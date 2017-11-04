# Data Types
Instead of using the words _number_ and _array_, matrix math uses these four specific terms.

* #### scalar
a single number  ![$a = 12$](http://samantha.voyc.com/docs/images/equations/mma12.png) 

* #### vector
a 1-dimensional list of numbers  
![$A = \begin{bmatrix}1 & 2 & 3 & 4 \end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmah4.png) or 
![$B = \begin{bmatrix}5 \\ 9 \\ 6 \end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmbv3.png)

* #### matrix
a 2-dimensional list of numbers  
![$B = \begin{bmatrix}12 & 6 \\ 9 & 2 \\ 6 & 7 \end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmb2x3.png)

* #### tensor
a 3-or-more-dimensional list of numbers  

These terms are inclusive, so that a scalar is a vector, a matrix and a tensor; a vector is a matrix, a vector, and a tensor, and all of these terms are tensors of different sizes.

In statistical modeling, regression analysis is a set of statistical processes for estimating the relationships among variables.  
  
Simple linear regression  
y = ax + b  
  
Multiple linear regression  
  
Multivariate linear regression  
  
---  
  
  
vector = one-dimensional vector  
matrix = rectangular (two-dimensional) array  
  
vector algebra  
matrix algebra  
  
examples of tensor  
	dot product  
	cross product  
	linear map  
  
tensor = multi-dimensional array  
	relationship among vector, scalar, other tensor  
	  
scalor = tensor of rank zero, ie, no index  
vector = tensor of rank one, ie, one index per component  
tensor of rank two  
tensor of rank three  
  
tensors = the facts of the universe  
  
tensor math (called tensor calculus or the absolute differential calculus)  
  
a tensor is a mathematical version of a relational database  
  
what about text and image data (non-numeric)?  
a tensor is an array of numbers.  How do you reduce an image to a tensor?  How do you regress a text string to a tensor?  
  
  
  


# Element-wise Math
#### Same-size Matrix
Add, subtract, multiply and divide operations can be applied to two same-size matrices.  
The operations are executed element-by-element among corresponding cells.  

#### Matrix times Matrix
![$\begin{bmatrix}1 & 2\\ 3 & 4\end{bmatrix} * \begin{bmatrix}5 & 7\\ 6 & 4\end{bmatrix} = \begin{bmatrix}5 & 14\\ 18 & 16\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmelemmxm.png)

#### Vector plus Matrix
If the vector is the right size, it will be treated as if it were replicated into a same-size matrix.  
![$\begin{bmatrix}1 & 2\end{bmatrix} + \begin{bmatrix}5 & 7\\ 6 & 4\end{bmatrix} \Rightarrow \begin{bmatrix}1 & 2\\ 1 & 2\end{bmatrix} + \begin{bmatrix}5 & 7\\ 6 & 4\end{bmatrix} = \begin{bmatrix}6 & 9\\ 7 & 6\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmelemvxm.png)

#### Scalar times Matrix
A scalar can be treated as if it were replicated to fill a same-size matrix.  
![$2 * \begin{bmatrix}5 & 7\\ 6 & 4\end{bmatrix} \Rightarrow \begin{bmatrix}2 & 2\\ 2 & 2\end{bmatrix} * \begin{bmatrix}5 & 7\\ 6 & 4\end{bmatrix} = \begin{bmatrix}10 & 14\\ 12 & 8\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmelemsxm.png)

#### Properties
Because each element-wise operation takes place between two numbers, the element-wise matrix math operations have the same properties as their single-number counterparts.  
Element-wise matrix operations are:
* commutative: ![$a+b = b+a$](http://samantha.voyc.com/docs/images/equations/propcommutative.png)
* associative: ![$(a+b)+c == a+(b+c)$](http://samantha.voyc.com/docs/images/equations/propassociative.png)
* distributive: ![$a(b+c) == (a*b) + (a*c)$](http://samantha.voyc.com/docs/images/equations/propdistributive.png)

# Matrix Multiplication
Matrix Multiplication is completely different from element-wise math.  
The rows of the first matrix are combined with the columns of the second matrix, like this example:  
![$\begin{bmatrix}5&7\\6&4\end{bmatrix}*\begin{bmatrix}2&1\\4&2\end{bmatrix}=\begin{bmatrix}(5*2)+(7*4)&(5*1)+(7*2)\\(6*2)+(4*4)&(6*1)+(4*2)\end{bmatrix}=\begin{bmatrix}38&19\\28&14\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmmatmul1.png)

Another example:  
![$\begin{bmatrix}5&7\\6&4\\3&2\end{bmatrix}*\begin{bmatrix}2&1&3&2\\4&2&1&5\end{bmatrix}=\begin{bmatrix}(5*2)+(7*4)&(5*1)+(7*2)&(5*3)+(7*1)&(5*2)+(7*5)\\(6*2)+(4*4)&(6*1)+(4*2)&(6*3)+(4*1)&(6*2)+(4*5)\\(3*2)+(2*4)&(3*1)+(2*2)&(3*3)+(2*1)&(3*2)+(2*5)\end{bmatrix}=\begin{bmatrix}38&19&22&45\\28&14&22&32\\14&7&11&16\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmmatmul2.png)

#### Appropriately Sized
The number of columns in the first matrix must equal the number of rows in the second matrix.  
The resulting matrix is the number of rows in the first matrix by the number of columns in the second matrix.  

Example 1: ![$A*B$](http://samantha.voyc.com/docs/images/equations/mmaxb.png)  
Matrix A is 2x3, matrix B is 3x4.  3 == 3.  OK.  The resulting matrix will be 2x4.  

Example 2: ![$C*D$](http://samantha.voyc.com/docs/images/equations/mmcxd.png)  
Matrix C is 4x2, matrix D is 3x2.  2 != 3.  Error.  These two matrices cannot be multiplied together. 

#### Properties
Matrix multiplication is:  
* NOT commutative: ![$A*B \neq B*A$](http://samantha.voyc.com/docs/images/equations/mmnotcommutative.png)
* NOT associative: ![$(A+B)+C == A+(B+C)$](http://samantha.voyc.com/docs/images/equations/mmnotassociative.png)
* NOT distributive: ![$A(B+C) == (A*B) + (A*C)$](http://samantha.voyc.com/docs/images/equations/mmnotdistributive.png)

## Matrix Transpose
Transposing a matrix reverses its columns and rows.
The transpose of a matrix is denoted with a superscript T.

Create a 3x2 matrix.  
![$A = \begin{bmatrix}a & b\\ c & d\\e & f\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mma3x2.png)  

Transpose it.  
![$A^T = \begin{bmatrix}a & b & c\\ d & e & f\end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmatranspose.png)  

Row and column indexes are reversed.  
![$A_{ij} = A^T_{ji}$](http://samantha.voyc.com/docs/images/equations/mmndxreversed.png)  

## Identity Matrix
The identity matrix contains all zeros except for a diagonal of ones.  
Multiply a matrix times the identity matrix and you get the original matrix unchanged.  
Only a square matrix has an identity matrix.  
![$I = \begin{bmatrix}1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 1 \end{bmatrix}$](http://samantha.voyc.com/docs/images/equations/mmidentity.png)

# Matrix Inversion
Only square matrices can be inverted.  
For a matrix ![$A$](http://samantha.voyc.com/docs/images/equations/matrix_a.png), its inversion is denoted ![$A^{-1}$](http://samantha.voyc.com/docs/images/equations/matrix_a_inverted.png)  
Multiplying a matrix times it's inverse results in the Identity matrix.  

![A=\begin{bmatrix}3&4&8\\2&16&4\\4&2&9\end{bmatrix}\\\\\\A^{-1}=\begin{bmatrix}-1.7&0.25&1.4\\0.025&0.0625&-0.05\\0.75&-0.125&-0.5\end{bmatrix}\\\\\\A*A^{-1}=I](http://samantha.voyc.com/docs/images/equations/matrix_inverse.png)

## Determinate
## Dot product
## Cross product
## Eigen values


# Software Implementations
* MATLAB - commercial expensive  
* Octave - MATLAB compatible, free open source GNU
* Python packages
    * numpy - numerical
    * mapplotlib - plot 2D and 3D graphs
    * numpy.matlib - matrix math
    * scipy - scientific, including linear regression
* TensorFlow - latest and greatest, placed into open source by Google in November 2015

|operation | Octave | Python | TensorFlow
|--- | :---: | :---: | :---: |
|element-wise | A .* B | np.multiply(A,B) | A * B
|dot product  | A * B  | A * B | tf.matmul(A,B) }
|on size mismatch | error | data fudged to make it match | |
|array index | 1 based | 0 based | 0 based |

To support this wiki page, we have built a _matrix_math_ script in each of Python, Octave and TensorFlow executing the equations shown above.
http://samantha.voyc.com/docs/scripts/

# Hardware Implementation
## GPU
Graphics processing drives a display screen which is a matrix of pixels, one color for each pixel, and therefore is a fit with matrix math.  A graphics processing unit (GPU) is a chip designed to with built-in matrix math capabilities.  Recently AI software has begun to take advantage of the GPU's matrix math capabilities.

The largest manufacturer of GPU's is Nvidia with their GeForce line of products.  Others include Intel, AMD, Qualcomm, Huawei Kirin, Google TPU, Wave Computing, and GraphCore, plus a slew of startups.

## TPU
In May 2016, Google announced the tensor processing unit (TPU) a chip specially designed for matrix math using low 8-bit precision, and claimed a 10x improvement in performance per watt.

In May 2017, Google announced availability of clusters of TPUs in the Google Compute Engine, making this power available as a service.

# References  
* Compare MATLAB and numpy https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html
* Matrix Math on wikipedia.  https://en.wikipedia.org/wiki/Matrix_(mathematics)
* Nvidia on wikipedia.  https://en.wikipedia.org/wiki/nvidia  
* TensorFlow on wikipedia.  https://en.wikipedia.org/wiki/TensorFlow  
* GPU companies.  https://ark-invest.com/research/gpu-tpu-nvidia

# Documentation
* jupyter - notebook editor, replaces ipython notebook
* Online Equation Editor https://www.codecogs.com/latex/eqneditor.php generates LaTex code.
* LaTex - text syntax for pretty displayed equations.  Supported in jupyter notebooks, but not in the github wiki.
