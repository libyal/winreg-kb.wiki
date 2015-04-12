winreg-kb is a project dedicated to various Windows Registry resources initially intended for forensics analysis.

**Note that this a continuous work in progress**

The source repository contains several scripts to retrieve specific information from Registry files. Note that these scripts are intended as quick-and-dirty solutions for format analysis and currently only the REGF Registry file format is supported.

Dependencies:
* [dfVFS](https://github.com/log2timeline/dfvfs/); Digital Forensics Virtual File System
* [pyregf](https://github.com/libyal/libregf/); Python-bindings to access the Windows NT Registry File (REGF) format

Also see:
* [libcreg](https://github.com/libyal/libcreg/); library and tools to access the Windows 9x/Me Registry File (CREG) format
* [libregf](https://github.com/libyal/libregf/); library and tools to access the Windows NT Registry File (REGF) format
