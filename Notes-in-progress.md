# Resources to consume
* <https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi>  3blue1brown youtube channel with numerous videos on math with animations  
    * Neural Net Deep Learning 1, ft hot chick  
    * Neural Net Deep Learning 2, done  
    * Neural Net Deep Learning 3, Back Propagation, not public yet  
* <http://neuralnetworksanddeeplearning.com>  online html book  
* <https://www.deepbootcamp.io/>  website on Google DeepMind bootcamp on Reinforcement Learning
    * <https://www.youtube.com/watch?v=bsuvM1jO-4w&feature=youtu.be>  youtube from RL bootcamp
* <http://colah.github.io/>  Christopher Ohlah's blog, multiple articles, visualizations, article on NHIST
* <https://distill.pub>  Distill Blog, co-edited by Christopher Ohlah
* https://www.tensorflow.org/get_started/get_started  tensorflow getting started, 1/3 of the way thru the first tutorial

# Notes from Jack's blog
DeepMind invents Rainbow, a composite system developed by DeepMind that  
"cobbles together several recent RL techniques" [meta learning?], like  
A3C,  
Prioritized Experience Replay,  
Dueling Networks,  
Distributional RL,  
and so on.  
[good results] on the benchmark suite of 57 Atari 2600 games from the Arcade Learning Environment (Bellemare et al. 2013), both in terms of data efficiency and of final performance  
Atari 2600 benchmark,  benchmarks, like handwriting digits   
source https://arxiv.org/abs/1710.02298

...One of the more popular tropes within AI research is that of the paperclip maximizer - the worry that if we build a super-intelligent AI and give it overly simple objectives (eg, make paper clips), it will seek to achieve those objectives to the detriment of everything else.

...Kudos to Ilya Kostrikov at NYU for being so inspired by OpenAI Baselines to re-write the PPO, A3C, and ACKTR algorithms into PyTorch.

Quasi Recurrent Neural Network, from Salesforce
https://github.com/salesforce/pytorch-qrnn

"AI is basically made of matrix multiplication. "  
Speed up using 16-bit floating point numbers instead of or along with 32-bit.  
https://arxiv.org/abs/1710.03740  

ant colony optimization ACO  
...While most people are focusing on different evolutionary optimization algorithms when using deep learning (eg, REINFORCE, HYPERNEAT, NEAT, and so on), ant colony optimization is an interesting side-channel: you get a bunch of agents - 'ants' - to go and explore the problem space and, much like their real world insect counterparts, lay down synthetic pheromones for their other ant chums to follow when they find something that approximates to 'food'.
https://arxiv.org/abs/1710.03753  

a new multi-agent competitive environment, RoboSumo,   
"simulated environment"  
https://arxiv.org/abs/1710.03641  

# great thoughts
math  
matrix math  

UI  
chatbot  
pokerface  
nlp  
body language, facial expressions  
polyglot, translation  
brain implants  

Liebniz  
Introduced elongated s symbol, from the word sum, now the integral symbol, realizing  that the area under the curve us a summation, whereas the tangent of the curve is a difference.  

Niels bohr, goes beyond Newton in subparticle and interplanetary physics.  

The mentally disturbed do not employ the Principle of Scientific Parsimony: the most simple theory to explain a given set of facts. They shoot for the baroque.  

Conversations with oneself  

transactional analysis  
also differs from Freudian analysis in explaining that an individual's final emotional state is the result of inner dialogue between different parts of the psyche, as opposed to the Freudian hypothesis that imagery is the overriding determinant of inner emotional state. (For example, depression may be due to ongoing critical verbal messages from the inner Parent to the inner Child.) Berne believed that it is relatively easy to identify these inner dialogues and that the ability to do so is parentally suppressed in early childhood.[6]  

Revising Freud's concept of the human psyche as composed of the id, ego, and super-ego, Berne postulated in addition three "ego states"—the Parent, Adult, and Child states—which were largely shaped through childhood experiences. These three are all part of Freud's ego; none represent the id or the superego.  

Berne presented his theories in two popular books on transactional analysis: Games People Play (1964) and What Do You Say After You Say Hello? (1975). I'm OK, You're OK (1969), written by Berne's long-time friend Thomas Anthony Harris, is probably the most popular TA book.  

Specifically: What to do (difference between human and AI)

hot climate vs cold climate  
sarah lanier: Foreign to familiar  

sociology, groups  
samantha must work with groups, ie Google, Amazon
and must know when she is dealing with an individual
how that individual may or not have power within the organization
to what extent does the group have feelings and tendencies
model individuals and their corporations  

feelings includes emotions plus intuitions  

entertainment - movies, films, friendship, social intercourse, books - how does samantha implement?  

voice dialog, multiple personalities  
how implemented in memories  
using AI algorithms as thinker  

girls in the audience at a Michael Jackson concert  
how does Samantha relate to this?  

groups of drones operating in concert to lift a heavy thing  (AI sociology)  

in math  
linear algebra  
nonlinear programming  
matrix multiplication

Alter ego  
Facebook photo with others  
Avatar  
Identity  

differences in human and ai  
hormones  chemistry 

Measurement as separate topic in psyche  
A psychometric test comes with its own model  

