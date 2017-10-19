
# Artificial Neurons

Two types of artificial neuron: the perceptron and the sigmoid neuron.

## Perceptron
![Perceptron](http://john.hagstrand.com/wikifiles/perceptron.png)

Perceptrons were developed in the 1950s and 1960s by the scientist Frank Rosenblatt.

Multiple inputs: x₁, x₂, x₃

One output, boolean (1 or 0).

Inside the perceptron is a function, using weights and a threshhold.

One weight for each input: w₁, w₂, w₃ 

Multiply each weight times its input and sum them together.  
weighted sum of three inputs = x₁w₁ + x₂w₂ + x₃w₃

For any number of inputs j, 
weighted sum = ∑ⱼxⱼwⱼ

Compare the sum of weighted inputs to the threshhold to determine the output.  
output = 0 if ∑ⱼxⱼwⱼ ≤ threshhold  
output = 1 if ∑ⱼxⱼwⱼ > threshhold  

Using the language of matrix math, express the inputs and weights as vectors X and W, and the weighted sum as the dot product.  
∑ⱼxⱼwⱼ = X ⋅ W
 
Also, instead of comparing to threshhold, change the name to bias and compare to 0.  
output = 0 if X ⋅ W + b ≤ 0  
output = 1 if X ⋅ W + b > 0  

ƒ(x) = 1 if X ⋅ W + b > 0, else 0  

Now tune the weights and bias until you get the results you want.  A higher bias makes it harder to get an output=1, and a lower bias makes it easier to get an output=1.
Use this 
[perceptron 1 spreadsheet](https://docs.google.com/a/hagstrand.com/spreadsheets/d/1EbkBAdOLGc13XdM4OT9vblJEh6Jq-THXIg9CwgrDZJA/edit?usp=sharing)
to experiment.
