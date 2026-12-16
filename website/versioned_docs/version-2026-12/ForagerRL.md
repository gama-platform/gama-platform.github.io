---
title: "Smart Forager: reinforcement learning in GAMA"
---


This tutorial uses a foraging model to introduce reinforcement learning in three stages. The first uses tabular Q-learning implemented in GAML. The second connects a continuous GAMA model to Python through Gymnasium and trains a PPO policy. The third extends the model to cooperative multi-agent learning with PettingZoo.

Part 1 can be followed with GAMA alone. Parts 2 and 3 use external Python packages and a GAMA server. Check the current requirements for [GAMA-Gymnasium](https://github.com/gama-platform/gama-gymnasium) and [GAMA-PettingZoo](https://github.com/gama-platform/gama-pettingzoo) before installing them.

## Part 1: Tabular Q-learning in GAML

Build a grid world, add a forager, define rewards and episode resets, then implement a Q-table and Q-learning policy. The final step adds training metrics, a learned-value heatmap and a test mode.

Each step in this part ends with a complete model for that stage. The listing repeats the previous step and adds the new behavior, so it can be used without assembling code from earlier pages.

1. [The grid world](ForagerRL_step1)
2. [The forager agent](ForagerRL_step2)
3. [Rewards and episodes](ForagerRL_step3)
4. [The Q-table](ForagerRL_step4)
5. [The Q-learning algorithm](ForagerRL_step5)
6. [Training charts and test mode](ForagerRL_step6)

![Grid heatmap and training charts showing learned values, episode reward and epsilon](/resources/images/tutorials/forager_training.png)

*The model's grid heatmap and reward and epsilon charts during training.*

## Part 2: Continuous forager with Gymnasium

Replace the grid with a continuous world and connect it to Python using the `gama-gymnasium` bridge. The steps define the bridge, sensors, movement and rewards, then train and test a PPO policy.

7. [Introduction and continuous world](ForagerRL_step7)
8. [The GymAgent bridge](ForagerRL_step8)
9. [Sensors, movement and rewards](ForagerRL_step9)
10. [Headless training with PPO](ForagerRL_step10)
11. [Evaluating the trained policy](ForagerRL_step11)

## Part 3: Cooperative foragers with PettingZoo

Extend the continuous model to multiple foragers with a shared policy. The final step applies that policy to a larger group.

12. [From one forager to multiple agents](ForagerRL_step12)
13. [The multi-agent GAML model](ForagerRL_step13)
14. [Training multiple agents](ForagerRL_step14)
15. [Testing and summary](ForagerRL_step15)
16. [Scaling to ten agents](ForagerRL_step16)
