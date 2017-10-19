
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

Using the language of matrix math, express the inputs and weights as vectors X and W, and the weighted sum as the dot product X ⋅ W.  
Also, instead of threshhold, use bias b as 0 - threshhold.  

output = 0 if X ⋅ W + b ≤ 0  
output = 1 if X ⋅ W + b > 0  


