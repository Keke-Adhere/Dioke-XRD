# Dependency source downloads

The current local application is Dioke-XRD 1.1.0. The matching working
source is in z_过程文件/Dioke-XRD_1.1.0_source. Final source and runtime
archives have not been prepared for this iteration and are not uploaded.
Historical 1.1.0 archives remain unchanged and do not represent this build.
Dependency copyrights and full notices are in THIRD_PARTY_NOTICES.md and
THIRD_PARTY_LICENSES.txt.

PyQt5 5.15.9 source is also supplied locally in third_party_sources/.
Official source release: https://pypi.org/project/PyQt5/5.15.9/#files

The unchanged Qt runtime is Qt 5.15.2 from the PyQt5-Qt5 wheel. Its complete
official source is available, without charge, at:
https://download.qt.io/archive/qt/5.15/5.15.2/single/qt-everywhere-src-5.15.2.tar.xz

Qt DLLs are dynamically loaded from _internal/PyQt5/Qt5/bin. This application
does not add technical restrictions preventing replacement with compatible
modified libraries. Keep the library layout and a recoverable copy when doing
so. The LGPL and the third-party notices supplied with the libraries apply.

Additional exact dependency versions are recorded in
Dioke-XRD_1.1.0_source/requirements-build.txt in the current local workspace.
Versioned source files are available from each package's PyPI release page,
https://pypi.org/project/<package>/<version>/#files, or its listed upstream.
The environment inventory includes build-only and test-only tools.
