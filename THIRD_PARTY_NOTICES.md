# 第三方组件与许可证

Dioke-XRD 的应用代码沿用 GNU GPL v3 或更高版本；这不会替换第三方组件自己的版权或许可条件。原始声明见 [COPYRIGHT.txt](COPYRIGHT.txt)，GPL 全文见 [LICENSE](LICENSE)。

本仓库中的依赖清单用于复现构建；下表和 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) 记录本地环境中的组件与许可材料，包含部分仅用于构建、恢复或测试的工具，并不表示它们全部被打进 EXE。

| 组件 | 构建版本 | 许可概要 | 对应源码／官方项目 |
| --- | --- | --- | --- |
| PyQt5 | 5.15.9 | GPL v3 | [PyPI 5.15.9 源码包](https://pypi.org/project/PyQt5/5.15.9/#files) |
| Qt | 5.15.2 | LGPL v3（当前 wheel 声明） | [Qt 5.15.2 官方源码](https://download.qt.io/archive/qt/5.15/5.15.2/single/) |
| pyFAI | 0.21.3 | MIT | [pyFAI](https://github.com/silx-kit/pyFAI) |
| FabIO | 2023.10.0 | MIT | [FabIO](https://github.com/silx-kit/fabio) |
| NumPy | 1.23.5 | BSD | [NumPy 1.23.5](https://github.com/numpy/numpy/tree/v1.23.5) |
| SciPy | 1.10.1 | BSD | [SciPy 1.10.1](https://github.com/scipy/scipy/tree/v1.10.1) |

PyQt 与 Qt 的许可不同：本项目采用与 PyQt GPL 版本相容的 GPL 发布方式。Qt 以动态库分发时，应保留库的可替换性及 LGPL 声明；不得把这些库描述为 Zhouyiyang 的原创代码。其他组件及嵌套第三方代码的具体条件，以各自随附的完整声明为准。

Windows 二进制发布包应同时附带上述许可材料与清楚的源码获取说明。仓库源代码与未来的二进制分发需要分别核对，不能仅凭保留主项目的一份 LICENSE 就认为依赖许可已经全部处理。
