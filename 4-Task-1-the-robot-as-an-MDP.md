⏱ 40 min

> **▶ Running**
>
> terminal 2:
>
> ```bash
> python3 check.py 1
> ```

> **📖 Lecture script, section 7.1, the Markov decision process**
>
> An MDP is $`(S, A, P, R, \gamma)`$: the states, the actions, the transitions $`P(s' \mid s, a)`$, the reward and the discount factor. Markov: the next state depends only on the state and the action now, not on the history. In robotics $`P`$ is unknown, and the robot sees sensor data, not the true state.

Q-learning needs a table, so the states and actions must be few. The robot does not know where it is. It only knows what its laser sees, and of that only three numbers (fig. 3): the nearest echo on the left (20$`^\circ`$ to 80$`^\circ`$), in front ($`-20^\circ`$ to 20$`^\circ`$) and on the right ($`-80^\circ`$ to $`-20^\circ`$), each as *near* (below 0.35 m), *mid* (below 0.7 m) or *far*. Three digits with three values each:

```math
s = 9\,d_\text{left} + 3\,d_\text{front} + d_\text{right}, \qquad d \in \{0 \text{ near}, 1 \text{ mid}, 2 \text{ far}\}, \qquad s \in \{0, \dots, 26\}.
```

<img src="images/sectors.png" alt="sectors">

*Figure 3: The robot from above, ahead to the right. Three sectors of the scan, each split at 0.35 m and 0.7 m. Behind the robot and at its sides (beyond $`\pm80^\circ`$) it sees nothing that counts.*

> ✏️ **STUDENT 1.1** &nbsp; 📄 [`student/robot_mdp.py`, lines 36–40](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/robot_mdp.py#L36-L40) &nbsp; 💡 `python3 hint.py 1.1`
>
> `robot_mdp.py`, `sector_distances(angles, ranges)`: for every sector of `SECTORS` the smallest range of the beams with $`\text{lo} \le \phi \le \text{hi}`$.
>
> <details><summary>Placeholder 1.1 in <code>student/robot_mdp.py</code></summary>
>
> ```python
> # for every sector (name, lo, hi) of SECTORS: the beams with lo <= angle <= hi (the angles in degrees:
> # np.radians), and the smallest range among them (np.min); append it to distances
> # TODO STUDENT 1.1
> raise NotImplementedError("STUDENT 1.1")
> return tuple(distances)
> ```
>
> </details>

> ✏️ **STUDENT 1.2** &nbsp; 📄 [`student/robot_mdp.py`, lines 50–54](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/robot_mdp.py#L50-L54) &nbsp; 💡 `python3 hint.py 1.2`
>
> `robot_mdp.py`, `state(angles, ranges)`: the digit of each distance with `BINS`, then $`s = 9\,d_\text{left} + 3\,d_\text{front} + d_\text{right}`$.
>
> <details><summary>Placeholder 1.2 in <code>student/robot_mdp.py</code></summary>
>
> ```python
> # the digit of each distance with BINS: below BINS[0] 0, below BINS[1] 1, else 2 (np.digitize(d, BINS)
> # does it; int(...) makes it a plain number); then s = left digit * 9 + front digit * 3 + right digit
> # TODO STUDENT 1.2
> raise NotImplementedError("STUDENT 1.2")
> return s
> ```
>
> </details>

**Actions.** Five, each held for 0.2 s: the robot decides five times a second. The mecanum robot could also drive sideways; here it drives like a car.

| $`a`$ | name | $`v_x`$ in m/s | $`\omega`$ in rad/s | reward without a crash |
|---|---|---|---|---|
| 0 | ahead | 0.4 | 0 | $`+0.3`$ |
| 1, 2 | arc left, arc right | 0.25 | $`\pm0.8`$ | 0 |
| 3, 4 | turn left, turn right | 0 | $`\pm1.5`$ | $`-0.1`$ |

**Reward.** A crash, any touch of a wall or a pillar, costs $`-10`$ and ends the episode. Otherwise the table above: driving ahead pays, turning on the spot costs. This is the only place where you say what you want.

> ✏️ **STUDENT 1.3** &nbsp; 📄 [`student/robot_mdp.py`, lines 61–64](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/robot_mdp.py#L61-L64) &nbsp; 💡 `python3 hint.py 1.3`
>
> `robot_mdp.py`, `reward(action, crashed)`: `CRASH` for a crash, else `AHEAD`, `ARC` or `TURN` by the kind of action.
>
> <details><summary>Placeholder 1.3 in <code>student/robot_mdp.py</code></summary>
>
> ```python
> # CRASH if crashed; else AHEAD for "ahead", ARC for an arc, TURN for a turn on the spot
> # TODO STUDENT 1.3
> raise NotImplementedError("STUDENT 1.3")
> return r
> ```
>
> </details>

- What is the state when the robot stands in the middle of an empty hall? Right in front of a wall, with the wall on its left too?
- The robot drives along a wall on its left at 0.5 m, and in another place it drives towards that wall at 30$`^\circ`$. Is the state different? What does that mean for the Markov property?
- Why not 3 sectors with 10 levels each? Count the entries of the table.

> **✅ Checkpoint**
>
> `python3 check.py 1` passes. 27 states $`\times`$ 5 actions: the table has 135 entries, and the robot will fill them in by driving.
