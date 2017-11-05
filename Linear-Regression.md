Regression Analysis

# Mathematical Model
The word _regression_ implies that the data points were originally lined up neatly.  As time progressed, they drifted off of the line in a random chaotic way.  Now we want to _regress_ the points back onto the line.

Knowing the line, and knowing its equation, gives us a mathematical model we can use for understanding the data and making predictions about future data.

# Data Fitting
_Data fitting_ is the process of finding the line that most closely fits the data.

Terminology:
* If we try to fit the data to a _straight line_ we call it _line fitting_ and when successful we say we have a _linear_ model.  
* If the data fits a curve, we call it _curve fitting_ and we say it is a _non-linear model_.
* If we want to confuse ourselves further, we refer to the curve as a curved line and we say we have a curvilinear model.  

We have different types of regression analysis depending on the type of model.
* linear regression for a straight line
* non-linear regression for a curve

But sometimes we can use use linear regression for non-linear data.

Linear Regression is 
linear regression = fitting a straight line to our data
line fitting


There are two methods of line fitting: 
1. Normal Equation
2. Gradient Descent

Both of these methods make use of the Least Squares algorithm

## Least Squares

least squares = sum of least squares = sum of squared error = 

cost function =  

Minimize the cost function.

# Normal Equation
Linear Algebra
Use Calculus and Matrix Math to find the optimal theta
![normal_equation_data X = \begin{bmatrix} 1 & 2104 & 5 & 1 & 45 \\  1 & 1416 & 3 & 2 & 40 \\  1 & 1534 & 3 & 2 & 30 \\  1 &  852 & 2 & 1 & 36 \end{bmatrix} y = \begin{bmatrix} 460\\  232\\  315\\  178 \end{bmatrix}](http://samantha.voyc.com/docs/assets/images/equations/normal_equation_data.png)

![normal_equation \theta = \left ( X^TX \right )^{-1}X^Ty](http://samantha.voyc.com/docs/assets/images/equations/normal_equation.png)

## Gradient Descent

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


Source: Andrew Ng, Coursera Machine Language course, week 2