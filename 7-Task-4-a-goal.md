⏱ 40 min

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_reinforcement_learning rl.launch.py
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_reinforcement_learning drive_node.py --ros-args -p task:=goal
> ```

So far the robot drives anywhere, as long as it touches nothing. Now it is to get somewhere. Two things change.

**The state** gets one more digit: where the goal lies, seen from the robot. The angle $`\beta`$ between the heading and the direction to the goal falls into one of five sectors: *ahead* ($`|\beta| \le 20^\circ`$), *left* or *right* (up to $`90^\circ`$), *behind left* or *behind right*. The state of the scan times 5 plus the sector: $`27 \cdot 5 = 135`$ states.

```math
\beta = \mathrm{wrap}\bigl(\mathrm{atan2}(y_g - y,\ x_g - x) - \theta\bigr)
```

$`\mathrm{wrap}`$ brings the angle into $`(-\pi, \pi]`$: without it, $`350^\circ`$ would be behind the robot although it is $`10^\circ`$ to its right.

> ✏️ **STUDENT 4.1** &nbsp; 📄 [`student/robot_mdp.py`, lines 95–100](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/robot_mdp.py#L95-L100) &nbsp; 💡 `python3 hint.py 4.1`
>
> `robot_mdp.py`, `goal_sector(pose, goal)`: $`\beta`$ in degrees, then the number of the sector, 0 to 4 in the order of `GOAL_SECTORS`.
>
> <details><summary>Placeholder 4.1 in <code>student/robot_mdp.py</code></summary>
>
> ```python
> # beta: the direction to the goal (math.atan2) minus the heading theta, wrapped into (-pi, pi] (wrap) and in
> # degrees (math.degrees); then the sector: |beta| <= AHEAD_DEG ahead, up to SIDE_DEG left (beta > 0) or
> # right, beyond that behind left (beta > 0) or behind right
> # TODO STUDENT 4.1
> raise NotImplementedError("STUDENT 4.1")
> return g
> ```
>
> </details>

**The reward.** The goal pays $`+10`$ and ends the episode, a crash costs $`-10`$ as before. On the way, a reward only at the goal would be found by chance and rarely: the robot is also paid for every step that brings it nearer. `potential(pose, goal)` (given) says how good a pose is for the goal,

```math
\Phi = -2 \cdot d + 1 \cdot \cos\beta ,
```

with $`d`$ the distance to the goal in m. It grows when the robot gets closer and when it turns towards the goal. The reward of a step is what it gained, $`r = \Phi_\text{after} - \Phi_\text{before} - 0.05`$: a step that leads nowhere costs $`0.05`$. The goal is reached closer than 0.4 m.

> ✏️ **STUDENT 4.2** &nbsp; 📄 [`student/robot_mdp.py`, lines 119–122](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/robot_mdp.py#L119-L122) &nbsp; 💡 `python3 hint.py 4.2`
>
> `robot_mdp.py`, `goal_reward(crashed, reached, before, after)`: `CRASH`, `GOAL`, or `after - before + STEP`.
>
> <details><summary>Placeholder 4.2 in <code>student/robot_mdp.py</code></summary>
>
> ```python
> # CRASH if crashed, else GOAL if reached, else the gain in potential after - before, plus STEP
> # TODO STUDENT 4.2
> raise NotImplementedError("STUDENT 4.2")
> return r
> ```
>
> </details>

**Training.** The loop is yours from task 2, with the goal: every episode a new random goal at least 2 m away, 1500 episodes, the learning rate falls from 0.2 to 0.02. About two minutes:

```bash
python3 student/train.py --task goal
```

> **👁 What you should see**
>
> `python3 student/train.py --task goal` (the numbers change from run to run):
>
> ```text
> Q-learning in the course, a new goal every episode: 1500 episodes of at most 60 s, alpha 0.2, gamma 0.9, reward goal
> episode  125 | return  -11.4 |   12 s | crashes 120 of 125 | goals   5 | epsilon 0.83 |    5 s
> episode  250 | return   -6.6 |   15 s | crashes 103 of 125 | goals  21 | epsilon 0.67 |   12 s
> episode  375 | return   -3.4 |   16 s | crashes  91 of 125 | goals  34 | epsilon 0.50 |   18 s
> episode  500 | return   -0.2 |   17 s | crashes  76 of 125 | goals  49 | epsilon 0.33 |   26 s
> episode  625 | return    2.5 |   18 s | crashes  63 of 125 | goals  62 | epsilon 0.17 |   34 s
> episode  750 | return    5.9 |   19 s | crashes  45 of 125 | goals  80 | epsilon 0.05 |   42 s
> episode  875 | return    9.5 |   20 s | crashes  24 of 125 | goals 100 | epsilon 0.05 |   50 s
> episode 1000 | return    7.3 |   23 s | crashes  35 of 125 | goals  89 | epsilon 0.05 |   60 s
> episode 1125 | return   10.4 |   25 s | crashes  18 of 125 | goals 105 | epsilon 0.05 |   70 s
> episode 1250 | return   12.0 |   21 s | crashes  16 of 125 | goals 108 | epsilon 0.05 |   80 s
> episode 1375 | return   13.5 |   21 s | crashes   8 of 125 | goals 116 | epsilon 0.05 |   88 s
> episode 1500 | return   13.6 |   21 s | crashes  10 of 125 | goals 114 | epsilon 0.05 |   97 s
> test without exploration: 19 of 20 goals reached within 60 s (in 15.9 s on average), 1 crashes
> ```

**The round.** With ROS the node now also reads the robot's true pose (`/muster/truth`) and drives to five goals of the course one after the other (green in the figure below), then starts again. Terminal 2 says when a goal is reached, the monitor counts them.

> **👁 What you should see**
>
> <img src="images/run_goal.png" alt="run_goal">
>
> The round of five goals (green, in this order), 120 s. Red: the path. The monitor in terminal 1 (the numbers change from run to run):
>
> ```text
> terminals 2 and 1:
> [drive]: GOAL 1 (4.0, 5.5) reached after 13.4 s
> [monitor]: t  20.0 s | driven  7.28 m | contacts 0 | ahead 82 arc 14 turn 4 % | goals 1
> [drive]: GOAL 2 (9.0, 7.6) reached after 15.2 s
> [drive]: GOAL 3 (10.9, 5.8) reached after 7.4 s
> [monitor]: t  40.0 s | driven 14.65 m | contacts 0 | ahead 80 arc 18 turn 2 % | goals 3
> [drive]: GOAL 4 (10.8, 1.2) reached after 12.0 s
> [monitor]: t  60.0 s | driven 21.94 m | contacts 0 | ahead 79 arc 19 turn 2 % | goals 4
> [drive]: GOAL 5 (6.8, 3.0) reached after 13.8 s
> [drive]: GOAL 1 (4.0, 5.5) reached after 12.0 s
> [monitor]: t  80.0 s | driven 28.77 m | contacts 0 | ahead 76 arc 23 turn 2 % | goals 6
> [drive]: GOAL 2 (9.0, 7.6) reached after 15.2 s
> [drive]: GOAL 3 (10.9, 5.8) reached after 7.6 s
> [monitor]: t 100.0 s | driven 36.19 m | contacts 0 | ahead 76 arc 22 turn 1 % | goals 8
> [drive]: GOAL 4 (10.8, 1.2) reached after 12.0 s
> [monitor]: t 120.0 s | driven 43.40 m | contacts 0 | ahead 76 arc 23 turn 1 % | goals 9
> ```

**Another hall.** Start terminal 1 with `world:=rooms`, then give the node one goal of your own, first one in the room next door, then G of lab 5:

```bash
ros2 run ohm_reinforcement_learning drive_node.py --ros-args -p task:=goal -p goals:="[12.0, 13.0]"
```

```bash
ros2 run ohm_reinforcement_learning drive_node.py --ros-args -p task:=goal -p goals:="[19.75, 13.75]"
```

**Table 5:** A goal. Fill in.

|  | goals reached | contacts | where it gets stuck, if |
|---|---|---|---|
| test of `train.py` | of 20 |   |   |
| the round, 2 minutes |   |   |   |
| rooms, $`(12.0, 13.0)`$ |   |   |   |
| rooms, G $`(19.75, 13.75)`$ |   |   |   |

- A turn on the spot does not bring the robot closer. Why does it still pay to turn towards the goal? What would happen without the $`\cos\beta`$ in $`\Phi`$?
- The step reward pays for getting nearer. Could the robot collect reward by driving towards the goal and away again, back and forth? Add up $`\Phi_\text{after} - \Phi_\text{before}`$ over a whole trip.
- Why does the robot reach the goal in the room next door, but not G? Compare with the reactive navigation of lab 5: which method of that lab gets to G, and what does it know that the table does not?
- The state knows where the goal lies, but not how far it is. When would the distance help?

> **✅ Checkpoint**
>
> `python3 check.py 4` passes and the robot drives the round. It learned to go somewhere with a table of 135 states. What it cannot learn this way is a plan: a goal behind a wall needs a map, as in lab 5.
