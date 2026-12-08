# Cadence Python 实践经验参考

这是一份 Cadence Python 脚本实践参考。要从外部运行任务，可先查[各工具的批处理参数](#批处理命令行参数)或[在 Windows 下启动 PowerSI 的示例](#外部启动示例以-powersi-为例)；排查结果时，可直接看[步骤进度的含义](#启动器看到的状态分别说明什么)和[Touchstone 导出的同名文件](#touchstone-导出处理同名-ckt-文件)。

## 按模块查 API

以下六份官方模块文档导出自 **Sigrity and Systems Analysis 2026.1 系列** Python 环境。下载后用浏览器打开对应 HTML，搜索类名或函数名即可查看参数和返回值。离线查阅不需要安装 Cadence；执行示例则需要支持相应接口或启动参数的工具，并自行准备脚本和工程文件。

- [`sigrity`](SigritySuite.sigrity.html)：Layout Workbench 工具的基础函数，如获取脚本目录、保存并退出。
- [`curvedb`](SigritySuite.curvedb.html)：BNP Viewer 的曲线、网络和结果导出接口。
- [`mat`](SigritySuite.mat.html)：Material Manager，查找材料及其属性。
- [`amm`](SigritySuite.amm.html)：Analysis Model Manager，管理分析模型。
- [`diagram`](SigritySuite.diagram.html)：图表视图中的块模型、实例和连接。
- [`cmsa3d`](cmsa3d.html)：Clarity 3D Workbench 和 Celsius 3D 的 Python 接口。

部分 HTML 内的包索引和 Python 内置类链接指向未随库提供的页面。遇到这类链接时，可返回上面的模块列表，直接在对应页面内搜索。

## 命令合集的导出方式

如果要查看自己安装的版本，可在对应的 Cadence Python 环境中用 `pydoc` 导出模块文档。先选一个单独的输出目录作为当前工作目录，再将下例两处 `模块名` 替换为实际可导入的模块名；`writedoc` 会把 HTML 写入当前目录。

```python
import pydoc
import 模块名
pydoc.writedoc(模块名)
```

## 批处理命令行参数

下例从命令行启动 Broadband SPICE，不打开图形界面，执行指定的 Python 脚本。这里的开关由可执行文件解析，不是 Python 模块的函数。

```cmd
BroadbandSPICE.exe -b -NoUI -py "example.py"
```

- `-b`：在 Broadband SPICE 中选择批处理提取模式。
- `-NoUI`：不启动图形界面。在没有图形会话的 Linux 控制台或计算集群上通常需要此选项；用于其他工具时须确认其支持该开关。
- `-py`：指定由工具执行的脚本文件。Broadband SPICE 手册也列出了 `*.py` 命令行选项。

以下按产品手册摘录区分各工具的 `-b`，具体行为以安装版本为准：

| 工具 | `-b` 的作用及省略时的行为 |
| --- | --- |
| Broadband SPICE | 以批处理提取模式运行。在 Passivity Mode IV 下，这是默认行为，可省略 `-b`。 |
| PowerSI | 进入批处理模式，使批处理仿真参数表中的其他开关生效。省略 `-b` 时，按 `.spd` 文件指定的模式仿真。 |
| XcitePI | `-b` 或 `/b` 均表示无 GUI 批处理，仿真结束后程序自动退出。省略时进入交互模式，仿真结束后程序不会自动退出。 |
| T2B | 以批处理模式运行。 |

XtractIM、OptimizePI 和 Translators 系列（如 SPDLinks、Pads2Spd、Dsn2Spd）的批处理命令也以 `-b` 开头。这不表示它们都支持 Broadband SPICE 示例中的整组参数，也不表示它们都会在任务完成后自动退出。

### PowerSI：直接仿真已有工程

据 2026.1 产品手册的检索摘要，`powersi.exe -b "工程.spd"` 不带脚本时会加载指定工程，按工程已有设置直接开始仿真，不会停下来等待设置。这不等于不能调整任何参数：有对应批处理开关的选项可以在启动时指定。如果需要先修改端口、替换模型，再启动求解，则应使用业务脚本明确执行顺序。

## 外部启动示例：以 PowerSI 为例

在已验证的 Windows PowerSI 环境中，`powersi.exe -py 脚本路径` 会启动新进程，由 PowerSI 执行业务脚本，不要求隐藏窗口。这不是接管已有窗口的接口，也不能仅替换程序名就套用到其他工具。下面三种写法使用相同的准备条件：将环境变量 `POWERSI_EXE` 设为 `powersi.exe` 的实际路径，准备自己的 `simulation.py`，在脚本所在目录运行示例。

### PowerShell：从终端启动

```powershell
$powerSI = (Resolve-Path $env:POWERSI_EXE).Path
$script = (Resolve-Path ./simulation.py).Path
& $powerSI -py $script
```

### 外部 Python：启动后立即返回

适合外部程序需要继续响应操作的情况。PID 标识刚启动的进程，不表示业务脚本已经执行成功。此写法默认继承外部程序的工作目录。

```python
import os
import subprocess
from pathlib import Path

def require_file(name):
    path = Path(name).resolve(strict=True)
    if not path.is_file():
        raise FileNotFoundError(path)
    return path

powersi = require_file(os.environ["POWERSI_EXE"])
script = require_file("simulation.py")

process = subprocess.Popen([str(powersi), "-py", str(script)])
print(f"已启动 PowerSI，进程 ID：{process.pid}")
```

### 外部 Python：等待启动的进程退出

适合串行任务。`cwd` 将子进程的初始工作目录设为脚本所在目录；这与是否等待无关，`Popen` 也可传入相同的 `cwd`。`check=True` 在进程以非零状态码退出时报错。即使脚本已返回，只要该进程未退出，`run` 就会继续等待。

```python
# 复用上一例的准备代码，以此调用替代 Popen。
subprocess.run(
    [str(powersi), "-py", str(script)],
    cwd=script.parent,
    check=True,
)
```

## PowerSI 能直接接收 Python 源码吗？

已验证的 `-py` 用法传入的是**脚本路径**。目前查到的 2026.1 资料没有给出类似 `python -c "代码"` 的 PowerSI 用法，也没有确认它能从标准输入执行 Python。不能仅把 `Popen` 中的路径换成源码字符串，或设置 `stdin=PIPE`，就指望 PowerSI 执行这些代码。

据手册检索摘要，GUI 的 Script IDE 可以直接输入并运行 Python；这是界面内交互，并非外部程序向已有窗口发送命令的接口。批处理的 `-recpython` 用于根据 Tcl 脚本生成 `.py` 文件，也不是执行内联 Python 的开关。

## 目录版 EXE：随包分发固定脚本，每次只传参数

如果每次只变工程路径、端口名或频率，不必为每个任务生成新的 `.py`。可以把固定流程写在 `bootstrap.py`，作为独立资源随外部启动器发布。假设发布目录中有 `MyApp.exe` 和 `scripts/bootstrap.py`：脚本必须位于 PowerSI 可读取的实际路径，仅将它作为 Python 模块封入 EXE 不够。

以下是集成示例，环境变量传参未在 PowerSI 中实测。只需复用前文的导入、`require_file` 定义和 `powersi` 赋值，不要先执行前例的 `Popen`。打包后的启动器按 **EXE 所在目录**查找入口脚本，按当前工作目录查找 `board.spd`；若直接用普通 Python 解释器运行，`sys.executable` 指向解释器，不是启动器脚本。

```python
import os
# 复用前文的 os、subprocess、Path、powersi 和 require_file。
import sys

bootstrap = require_file(Path(sys.executable).resolve().parent / "scripts" / "bootstrap.py")
layout = require_file("board.spd")  # 相对于启动器当前工作目录

subprocess.Popen(
    [str(powersi), "-py", str(bootstrap)],
    env={**os.environ, "POWERSI_LAYOUT": str(layout)},
)
```

由 PowerSI 执行的 `scripts/bootstrap.py` 从同名变量取值，再把路径传给自己的工程加载流程。下例只演示取参，不会启动仿真：

```python
import os
from pathlib import Path as LayoutPath

layout = LayoutPath(os.environ["POWERSI_LAYOUT"])
```

如果连执行步骤也随任务变化，外部程序可以生成任务专属 `.py`，再将文件路径交给 `-py`。另一种未实测的做法是让固定入口从环境变量读取并执行短小、可信的源码；环境变量有长度限制，且不能执行来自不可信输入的代码。这仍依赖入口文件，不是 PowerSI 原生的无文件执行方式。

### `-py` 入口报字符串未闭合，出错行同时出现乱码

在 Windows 的 Sigrity 2026.1 环境中，用户实测：入口脚本的一条 `raise RuntimeError(...)` 原本引号成对，但 Cadence 显示的源码中，中文提示变成乱码，结束引号也不见了，报 `SyntaxError: unterminated string literal`。将固定提示改成英文、入口源码保持纯 ASCII 后，同一场景不再报这个错误。具体在哪一步发生转码未确定。

遇到相同现象，先检查 `-py` **实际指向的文件**；目录版启动器可能加载的是随包副本，而不是刚修改的源文件。固定提示用英文；如果还生成动态任务，也让最终发送的源码只含 ASCII。中文路径和端口名属于数据，不必改名：生成 Python 字符串字面量时可用 `ascii(value)`，解释器执行时会还原原值。这项经验不限制外部启动器界面的语言，也不代表所有 Cadence 版本都不支持中文。

## 动态任务：向指定工具传入 Python 代码，并收回步骤进度

如果每次只换参数，上一节的固定脚本就够了。如果执行步骤也随任务变化，又不想为每次运行写一个 `.py` 文件，可让外部启动器和固定入口通过本机连接交换消息。以下是应用自定义的集成方案，未在目标 Cadence 环境做端到端验证。`-py` 仍然只接收**入口文件的路径**；发送源码、确认接收和回报进度均由应用实现，不是 Cadence 原生接口。

1. 启动器先在本机回环地址监听一个临时端口，为本次任务生成一次性密钥。启动所选 Cadence 可执行文件时，将端口和密钥加入子进程环境，命令行只传启动选项和固定入口的文件路径。打包时须把入口作为可读取的文件分发。这个流程不接管已打开的窗口，也不依赖 `-NoUI`。
2. 入口从环境中取出并移除连接参数，回连启动器。启动器用随机数和 HMAC-SHA256 校验回连方，再发送带长度和校验标签的 UTF-8 源码。入口先核验长度字段，再按长度收全并校验源码，成功后才回传接收确认。
3. 入口把进度和完成回调提供给任务，再在 Cadence 的 Python 环境中编译、执行源码。只有可信启动器生成的任务才应走这条通道：认证可以校验消息来源和完整性，不会加密源码，也不会限制代码在 Cadence 进程中的权限。

### 启动器看到的状态分别说明什么？

| 状态 | 可以确认 | 不能据此断定 |
| --- | --- | --- |
| 已启动（有 PID） | 操作系统已创建目标进程 | 入口已运行或源码已送达 |
| `R`：已接收 | 入口已收全并校验源码 | 编译成功或第一步已执行 |
| `P`：步骤进度 | 内部脚本已到达发出这条消息的位置 | 当前操作已完成，或求解器已达到某个百分比 |
| `E`：执行错误 | 入口捕获到编译或执行异常并回报摘要 | 之前的操作已经回滚 |
| `D`：任务完成标记 | 脚本走到了显式调用完成回调的位置 | GUI 已退出、异步求解已结束或结果文件正确 |

例如，任务只有「加载输入」和「导出结果」两步：先发 `P：已完成 0/2，正在加载输入`，加载调用返回后才发 `P：已完成 1/2，正在导出结果`；导出调用返回后发 `P：已完成 2/2`，再发 `D`。长调用期间没有新消息，不等于卡死。如果某一步只是提交异步作业，它返回也不等于作业完成，仍须检查求解状态和预期输出。若脚本还要请求关闭 GUI，`D` 在退出请求**之前**发送。

排查时看最后一个已确认的状态：进程在回连前退出，应先查启动参数和入口路径；等待回连超时，还应核对工具版本、许可证及 `-py` 支持情况。收到 `R` 后若连接中断且没有 `D` 或 `E`，只能记为「最终状态未知」，不能当作成功，也不能假定任务没有产生输出。

### 逐条记录 Cadence 调用

由 Cadence 内部脚本在每条调用前报告文件、步骤和开始状态，调用返回后报告实际返回值，异常时回报异常类型和消息。接口返回 `None` 时按原值记录。计数以已经返回的调用为准。长调用的内部百分比需要该接口另行提供。退出调用可能直接结束进程，应在启动端等待并记录退出码。

## Touchstone 导出：处理同名 `.ckt` 文件

在 Layout Workbench 26.1 保存 Touchstone 时，可能同时得到同名 `.ckt`。已观察到的 `.ckt` 是 SPICE 子电路，通过 `TSTONEFILE` 引用导出的 `.sNp`。2026.1 的 [`curvedb.save_curve`](SigritySuite.curvedb.html#-save_curve) 参数表将 `MCPFileName` 定义为 MCP 文件路径，未列出关闭 `.ckt` 输出的开关。其他提取模块的 SPEF-only 选项不适用于这个导出接口。

只需要 Touchstone 时，先确认每个结果已成功保存并关闭相关网络，再从本次结果清单逐项取绝对路径，将扩展名换成 `.ckt` 定位候选文件。不要按同名直接删除：确认是本次导出且不需要的附带文件后才清理，已有文件或来源不明的文件应保留。逐项记录已删除、已保留、不存在或删除错误。

## Sigrity 内部 Python：按脚本所在目录定位文件

如果 `board.spd` 和 Python 脚本放在同一目录，在 Sigrity 内部执行脚本时，可用 `sigrity.get_script_path()` 定位工程文件，不必假定启动 Cadence 时的工作目录就是脚本目录。

据 [2026.1 本地 API 文档：sigrity.get_script_path](SigritySuite.sigrity.html#-get_script_path)，即使以相对路径启动脚本，接口返回的也是**脚本所在目录的绝对路径**。不要直接对返回值调用 `os.path.dirname()`，否则会退到上一级目录。下例保留了防御性判断：仅当返回值指向已有文件时才取其父目录；这并非文档规定的另一种返回形式。

```python
import os

try:
    sigrity
except NameError:
    import sigrity

currentpath = sigrity.get_script_path()
if not isinstance(currentpath, str) or not os.path.isabs(currentpath):
    raise ValueError("Expected an absolute script path: %r" % (currentpath,))
if os.path.isfile(currentpath):
    _directory = os.path.dirname(currentpath)
elif os.path.isdir(currentpath):
    _directory = currentpath
else:
    raise ValueError("Script path does not exist: %r" % (currentpath,))

def local_file(name, directory=_directory):
    return os.path.normpath(os.path.join(directory, name))

layout_path = local_file("board.spd")
```

`local_file` 接收相对文件名或子路径。例如传入 `board.spd` 时，结果指向脚本同目录下该文件的绝对路径。函数只拼接并规范化路径，不会创建或检查文件。

## PowerSI 内部 Python：保存或放弃更改后退出

以下语句用于已可访问 `sigrity` 的 PowerSI 内部脚本，不是外部启动器的命令。按需要选一条；如需保留窗口，不调用 `exit`。

- **保存更改并退出：** `sigrity.exit(True)`
- **不保存更改并退出：** `sigrity.exit(False)`（默认行为，未保存的更改会丢失）。

如果脚本提交的是异步仿真，应确认求解已完成、预期结果已写入，再退出。保存工程和进程返回零都不能替代对仿真结果的检查。退出参数依据：[本地 API 文档：sigrity.exit](SigritySuite.sigrity.html#-exit)。

## 许可证

本仓库原创的整理与实践内容采用 [CC BY-NC-SA 4.0（署名—非商业性使用—相同方式共享 4.0 国际）](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 许可证，完整条款见 [LICENSE](LICENSE)。Cadence 官方模块文档及其他第三方内容仍遵循其各自的权利声明与使用条件。
