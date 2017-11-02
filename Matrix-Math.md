# Data Types
Instead of using the words number and array, matrix math uses these four specific terms.
* #### scalar
a single number  $a = 12$
* #### vector
a 1-dimensional list of numbers $A = \begin{bmatrix}1 & 2 & 3 & 4 \end{bmatrix}$ or $B = \begin{bmatrix}5 \\ 9 \\ 6 \end{bmatrix}$
* #### matrix
a 2-dimensional list of numbers $B = \begin{bmatrix}12 & 6 \\ 9 & 2 \\ 6 & 7 \end{bmatrix}$
* #### tensor
a 3-or-more-dimensional list of numbers  

These terms are inclusive, so that a scalar is a vector, a matrix and a tensor; a vector is a matrix, a vector, and a tensor, and all of these terms are tensors of different sizes.

% scalar-vector and scalar-matrix operations are always element-wise
s+v == s.+v == [13,14,15]  
s*v == s.*v == [30,33,36]  
s+A == s.+A == [4 5][6 7][9 0]  
s*A == s.*A == [3 6][9 12][15 18]  

% matrix-matrix element-wise multiplication  
size must be identical, or one of the dimensions of one of the matrices must be one  
3x4 times 3x4  ok  
3x4 times 3x1  ok  (this case is treated as if the 1 col in the 2nd matrix is replicated 4 times)
3x4 times 3x2  error  

% matrix-matrix element-wise multiplication 


Matrix Addition requires same dimensions

Scalar Multiplication

Matrix-Vector multiplication
	3x2  2x1  : 3x1    2 and 2 match


Matrix x Matrix multiplication is associative but NOT commutative
	(AB)C = A(BC)  : associative
	AB != BA   : not commutative

The identity matrix has ones on the diagonal, zeros elsewhere.
Multiplying a matrix times the identity matrix results in a matrix equal to the original.
	AI = IA = A   : an exception to the non-associative rule

linear algebra libraries - one for each language  
Octave/MatLab can do linear regression and matrix math  

linear algebra evidently includes linear regression and matrix math

A  A<sup>T</sup>  

$$\sum_{i=1}^n X_i$$

# Dot Product
matrices must be size appropriate, for example:  
4x3 times 3x1 => 4x1  
2x5 times 5x3 => 2x3  

num cols in first matrix must equal num rows in second matrix  

# Matrix Inversion
Only square matrices can be inverted.  
For a matrix ![$A$](http://samantha.voyc.com/docs/images/equations/matrix_a.png), its inversion is denoted ![$A^{-1}$](http://samantha.voyc.com/docs/images/equations/matrix_a_inverted.png)  
Multiplying a matrix times it's inverse results in the Identity matrix.  

![A=\begin{bmatrix}3&4&8\\2&16&4\\4&2&9\end{bmatrix}\\\\\\A^{-1}=\begin{bmatrix}-1.7&0.25&1.4\\0.025&0.0625&-0.05\\0.75&-0.125&-0.5\end{bmatrix}\\\\\\A*A^{-1}=I](http://samantha.voyc.com/docs/images/equations/matrix_inverse.png)

# Software Implementations
* MATLAB - commercial expensive  
* Octave - MATLAB compatible, free open source GNU
* python packages
    * numpy - numerical
    * mapplotlib - plot 2D and 3D graphs
    * numpy.matlib - matrix math
    * scipy - scientific, including linear regression
* tensorflow - latest and greatest, placed into open source by Google in November 2015

|operation | Octave | Python | TensorFlow
|--- | :---: | :---: | :---: |
|element-wise | A .* B | np.multiply(A,B) | A * B
|dot product  | A * B  | A * B | tf.matmul(A,B) }
|on size mismatch | error | data fudged to make it match | |
|array index | 1 based | 0 based | 0 based |

# Hardware Implementation
## GPU
Graphics processing drives a display screen which is a matrix of pixels, one color for each pixel, and therefore is a fit with matrix math.  A graphics processing unit (GPU) is a chip designed to with built-in matrix math capabilities.  Recently AI software has begun to take advantage of the GPU's matrix math capabilities.

One of the largest manufacturer of GPU's is Nvidia with their GeForce line of products.

## TPU
In May 2016, Google announced the tensor processing unit (TPU) a chip specially designed for matrix math using low 8-bit precision, and claimed a 10x improvement in performance per watt.

In May 2017, Google announced availability of clusters of TPUs in the Google Compute Engine, making this power available as a service.

# References  
* Compare MATLAB and numpy https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html
* Matrix Math on wikipedia.  https://en.wikipedia.org/wiki/Matrix_(mathematics)
* Nvidia on wikipedia.  https://en.wikipedia.org/wiki/nvidia  
* TensorFlow on wikipedia.  https://en.wikipedia.org/wiki/TensorFlow  

# Documentation
* jupyter - notebook editor, replaces ipython notebook
* Online Equation Editor https://www.codecogs.com/latex/eqneditor.php generates LaTex code.
* LaTex - text syntax for pretty displayed equations.  Supported in jupyter notebooks, but not in the github wiki.
