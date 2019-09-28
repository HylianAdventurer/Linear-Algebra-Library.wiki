<h2>public static double trace(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the trace of a matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to use<br>
	</p>
	<h3>Throws:</h3>
	<p>
		NotSquareException Throws when the matrix is not square<br>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] add(double[][] m1, double[][] m2) </h2>
	<h3>Description:</h3>
	<p>
		Adds two matrices together<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: Result matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m1 double[][]: First matrix to be added<br>
		m2 double[][]: Second matrix to be added<br>
	</p>
	<h3>Throws:</h3>
	<p>
		MatrixSizeMismatchException Thrown if sizes of matrices do not match<br>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[] add(double[] v1, double[] v2) </h2>
	<h3>Description:</h3>
	<p>
		Adds two vectors together<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: Result vector<br>
	</p>
	<h3>Param:</h3>
	<p>
		v1 double[]: First vector to be added<br>
		v2 double[]: Second vector to be added<br>
	</p>
	<h3>Throws:</h3>
	<p>
		VectorSizeMismatchException Thrown if sizes of vectors do not match<br>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] subtract(double[][] m1, double[][] m2) </h2>
	<h3>Description:</h3>
	<p>
		Subtracts two matrices together<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: Result matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m1 double[][]: First matrix to be subtracted<br>
		m2 double[][]: Second matrix to be subtracted<br>
	</p>
	<h3>Throws:</h3>
	<p>
		MatrixSizeMismatchException Thrown if sizes of matrices do not match<br>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[] subtract(double[] v1, double[] v2) </h2>
	<h3>Description:</h3>
	<p>
		Subtracts two vectors together<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: Result vector<br>
	</p>
	<h3>Param:</h3>
	<p>
		v1 double[]: First vector to be subtracted<br>
		v2 double[]: Second vector to be subtracted<br>
	</p>
	<h3>Throws:</h3>
	<p>
		VectorSizeMismatchException Thrown if sizes of vectors do not match<br>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] multiply(double k, double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Multiplies a matrix by a constant and returns the result<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: Result of multiplication<br>
	</p>
	<h3>Param:</h3>
	<p>
		k double: Constant matrix is multiplied by<br>
		m double[][]: Matrix to be multiplied<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[] multiply(double k, double[] v) </h2>
	<h3>Description:</h3>
	<p>
		Multiplies a vector by a constant and returns the result<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[]: Result of multiplication<br>
	</p>
	<h3>Param:</h3>
	<p>
		k double: Constant matrix is multiplied by<br>
		v double[][]: Vector to be multiplied<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] multiply(double[][] m1, double[][] m2) </h2>
	<h3>Description:</h3>
	<p>
		Multiplies two matrices together and returns the new matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: Resulting matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m1 double[][]: First matrix being multiplied<br>
		m2 double[][]: Second matrix being multiplied<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		MatrixSizeMismatchException Throws when m1 columns and m2 rows do not match<br>
	</p><br>
