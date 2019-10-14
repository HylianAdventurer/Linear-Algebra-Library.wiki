### Declaration
#### `private class VectorRuntimeException`
## Description
The superclass of all runtime exceptions for vectors. Stores a copy of the vector that caused the error under `VectorRuntimeException.vector`. Never is itself thrown, only subclasses of it.