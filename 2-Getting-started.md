**Your own copy.** Fork `ohm-reinforcement-learning` on GitHub (button *Fork* at the top right), then clone your fork into the `src/` folder of your workspace. Update the simulator:

```bash
git clone git@github.com:<your-name>/ohm-reinforcement-learning.git
```

```bash
git -C ir-mecanum-lab pull
```

Commit after every task and push, so nothing is lost at the end of the session.

**Build.** Build once, then source the workspace in every new terminal:

```bash
colcon build --symlink-install --packages-select mecanum_lab_interfaces mecanum_lab ohm_reinforcement_learning
```

```bash
source install/setup.bash
```

You do not need to build again after a change to your code.

**Your files.** `student/gridworld.py` (task 0), `student/robot_mdp.py` (tasks 1 and 4) and `student/train.py` (task 2). You write only the few lines in the middle, marked

```python
# the TD target: r + gamma * the largest Q of s_next, ...
# TODO STUDENT 0.2
raise NotImplementedError("STUDENT 0.2")
```

The comment above it says in words what goes there; the equation is in the task of this handout. Replace the `raise` line by your code. Tasks 0 to 2 need no ROS and no window: they run in the folder `ohm-reinforcement-learning` with `python3`.

> **numpy**: `q` is a 2D array, `q[s]` the row of state `s`, `q[s, a]` one entry. `np.max(q[s])` is the largest value of the row, `np.argmax(q[s])` its column, the best action. `a[mask]` keeps the entries where the bool array `mask` is `True`. A random generator `rng`: `rng.random()` is a number in $`[0, 1)`$, `rng.integers(n)` one of $`0 \dots n-1`$.

**Self check.** The tests try your functions on small made-up cases. In the folder `ohm-reinforcement-learning`:

```bash
python3 check.py 0.2
```

`check.py 0.2` runs the tests of block 0.2 and shows what went wrong, `check.py 1` lists every block of task 1 as *empty*, *fails* or *passes*, `check.py` alone every block of the lab.

**Hints.** Stuck? Every block has three hints: the idea, how to write it in Python, and at last the code. Each call opens the next one:

```bash
python3 hint.py 0.2
```

`python3 hint.py` alone shows the hints you have opened. The first hint of a block opens at once, the next one only after a try of your own (the `raise` line is gone) and five minutes after the previous one.

**Terminals.** Tasks 0 to 2 need one terminal in the folder `ohm-reinforcement-learning`. Tasks 3 and 4 need two more, sourced: the simulator and the monitor in terminal 1, the robot in terminal 2.
