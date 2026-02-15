<h1 style="text-align: center;">ECEN 743: Reinforcement Learning</h1>
<h1 style="text-align: center;">Assignment 2</h1>


## Overview
1. You have to submit a report in `HTML` and your code to Canvas.
2. Put all your files (`HTML` report and code) into a **single compressed folder** named `Lastname_Firstname_A2.zip`.
3. In Jupyter Notebook, you can export it in `HTML` by going through the top toolbar: File -> Save and Export Notebook As... -> HTML.
4. This homework is self-containted in one Jupyter notebook. In your `zip`, we expect only your `HTML` report and **one** Jupyter notebook.


## Installation Instructions
This course uses the Texas A&M High Performance Research Computing (HPRC) system for all programming assignments.  
Follow the instructions from [Assignment 1](https://github.com/ECEN743-TAMU/ECEN743-SP26-A1-DP) to create your account, set up the required conda environment, and launch JupyterLab.


## Assignment
In this assignment, you will implement a cononical model-free reinforcement learning algorithm. The term *model-free* means that the learner (you) does not have or do not explicitly estimate the model (transition probabilities) of the environment. You will still work on the `FrozenLake` environment from Gymnasium [(Link)](https://gymnasium.farama.org/environments/toy_text/frozen_lake/).

1. **Tabular Q-Learning:** Implement the tabular Q-Learning algorithm on the FrozenLake environment.  
    (a). Plot $G_k$, where $G_k$ is the cumulative reward obtained in episode $k$. Use a sliding window averaging to obtain smooth plots.  
    (b). Plot $\lVert Q_k-Q^* \rVert$, where $Q_k$ is the Q-value during the $k^{\mathrm{th}}$ iteration, and $Q^\*$ is the optimal Q-value function obtained from QVI. Note that the optimal Q-value function will be given to you, and you do not need to copy $Q^\*$ from your Assignment 1 submission.   
    (c). What is the policy and Q-value function obtained at the end of the learning? Are you able to learn the optimal policy?  

2. **Behavior Policy:** Implement tabular Q-learning with a uniformly random policy (where each action is taken with equal probability) as the behavior policy. Compare the convergence with the $\epsilon$-greedy exploration approach. Explain your observations and inference. Can you implement a better behavior policy and show its effectiveness?  

3. **TD-Learning:** Consider the following polices: (i) the optimal policy obtained from QVI and (ii) a uniformly random policy where each action is taken with equal probability. Learn the value of these policies using:
    (a). Monte Carlo (MC) Learning 
    (b). Temporal Difference (TD) Learning
    (c). What are the trade-offs of between MC vs. TD?