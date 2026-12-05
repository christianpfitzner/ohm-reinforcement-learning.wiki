*if time is left*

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
> ros2 run ohm_reinforcement_learning drive_node.py --ros-args -p table:=alive
> ```

The reward of task 1 says two things: do not crash, and drive ahead. A reward that only says “stay alive” looks as good: $`+0.1`$ for every step without a crash, $`-10`$ for a crash, whatever the action.

> ✏️ **STUDENT Z.1** &nbsp; 📄 [`student/robot_mdp.py`, lines 83–86](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/robot_mdp.py#L83-L86) &nbsp; 💡 `python3 hint.py Z.1`
>
> `robot_mdp.py`, `reward_alive(action, crashed)`: `CRASH` for a crash, else `ALIVE`.
>
> <details><summary>Placeholder Z.1 in <code>student/robot_mdp.py</code></summary>
>
> ```python
> # CRASH if crashed, else ALIVE, whatever the action was
> # TODO STUDENT Z.1
> raise NotImplementedError("STUDENT Z.1")
> return r
> ```
>
> </details>

Train with it, then let that table drive in the course:

```bash
python3 student/train.py --reward alive --name alive
```

> **👁 What you should see**
>
> <img src="images/run_alive.png" alt="run_alive">
>
> The table of `reward_alive` in the course, 60 s. The monitor in terminal 1 (the numbers change from run to run):
>
> ```text
> terminal 1:
> [monitor]: t  10.0 s | driven  2.46 m | nearest 0.70 m | contacts 0 | ahead 0 arc 100 turn 0 %
> [monitor]: t  20.0 s | driven  4.96 m | nearest 0.69 m | contacts 0 | ahead 0 arc 100 turn 0 %
> [monitor]: t  30.0 s | driven  7.46 m | nearest 0.69 m | contacts 0 | ahead 0 arc 100 turn 0 %
> [monitor]: t  40.0 s | driven  9.95 m | nearest 0.68 m | contacts 0 | ahead 0 arc 100 turn 0 %
> [monitor]: t  50.0 s | driven 12.45 m | nearest 0.68 m | contacts 0 | ahead 0 arc 100 turn 0 %
> [monitor]: t  60.0 s | driven 14.95 m | nearest 0.68 m | contacts 0 | ahead 0 arc 100 turn 0 %
> ```

- What does the robot do? Is that what the reward asked for?
- Why is this the best way to collect $`+0.1`$ per step? Which action keeps the robot away from every wall?
- The script lists this under reward design: a poorly shaped reward leads to *reward hacking*, the policy exploits the reward instead of solving the task. Find another reward for this robot that looks right but is not.