to allow for Radical improvement, also  Necessitates radical failure  
Bell curve  
Autism  
Idiot savant  
Genius  
Outliers, 0 to 1  

Stock protocols in language  
Regional differences  
Prejudices (beliefs)  

non-verbal communication, body language and facial expressions  
 
Antipathy empathy psychopathy

Hermann Minkowski 4d space time 1908

conscious of its existence

Sense of peace when quiet
Sense of angst when doing nothing
Stress as motivator



Yoshua Bengio, Head of Montreal Institute for Leaning Algorithms (MILA) 

TensorFlow and Caffe

Theano, python package for machine learning supported by Montreal Institute for Leaning Algorithms (MILA) from 2010 to 2017.  Eclipsed by TensorFlow and Caffe.

Caffe, python package for machine learning supported by Berkeley AI Research (BAIR).

Yangqing Jia (贾扬清), created Caffe at Berkeley, went to Google Brain and worked on TensorFlow, now at Facebook working on Caffe2 and ONNX.  [ONNX is the attempt by Facebook and Microsoft to keep themselves relevant under the onslaught of TensorFlow.]

equation drawing with rmarkdown, latex http://www.statpower.net/Content/310/R%20Stuff/SampleMarkdown.html  

python is installed here  
C:\Users\John\AppData\Local\Programs\Python\Python36  


In week 1, he uses the term "dimensional" incorrectly.
In week 2, Andrew Ng uses the word "multivariant linear regression" incorrectly


m = number of rows in the training data
n = number of independent variables in each row

independent variable - aka predictor, aka feature


there is no such thing as a 4-dimensional vector
a vector is a 1-dimensional matrix and a 1-dimensional tensor
this vector has 4 thingies occuring in one dimension

elements of an array
member of a set

vector in physics vs vector in matrix math

vector = array = a list of things, members, elements, numbers

with only two features, the cost function can be represented by a surface or contour

feature scaling = normalization
get every feature into 
-1 < x < +1 or
-3 < x < +3 or
0 < x < +1  - this last is called normalization
-.5 < 0 < +.5 this is called mean normalization, where the mean value is zero



feature scaling improves the efficience of gradient descent
demonstrated by the 2 variable case, where if one variable has a range of 1 to 2000 and the other variable has a range of 1 to 5,
the resulting contour will be long and skinny
and gradient descent works much better if the countour is zero.
so the squared errors of each variable are roughly similar in scale to one another

if feature scaling is not done to the data before hand
it will be implicitly done by the weights
so by feature scaling up front, we give more meaning to the resulting weights

alpha = learning rate
try .003, .03, .3, 3
plot the curve of the cost function y, by number of iterations x
in should be the kind of curve that is an asymptote (a parabola that never reaches the 0 origin on either axis)


polynomial regression
using a curve instead of a line, square, cubic, quadratic, etc
same use of least squares and gradient descent
feature scaling becomes important, because of squares and cubes in the equation, which increase the artificial weight of each feature


what is the difference between regression and neural net?
in a neural net, each neuron implements a regression analysis


the normal equation
in the beginning Andrew Ng uses the notation X_{ij}, and later X^{(i)}_j for an element in a matrix


regression analysis
	linear regression
	non-linear regression
	fitting data to a line or curve
	least squares
	normal equation
	gradient descent

	
1809, Carl Frederich Gauss formalized the least squares method.  Many predecessors had worked through the 1700s refining the concept of minimizing the total error in observations vs predictions of planetary orbits.  The term "regression" was not used until the 1920s.
1920, The word "regression" was first used to refer to the process of using the least squares method to fit data to a line or curve.



https://en.wikipedia.org/wiki/Gallery_of_curves

a parabola has two x,s for every y
what about a curve that has two y's for every x?  the function f(x) would have two results for every x.  like a circle for example.
how do you graph a circle?  x^2 + y^2 = 0


if the data matches an algebraic curve
non-linear data can sometimes be solved with either linear or nonlinear regression
for the former, we fudge the data until it fits a straight line

linear
nonlinear
curvilinear

http://blog.minitab.com/blog/adventures-in-statistics-2/what-is-the-difference-between-linear-and-nonlinear-equations-in-regression-analysis
http://blog.minitab.com/blog/adventures-in-statistics-2/curve-fitting-with-linear-and-nonlinear-regression
https://en.wikipedia.org/wiki/Curvilinear_coordinates

more curves
https://www.ck12.org/book/CK-12-Precalculus-Concepts/section/2.10/



---------------
x = 5184
range = max - min = 8836 - 4761 = 4075 
mean = (7921+5184+8836+4761) / 4 = 6675.5
smean = 
scaled = 5184/(8836 - 4761) = 1.2721472392638036
normalized = scaled-mean/range = 

x - mean / range
5184 - 6675.5 / 4075

min 
4761 / 4075
8836 / 4075

-----------


this is the Octave command to calculate theta using normal equation
\theta = pinv({X}'*X)*{X}'*y

feature scaling is NOT necessary in normal equation method

Sigmoid - old school, replaced by ReLU  
ReLU  Rectified Linear Unit  function, straight horizontal line to a point then an angle up  
source minute 17:00 of https://www.youtube.com/watch?v=aircAruvnKk  

