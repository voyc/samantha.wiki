Most of these items were gathered from Jack Clark's ![Import AI](https://jack-clark.net/about/) newsletter. [Import AI](https://jack-clark.net/about)

2017 October: DeepMind invents Rainbow, a composite system developed by DeepMind that  
"cobbles together several recent RL techniques" [[Meta Learning]]?, like  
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

