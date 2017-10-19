
# Artificial Neurons

Two types of artificial neuron: the perceptron and the sigmoid neuron.

## Perceptron
![Perceptron](http://john.hagstrand.com/wikifiles/perceptron.png)

Perceptrons were developed in the 1950s and 1960s by the scientist Frank Rosenblatt.


Multiple inputs: x<sub>1</sub>, x<sub>2</sub>, x<sub>3</sub>.

One output, boolean (1 or 0).

Inside the perceptron is a function, using weights and a threshhold.

One weight for each input: w<sub>1</sub>, w<sub>2</sub>, w<sub>3</sub>.

One way to express this is 
The equation is y = x₁w₁ + x₂w₂ + x₃w₃ 

&nbsp;
&nbsp;&nbsp;&nbsp;output = 0 if ∑ⱼxⱼwⱼ ≤ threshhold  
&nbsp;&nbsp;&nbsp;output = 1 if ∑ⱼxⱼwⱼ > threshhold  


y = x₁w₁ + x₂w₂ + x₃w₃ 


Instead of threshhold, use bias as 0 - threshhold.


