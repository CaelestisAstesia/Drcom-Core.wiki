# 快速开始

本指南将带领您使用 `drcom-core` 库编写一个完整的认证客户端脚本。

## 1\. 准备配置 (config.toml)

在您的项目根目录下创建一个名为 `config.toml` 的文件。这是最基本的配置模板，请替换为您的真实信息。

> **提示**：关于 `host_ip`、`mac` 等参数如何获取，或者如何使用环境变量配置，请查阅 [配置文件详解](Configuration)

```toml
[profile.default]
# === 必填：账号信息 ===
username = "YOUR_STUDENT_ID"
password = "YOUR_PASSWORD"

# === 必填：服务器信息 ===
# 认证服务器 IP 
server_ip = "192.168.1.1"
# 确保此 IP 是您本机在内网中获取到的真实 IP
host_ip = "10.10.20.55"

# === 必填：物理地址 ===
# 必须与您上网网卡的 MAC 地址一致 (格式: XX:XX:XX...)
mac = "AA:BB:CC:DD:EE:FF"

# === 选填：其他 ===
# 如果您的学校使用 D 版协议，通常保持 "D" 即可
protocol_version = "D"
```

-----

## 2\. 最小化示例 (Minimal Example)

这是让程序跑起来的最少代码量。

创建文件 `simple_login.py`：

```python
import time
from pathlib import Path
from drcom_core import DrcomCore, load_config_from_toml

def main():
    # 1. 加载配置
    config = load_config_from_toml(Path("config.toml"))

    # 2. 初始化核心
    core = DrcomCore(config)

    # 3. 登录
    print("正在连接...")
    if core.login():
        print("✅ 登录成功！")
        
        # 4. 启动后台心跳 (至关重要，否则几分钟后会掉线)
        core.start_heartbeat()
        
        # 5. 阻塞主线程，防止程序退出
        while True:
            time.sleep(1)
    else:
        print("❌ 登录失败。")

if __name__ == "__main__":
    main()
```

运行它：

```bash
python simple_login.py
```

-----

## 3\. 生产级示例 (Robust Example)

在实际使用中（例如作为系统服务运行），我们需要更健壮的代码。下面的示例增加了：

  * **日志记录 (Logging)**：便于排查问题。
  * **状态回调 (Callback)**：实时感知掉线或重连。
  * **优雅退出 (Signal Handling)**：捕获 Ctrl+C，执行正常的注销 (Logout) 流程。

创建文件 `main.py`：

```python
import logging
import signal
import sys
import time
from pathlib import Path

from drcom_core import DrcomCore, CoreStatus, load_config_from_toml
from drcom_core.exceptions import DrcomError

# 配置日志格式
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S"
)
logger = logging.getLogger("MyDrcomClient")

# 全局变量，用于在信号处理中访问 core
core_engine = None

def on_status_change(status: CoreStatus, message: str):
    """
    当底层状态发生变化时被调用
    """
    logger.info(f"👉 状态变更 [{status.name}]: {message}")
    
    if status == CoreStatus.OFFLINE:
        # 这里可以添加额外的逻辑，例如发送邮件通知管理员
        pass

def signal_handler(sig, frame):
    """
    捕获 Ctrl+C (SIGINT) 信号，执行优雅退出
    """
    print("\n")
    logger.warning("接收到退出信号，正在注销...")
    if core_engine:
        core_engine.stop()
    sys.exit(0)

def main():
    global core_engine

    # 注册信号处理器
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)

    try:
        # 1. 加载配置
        # 这里演示如何加载特定的 Profile (例如 'dormitory')
        config_path = Path("config.toml")
        if not config_path.exists():
            logger.error(f"配置文件未找到: {config_path}")
            return

        config = load_config_from_toml(config_path, profile="default")
        logger.info(f"配置已加载: 用户 {config.username} @ {config.server_address}")

        # 2. 初始化引擎
        core_engine = DrcomCore(config, status_callback=on_status_change)

        # 3. 执行登录
        # login() 是同步阻塞方法，会根据网络情况等待数秒
        if core_engine.login():
            # 4. 开启心跳
            # start_heartbeat() 是异步非阻塞的，会启动一个 Daemon 线程
            core_engine.start_heartbeat()
            
            logger.info("客户端已就绪，按 Ctrl+C 停止运行。")
            
            # 主循环：这里仅仅是保持主线程存活
            # 您可以在这里做其他事情，比如定时检查网络连通性
            while True:
                time.sleep(1)
        else:
            logger.error("登录失败，请检查日志中的错误详情。")

    except DrcomError as e:
        logger.error(f"发生预期内的 Dr.COM 错误: {e}")
    except Exception as e:
        logger.exception(f"发生未预期的崩溃错误: {e}")
    finally:
        # 确保在异常退出时也尝试清理资源
        if core_engine:
            core_engine.stop()

if __name__ == "__main__":
    main()
```

## 4\. 下一步

  * **配置详解**: 阅读 [配置文件详解](Configuration) 了解 `config.toml` 中的每一个参数，特别是如何处理 `0x03` (密码错误) 或 `0x07` (IP不匹配) 错误。
  * **Docker 部署**: 如果你想在 Docker 中运行，请参考 [环境变量配置](Environment-Variables)。