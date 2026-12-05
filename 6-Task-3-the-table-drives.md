⏱ 25 min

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
> ros2 run ohm_reinforcement_learning drive_node.py
> ```

Now with ROS and in the window. `drive_node.py` is given: five times a second it takes the newest scan, makes the state with your `state()` and sends the action with the largest Q of `runs/q_course.npy`. Terminal 2 prints the state and the action, terminal 1 the monitor: the path driven, the nearest echo, the wall contacts and how often the robot chose ahead, an arc or a turn. In terminal 1:

```bash
ros2 launch ohm_reinforcement_learning rl.launch.py
```

In terminal 2:

```bash
ros2 run ohm_reinforcement_learning drive_node.py
```

Let it drive two minutes. A contact now and then is possible: the test of task 2 showed how often your table touches a wall. Then stop both and start terminal 1 in the hall of lab 5, which the robot has never seen:

```bash
ros2 launch ohm_reinforcement_learning rl.launch.py world:=rooms
```

> **👁 What you should see**
>
> <img src="images/run_course.png" alt="run_course">
>
> The course, 60 s from the start. Red: the path, black: the end. This table drives the lower corridor back and forth; after 44 s it touches the lower pillar and then turns on the spot next to it. The monitor in terminal 1 (the numbers change from run to run):
>
> ```text
> terminal 1:
> [monitor]: t  10.0 s | driven  3.80 m | nearest 0.46 m | contacts 0 | ahead 96 arc 0 turn 4 %
> [monitor]: t  20.0 s | driven  6.18 m | nearest 0.28 m | contacts 0 | ahead 67 arc 15 turn 18 %
> [monitor]: t  30.0 s | driven  9.93 m | nearest 0.21 m | contacts 0 | ahead 75 arc 10 turn 15 %
> [monitor]: t  40.0 s | driven 13.30 m | nearest 0.18 m | contacts 0 | ahead 78 arc 8 turn 14 %
> [monitor]: t  50.0 s | driven 14.66 m | nearest 0.17 m | contacts 1 | ahead 68 arc 7 turn 25 %
> [monitor]: t  60.0 s | driven 14.69 m | nearest 0.17 m | contacts 1 | ahead 57 arc 6 turn 37 %
> ```

> **👁 What you should see**
>
> <img src="images/run_rooms.png" alt="run_rooms">
>
> The hall `rooms` of lab 5, 60 s from the start in the upper left room. The monitor in terminal 1 (the numbers change from run to run):
>
> ```text
> terminal 1:
> [monitor]: t  10.0 s | driven  3.23 m | nearest 0.20 m | contacts 0 | ahead 82 arc 0 turn 18 %
> [monitor]: t  20.0 s | driven  7.23 m | nearest 0.20 m | contacts 0 | ahead 91 arc 0 turn 9 %
> [monitor]: t  30.0 s | driven 10.61 m | nearest 0.20 m | contacts 0 | ahead 88 arc 0 turn 12 %
> [monitor]: t  40.0 s | driven 14.35 m | nearest 0.20 m | contacts 0 | ahead 90 arc 0 turn 10 %
> [monitor]: t  50.0 s | driven 17.92 m | nearest 0.20 m | contacts 0 | ahead 88 arc 2 turn 10 %
> [monitor]: t  60.0 s | driven 21.59 m | nearest 0.20 m | contacts 0 | ahead 88 arc 3 turn 9 %
> ```

**Table 4:** The table drives, two minutes each. Fill in from the monitor.

| hall | driven in m | nearest echo | contacts | ahead / arc / turn in % |
|---|---|---|---|---|
| course |   |   |   |   |
| rooms |   |   |   |   |

- The training had 36 beams and one scan per action. The simulator now sends 360 beams, 20 times a second, with noise. Why does the table still work?
- Why does a table learned in the course drive in a hall it has never seen? What would have to be in the state for that to fail?
- Compare with the reactive navigation of lab 5. What does each of the two know about the hall, and who wrote the rule that keeps the robot off the walls?
- In the figure the robot gets stuck turning next to a pillar. Which state does it see there, and why does turning not change it?
- The robot drives, but it goes nowhere in particular. What would the state and the reward need so that it drives to a goal? Task 4 does it.

> **✅ Checkpoint**
>
> The table drives the robot with ROS as it did in the training. A state built from what the robot sees, not from where it is, carries over to another hall.
