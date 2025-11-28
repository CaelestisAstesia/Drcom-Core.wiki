# 架构设计与原理

`drcom-core` 并非只是对旧版脚本的简单重写，而是采用现代软件工程理念重新设计的认证框架。本篇文档将深入剖析其内部架构、设计模式以及核心组件的交互流程。

## 1\. 设计哲学

在构建本项目时，我们遵循了以下核心原则：

  * **关注点分离 (SoC)**：核心引擎只管生命周期，协议策略只管数据包交互，网络层只管收发 IO。
  * **配置与状态分离**：配置 (`DrcomConfig`) 是只读的，状态 (`DrcomState`) 是易变的。
  * **无状态协议逻辑**：封包构建模块 (`packets.py`) 是纯函数集合，不持有任何副作用。
  * **类型安全**：利用 Python 3.13 的类型系统，消除隐式转换带来的 Bug。

## 2\. 宏观架构图

系统采用了经典的 **外观模式 (Facade)** + **策略模式 (Strategy)** 架构。

```mermaid
graph TD
    User[用户代码 / CLI] -->|调用| Core["核心引擎 (DrcomCore)"]
    
    subgraph "Drcom-Core Library"
        Core -->|读取| Config["配置 (DrcomConfig)"]
        Core -->|持有| State["状态 (DrcomState)"]
        Core -->|驱动| Net["网络层 (NetworkClient)"]
        
        Core -->|委托| Strategy["协议策略 (BaseProtocol)"]
        
        Strategy -.->|实现| D_Proto["D版协议 (Protocol520D)"]
        Strategy -.->|实现| P_Proto["P版协议 (ProtocolPPPoE)"]
        
        D_Proto -->|读写| State
        D_Proto -->|调用| Net
        D_Proto -->|调用| Packets["封包构建器 (Packets)"]
    end
```

## 3\. 核心组件详解

### 3.1 核心引擎 (The Engine)

  * **类名**: `DrcomCore` (`src/drcom_core/core.py`)
  * **角色**: **Facade (外观)**
  * **职责**:
      * 它是外部世界与库交互的唯一入口。
      * 负责组装各个组件（将 Config、State、Network 注入到 Protocol 中）。
      * 管理心跳守护线程的生命周期（启动、停止、异常捕获）。
      * 通过回调函数向外部报告状态变更 (Idle -\> Connecting -\> Online)。

### 3.2 协议策略 (The Strategy)

  * **基类**: `BaseProtocol` (`src/drcom_core/protocols/base.py`)
  * **实现**: `Protocol520D` (`src/drcom_core/protocols/d_series/strategy.py`)
  * **角色**: **Strategy (策略)**
  * **职责**:
      * 屏蔽不同版本 Dr.COM 协议的差异（D版、P版、X版）。
      * 实现具体的 `login()`, `keep_alive()`, `logout()` 逻辑。
      * **D版特有逻辑**：
          * 管理复杂的 KeepAlive2 序列号状态机 (Init Sequence -\> Loop Sequence)。
          * 处理 Challenge -\> Login 的哈希计算流程。

### 3.3 封包构建器 (Packet Builders)

  * **模块**: `src/drcom_core/protocols/d_series/packets.py`
  * **角色**: **Functional Helper (纯函数集合)**
  * **特点**:
      * **完全无状态**：函数签名通常是 `build_xxx(params) -> bytes`。
      * **易于测试**：不需要 Mock 网络或状态即可单独对封包逻辑进行单元测试。
      * 不包含任何业务逻辑（如重试、状态跳转），只负责“数据结构”与“二进制流”的转换。

### 3.4 状态容器 (The State)

  * **类名**: `DrcomState` (`src/drcom_core/state.py`)
  * **角色**: **Data Transfer Object (数据容器)**
  * **职责**:
      * 存储会话期间产生的易变数据：`salt` (盐值), `auth_info` (令牌), `keep_alive_serial_num` (心跳序号)。
      * **设计亮点**：将状态从协议逻辑中剥离，使得“重置会话”变得非常简单——只需丢弃旧的 State 实例并创建一个新的即可。

### 3.5 配置对象 (The Config)

  * **类名**: `DrcomConfig` (`src/drcom_core/config.py`)
  * **角色**: **Immutable Configuration (不可变配置)**
  * **特点**:
      * 使用 `@dataclass(frozen=True)` 定义，确保运行时不可修改。
      * 在加载阶段即完成强类型校验（如将 Hex 字符串 `"dc 02"` 清洗并转换为 `b'\xdc\x02'`），保证后续逻辑拿到的数据绝对干净。

## 4\. 关键流程分析

### 4.1 登录流程 (Login Flow)

1.  **初始化**: `DrcomCore` 实例化，加载配置，绑定端口。
2.  **委托**: 用户调用 `core.login()`，Core 委托给 `protocol.login()`。
3.  **握手 (Challenge)**:
      * Protocol 调用 `packets.build_challenge()` 生成数据包。
      * 通过 `net_client` 发送，并接收响应。
      * 解析响应中的 `Salt`，存入 `state.salt`。
4.  **认证 (Login)**:
      * Protocol 从 `config` 读取账号密码，从 `state` 读取 Salt。
      * 调用 `packets.build_login()`，该函数内部进行多次 MD5 和 CRC 运算。
      * 发送并等待响应。
5.  **结果**:
      * 成功：解析 `AuthInfo` 存入 `state`，返回 True。
      * 失败：解析错误码 (如 `0x03`)，抛出 `AuthError`。

### 4.2 心跳保活 (Keep-Alive Mechanism)

D版协议的心跳机制较为特殊，分为两个阶段：

1.  **KA1 (0xFF)**:
      * **目的**: 验证客户端是否持有正确的 Session（通过 Salt 和 Password 哈希验证）。
      * **行为**: 发送 0xFF 包，服务器回复 0x07。
2.  **KA2 (0x07)**:
      * **目的**: 防止重放攻击，检测在线时长。
      * **行为**: 维护一个 0-255 循环的序列号 (`packet_number`) 和一个动态签名字段 (`tail`)。
      * **状态机**:
          * **Init 阶段**: 刚登录时，连续发送 2 个 Type=1 包和 1 个 Type=3 包，建立初始序列。
          * **Loop 阶段**: 之后每次心跳，发送 1 个 Type=1 包和 1 个 Type=3 包。

## 5\. 目录结构说明

```text
src/drcom_core/
├── core.py             # [Facade] 核心引擎入口
├── config.py           # [Model] 配置加载与校验
├── state.py            # [Model] 运行时状态定义
├── network.py          # [IO] UDP Socket 封装
├── utils.py            # [Util] CRC, MD5, ROR 等通用算法
├── exceptions.py       # [Error] 异常体系定义
└── protocols/          # [Strategy] 协议策略层
    ├── base.py         # 策略基类接口
    └── d_series/       # D版协议实现
        ├── strategy.py # 流程控制与状态机
        ├── packets.py  # 封包构建与解析 (纯函数)
        └── constants.py# 协议常量 (魔数)
```

## 6\. 扩展指南

如果您想支持 **P版 (PPPoE)** 协议：

1.  在 `src/drcom_core/protocols/` 下新建 `p_series/` 目录。
2.  编写 `packets.py` 实现 P 版的封包结构。
3.  继承 `BaseProtocol` 实现 `ProtocolPPPoE` 类。
4.  在 `DrcomCore._load_strategy` 方法中添加分支逻辑：`if ver == 'P': ...`。