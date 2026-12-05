[Handout as PDF](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/docs/rl.pdf)

**Intelligent Robotics (ASY2) · Lab 6**

# Reinforcement learning

*Tabular Q-learning on the grid of the script and for the robot in the simulator*

|  |  |  |  |
|---|---|---|---|
| ⏱ Duration | 180 minutes | 👥 Work in | pairs |
| 📖 Script | Cycle 7, section 7.1 | 📂 Files | `ohm_reinforcement_learning/student/` |

## 1 Overview

In lab 5 you wrote the rule that keeps the robot off the walls. Here the robot learns it: after every action it gets a number, the reward, and learns from it which action pays off in which state. The method is the Q-learning of the script: a table with one value per state and action, updated after every step.

- **Task 0**, the grid of the script: Q-learning on 20 cells, no robot. You watch the values spread from the goal.
- **Task 1**, the robot as a Markov decision process: what it sees (27 states from the laser scan), what it can do (5 actions), what it is told (the reward).
- **Task 2**, training: the robot learns in the course ([fig. 1](#1-overview)), in the simulator without a window, about 200 times faster than real time: 600 episodes in one to two minutes.
- **Task 3**, the table drives: with ROS, in the simulator window, first in the course, then in the hall of lab 5, which the robot has never seen.
- **Task 4**, a goal: the direction to the goal becomes part of the state, and the reward pays for getting there. The robot learns to drive a round of goals through the course.

<img src="images/course.png" alt="course">

*Figure 1: The course, the hall the robot learns in, 12 m $`\times`$ 9 m: walls (dark) and five round pillars (amber). In the training every episode starts at a random free pose; with ROS the robot starts at the red arrow.*

**Table 1:** Schedule.

| min | task | done when |
|---|---|---|
| 0–10 | Getting started | the grid runs |
| 10–40 | [section 3](3-Task-0-Q-learning-on-the-grid) The grid | [table 2](3-Task-0-Q-learning-on-the-grid) is filled in |
| 40–70 | [section 4](4-Task-1-the-robot-as-an-MDP) The robot as an MDP | `python3 check.py 1` passes |
| 70–80 | break |   |
| 80–115 | [section 5](5-Task-2-training-in-the-course) Training | [table 3](5-Task-2-training-in-the-course) is filled in |
| 115–140 | [section 6](6-Task-3-the-table-drives) The table drives | [table 4](6-Task-3-the-table-drives) is filled in |
| 140–180 | [section 7](7-Task-4-a-goal) A goal | [table 5](7-Task-4-a-goal) is filled in |
|   | [section 8](8-Extra-task-reward-hacking) Extra task: reward hacking | if time is left |

**Notation** as in the script. In the code the names are short:

| script | code |  |
|---|---|---|
| $`s`$, $`a`$, $`r`$, $`s'`$ | `s`, `a`, `r`, `s_next` | state, action, reward, the next state |
| $`Q(s, a)`$ | `q[s, a]` | the table: one row per state, one column per action |
| $`\alpha`$, $`\gamma`$, $`\varepsilon`$ | `alpha`, `gamma`, `epsilon` | learning rate, discount factor, exploration |
| $`V(s) = \max_a Q(s, a)`$ | `np.max(q[s])` | the value of a state |

States and actions are numbers: `s` is a row of the table, `a` a column.
