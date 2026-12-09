# 从源码运行与打包

请先下载并解压本仓库提供的 `Dioke-XRD_1.0.0_source.zip`。源码包包含 Dioke-XRD 1.0.0 的应用源码、资源、构建文件和本次修改的回归测试；以下命令均在解压后的源码包根目录运行。历史内部目录名 `Dioptas_1.0.0_source` 与 Python 包名 `dioptas` 为兼容性保留，产品名称为 Dioke-XRD。

## 运行

已验证环境为 Windows 64 位、Python 3.10.4。请在仓库根目录建立独立环境：

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r .\Dioptas_1.0.0_source\requirements-build.txt
.\.venv\Scripts\python.exe .\Dioptas_1.0.0_source\Dioke-XRD.py
```

`requirements-build.txt` 记录原构建环境，包含运行、打包及测试依赖；不是最小运行依赖表。若第三方发布站撤下某个固定版本，应先核对兼容性再调整版本。

## 回归测试

```powershell
.\.venv\Scripts\python.exe -m pytest .\tests -q
```

这些测试覆盖本次新增和修复的行为。合成数据测试不替代真实实验结果的科学判断。

## Windows 打包

```powershell
.\Build.ps1
```

脚本使用 `Dioke-XRD_1.0.0.spec`，输出到 `dist/Dioke-XRD_1.0.0/`。分发时须保留整个目录、GPL 许可证、原作者版权、对应源码，以及所捆绑依赖的许可证和源码获取说明。运行依赖的许可信息见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 源码来源

本版从用户持有的 Dioptas 0.5.4 分发包恢复并修改，保留原代码中的作者、机构版权与 GPL 声明。新增批处理及界面修改的版权声明为 `Copyright (C) 2026 Zhouyiyang - additions and modifications.`。恢复和修改记录随源码提供；本仓库并不声称自己是原上游 Git 仓库的完整历史镜像。

上传前，应用文件与本地交付源码逐字节核对；公开构建入口另行改为仓库相对路径。实验图像、项目会话、个人运行设置、虚拟环境和历史备份不属于本仓库。
