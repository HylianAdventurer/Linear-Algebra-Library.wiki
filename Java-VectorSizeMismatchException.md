### Declaration
#### `public class VectorSizeMismatchException extends`[`VectorRuntimeException`](Java-VectorRuntimeException)
## Description
The `VectorSizeMismatchException` is thrown when a function expects a two given vectors to have a specific size in relation to each other. The specifics differ between different functions and the Exception message will indicate what requirements there are for the function.

If the exception is thrown, it can be caught and the problematic matrices will be store in `VectorSizeMismatchException.vector` and `VectorSizeMismatchException.vector2`.