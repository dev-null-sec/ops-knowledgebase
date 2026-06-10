# Python 是什么与环境

Shell 适合把现成命令串起来，Python 更适合把数据、分支、异常和报告组织成清楚的脚本。脚本里开始出现 JSON 解析、接口调用、失败重试、批量目标清单时，继续用 Shell 拼下去会越来越难改。Python 的位置大致在这里：命令仍然可以交给系统工具执行，判断、整理、记录和输出交给 Python。

写 Python 脚本时涉及三个对象：`.py` 文件、Python 解释器、依赖环境。很多”本地能跑，定时任务里失败”的问题，本质都出在这三者没有对齐。

```mermaid
flowchart LR
    file["脚本文件<br/>check_disk.py"] --> interpreter["Python 解释器<br/>python3 / .venv/bin/python"]
    interpreter --> stdlib["标准库<br/>pathlib / json / logging / subprocess"]
    interpreter --> packages["第三方包<br/>requests / pyyaml / paramiko"]
    stdlib --> os["操作系统<br/>文件 / 进程 / 网络"]
    packages --> os
```

`.py` 文件只是文本，操作系统不能直接理解里面的 Python 语法。负责执行代码的是解释器。解释器再去加载标准库和第三方包，最后调用文件、网络、进程这些系统能力。

## 一、环境检查

写脚本前先看机器上有哪些 Python 命令，以及这些命令分别指向哪里。

Linux：

```bash
python --version
python3 --version
which python
which python3
```

Windows PowerShell：

```powershell
py -0p
py -3 --version
py -3 -m pip --version
```

`python` 这个命令在不同机器上含义不稳定。老系统里它可能指向 Python 2，也可能根本不存在。服务器脚本里更稳的写法是使用 `python3`、`uv run python`，或者直接写虚拟环境里的解释器路径。

常见问题可以按三层看：

| 层面 | 现象 | 检查入口 |
|---|---|---|
| 解释器 | `python` 找不到、版本太旧、f-string 报语法错误 | `python3 --version`、`which python3` |
| 依赖包 | `ModuleNotFoundError: No module named ...` | `uv pip list`、虚拟环境路径 |
| 系统能力 | 文件没权限、命令不存在、端口不通 | 文件权限、PATH、防火墙、系统日志 |

## 二、解释器安装

Python 3 是默认选择。脚本里用了 f-string、类型注解、新版标准库功能时，解释器版本太低会直接报语法错误。

Rocky / RHEL / CentOS：

```bash
# 安装解释器和传统 pip 工具
dnf install -y python3 python3-pip

python3 --version
python3 -m pip --version
```

Ubuntu / Debian：

```bash
apt-get update

# python3-venv 用于创建虚拟环境
apt-get install -y python3 python3-venv python3-pip

python3 --version
python3 -m pip --version
```

Windows 通常用 python.org 安装包或 winget。安装包里的 “Add Python to PATH” 影响 PowerShell 能不能直接找到 `python` 命令。已经安装但命令找不到时，先用 `py -0p` 看 Python 启动器能不能找到解释器。

## 三、依赖隔离

Python 自带一部分库，叫标准库。文件路径、JSON、日志、子进程这些能力已经在标准库里：

| 库 | 常见用途 |
|---|---|
| `pathlib` | 路径拼接、判断文件是否存在 |
| `json` | 读写 JSON |
| `logging` | 输出带时间和级别的日志 |
| `subprocess` | 调用系统命令 |
| `shutil` | 复制文件、查看磁盘使用率 |
| `configparser` | 读取 ini 配置 |

还有一些能力不在标准库里，比如 HTTP 请求、SSH、MySQL、Redis、YAML，这些要装第三方包：

| 包 | 常见用途 |
|---|---|
| `requests` | 调 HTTP API |
| `paramiko` | SSH 连接远端主机 |
| `pymysql` | 连接 MySQL |
| `redis` | 连接 Redis |
| `pyyaml` | 处理 YAML |

所有包都装进系统 Python 时，不同脚本的依赖版本会互相影响。脚本 A 需要 `requests 2.28`，脚本 B 升级到 `requests 3.0`——`pip install` 会直接覆盖，脚本 A 可能因为 API 变化而跑不起来。系统自带的 Python 版本也可能有特定约束（比如 CentOS 7 的 yum 依赖系统 Python 2），往里面装包风险更大。虚拟环境的作用是给每个项目单独准备一套包目录，脚本用哪个解释器启动，就从哪个环境里找包。

```mermaid
flowchart TB
    system["系统 Python"] --> projectA["项目 A 虚拟环境<br/>requests 2.x"]
    system --> projectB["项目 B 虚拟环境<br/>requests 3.x"]
    projectA --> scriptA["巡检脚本"]
    projectB --> scriptB["发布工具"]
```

虚拟环境不是另一个操作系统，只是一套独立的 Python 包目录。脚本用哪个解释器启动，就会从哪个环境里找包。

## 四、项目依赖管理

