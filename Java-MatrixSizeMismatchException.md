### Declaration
#### `public class MatrixSizeMismatchException extends`[`MatrixRuntimeException`](Java-MatrixRuntimeException)
## Description
The `MatrixSizeMismatchException` is thrown when a function expects a given matrix to be square and it is not.

You can prevent the exception from being thrown by using the [`isSquare()`](Java-isSquare()) function and ensuring it return true.

If the exception is thrown, it can be caught and the problematic matrix will be store in `MatrixSizeMismatchException.matrix`.