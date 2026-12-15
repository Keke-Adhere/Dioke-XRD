# 从源码运行、测试与构建

本版为 Dioke-XRD 1.1.1，基于 Dioptas 0.5.4。完整对应源码、构建脚本和回归测试由发布页的 `Dioke-XRD_1.1.1_source.zip` 提供。解压后根目录包含 `Dioke-XRD_1.1.1_source`、`tests_1.1.1` 及校验清单。以下命令在解压根目录执行；验证环境为 Windows x64、Python 3.10.4。

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\Dioke-XRD_1.1.1_source\requirements-build.txt
.\.venv\Scripts\python.exe .\Dioke-XRD_1.1.1_source\Dioke-XRD.py
.\.venv\Scripts\python.exe -m pytest .\tests_1.1.1 -q
.\Dioke-XRD_1.1.1_source\Build.ps1
```

依赖表包括构建与测试依赖。构建脚本使用相对路径，输出到 `dist/Dioke-XRD_1.1.1`。`BUILD_SOURCE_MANIFEST.json` 对应应用源码，`TEST_SOURCE_MANIFEST.json` 对应测试文件；本地验证记录还比对 EXE 内实际编译的项目模块。截图和测试使用模拟数据，不包含实验项目和运行缓存。

原生检查应同时核对成功报告、实际进程退出码和 EXE 哈希；功能成功不等于解释器退出清理一定成功。偶发组分析闪退尚未复现，不能据此宣称根因已解决。分发时保留完整 GPL、原作者版权、第三方许可和对应源码。

2026-12-15 本机检查中，一次 Python 源码图形会话在功能场景完成、Qt 主事件循环结束及监听线程停止后，于解释器清理阶段出现原生访问冲突，无 Python 栈。该次会话不能记为干净退出，也不能直接等同于用户此前报告的运行中闪退。Windows 打包版沿用已有的冻结程序退出处理，仍需以同一 EXE 的真实保存／关闭和退出码检查为准；不要将源码会话的功能成功报告替代进程退出验证。
