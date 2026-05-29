# Optimizing Social Utility in Sequential Experiments - Interactive Demo

This repository hosts an interactive companion demo for the paper **"Optimizing Social Utility in Sequential Experiments"** by Ander Artola Velasco, Stratis Tsirtsis, and Manuel Gomez Rodriguez.

## Overview

Regulatory approval of products in high-stakes domains (like drug development) requires statistical evidence of safety and efficacy through large-scale randomized controlled trials. However, the high financial cost of these trials may deter developers, stifling the development of high-utility products. 

To address this inefficiency, we study a statistical protocol where the product developer (the agent) conducts trials sequentially and the regulator (the principal) partially subsidizes its cost. 

This interactive HTML dashboard lets you visualize how subsidizing these trials changes the optimal behavior of the agent in real-time.

## Features

The demo utilizes a belief Markov decision process (MDP) to illustrate:
* **Optimal Policy in Belief Space:** A heatmap depicting the agent's optimal trial size given varying beliefs about efficacy. 
* **Optimal Value Function:** The agent's value function from each belief under the optimal policy.
* **Social Utility vs. Subsidy Curve:** The principal's objective function (the social utility).
* **Agent Utility vs. Subsidy Curve:** The agent's anticipated utility, demonstrating its piecewise-linear and convex nature.



## References
Ander Artola Velasco, Stratis Tsirtsis, Manuel Gomez Rodriguez. [*Optimizing Social Utility in Sequential Experiments.*](https://arxiv.org/abs/2605.06520)