Python 脚本项目如果只靠 `python3 -m venv`、`pip install`、`requirements.txt` 和手动 `activate`，常见问题是依赖装到了哪个环境不清楚，换机器后版本不一致，cron 或 systemd 里没有加载虚拟环境。`uv` 把创建项目、创建虚拟环境、安装依赖、锁定版本和运行命令放在同一套入口里：`uv add` 写依赖并更新锁文件，`uv run` 用项目环境执行脚本，`uv sync` 在新机器上恢复环境。

机器上需要先安装 `uv`，安装完成后它是一个命令行工具，用来管理 Python 项目环境。

安装 uv：

```bash
# 安装脚本会提示 uv 被放到哪个用户目录
curl -LsSf https://astral.sh/uv/install.sh | sh

uv --version
```

Windows PowerShell：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

uv --version
```

安装后提示 `uv: command not found`，通常是终端还没刷新 PATH。重新打开终端，或者按安装输出把 uv 所在目录加入 PATH。

一个最小脚本项目可以长这样：

```text
ops-scripts/
├── pyproject.toml
├── uv.lock
└── scripts/
    └── check_disk.py
```

`pyproject.toml` 记录项目和依赖，`uv.lock` 锁定具体版本，`scripts/` 放脚本文件。换机器运行时，锁文件能减少“同一个包不同版本导致行为不一样”的问题。

创建项目并安装依赖：

```bash
uv init ops-scripts
cd ops-scripts

# requests 会写入 pyproject.toml，并安装到项目虚拟环境
uv add requests

# 用项目环境执行 Python
uv run python --version
uv pip list
```

传统虚拟环境也能完成类似的事：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests
```

区别在于 uv 项目里通常不用手动 `activate`，直接通过 `uv run` 进入项目环境。cron 或 systemd 里执行脚本时，这一点很有用，因为非交互环境不会自动加载交互式终端里的虚拟环境。

## 五、包索引配置

访问 PyPI 慢或超时时，可以给 pip 或 uv 配置镜像源。

pip 临时使用镜像：

```bash
python3 -m pip install requests -i https://pypi.tuna.tsinghua.edu.cn/simple
```

pip 用户级配置：

```bash
python3 -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
python3 -m pip config set global.timeout 60
python3 -m pip config list
```

uv 临时使用镜像：

```bash
uv add requests --default-index https://pypi.tuna.tsinghua.edu.cn/simple
```

uv 当前 shell 临时生效：

```bash
export UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple
uv add requests
```

Windows PowerShell：

```powershell
$env:UV_DEFAULT_INDEX = "https://pypi.tuna.tsinghua.edu.cn/simple"
uv add requests
```

常见镜像源：

| 镜像 | 地址 |
|---|---|
| 清华 | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| 阿里云 | `https://mirrors.aliyun.com/pypi/simple/` |
| 腾讯云 | `https://mirrors.cloud.tencent.com/pypi/simple` |
| 华为云 | `https://repo.huaweicloud.com/repository/pypi/simple` |

`https` 镜像源通常不需要额外设置 `trusted-host`。公司内部 `http` 源或证书异常的源，才会涉及证书和信任配置。

## 六、入口结构

一个 `.py` 文件通常把主要流程放进 `main()`。

新增文件：`scripts/hello.py`

```python
#!/usr/bin/env python3
"""最小 Python 脚本入口。"""


def main():
    # 主要逻辑放在 main 里，之后更容易拆函数和测试。
    print("hello python")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`#!/usr/bin/env python3` 是 shebang。Linux 上给脚本加执行权限后，系统会按这一行找到解释器：

```bash
chmod +x scripts/hello.py
./scripts/hello.py
```

`if __name__ == "__main__":` 用来区分直接执行和被其他文件 import。直接执行时进入 `main()`；被 import 时只加载函数，不自动跑主流程。脚本拆成多个文件后，这个写法能减少很多意外执行。

## 七、磁盘检查脚本

磁盘检查脚本只用标准库，适合当作起点。它做三件事：读取磁盘使用率、打印结果、按退出码告诉外层系统是否异常。

新增文件：`scripts/check_disk.py`

```python
#!/usr/bin/env python3
"""检查指定挂载点的磁盘使用率。"""

import shutil
import sys


def check_disk(path, warning_percent):
    # shutil.disk_usage 返回 total、used、free，单位是字节。
    total, used, free = shutil.disk_usage(path)
    used_percent = used / total * 100

    print(f"path={path} used={used_percent:.2f}% free={free // (1024 ** 3)}GB")

    # 返回布尔值，让 main 统一处理退出码。
    return used_percent < warning_percent


def main():
    path = "/"
    warning_percent = 80

    if check_disk(path, warning_percent):
        return 0

    print(f"disk usage reached warning threshold: {warning_percent}%", file=sys.stderr)
    return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

运行：

```bash
uv run python scripts/check_disk.py
echo $?
```

退出码 `0` 表示正常，非零表示异常。cron、systemd、CI、监控探针都依赖退出码判断脚本结果。脚本只打印“磁盘满了”，但退出码仍然是 `0`，外层系统就会把失败当成成功。
