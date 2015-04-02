+ Lib\_VTK\_IO is a pure Fortran library to write and read data conforming the [VTK standard](http://www.vtk.org/);
+ Lib\_VTK\_IO is Fortran 2003 standard compliant;
+ Lib\_VTK\_IO supports parallel architectures by means OpenMP and MPI paradigms;
+ Lib\_VTK\_IO supports _ascii_, _binary_ and _base64_ file formats;
+ Lib\_VTK\_IO is a Free, Open Source Project.

#### Team Members
* Stefano Zaghi, aka _szaghi_ <https://github.com/szaghi>

##### Contributors
* _MarDiehl_ <https://github.com/MarDiehl>
* _corentinroussel_ <https://github.com/corentinroussel>
* be the next! More details can be found in [[CONTRIBUTING]].

The author would like to thank all the users having indirectly contributed to the library development.

### Why?

Even though there are many wrappers/porting of the VTK source code (C++ code), there is not a Fortran one. This library is not a porting or a wrapper of the VTK code, but it is only an exporter/importer of VTK data format written in pure Fortran language (standard Fortran 2003) that can be used by Fortran coders (yes, there are still a lot of these brave coders...) without mixing Fortran with C++ language. Why VTK? Just read [[VTK and Co]].

#### For whom?

Lib\_VTK\_IO is tailored for Fortran programmers that need to use visualization tool based on the great [VTK standard](http://www.vtk.org/). Such a brave programmers has two possibilities:
1. rely on mixed language programming, e.g. using C++ or python wrappers;
2. fight for writing/reading VTK compliant file directly from their Fortran codes.

Lib\_VTK\_IO provides a third way: use a _user-friendly_ library that already solves all conversion-related problems directly in Fortran.

Many programmers have already integrated Lib\_VTK\_IO into their projects.

### Documentations

Lib\_VTK\_IO documentations is hosted on GitHub. The [wiki](https://github.com/szaghi/Lib_VTK_IO/wiki) and the [README](https://github.com/szaghi/Lib_VTK_IO) are the main documentation resources. Detailed API documentation can be found on the [GitHub pages](http://szaghi.github.com/Lib_VTK_IO/index.html) of the project.

### Features

The library is still in developing and testing (the importer is under devloping and the exporter is not complete), but it is already usable. Surely there are a lot of bugs and the programming style is not the best, but the exporters are far-complete.

The main features are listed in [[Main features]].

## Copyrights

The Lib\_VTK\_IO is an open source project, it is distributed under a dual licensing system: the [GPL v3](http://www.gnu.org/licenses/gpl-3.0.html) and the [MIT](http://opensource.org/licenses/MIT) licenses. Anyone is interest to use, to develop or to contribute to FiNeR is welcome: you are free to select the GPL license for FOSS projects or the MIT one for commercial softwares. Take a look at the [contributing guidelines](CONTRIBUTING.md).
