Linear Regression is a type of [[Regression Analysis]] where we fit a set of data points to a straight line.

For example, here are four (x,y) data points which appear roughly in the shape of a straight line.

| x | y | 
|:---:|:---:|
|1|4|
|3|4|
|6|7|
|9|8|

![four data points](http://samantha.voyc.com/doc/image/plot/four_data_points.png)

# Trial and Error

How do we find the equation for the line that best fits these four points.  One way is trial and error.

![four data points](http://samantha.voyc.com/doc/image/plot/trial_and_error.png)

In this graph we made three attempts, and that third line comes pretty close, but now we need to be more rigorous and more mathematically certain.

# Least Squares
### Predictor Function
Write the linear equation as a function of x.
**ƒ(x) = ax + b**  
This is the predictor function.  **ƒ(x)** gives the predicted value of y.

### Error
Compare the predicted value to the actual value of **y** by subtracting.
**ƒ(x) - y**  
This gives us the error of the predictor function for each data point.  The _error_ is also sometimes called the _residual_.

### Squared Error
Square the error to make it more intense.
**(ƒ(x) - y)²**  
The squared error.  

### Sum of Squared Error
Sum the squared error for all the data points.
**∑(ƒ(xᵢ) - yᵢ)**  where **i** = 1 to the number of data points.
The sum of the squared errors.

### Least Squares
Now we have a single number to represent the accuracy of the predictor function.  We can calculate the _sum of the squared errors_ for different predictor functions, and the one with the smallest value, the _least squares_, is the best predictor.

We are still doing trial and error, and we need to be more rigorous still.

### Using Matrix Math

Now let's set up to calculate the least squares for all of the data points in one go using [[Matrix Math]].

Rewrite the predictor function like this.  
**ƒ(X,θ) = θ₀x₀ + θ₁x₁**  
where **θ** is a vector containing the values for a and b (in reverse order),  
**X** is a matrix containing the x data points, prefixed with a column of ones, and  
**y** is a vector containing the y data points, like this:  

![least_squares \Theta=\begin{bmatrix}2\\.8\end{bmatrix}\hspace{30}x=\begin{bmatrix}1&1\\1&3\\1&6\\1&9\end{bmatrix}\hspace{30}y=\begin{bmatrix}4\\4\\7\\8\end{bmatrix}](http://samantha.voyc.com/doc/image/equation/least_squares.png)

Now the predictor function simplifies to **ƒ(X,θ) = θ<sup>T</sup>X** using element-wise matrix multiplication, and  

Sum of Squared Errors = **∑(((θX) - y)²)**  

This equation is now generalized to use any number of input values, by expanding **θ** and **X**.

Our goal is to find the optimal **θ**, the one that gives us the least squares.

There are two methods of finding the optimal **θ**.
1. Normal Equation
2. Gradient Descent

# Normal Equation

Applying derivative calculus to minimize the Sum of Squared Errors, we come up with this formula.

Use Calculus and Matrix Math to find the optimal theta
![normal_equation_data X = \begin{bmatrix} 1 & 2104 & 5 & 1 & 45 \\  1 & 1416 & 3 & 2 & 40 \\  1 & 1534 & 3 & 2 & 30 \\  1 &  852 & 2 & 1 & 36 \end{bmatrix} y = \begin{bmatrix} 460\\  232\\  315\\  178 \end{bmatrix}](http://samantha.voyc.com/docs/assets/images/equations/normal_equation_data.png)

![normal_equation \theta = \left ( X^TX \right )^{-1}X^Ty](http://samantha.voyc.com/docs/assets/images/equations/normal_equation.png)

But that was much too easy, so let's continue on with the Gradient Descent method.

# Gradient Descent

### Cost Function

batch gradient descent = each step uses all the training examples  

hθ(x) = hypothesis = straight line which passes through scattered data points
hθ(x) = θ₀+θ₁x  

cost function	
J(θ0,θ1)  
J(θ0,θ1) = (1/2m)∑ᵢ₋ₘ(hθ(xᵢ)−yᵢ)²  

gradient descent  
θⱼ := θⱼ − α(∂/∂θⱼ) J(θ₀,θ₁)  

temp0 := θ₀ − α(∂/∂θ₀) J(θ₀,θ₁)  
temp1 := θ₁ − α(∂/∂θ₁) J(θ₀,θ₁)  
θ₀ := temp0  
θ₁ := temp1  

α = learning rate  
(d/dθ₁) J(θ₀,θ₁) = derivative  
(∂/∂θ₁) J(θ₀,θ₁) = partial derivative (same thing)  

∂/∂θ = 1/m = 1/2  

normal equations method = an alternative to gradient descent, a way to solve the cost function mathematically using linear algebra  


| col 1 |  col 2 |
| ---   | ---:    |
| 2     | A      |
| 3     | B      |

# References
* Source: Andrew Ng, Coursera Machine Language course, week 2
* http://mathworld.wolfram.com/NormalEquation.html
