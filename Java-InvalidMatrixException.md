### Declaration
#### `public class InvalidMatrixException extends `[`MatrixRuntimeException`](Java-MatrixRuntimeException)
## Description
The `InvalidMatrixException` is thrown when a function attempts to use an "invalid" matrix. A matrix is considered "invalid" if the lengths of its rows are inconsistant. For example:

```
[1,2,3]
[4,5,6]
[7,8,9,0]
```

Ensuring [`invalidMatrix()`](Java-invalidMatrix()) returns **`true`** before using another function will ensure that this exception will not be thrown.

If the exception is thrown, it can be caught and the problematic matrix will be store in `InvalidMatrixException.matrix`.

#### Note
[`toString()`](Java-toString()) can still be used with an invalid matrix. This can be useful for debugging.