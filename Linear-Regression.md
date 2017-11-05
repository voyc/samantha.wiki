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