<h2>public static double determinant(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Finds the determinant of the given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double: The determinant of the matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find the determinant of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static double cofactor(double[][] m, int r, int c) </h2>
	<h3>Description:</h3>
	<p>
		Returns the cofactor of a matrix for some given row and column<br>
	</p>
	<h3>Return:</h3>
	<p>
		double: The cofactor of the matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find the cofactor of<br>
		r int: The row to find the cofactor<br>
		c int: The column to find the cofactor<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static double[][] minor(double[][] m, int r, int c) </h2>
	<h3>Description:</h3>
	<p>
		Returns the minor of the given matrix for the given row and column<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: The resulting matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to take the minor of<br>
		r int: The row to be removed. Must be 1 or greater<br>
		c int: The column to be removed. Must be 1 or greater<br>
	</p>
	<h3>Throws:</h3>
	<p>
		ArrayIndexOutOfBoundsException Throws if the row or column numbers passed are outside of the bounds of the matrix<br>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] transpose(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the transpose of the given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: The transposed matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find the transpose of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] matrixOfCofactors(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the matrix of cofactors for a given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: The matrix of cofactors<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find to matrix of cofactors of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static double[][] matrixOfMinors(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the matrix of minors for the given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: The matrix of minors<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find the matrix of minors of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static double[][] adjoint(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the adjoint of a matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: The adjoint of the given matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find the adjoint of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static double[][] inverse(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the inverse matrix of the given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: The inverse of the given matrix<br>
		null: No inverse matrix exists; singular<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: The matrix to find the inverse of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static boolean validMatrix(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Checks to make sure all rows in a matrix are the same size. If so returns true; else returns false<br>
	</p>
	<h3>Return:</h3>
	<p>
		boolean<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to be check<br>
	</p><br>
<h2>public static Rectangle getSize(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns a Rectangle object representing the size of the matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		Rectangle: Size of matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to find size of<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p>
	<h3>ApiNote:</h3>
	<p>
		new Rectangle(m.length,m[0].length) returns the same result and is faster but will not catch InvalidMatrixException<br>
	</p><br>
<h2>public static int getHeight(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the height (the number of rows) of given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		int: Height of matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to be checked<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p>
	<h3>ApiNote:</h3>
	<p>
		m.length returns the same result and is faster but will not catch InvalidMatrixException<br>
	</p><br>
<h2>public static int getWidth(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns the height (the number of columns) of a given matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		int: Width of matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to be check<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p>
	<h3>ApiNote:</h3>
	<p>
		m[0].length returns the same result and is faster but will not catch InvalidMatrixException<br>
	</p><br>
<h2>public static boolean isSquare(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Checks if the number of rows is equal to number of columns<br>
	</p>
	<h3>Return:</h3>
	<p>
		boolean<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to be checked<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static double[][] newMatrix(int height, int width) </h2>
	<h3>Description:</h3>
	<p>
		Returns a new matrix of specified size with all zeros<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: New Matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		height int: Height (number of rows) of new matrix<br>
		width int: Width (number of columns) of new matrix<br>
	</p><br>
<h2>public static double[][] newMatrix(Rectangle size) </h2>
	<h3>Description:</h3>
	<p>
		Returns a new matrix of specified size with all zeros<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: New matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		size Rectangle: Specifies size of new matrix<br>
	</p><br>
<h2>public static double[][] newIdentity(int size) </h2>
	<h3>Description:</h3>
	<p>
		Returns an identity matrix of specified size<br>
	</p>
	<h3>Return:</h3>
	<p>
		double[][]: New identity matrix<br>
	</p>
	<h3>Param:</h3>
	<p>
		size int: size of new identity matrix<br>
	</p><br>
<h2>public static String toString(double[][] m) </h2>
	<h3>Description:</h3>
	<p>
		Returns a string that describes an matrix<br>
	</p>
	<h3>Return:</h3>
	<p>
		String<br>
	</p>
	<h3>Param:</h3>
	<p>
		m double[][]: Matrix to be described<br>
	</p><br>
<h2>public static String toString(double[] v) </h2>
	<h3>Description:</h3>
	<p>
		Returns a string that describes an vector<br>
	</p>
	<h3>Return:</h3>
	<p>
		String<br>
	</p>
	<h3>Param:</h3>
	<p>
		v double[][]: Vector to be described<br>
	</p><br>
<h2>private static class MatrixRuntimeException extends RuntimeException </h2>
	<h3>Description:</h3>
	<p>
		Contains a copy of the matrix that caused the exception to occur for error checking purposes<br>
	</p><br>
<h2>public static class InvalidMatrixException extends MatrixRuntimeException </h2>
	<h3>Description:</h3>
	<p>
		Occurs when the matrix has an invalid format<br>
	</p>
	<h3>Throws:</h3>
	<p>
		InvalidMatrixException Throws when matrix is invalid<br>
	</p><br>
<h2>public static class NotSquareException extends MatrixRuntimeException </h2>
	<h3>Description:</h3>
	<p>
		Occurs when a matrix is expected to be square and is not<br>
	</p>
	<h3>Throws:</h3>
	<p>
		NotSquareException Throws when the matrix is not square<br>
	</p><br>
<h2>public static class MatrixSizeMismatchException extends MatrixRuntimeException </h2>
	<h3>Description:</h3>
	<p>
		Occurs when two matrices are expected to have compatible sizes<br>
		Stores both matrices<br>
	</p><br>
<h2>private static class VectorRuntimeException extends RuntimeException </h2>
	<h3>Description:</h3>
	<p>
		Contains a copy of the vector that caused the exception to occur for error checking purposes<br>
	</p><br>
<h2>public static class VectorSizeMismatchException extends VectorRuntimeException </h2>
	<h3>Description:</h3>
	<p>
		Occurs when two vectors are expected to have compatible sizes<br>
		Stores both vectors<br>
	</p><br>
