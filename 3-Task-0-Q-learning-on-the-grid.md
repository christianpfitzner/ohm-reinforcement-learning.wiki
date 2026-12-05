⏱ 30 min

> **▶ Running**
>
> terminal 2:
>
> ```bash
> python3 student/gridworld.py
> ```

> **📖 Lecture script, section 7.1, the running example, (7.4) and (7.5)**
>
> The robot on a grid of $`5 \times 4`$ cells must reach the goal G and avoid the pit X. Every step gives $`-0.1`$, the goal $`+10`$, the pit $`-10`$. Bellman: the value of an action is the reward now plus the discounted value of where it leads,
>
> ```math
> Q^*(s, a) = R(s, a) + \gamma \max_{a'} Q^*(s', a') . \qquad\qquad (7.4)
> ```
>
> Q-learning moves its estimate a fraction $`\alpha`$ towards that target after every step $`(s, a, r, s')`$:
>
> ```math
> Q(s, a) \leftarrow Q(s, a) + \alpha \bigl[\, r + \gamma \max_{a'} Q(s', a') - Q(s, a) \,\bigr]. \qquad\qquad (7.5)
> ```
>
> The bracket is the TD error, $`r + \gamma \max_{a'} Q(s', a')`$ the TD target. $`\varepsilon`$-greedy: with probability $`\varepsilon`$ a random action, otherwise $`\arg\max_a Q(s, a)`$.

The grid of `gridworld.py` is the one of the script: S at the bottom left, an obstacle in the middle, G at the top right and the pit X right below it. In G the next action gets $`+10`$ and the episode ends, in X $`-10`$. An episode that ends has no $`s'`$ to look ahead from: then the TD target is $`r`$ alone.

> ✏️ **STUDENT 0.1** &nbsp; 📄 [`student/gridworld.py`, lines 41–45](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/gridworld.py#L41-L45) &nbsp; 💡 `python3 hint.py 0.1`
>
> `gridworld.py`, `epsilon_greedy(q_row, epsilon, rng)`: with probability `epsilon` a random action, otherwise the one with the largest Q.
>
> <details><summary>Placeholder 0.1 in <code>student/gridworld.py</code></summary>
>
> ```python
> # explore with probability epsilon: a random action of all len(q_row); otherwise exploit: the action
> # with the largest Q value (np.argmax)
> # TODO STUDENT 0.1
> raise NotImplementedError("STUDENT 0.1")
> return int(action)
> ```
>
> </details>

> ✏️ **STUDENT 0.2** &nbsp; 📄 [`student/gridworld.py`, lines 63–67](https://github.com/christianpfitzner/ohm-reinforcement-learning/blob/master/student/gridworld.py#L63-L67) &nbsp; 💡 `python3 hint.py 0.2`
>
> `gridworld.py`, `td_update(q, s, a, r, s_next, done, alpha, gamma)`: the TD target, the TD error and the update (7.5). The target is `r` alone when `done`. Return the TD error.
>
> <details><summary>Placeholder 0.2 in <code>student/gridworld.py</code></summary>
>
> ```python
> # the TD target: r + gamma * the largest Q of s_next, or r alone when done; the TD error: target - Q[s, a];
> # then move Q[s, a] by alpha * error
> # TODO STUDENT 0.2
> raise NotImplementedError("STUDENT 0.2")
> return error
> ```
>
> </details>

The worked example of the script is the first test: $`Q(s, a) = 4.0`$, $`r = -0.1`$, $`\max_{a'} Q(s', a') = 8.0`$, $`\gamma = 0.9`$, $`\alpha = 0.5`$ gives 5.55. Then run the grid. It trains with $`\alpha = 0.5`$, $`\gamma = 0.9`$, $`\varepsilon = 0.2`$ and prints the values $`V = \max_a Q`$ and the greedy action of every cell after 10, 100 and 1000 episodes (fig. 2).

|  |  |  |
|---|---|---|
| <img src="images/grid_10.png" alt="grid_10"> | <img src="images/grid_100.png" alt="grid_100"> | <img src="images/grid_1000.png" alt="grid_1000"> |
| 10 episodes | 100 episodes | 1000 episodes |

*Figure 2: The grid after 10, 100 and 1000 episodes: $`V = \max_a Q`$ in every cell (green: high), the arrow the greedy action. White cells were never left yet. What `python3 student/gridworld.py` prints in numbers.*

**Table 2:** The top row after 1000 episodes. Fill in.

| cell | G | 1 left of G | 2 left | 3 left |
|---|---|---|---|---|
| $`V`$ from `gridworld.py` |   |   |   |   |
| $`V(n)`$ of the script, by hand | 10 |   |   |   |

- The script computes the corridor $`V(n) = -0.1\,(1 + \gamma + \dots + \gamma^{n-1}) + \gamma^n \cdot 10`$. Compute $`V(1)`$, $`V(2)`$, $`V(3)`$ and compare with the top row.
- After 10 episodes only a few cells near G have a value. Why does the value come from the goal and spread backwards? Which equation makes it spread?
- The robot explored with $`\varepsilon = 0.2`$ all the time, so it also stepped into the pit now and then. Why are the values of the top row still exactly those of the best path?
- Which way does the greedy path take from S, and why not the one along the pit?

> **✅ Checkpoint**
>
> `python3 check.py 0` passes. Q-learning finds the values of the best path from rewards alone, without a model of the grid.
