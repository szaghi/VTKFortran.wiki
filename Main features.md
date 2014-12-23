Here the main features are listed whereas for a complete list read all the documentation material (examples, wiki, etc...).

### VTK features

#### Exporters

##### Legacy standard
* [x] Structured Points;
* [x] Structured Grid;
* [x] Unstructured Grid;
* [ ] Polydata;
* [x] Rectilinear Grid;
* [ ] Field;

##### XML standard
* [ ] serial dataset:
    * [ ] Image Data;
    * [ ] Polydata;
    * [x] Rectilinear Grid;
    * [x] Structured Grid;
    * [x] Unstructured Grid;
* [ ] parallel (partitioned) dataset:
    * [ ] Image Data;
    * [ ] Polydata;
    * [x] Rectilinear Grid;
    * [x] Structured Grid;
    * [x] Unstructured Grid;
* [x] composite dataset:
    * [x] vtkMultiBlockDataSet.

#### Importers
The importers are under developing.

### Parallel Architectures

Lib\_VTK\_IO can handle multiple concurrent files and it is \b thread/processor-safe, meaning that it can be safely used into parallel architectures using OpenMP and/or MPI paradigms. Into section [[Parallel-benchmarks]] some more details can be found.
