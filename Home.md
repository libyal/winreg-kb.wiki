winreg-kb is a project dedicated to various Windows Registry resources initially intended for forensics analysis.

The source repository contains several scripts to retrieve specific information from Registry files. Note that these scripts are intended as quick-and-dirty solutions for format analysis and currently only the REGF Registry file format is supported. The scripts rely on [dfvfs](https://github.com/log2timeline/dfvfs) and [pyregf](http://code.google.com/p/libregf/).

Also see:
* [libcreg](https://code.google.com/p/libcreg/); library and tools to access the Windows 9x/Me Registry File (CREG) format
* [libregf](https://code.google.com/p/libregf/); library and tools to access the Windows NT Registry File (REGF) format

**Note that this a continuous work in progress**