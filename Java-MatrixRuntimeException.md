### Declaration
#### `private class MatrixRuntimeException`
## Description
The superclass of all runtime exceptions for matrices. Stores a copy of the matrix that caused the error under `MatrixRuntimeException.matrix`. Never is itself thrown, only subclasses of it.