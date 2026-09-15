RTB has been the implementation substrate for a line of published research on reactive, optimisation-based manipulator control out of QUT — real-time controllers that recompute a motion command every control cycle from the robot's current state, rather than planning a trajectory in advance. Each paper below has a runnable code example in the toolbox's [`examples/`](https://github.com/petercorke/robotics-toolbox-python/tree/main/examples) folder.

## NEO: A Novel Expeditious Optimisation Algorithm for Reactive Motion Control of Manipulators

J. Haviland and P. Corke, *IEEE Robotics and Automation Letters*, doi: [10.1109/LRA.2021.3056060](https://ieeexplore.ieee.org/document/9343718)

A quadratic-programming formulation that, in a single optimisation per control cycle, jointly handles reaching a target pose, avoiding joint limits, avoiding self/environment collisions, and maximising manipulability — all as one QP rather than a stack of separate heuristics. This is the algorithm behind RTB's `link_collision_damper()`/`joint_velocity_damper()` QP-constraint helpers.

[[Arxiv Paper](https://arxiv.org/abs/2010.08686)] [[IEEE Xplore](https://ieeexplore.ieee.org/document/9343718)] [[Project Website](https://jhavl.github.io/neo/)] [[Video](https://youtu.be/jSLPJBr8QTY)] [[Code Example](https://github.com/petercorke/robotics-toolbox-python/blob/main/examples/neo.py)]

<p>
  <a href="https://youtu.be/jSLPJBr8QTY">
    <img src="https://raw.githubusercontent.com/petercorke/robotics-toolbox-python/main/docs/figs/neo_youtube.png" width="560">
  </a>
</p>

## A Holistic Approach to Reactive Mobile Manipulation

J. Haviland, N. Sünderhauf and P. Corke, *IEEE Robotics and Automation Letters*, doi: [10.1109/LRA.2022.3146554](https://ieeexplore.ieee.org/abstract/document/9695298)

Extends the NEO-style QP approach from a fixed-base arm to a mobile manipulator (arm + non-holonomic mobile base), controlling both simultaneously as one reactive system rather than treating base navigation and arm motion as separate stages.

[[Arxiv Paper](https://arxiv.org/abs/2109.04749)] [[IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/9695298)] [[Project Website](https://jhavl.github.io/holistic/)] [[Video](https://youtu.be/-DXBQPeLIV4)] [[Code Example](https://github.com/petercorke/robotics-toolbox-python/blob/main/examples/holistic_mm_non_holonomic.py)]

## Visibility Maximization Controller for Robotic Manipulation

K. He, R. Newbury, T. Tran, J. Haviland, B. Burgess-Limerick, D. Kulić, P. Corke, A. Cosgun, *IEEE Robotics and Automation Letters*, doi: [10.1109/LRA.2022.3188430](https://ieeexplore.ieee.org/abstract/document/9815144)

Adds a visibility objective to the reactive QP controller: keeps a target object inside the field of view of a wrist- or arm-mounted camera while the arm moves, rather than letting the arm's own motion occlude what it's meant to be looking at.

[[Arxiv Paper](https://arxiv.org/abs/2202.12557)] [[IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/9815144)] [[Project Website](https://rhys-newbury.github.io/projects/vmc/)] [[Video](https://youtu.be/vobLvg4E3kM)] [[Code Example](https://github.com/petercorke/robotics-toolbox-python/blob/main/examples/fetch_vision.py)]

## A Purely-Reactive Manipulability-Maximising Motion Controller

J. Haviland and P. Corke

An earlier, simpler reactive controller that maximises manipulability (avoiding singular/low-dexterity configurations) as its secondary objective while reaching a target pose — a precursor to the full QP formulation used in NEO and the papers above.

[[Paper](https://arxiv.org/abs/2002.11901)] [[Project Website](https://jhavl.github.io/mmc/)] [[Video](https://youtu.be/Vu_rcPlaADI)] [[Code Example](https://github.com/petercorke/robotics-toolbox-python/blob/main/examples/mmc.py)]

## See also

- [Inverse kinematics](Inverse-kinematics) — the underlying differential-kinematics theory (Jacobian, Hessian) these controllers build on.
- [Kinematics](Kinematics) — RTB's own numerical IK solver classes.
