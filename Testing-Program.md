As a practical example of Lib\_VTK\_IO usage a testing program named __Test_Driver__ is [provided](https://github.com/szaghi/Lib_VTK_IO/blob/master/src/Test_Driver.f90).

You can compile with Fortran compiler supporting modern standards (2003+). Note that the dependency hierarchy of modules USE statement must be respected in order to successfully compile the program. If you are tired by frustrating usage of makefiles & co. you can try [FoBiS.py](https://github.com/szaghi/FoBiS) for building the program. A _fobos_ file is provided with Lib\_VTK\_IO, see the [[Compiling instructions|Compile]].
