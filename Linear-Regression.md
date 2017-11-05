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

### Vectorized
Now let's set up to calculate the least squares for all of the data points in one go using [[Matrix Math]].

Rewrite the predictor function like this.  
**ƒ(X,θ) = θ₀x₀ + θ₁x₁**  
where **θ** is a vector containing the values for a and b (in reverse order),  
**X** is a matrix containing the x data points, prefixed with a column of ones, and  
**y** is a vector containing the y data points, like this:  

![least_squares \Theta=\begin{bmatrix}2\\.8\end{bmatrix}\hspace{30}x=\begin{bmatrix}1&1\\1&3\\1&6\\1&9\end{bmatrix}\hspace{30}y=\begin{bmatrix}4\\4\\7\\8\end{bmatrix}](http://samantha.voyc.com/doc/image/equation/least_squares.png#1)

Now the predictor function simplifies to **ƒ(X,θ) = θ<sup>T</sup>X** using element-wise matrix multiplication, and  

Sum of Squared Errors = **∑(((θX) - y)²)**   

In Octave:
```
Sum_of_Squared_Errors = sum(theta' .* x,2) 
```

This equation is generalized to use any number of input values, by expanding **θ** and **X**.

### Least Squares
Now we have a single number to represent the accuracy of the predictor function.  We can calculate the _sum of the squared errors_ for different predictor functions, and the one with the smallest value, the _least squares_, is the best predictor.

### Optimize
Our goal is to find the optimal **θ**, the one that gives us the least squares.

There are two methods of finding the optimal **θ**.
1. Normal Equation
2. Gradient Descent

# Normal Equation

Applying derivative [[Calculus]] to minimize the Sum of Squared Errors, we come up with this formula:

![normal_equation \theta = \left ( X^TX \right )^{-1}X^Ty](http://samantha.voyc.com/docs/assets/images/equations/normal_equation.png)

But that was much too easy, so let's continue on with the Gradient Descent method.

# Gradient Descent

We will continue with trial and error, trying different values of **θ**, until we find the optimal.  But we know we're using a computer, so we can afford to do a lot of trials, and so it's not so much trial and error, as repetitively and consistently change the value of **θ**.

### Hypothesis

To emphasize the idea that we are no longer doing trial and error, but really using the scientific method, we will rename the predictor function to the _hypothesis_.  So **ƒ(X,θ)** becomes **h<sub>θ</sub>(x)**.

### Iterative Steps
As much as we like matrix math, for this process, we use a procedural loop.
```
set number_of_iterations  
set alpha α
set starting θ
For (1 to number_of_iterations)  
    Calculate the cost function J(θ)
    Calculate the gradient g(θ) 
    Subtract the gradient from θ  
end loop  
```

### Cost Function

The Cost Function can be the same as the Sum of Squared Errors function.  Or it can be a modified in some way.

Andrew Ng multiplies the Squared Errors formula by 1/2m, where m is the number of data points.  He says it makes the math work out better.

![cost_function J(\theta ) = \left ( \frac{1}{2m} \right )\sum \left ( h_\theta (x) - y)^2 \right )](http://samantha.voyc.com/doc/image/equation/cost_function.png)  
where m = the number of data points

In Octave, it looks like this:
```
	J = (1/(2*m)) * sum((sum(theta' .* X,2) - y).^2);
```

### Gradient 

Like the derivative, the gradient represents the slope of the tangent of the graph of the function. More precisely, the gradient points in the direction of the greatest rate of increase of the function, and its magnitude is the slope of the graph in that direction. 

**g(θ) = α(∂/∂θ) J(θ)** 
α = learning rate  
∂/∂θ = partial derivative of **J(θ)** with respect to **θ**

Expanded, it looks like this:
**g(θ) = α(∂/∂θ) (1/2m)∑ᵢ₋ₘ(hθ(xᵢ)−yᵢ)²**  


α = learning rate  
(d/dθ₁) J(θ₀,θ₁) = derivative  
(∂/∂θ₁) J(θ₀,θ₁) = partial derivative (same thing)  

∂/∂θ = 1/m = 1/2  

In Octave
```
	gradient =  alpha * (1/(2*m)) * sum(((sum(theta' .* X,2) - y).*2) .* X);
```

learning

# Normalized Data
# Variations



# References
* Source: Andrew Ng, Coursera Machine Language course, week 2
* http://mathworld.wolfram.com/NormalEquation.html
