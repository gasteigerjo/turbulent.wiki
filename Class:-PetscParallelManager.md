### Memeber method: *communicatePressure*
####  *ParallelBoundaryIterator*

####  *PressureBufferFillStencil*
	 
- Function: reads the pressure values in each of the six (3D) boundary faces of a sub-domain (i.e. the domain of one process) and stores them consecutively in one-dimensional buffer arrays (one array for each of the six faces)

- Private members: 6 buffer arrays for each boundary faces (?)

- Member methods: apply(), output the pressure value to buffer array; the boundary cell by  Iterator

####  *PressureBufferReadStencil*