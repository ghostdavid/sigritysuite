# 项目记忆

## 项目概况与现状

本库面向使用 Cadence Python 编写自动化脚本的读者，交付从 Sigrity and Systems Analysis 2026.1 系列环境导出的六份模块 API 文档，以及按使用场景整理的中文实践参考。范围不限于 PowerSI；本库不是 Python 包，不附带 Cadence 工具、启动器或仿真工程。

## 规则与限制

- 外部经验只更新 `README.md` 与本文件。官方模块 HTML 只读，禁止修改或重新导出覆盖。
- 每次更新先通读 README，核对依据与适用范围，将补充或修正并入相应场景，合并重复说明、理顺顺序。保留用户提供的示例命令原文，改写前须征得同意。
- 区分模块 API 文档、用户提供的产品手册摘录或检索摘要、目标环境实测、应用集成示例。产品手册和集成应用源码未随库分发，不能把手册摘要写成实测结论，也不能把应用约定写成产品接口。
- Windows 下 PowerSI 通过 `-py` 加载脚本的实测只覆盖相应环境中的新进程，执行内部 Python 不要求隐藏窗口。不能据此推断其他工具的启动参数或已有窗口接管能力。环境变量传参未在 PowerSI 中实测，双向进度回传未在目标 Cadence 环境做端到端验证。

## 关键决策点

- 类、函数和参数指向模块导出页；可执行文件的启动开关按工具分别说明。两者由不同入口解释，同名开关也不能跨工具套用。
- Windows Sigrity 2026.1 的 `-py` 入口实测：中文固定提示出现乱码并报字符串未闭合，改为英文后不再报错。将纯 ASCII 源码作为该场景的兼容写法，不推断具体转码环节，也不将其列为 Cadence API 对用户数据的限制。
- 判断仿真成功看求解状态与预期输出，而不是 PID、脚本完成标记或退出码。异步调用可能在求解结束前返回，须确认求解完成且结果已写入，再按需保存或退出。

## 资料与文件地图

仓库根目录（省略 Git 元数据）；每行同时标明文件用途：

```text
./
├── .gitattributes             Git 文本文件换行规范
├── AGENTS.md                  项目范围、维护约束与决策依据
├── README.md                  面向读者的场景指南与 API 查阅入口
├── LICENSE                    CC BY-NC-SA 4.0 正式条款
├── SigritySuite.amm.html      Analysis Model Manager 模块参考
├── SigritySuite.curvedb.html  曲线数据库、网络与导出接口参考
├── SigritySuite.diagram.html  图表视图的块模型与连接接口参考
├── SigritySuite.mat.html      材料管理接口参考
├── SigritySuite.sigrity.html  Layout Workbench 工具的基础 API 参考
└── cmsa3d.html                Clarity 3D Workbench 和 Celsius 3D 模块参考
```

## 设计思路

README 用场景说明一项操作应在哪一侧执行，遇到具体接口则用相对链接指向随附 HTML，可离线查阅。示例中的外部启动器选择工具并传入脚本路径；脚本在 Cadence 进程内调用模块，求解和结果写入由目标工具负责。需要向启动器回报步骤时，回传通道属于集成应用，不是本库提供的服务。
