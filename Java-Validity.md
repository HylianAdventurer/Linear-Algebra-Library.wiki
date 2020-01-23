Many functions require that the matrix they are using is "valid". A matrix is considered "valid" if the lengths of its rows are consistant. For example:

```
[1,2,3]
[4,5,6]
[7,8,9]
```

A matrix is considered "invalid" if the lengths of its rows are inconsistant. For example:

```
[1,2,3]
[4,5,6]
[7,8,9,0]
```

The function [`validMatrix()`](Java-validMatrix()) will check if a given matrix is valid and will return a boolean value corresponding to its validity. If a function that expects a matrix to be valid is passed an invalid matrix it will throw an [`InvalidMatrixException`](Java-InvalidMatrixException).