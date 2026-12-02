# Easy Connect (FESTO Connector)

面向工业现场的 PLC 数据采集与 MQTT 发布应用（当前版本 **v3.3**），支持 **Modbus TCP**、**Siemens S7** 与 **OPC UA**，内置 **Debug Bot** 用于实时巡检与 AI 辅助排障，提供中英文双语界面。

- 仓库地址：[https://github.com/Yingyu-Long/FESTO-Connector](https://github.com/Yingyu-Long/FESTO-Connector)
- 离线部署文档：[deploy/README.md](deploy/README.md)

## 核心功能

- **多协议 PLC 数据块采集**
  - **Modbus TCP**：支持按寄存器读取（`Read by registers`）与按数据块批量读取（`Read by Datablocks`），内置 **Standard MIP Function Block（58 寄存器标准块）** 与 **Custom Layout（自定义块结构）** 两种模式；支持 Big-Endian / Little-Endian 字序、共享 TCP 连接池与 Excel（`.xlsx`）模板导入/导出。
  - **Siemens S7**：读取 MIP Function Data Block，自动或自定义生成 MQTT Topic 并发布结构化 JSON `msg.payload`。
  - **OPC UA**：支持实时节点树浏览、按分组订阅数据块，并扩展指定数据字段的封装与推送。
- **轻量配置持久化**：PostgreSQL 仅存储 PLC、MQTT Broker 与 Debug Bot 的连接及配置信息，不存储高频采集数据；服务重启后自动恢复已保存的 Modbus 采集任务。
- **稳定 MQTT 发布机制**：针对标准气缸数据块内置 6 点时间戳周期一致性校验（防止撕裂、重复或未初始化数据误发），并支持在 Debug Bot 中按需触发 **Test Mode** 强制发数验证链路。
- **内置 Debug Bot（`/debug-bot`）**
  - **实时巡检（无需 API Key）**：气缸新鲜度监测与 3 类根因归类、MQTT 实时采样、Broker 消息堆积检测（含清空检测统计）、按需 Test Mode 发布、静态配置体检与系统运行健康检查。
  - **智能对话诊断**：兼容 OpenAI、Anthropic 与本地 Ollama 模型，支持 **Think / No-Think 思考深度切换**（`off` / `low` / `medium` / `high`），自动调用 7 个实时诊断工具定位故障。

## 系统架构

```
    UI <--> API
    API <--> DB
    API --> Poller
    Poller <--> PLC
    API --> MQTT
    API -. "实时采样 / 堆积检测 / 环回探针" .-> MQTT
    API -. "协议握手试读 / OPC UA 节点浏览" .-> PLC
```

## Modbus TCP 详解

### 1. Standard DB（标准 MIP Function Block）

- **单块大小**：每个标准 FB 固定占用 **58 个保持寄存器（116 Bytes）**，采用从 `0` 开始的零基地址寻址（地址上限 `65535`），可自由配置首个 DB 的起始地址与批量读取的 FB 数量。
- **批量读取策略**：受 Modbus FC03 单次最多读取 `125` 个寄存器限制，Connector 每次请求批量读取 **2 个 FB（116 个寄存器）**，在保证单个 FB 数据帧内完整的同时最大化采集吞吐。

| 变量名称（PLC / MQTT Key）          | 数据类型     | 位宽    | 寄存器数量 | 寄存器偏移 |
| ----------------------------------- | ------------ | ------- | :--------: | :--------: |
| `timestamp_DI_IPos_ON`              | `ULINT`      | 64 位   |     4      |   `0–3`    |
| `timestamp_DI_IPos_OFF`             | `ULINT`      | 64 位   |     4      |   `4–7`    |
| `timestamp_DI_EPos_ON`              | `ULINT`      | 64 位   |     4      |   `8–11`   |
| `timestamp_DI_EPos_OFF`             | `ULINT`      | 64 位   |     4      |  `12–15`   |
| `timestamp_DO_MCtrl12_ON`           | `ULINT`      | 64 位   |     4      |  `16–19`   |
| `timestamp_DO_MCtrl12_OFF`          | `ULINT`      | 64 位   |     4      |  `20–23`   |
| `timestamp_DO_MCtrl14_ON`           | `ULINT`      | 64 位   |     4      |  `24–27`   |
| `timestamp_DO_MCtrl14_OFF`          | `ULINT`      | 64 位   |     4      |  `28–31`   |
| `udiCycleCounter` (`cycle_counter`) | `UDINT`      | 32 位   |     2      |  `32–33`   |
| `sPartnumber` (`part_number`)       | `STRING[48]` | 48 字节 |     24     |  `34–57`   |

> 合计：**58 registers / 116 bytes per Datablock**。发布标准 FB JSON 时会附带 `isThisAutomaticMode: true`。

#### 气缸周期校验与行程耗时计算

正常模式下，Connector 启动时会先对初始数据完成基线校准（Calibrate），随后仅在 6 个关键时间戳严格满足完整「缩回 → 伸出 → 缩回」单调时序（`0 < MCtrl14_ON < IPos_OFF < EPos_ON < MCtrl12_ON < EPos_OFF < IPos_ON`，确保 `MCtrl12_ON > EPos_ON`）且较上一基线全量推进时，才判定为一组新数据并发布 MQTT 消息；基于这 6 个时间戳可计算气缸 4 个关键行程耗时（单位 `ms`）：

```text
t1（伸出响应延迟） = timestamp_DI_IPos_OFF - timestamp_DO_MCtrl14_ON
t2（伸出运动耗时） = timestamp_DI_EPos_ON  - timestamp_DI_IPos_OFF
t3（缩回响应延迟） = timestamp_DI_EPos_OFF - timestamp_DO_MCtrl12_ON
t4（缩回运动耗时） = timestamp_DI_IPos_ON  - timestamp_DI_EPos_OFF
```

### 2. Customized DB（自定义数据块）

支持按需定义字段数量,变量名称,数据类型及位宽/字节长度，自动计算每个字段的寄存器占用与偏移量（单块上限 **125 个寄存器**），支持 Excel 模板导出与导入。

![Modbus TCP Custom Layout](docs/images/modbus-custom-layout.png)

### 3. MQTT Output 配置

支持设置数据块数量（`Number of Datablocks`）、起始地址（`Start address`）、字序（`Big-Endian` / `Little-Endian`）及轮询周期（`Polling interval`），每个 DB 均可绑定独立的 MQTT Topic，并支持通过 Excel 模板批量导入与导出。

![Modbus TCP MQTT Output](docs/images/modbus-mqtt-output.png)

## Debug Bot 与 Agent Tools

点击顶部导航栏右侧 **Debug Bot** 即可进入诊断界面：

- **实时巡检（Quick Diagnostics）**：无需配置大模型 API Key，直接执行气缸新鲜度监测、MQTT 实时采样、Broker 堆积检测（支持清空本地背压统计）、按需 **Test Mode** 测试发布、配置审计与系统健康检查。
- **对话诊断（Chat）**：配置 OpenAI 兼容接口（如 DeepSeek、OpenAI、Qwen、OpenRouter）、Anthropic 或本地 Ollama 后，即可通过自然语言排障；输入框内置 **Think / No-Think** 开关与思考深度（`Low` / `Med` / `High`）选择。

内置 7 个诊断 Agent Tools：

| Tool 名称                          | 核心作用                                                                                                                                                                                                       | 常见排查场景                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `subscribe_connector_mqtt`         | 实时订阅已配置（或指定）Topic 采样 1–10s，统计推送速率、校验 6 点气缸时间戳并计算 `t1`–`t4` 四个行程耗时（ms）                                                                                                 | 查 Broker 是否收到数据、JSON 字段格式是否正常、气缸动作耗时是否合理 |
| `diagnose_mqtt_broker_backlog`     | 结合三项实时指标判断 Broker 是否堆积：<br>1. `$SYS/#` 队列/丢包/离线会话/收发速率<br>2. Connector 发送端背压（in-flight、PUBACK 延迟、超时、Socket 缓冲）<br>3. 非保留 QoS 1 环回延迟探测                      | 排查消息积压、消费端跟不上、发布卡顿或 Broker 拥塞                  |
| `inspect_modbus_datablocks`        | 检查所有活跃 Modbus 气缸数据块的新鲜度，并将未刷新气缸精确归为 3 类根因：`READ_FAILED`（读不上 PLC）、`DATA_UNCHANGED`（读成功但寄存器未变化）、`PARTIAL_CHANGE_REJECTED`（部分变化但不符 6 时间戳新发送标准） | 排查“某个气缸一直不发数 / 数据停止更新”的准确根因                   |
| `validate_connector_configuration` | 对数据库保存的配置做静态深度审计：寄存器地址越界（`> 65535`）、FC03 批量读取次数与轮询周期是否匹配、寄存器区间重叠、重复或非法 MQTT Topic、自定义布局与重复 PLC ID                                             | 上线前配置审计、排查读错地址或串 Topic                              |
| `test_plc_and_mqtt_connectivity`   | 主动执行 **TCP 建连 + 协议层握手**（Modbus FC03 试读 / OPC UA 连接 / MQTT 握手）并拆分各阶段延迟                                                                                                               | 快速区分网络不通、端口拒绝、协议异常或鉴权失败                      |
| `get_system_runtime_health`        | 检查 PostgreSQL 连通性与延迟、Node.js 运行时长与内存占用、活跃轮询器数量及后端最近诊断错误日志缓冲区                                                                                                           | 排查后端报错、数据库异常、进程重启或内存异常                        |
| `diagnose_opcua_and_siemens`       | 检查已保存与运行中的 Siemens S7（MIP 数据块、气缸/阀标识及解析后的 MQTT Topic）和 OPC UA 轮询状态，支持实时浏览 OPC UA 节点树                                                                                  | 排查 Siemens S7 / OPC UA 采集状态与节点路径问题                     |

## 快速开始

### 方式一：本地开发运行

#### 环境依赖

- Node.js `20.19+` 或 `22.12+`
- PostgreSQL
- MQTT Broker（如 Mosquitto）

#### 1. 安装依赖

```bash
npm install
```

#### 2. 初始化 PostgreSQL

创建数据库 `festo_connector` 并执行建表语句（也可直接使用 [deploy/init/01-schema.sql](deploy/init/01-schema.sql)）：

```sql
CREATE TABLE IF NOT EXISTS connector_configurations (
  id TEXT PRIMARY KEY,
  configuration JSONB NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS debug_bot_configurations (
  id TEXT PRIMARY KEY,
  configuration JSONB NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### 3. 配置环境变量

```bash
cp .env.example .env
```

按本地环境修改 `.env`：

````

#### 4. 启动前后端服务

在两个终端分别启动后端与前端：

```bash
npm run server
````

```bash
npm run dev
```

### 方式二：Docker 离线部署

项目提供完整的 Docker 离线交付方案（含应用镜像与 PostgreSQL 17），详细部署、运维与升级步骤请参阅 [deploy/README.md](deploy/README.md)。
