winreg-kb is a project dedicated to various Windows Registry resources initially intended for forensics analysis.

**Note that this a continuous work in progress**

Format documentation can be found in the [documentation](https://github.com/libyal/winreg-kb/tree/master/documentation) directory of the source repository.

The source repository also contains several scripts to retrieve specific information from Registry files. Note that these scripts are intended as quick-and-dirty solutions for format analysis and currently only the REGF Registry file format is supported.

### Project status

[Travis-CI](https://travis-ci.org/) | [AppVeyor](https://ci.appveyor.com) | [Coveralls](https://coveralls.io/) | [PyPI](https://pypi.python.org/pypi)
--- | --- | --- | ---
[![Build Status](https://travis-ci.org/libyal/winreg-kb.svg)](https://travis-ci.org/libyal/winreg-kb) | [![Build status](https://ci.appveyor.com/api/projects/status/6ur5j81a32i1tuyc?svg=true)](https://ci.appveyor.com/project/joachimmetz/winreg-kb) | [![Coverage Status](https://coveralls.io/repos/github/libyal/winreg-kb/badge.svg?branch=master)](https://coveralls.io/github/libyal/winreg-kb?branch=master) | [![PyPI version](https://badge.fury.io/py/winreg-kb.svg)](https://badge.fury.io/py/winreg-kb)

### Dependencies

* [dfVFS](https://github.com/log2timeline/dfvfs/); Digital Forensics Virtual File System
* [dfWinReg](https://github.com/log2timeline/dfwinreg); Digital Forensics Windows Registry
* [pyregf](https://github.com/libyal/libregf/); Python-bindings to access the Windows NT Registry File (REGF) format

### Also see

* [libcreg](https://github.com/libyal/libcreg/); library and tools to access the Windows 9x/Me Registry File (CREG) format
* [libregf](https://github.com/libyal/libregf/); library and tools to access the Windows NT Registry File (REGF) format
