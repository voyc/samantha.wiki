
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
sum of weighted inputs = x₁w₁ + x₂w₂ + x₃w₃ 

Compare the sum of weighted inputs to the threshhold.  
output = 0 if ∑ⱼxⱼwⱼ ≤ threshhold  
output = 1 if ∑ⱼxⱼwⱼ > threshhold  

Instead of threshhold, use bias b as 0 - threshhold.  
y = ∑ⱼxⱼwⱼ - b



