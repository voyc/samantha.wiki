# Software Products
## Deep blue
IBM, chess  

## AlphaGo
Google Deep Mind  
plays the ancient Chinese game of Go  
consistently defeats the world's best human Go players  
Alpha go uses two neural networks  
1. the policy net  
2. the value net  
A new upgrade AlphaGoZero, defeats the old AlphaGo soundly  

# Services 
## Google Cloud Platform (GCP)
offering paid services by the minute  
Google Cloud Organization  
## Universe, OpenAI

but if you want to rent your own infrastructure you will typically be charged by the minute (Google) or hour (Amazon, Microsoft). 

# Simulators
## Unity Machine Learning Agents
software to turn games made via the Unity game engine into environments in which to train AI systems.

## UE4
_Unreal 4_ game engine used as simulation for vision training within Unity

# APIs, Tools, Frameworks
## Tensorflow
Tensorboard

## SciKit Learn
Does logistic regression, k nearest neighbor, support vector machines.  
Does Not do neural networks. Does NOT have gpu support.  
(Use anaconda to install with dependencies.)  

## Caffe
first, 2013, but now passe

## Keras
high-level, sits on top of tensorflow and theano  

## tflearn
high-level, sits on top of tensorflow  
Opinion on the internet: "Use keras on top of theano, or, use tflearn on top of tensorflow.  

## Universe
product released by openai, uses tensorflow

Google Cloud API’s
Machine Learning Engine
Jobs
Natural Language
Speech
Translation
Vision
Video Intelligence

ImageNet - dataset used by developers
Kaggle, acquired by google cloud, builds datasets

Frameworks
Because TF is a 'yuge' success for Google, having quickly become the default AI programming framework used by newbies, Googlers, and established teams outside of Google, to train and develop AI systems.
also creating a larger and larger set of software developers primed to use its many cloud services, which tend to require or gain additional performance boosts from using TensorFlow (see: TPUs).

TensorFlow is the last word.
To compete,
Amazon and Apple, who have decided to pool development resources to build systems to let users easily translate AI applications written in MXNET (Amazon's framework) into CoreML, the framework APple demands developers use who want to bring AI services to MacOS, iOS, watchOS, and tvOS.

Facebook and Microsoft, who have created the Open Neural Network Exchange (ONNX) format, which "provides a shared model representation for interoperability and innovation in the AI framework ecosystem." At launch, it supports CNTK (Microsoft's AI framework), PyTorch (Facebook's AI framework), and Caffe2 (also developed by Facebook).

TensorFlow
Express a numeric computation as a graph.
Data flow graph with nodes (aka vertices or points) and edges (aka lines or arcs).

Graph nodes are operations. (This is theoretical.  Sometimes a node represents a variable.)
Graph edges are tensors which flow between nodes.  (per Stanford lecture)

Types of graph nodes:
	Variable
	Placeholder
	Mathematical operations

Theano discontinued as of 28 Sep 2017
https://groups.google.com/forum/#!topic/theano-users/7Poq8BZutbY
Per Yoshua Bengio, MILA
Montreal Institute for Learning Algorithms
University of Montreal
Yoshua Bengio, Director
Supported by Facebook, IBM, Google



