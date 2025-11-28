# 配置参考手册 (Configuration Reference)

`drcom-core` 的配置系统非常灵活，支持 **TOML 配置文件**（推荐）和 **环境变量**（适合 Docker/云原生）。

## 1\. TOML 配置文件结构

配置文件通常命名为 `config.toml`。我们采用 **Profile（预设）** 的设计，允许你在一个文件中存储多套配置（例如：宿舍、实验室、家里），并通过 `profile="xxx"` 参数切换。

### 完整示例 (config.toml)

```toml
# 默认配置 (profile="default")
[profile.default]
# === 1. 核心认证信息 (必填) ===
username = "20230001"           # 宽带账号
password = "my_password"        # 宽带密码
server_ip = "192.168.167.1"     # 认证服务器 IP (并不是你的网关 IP)
host_ip = "10.100.20.5"         # 本机内网 IP (务必与 ipconfig/ifconfig 保持一致)
mac = "00:E0:4C:11:22:33"       # 本机 MAC 地址 (冒号分隔或无分隔均可)

# === 2. 基础网络设置 (选填) ===
drcom_port = 61440              # 默认 61440，极少变动
bind_ip = "0.0.0.0"             # 本地绑定 IP，0.0.0.0 表示绑定所有网卡
protocol_version = "D"          # 协议版本: "D" (默认) 或 "P"

# === 3. 详细指纹信息 (抓包获取) ===
# 以下参数通常需要通过 Wireshark 抓包，参考原版客户端的数据包填写
primary_dns = "114.114.114.114" # 主 DNS
secondary_dns = "8.8.8.8"       # 次 DNS (可选)
dhcp_server = "10.100.20.1"     # DHCP 服务器地址
host_name = "DESKTOP-PC"        # 主机名 (会对协议产生填充影响)
host_os = "Windows 10"          # 伪装的操作系统名

# === 4. 协议魔数 (高级/非必要勿动) ===
# 这些 Hex 字符串通常固定，除非你明确知道你们学校使用了魔改版
# 格式支持: "0x1234", "12 34", "1234"
os_info_hex = "94 00 00 00 06 00 00 00 00 00 00 00 28 0a 00 00 02 00 00 00" # Win10 指纹
keep_alive_version = "dc 02"    # 心跳版本，常见有 dc02, d802
auth_version = "2c 00"          # 认证版本
ipdog = "01"                    # IPDog 开关 (01=开)

# === 5. 另一个 Profile 示例 ===
[profile.lab]
username = "lab_user"
password = "lab_password"
server_ip = "172.16.1.1"
# ... 其他参数 ...
```

-----

## 2\. 参数详细说明

### 核心参数 (Essential)

这些参数是必须正确填写的，否则无法发起请求。

| 参数名 (TOML) | 参数名 (Env) | 类型 | 说明 |
| :--- | :--- | :--- | :--- |
| **username** | `DRCOM_USERNAME` | String | 您的上网账号。 |
| **password** | `DRCOM_PASSWORD` | String | 您的上网密码。 |
| **server\_ip** | `DRCOM_SERVER_IP` | IPv4 | **认证服务器**的地址。注意：这通常**不是**您的网关地址。您可以在官方客户端的设置中看到，或者抓包看发往哪个 IP（通常是 UDP 61440）。 |
| **host\_ip** | `DRCOM_HOST_IP` | IPv4 | **本机 IP**。Dr.COM 协议会校验包体内的 IP 与实际 IP 是否一致。如果您通过路由器使用，这里应填写路由器 WAN 口获取到的 IP。 |
| **mac** | `DRCOM_MAC` | String | **本机 MAC**。格式支持 `AA:BB:CC...` 或 `AABBCC...`。用于加密计算，必须正确。 |

### 网络指纹 (Fingerprint)

这些参数用于服务器校验客户端的合法性。如果服务器开启了严格校验，这些字段必须与官方客户端一致。

| 参数名 (TOML) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `primary_dns` | IPv4 | 0.0.0.0 | 主 DNS 地址。 |
| `secondary_dns` | IPv4 | 0.0.0.0 | 备用 DNS 地址。 |
| `dhcp_server` | IPv4 | 0.0.0.0 | DHCP 服务器地址。如果不确定，可以填 `0.0.0.0` 或网关地址。 |
| `host_name` | String | "Drcom-Core" | 计算机名。会影响数据包的长度和填充。 |
| `host_os` | String | "Windows 10" | 操作系统名。会影响数据包的长度和填充。 |

### 协议魔数 (Magic Numbers)

这些是协议中的固定特征码。**除非遇到错误代码 `0x15` (版本错误) 或频繁掉线，否则通常不需要修改默认值。**

所有 `Hex` 类型的参数均支持空格分隔（如 `dc 02`）或无分隔（如 `dc02`）。

| 参数名 (TOML) | 默认值 | 说明 | 常见变体 |
| :--- | :--- | :--- | :--- |
| `os_info_hex` | *(Win10特征)* | 操作系统详细指纹（20字节）。 | 极少变动 |
| `keep_alive_version` | `dc 02` | 心跳包中的版本号。 | `d8 02` (部分旧版) |
| `auth_version` | `2c 00` | 登录包中的协议版本。 | `6a 00` |
| `ipdog` | `01` | 是否开启 IPDog 监控。 | `00` (关闭) |
| `control_check_status` | `20` | 控制位。 | - |
| `adapter_num` | `01` | 网卡数量。 | - |
| `ror_status` | `false` | 是否启用 ROR 算法加密密码 (bool)。 | `true` |

### 填充调整 (Padding Adjustment)

针对魔改版 Dr.COM 的高级参数。如果抓包发现您的版本在某个字段后多了一段不明数据，可以使用这些参数进行填充。

  * `padding_after_ipdog`: IPDog 字段后的填充（默认为 4 字节 0x00）。
  * `padding_after_dhcp`: DHCP 字段后的填充（默认为 8 字节 0x00）。
  * `padding_auth_ext`: 扩展认证区前的填充（默认为 2 字节 0x00）。

-----

## 3\. 环境变量配置 (Docker / Env)

所有配置项都可以通过环境变量注入，格式为 `DRCOM_` + 大写参数名。

**优先级说明**：环境变量 \> TOML 文件 \> 代码默认值。

**示例 (docker-compose.yml)**:

```yaml
version: '3'
services:
  drcom:
    image: my-drcom-client
    environment:
      - DRCOM_USERNAME=2021001
      - DRCOM_PASSWORD=secret
      - DRCOM_SERVER_IP=192.168.1.1
      - DRCOM_HOST_IP=10.20.30.40
      - DRCOM_MAC=AA:BB:CC:DD:EE:FF
      - DRCOM_KEEP_ALIVE_VERSION=d802  # 修改默认值
    restart: always
```

-----

## 4\. 如何获取这些值？(抓包教程简述)

最准确的方法是在 Windows 上运行官方客户端，并使用 Wireshark 抓包。

1.  **准备**：安装 Wireshark，关闭所有无关网络软件。
2.  **抓包**：启动 Wireshark 监听网卡，过滤规则输入 `udp.port == 61440`。
3.  **操作**：点击官方客户端的“登录”。
4.  **分析**：
      * 找到第一个长度较大的包（通常是 **Login Request**）。
      * 在 Data 部分，对照本文档的参数说明（或者 `src/drcom_core/protocols/d_series/packets.py` 中的结构）寻找对应的十六进制值。
      * 例如 `host_ip` 通常在密码 MD5 之后，`keep_alive_version` 通常在心跳包 (Length=38/42) 的中间位置。