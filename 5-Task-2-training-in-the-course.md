⏱ 35 min

> **▶ Running**
>
> terminal 2:
>
> ```bash
> python3 student/train.py
> ```

The robot learns without a window and without ROS: `env.Hall` steps the engine of the simulator, the same walls and the same physics, as fast as the computer can. An episode starts at a random free pose in the course and ends with a crash or after 250 actions (50 s). $`\varepsilon`$ falls from 1 (only random actions) to 0.05 over the first half of the 600 episodes, then stays. $`\alpha = 0.2`$, $`\gamma = 0.9`$.

One step of the robot is one step of `train` in `gridworld.py`, with `hall.step` in place of `grid.step` and the state from your `state`.

> ✏️ **STUDENT 2.1** &nbsp; 📄 [`student/train.py`, lines 53–57](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/train.py#L53-L57) &nbsp; 💡 `python3 hint.py 2.1`
>
> `train.py`, `run_episode(...)`: the action `a` with your `epsilon_greedy`; drive it with `hall.step(vx, omega)`; the reward with `reward_fn`; the new state with your `state`; `td_update` (`done` is the crash); then `s = s_next`.
>
> <details><summary>Placeholder 2.1 in <code>student/train.py</code></summary>
>
> ```python
> # one step: the action a with epsilon_greedy (gridworld.py) from the row q[s]; its vx and omega from
> # robot_mdp.ACTIONS[a]; hall.step(vx, omega) drives it and returns (angles, ranges, crashed); the
> # reward r with reward_fn(a, crashed); the new state s_next; td_update (done = crashed); s = s_next
> # TODO STUDENT 2.1
> raise NotImplementedError("STUDENT 2.1")
> ```
>
> </details>

Run it. It takes one or two minutes, prints every 50 episodes, then drives 20 times 60 s without exploration (the test) and prints the best action of every state. It writes the table to `runs/q_course.npy` and the learning curve to `runs/learning_course.png` (fig. 4).

<img src="images/learning.png" alt="learning">

*Figure 4: The training: the return of every episode (grey) and its mean over 25 episodes (red), and the crashes per 25 episodes. Left of the dashed line the robot still explores a lot.*

> **👁 What you should see**
>
> `python3 student/train.py` (the numbers change from run to run):
>
> ```text
> Q-learning in the course: 600 episodes of at most 50 s, alpha 0.2, gamma 0.9, reward default
> episode   50 | return   -7.3 |   14 s | crashes  50 of 50 | epsilon 0.84 |    2 s
> episode  100 | return   -6.1 |   10 s | crashes  50 of 50 | epsilon 0.67 |    4 s
> episode  150 | return   -2.6 |   14 s | crashes  48 of 50 | epsilon 0.50 |    6 s
> episode  200 | return    2.1 |   17 s | crashes  48 of 50 | epsilon 0.34 |    9 s
> episode  250 | return   25.9 |   35 s | crashes  25 of 50 | epsilon 0.17 |   15 s
> episode  300 | return   46.2 |   44 s | crashes   9 of 50 | epsilon 0.05 |   22 s
> episode  350 | return   55.1 |   48 s | crashes   3 of 50 | epsilon 0.05 |   30 s
> episode  400 | return   52.4 |   48 s | crashes   6 of 50 | epsilon 0.05 |   38 s
> episode  450 | return   56.7 |   50 s | crashes   4 of 50 | epsilon 0.05 |   46 s
> episode  500 | return   44.3 |   42 s | crashes  12 of 50 | epsilon 0.05 |   53 s
> episode  550 | return   45.6 |   43 s | crashes  11 of 50 | epsilon 0.05 |   60 s
> episode  600 | return   41.1 |   41 s | crashes  17 of 50 | epsilon 0.05 |   66 s
> test without exploration: 2 crashes in 20 drives of 60 s, 17.8 m per drive
> ```

Then train with other values and fill in table 3: `--gamma 0.5`, `--gamma 0.99`, `--episodes 200`. Give every run a name, so it does not overwrite the first table:

```bash
python3 student/train.py --gamma 0.5 --name gamma05
```

**Table 3:** Training in the course. Fill in from the last lines of `train.py`.

| run | crashes in the test | m per drive | best action in state 26 (all far) |
|---|---|---|---|
| default |   |   |   |
| `--gamma 0.5` |   |   |   |
| `--gamma 0.99` |   |   |   |
| `--episodes 200` |   |   |   |

- The first 150 episodes nearly all end in a crash. Why? Why does the return rise so steeply around episode 250?
- Even at the end some training episodes crash, more than in the test. Why?
- Look at the best actions of the table. Which states make sense to you? Find one that does not, and explain how the robot came to it.
- Some states may be *never seen*. Which ones, and why are they rare in the course?
- $`\gamma = 0.5`$ looks about two steps ahead, $`\gamma = 0.99`$ about a hundred. What does that change for a robot that is still 1 m from a wall?

> **✅ Checkpoint**
>
> `python3 check.py 2` passes, table 3 is filled in, and the test of the default run crashes in at most 3 of 20 drives. More: train again with `--seed 2`.
