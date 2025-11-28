
# 安装指南

`drcom-core` 被设计为零依赖的轻量级库，但为了确保最佳的开发体验和系统稳定性，我们建议遵循以下步骤进行安装。

## 1. 环境要求

在开始之前，请确保您的运行环境满足以下要求：

* **操作系统**: Windows, macOS, Linux (包括 Ubuntu, Debian, CentOS, OpenWrt 等)
* **Python 版本**: **Python 3.13** 或更高版本。
    * *原因*: 本项目使用了 Python 3.11+ 引入的 `tomllib` 标准库以及 Python 3.13 的部分新特性。

### 检查 Python 版本
在终端（Terminal）或命令提示符（CMD）中运行：
```bash
python --version

````

如果显示的版本低于 3.13，请前往 [[Python 官网](https://www.python.org/downloads/)](https://www.python.org/downloads/) 下载并升级。

-----

## 2\. 推荐：使用虚拟环境

为了避免污染您的系统 Python 环境，强烈建议在虚拟环境（Virtual Environment）中安装本项目。

### 创建虚拟环境

```bash
# 在项目根目录下运行
python -m venv .venv
```

### 激活虚拟环境

  * **Windows (PowerShell)**:
    ```powershell
    .\.venv\Scripts\Activate.ps1
    ```
  * **Windows (CMD)**:
    ```cmd
    .\.venv\Scripts\activate.bat
    ```
  * **Linux / macOS**:
    ```bash
    source .venv/bin/activate
    ```

激活成功后，您的命令行提示符前通常会出现 `(.venv)` 字样。

-----

## 3\. 安装步骤

由于本项目目前处于开发阶段，建议直接从源代码安装。

### 方法 A: 开发者模式 (推荐)

使用“可编辑模式”安装，这样您对源代码 (`src/`) 的任何修改都会立即生效，无需重新安装。

```bash
# 1. 克隆仓库
git clone [https://github.com/CaelestisAstesia/Drcom-Core.git](https://github.com/CaelestisAstesia/Drcom-Core.git)

# 2. 进入目录
cd Drcom-Core

# 3. 执行安装 (注意末尾的点)
pip install -e .
```

### 方法 B: 普通安装

如果您只是想使用该库而不需要修改代码：

```bash
pip install .
```

-----

## 4\. 验证安装

安装完成后，可以通过简单的 Python 命令来验证是否成功。

在终端中输入 `python` 进入交互式环境，然后尝试导入：

```python
>>> import drcom_core
>>> print(drcom_core.__version__)
1.0.0
>>> from drcom_core import DrcomCore
>>> # 如果没有报错，说明安装成功
```

-----

## 5\. 常见问题 (Troubleshooting)

**Q: 报错 `ModuleNotFoundError: No module named 'tomllib'`**

  * **原因**: 您的 Python 版本低于 3.11。`tomllib` 是在 Python 3.11 中加入标准库的。
  * **解决**: 请升级 Python 到 3.13+。如果不方便升级，您也可以尝试安装第三方回退库 `pip install tomli`，但需要手动修改源码中的导入语句（不推荐）。

**Q: 报错 `command not found: pip`**

  * **原因**: Python 环境未正确配置环境变量，或未安装 pip。
  * **解决**: 尝试使用 `python -m pip install -e .` 或 `python3 -m pip install -e .` 代替。

**Q: 在 Linux (如 Ubuntu) 上提示权限错误**

  * **解决**: 如果未通过虚拟环境安装，可能需要 `sudo` 权限。但我们强烈建议**不要**使用 `sudo pip`，而是使用虚拟环境或 `pip install --user -e .`。

<!-- end list -->

```
