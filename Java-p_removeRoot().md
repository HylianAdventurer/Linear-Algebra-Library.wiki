## Description
Removes a root from a polynomial equation

## Method Signatures
#### `private static double[] p_removeRoot(double[] equation, double root)`
#### Parameters
* `equation` - `double[]`: Polynomial equation to remove root from
* `root` - `double`: Root to remove from polynomial

#### Returns
* `double[]`: Polynomial equation with root removed

## Usage Notes
* This is a private function and not meant for normal use. If the user wishes to use this function they should read the article on [polynomial equations](Java-Polynomial-Equations)
* This function uses long division to remove the root but assumes that the given number is a root and will ignore any remainder