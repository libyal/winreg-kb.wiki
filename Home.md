winreg-kb is a project to build a Windows Registry Knowledge Base.

This project is a continuation of the libcreg and libregf application specific Windows Registry keys and values documentation.

**Note that this a continuous work in progress**

Format documentation can be found on [Read the Docs](https://winreg-kb.readthedocs.io/en/latest/)

winregrc is a Python module part of winreg-kb to allow reuse of Windows Registry Resources.

### Project status

[Github Actions](https://github.com/libyal/winreg-kb/actions) | [AppVeyor](https://ci.appveyor.com) | [Codecov](https://codecov.io/) | [PyPI](https://pypi.python.org/pypi)
--- | --- | --- | ---
![test_docker](https://github.com/libyal/winreg-kb/workflows/test_docker/badge.svg) | [![Build status](https://ci.appveyor.com/api/projects/status/6ur5j81a32i1tuyc?svg=true)](https://ci.appveyor.com/project/joachimmetz/winreg-kb) | [![codecov](https://codecov.io/gh/libyal/winreg-kb/branch/master/graph/badge.svg)](https://codecov.io/gh/libyal/winreg-kb) | [![PyPI version](https://badge.fury.io/py/winregrc.svg)](https://badge.fury.io/py/winregrc)

### Dependencies

* [dfVFS](https://github.com/log2timeline/dfvfs/); Digital Forensics Virtual File System
* [dfWinReg](https://github.com/log2timeline/dfwinreg); Digital Forensics Windows Registry
* [pycreg](https://github.com/libyal/libcreg/); Python-bindings to access the Windows 9x/Me Registry File (CREG) format
* [pyregf](https://github.com/libyal/libregf/); Python-bindings to access the Windows NT Registry File (REGF) format

### Also see

* [libcreg](https://github.com/libyal/libcreg/); library and tools to access the Windows 9x/Me Registry File (CREG) format
* [libregf](https://github.com/libyal/libregf/); library and tools to access the Windows NT Registry File (REGF) format
