# Optimizing Social Utility in Sequential Experiments - Interactive Demo

[cite_start]This repository hosts an interactive companion demo for the paper **"Optimizing Social Utility in Sequential Experiments"** by Ander Artola Velasco, Stratis Tsirtsis, and Manuel Gomez Rodriguez[cite: 2].

## Overview

Regulatory approval of products in high-stakes domains (like drug development) requires statistical evidence of safety and efficacy through large-scale randomized controlled trials. [cite_start]However, the high financial cost of these trials may deter developers, stifling the development of high-utility products[cite: 4, 5]. 

[cite_start]To address this inefficiency, the authors introduce a statistical protocol where the product developer (the agent) conducts trials sequentially and the regulator (the principal) partially subsidizes its cost[cite: 6]. 

This interactive HTML dashboard allows users to visualize how subsidizing these trials changes the optimal behavior of the agent in real-time.

## Features

[cite_start]The demo utilizes a belief Markov decision process (MDP) [cite: 7] to illustrate:
* **Optimal Policy in Belief Space:** A heatmap depicting the agent's optimal trial size given varying beliefs about efficacy. 
* **Optimal Value Function:** The agent's expected profit from each belief under the optimal policy.
* **Social Utility vs. Subsidy Curve:** The principal's objective function, highlighting the trade-off between higher approval probabilities and higher costs.
* [cite_start]**Agent Utility vs. Subsidy Curve:** The agent's anticipated utility, demonstrating its piecewise-linear and convex nature[cite: 8].

## Deployment 

This project is a single-file Vanilla JavaScript and HTML application. It can be hosted entirely statically.

**To host on GitHub Pages:**
1. Fork or clone this repository.
2. Go to your repository's **Settings** tab.
3. Select **Pages** from the left sidebar.
4. Under "Build and deployment", set the source to **Deploy from a branch**.
5. Select your `main` or `master` branch and save. 
6. Your interactive demo will be live at `https://[your-username].github.io/[repo-name]/`.

## References
Ander Artola Velasco, Stratis Tsirtsis, Manuel Gomez Rodriguez. *Optimizing Social Utility in Sequential Experiments.*