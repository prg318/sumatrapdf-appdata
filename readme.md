## Fork Info
By default, SumatraPDF only loads configuration from `%LOCALAPPDATA%` if either:
1. `SumatraPDF.exe` itself resides under `%LOCALAPPDATA%`
2. The `-appdata` command-line flag is passed explicitly

This fork removes that check and always loads configuration from `%LOCALAPPDATA%`, allowing `SumatraPDF.exe` to live anywhere without needing the `-appdata` flag.

# Original Readme

[![Build](https://github.com/sumatrapdfreader/sumatrapdf/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/sumatrapdfreader/sumatrapdf/actions/workflows/build.yml)
## SumatraPDF Reader

SumatraPDF is a multi-format (PDF, EPUB, MOBI, CBZ, CBR, FB2, CHM, XPS, DjVu) reader
for Windows under (A)GPLv3 license, with some code under BSD license (see
AUTHORS).

More Information:
* [Website](https://www.sumatrapdfreader.org/free-pdf-reader)
* [Manual](https://www.sumatrapdfreader.org/manual)
* [Developer Information](https://www.sumatrapdfreader.org/docs/Contribute-to-SumatraPDF)
