# 从源码运行、测试与构建

本版为 Dioke-XRD 1.1.0，基于 Dioptas 0.5.4。下载并解压 `Dioke-XRD_1.1.0_source.zip`，以下命令在解压后的 `Dioke-XRD-source-1.1.0` 目录执行。已验证环境为 Windows x64、Python 3.10.4。

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\Dioke-XRD_1.1.0_source\requirements-build.txt
.\.venv\Scripts\python.exe .\Dioke-XRD_1.1.0_source\Dioke-XRD.py
.\.venv\Scripts\python.exe -m pytest .\tests_1.1.0 -q
.\Build.ps1
```

依赖表包括构建与测试依赖。构建入口使用相对路径，输出到 `dist/Dioke-XRD_1.1.0`。`BUILD_SOURCE_MANIFEST.json` 列出与本地已验证 EXE 对应的388份应用文件及其 SHA256；源码内容按该清单核对。测试、截图均使用模拟数据，不包含实验项目、运行设置、缓存或历史备份。

打包程序通过真实保存、关闭和进程退出检查；源码 Qt5 图形会话的退出清理需单独验证。功能、范围及验证说明见 README、CHANGELOG 和使用说明书。分发时保留完整 GPL、原作者版权、第三方许可和对应源码。
