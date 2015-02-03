The tree structure of the Lib\_VTK\_IO project is the following:
```bash
├── CONTRIBUTING.md
├── fobos
├── LICENSE.gpl3.md
├── makefile
├── mpi_benchmark.sh
├── openmp_benchmark.sh
├── README.md
└── src
    ├── IR_Precision.f90
    ├── Lib_Base64.f90
    ├── Lib_VTK_IO.f90
    └── Test_Driver.f90
```

A minimal manual installation requires the 3 modules:

1. [IR_Precision.f90](https://github.com/szaghi/Lib_VTK_IO/blob/master/src/IR_Precision.f90);
2. [Lib_Base64.f90](https://github.com/szaghi/Lib_VTK_IO/blob/master/src/Lib_Base64.f90);
3. [Lib_VTK_IO.f90](https://github.com/szaghi/Lib_VTK_IO/blob/master/src/Lib_VTK_IO.f90);

that can be manually downloaded from the GitHub repository. However, to download all the available releases and utilities (fobos, license, readme, etc...), it can be convenient to _clone_ whole the project:
```bash
git clone https://github.com/szaghi/Lib_VTK_IO
```
Alternatively, you can directly download a release from GitHub server:
### v1.2.0
##### Download [ZIP](https://github.com/szaghi/Lib_VTK_IO/archive/v1.2.0.zip) ball or [TAR](https://github.com/szaghi/Lib_VTK_IO/archive/v1.2.0.tar.gz) one
Stable Release. Fully backward compatible. Modern compiler required.

### v1.1.1
##### Download [ZIP](https://github.com/szaghi/Lib_VTK_IO/archive/v1.1.1.zip) ball or [TAR](https://github.com/szaghi/Lib_VTK_IO/archive/v1.1.1.tar.gz) one
Stable Release. Fully backward compatible.

### v1.1.0
##### Download [ZIP](https://github.com/szaghi/Lib_VTK_IO/archive/v1.1.0.zip) ball or [TAR](https://github.com/szaghi/Lib_VTK_IO/archive/v1.1.0.tar.gz) one
Stable Release.

### Requirements
Before the download and compile Lib\_VTK\_IO you must check the [[requirements|Requirements]].
