# Dependency source downloads

This release is Dioke-XRD 1.1.1. Its complete corresponding application source, build scripts and regression tests are supplied in `Dioke-XRD_1.1.1_source.zip`. Download the matching archive from https://github.com/Keke-Adhere/Dioke-XRD/releases/tag/v1.1.1. Published 1.1.0 archives remain unchanged and do not represent this build.

Dependency copyrights and notices remain in THIRD_PARTY_NOTICES.md and THIRD_PARTY_LICENSES.txt. PyQt5 5.15.9 source is supplied in third_party_sources/; its official source release is https://pypi.org/project/PyQt5/5.15.9/#files.

The unchanged Qt runtime is Qt 5.15.2 from the PyQt5-Qt5 wheel. Complete official source is available without charge at https://download.qt.io/archive/qt/5.15/5.15.2/single/qt-everywhere-src-5.15.2.tar.xz.

Qt DLLs are dynamically loaded from _internal/PyQt5/Qt5/bin. No technical restriction is added against replacement with compatible modified libraries. Keep the library layout and a recoverable copy. The supplied LGPL and third-party notices apply.

Exact dependency versions are recorded in Dioke-XRD_1.1.1_source/requirements-build.txt. Corresponding releases are available from each package's PyPI release page or listed upstream. The inventory includes build-only and test-only tools.
