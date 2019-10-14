### Declaration
#### `public class MatrixSizeMismatchException extends`[`MatrixRuntimeException`](Java-MatrixRuntimeException)
## Description
The `MatrixSizeMismatchException` is thrown when a function expects a two given matrices to have a specific size in relation to each other. The specifics differ between different functions and the Exception message will indicate what requirements there are for the function.

If the exception is thrown, it can be caught and the problematic matrices will be store in `MatrixSizeMismatchException.matrix` and `MatrixSizeMismatchException.matrix2`.