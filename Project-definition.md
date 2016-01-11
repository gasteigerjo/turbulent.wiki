Our project is described mainly as:
Checkpointing using MPI-IO, plus finding good parameters for PETSc and configuration (and possibly other performance improvements). We work on the BFS scenario specifically and we also try to validate our results with experimental results.

Approach of the checkpointing:
* Output the necessary values every N iterations (see below) and be able to restart from this state.
* Use an arbitrary file format (not vtk) for the restart data.
* Don't change the final vtk output.
* Use binary (not ASCII) for the restart data.
* Use one file (with MPI-IO) for the restart data.
* Keep older restart data.
* Specify the directory to write the restart data (e.g. to make sure that the restart data are written in the $SCRATCH/).
* [Optional] Create a post-processing script in arbitrary language to convert our restart data to vtk for intermediate visualization.
* [Optional] Create a way to decide for the frequency of output of restart data. E.g. if the system doesn't crash, make N higher.
* Make sure to take some measurements e.g. for the binary vs ASCII.
* Keep in mind that we need to be able to restart the simulation on a different number of processes.

Approach for the performance improvements:
* Find some good combination of preconditioner, tolerances, max number of iterations of the PETSc solver for our BFS scenario. [done - Mou]
* Mesh (stretching) improvements for the BFS scenario. [done - Thomas]

Approach for the validation:
* Try to reproduce the available experimental results, exploring different turbulence model parameters.