# Working with Jupyter

The toolbox works in a notebook locally (Jupyter, JupyterLab, VS Code), on Google Colab, and in the browser with JupyterLite. The example notebooks in [docs/notebooks](https://github.com/petercorke/robotics-toolbox-python/tree/main/docs/notebooks) are listed in `index.ipynb` there and run in all three.

## Where a notebook runs

| | Install | Plotting |
|---|---|---|
| Local | `pip install roboticstoolbox-python` | PyPlot (matplotlib) or Swift |
| Google Colab | done by the notebook's first code cell | PyPlot |
| JupyterLite (browser) | done by the same cell, from the wheel bundled with the site, or PyPI | PyPlot |

Colab fetches only the single `.ipynb` it is opened from, so each notebook carries its own copy of the install cell, the one whose first line is `# RTB_BOOTSTRAP_CELL`. It is generated, never edit it by hand: see the [notebooks README](https://github.com/petercorke/robotics-toolbox-python/blob/main/docs/notebooks/README.md) for how it is made and checked, and for the hook that tidies a notebook (no outputs, stable metadata) when you commit it. The conventions for writing one are in [rvc-ecosystem notebooks.md](https://github.com/petercorke/rvc-ecosystem/blob/main/notebooks.md).

Inverse kinematics with the compiled solvers (`ik_NR`, `ik_LM`, `ik_GN`) is not available in the browser, since they are compiled; the Python solvers (`ikine_LM`, `ikine_NR`, `ikine_GN`, `ikine_QP`) are.

## Plotting in a notebook

The same call works in a script and in a notebook:

```python
robot.plot(q)                       # one pose
robot.plot(traj.q, backend="pyplot")  # animate a trajectory
```

* **PyPlot** chooses how to draw from the `%matplotlib` setting: a widget you can rotate for a single pose with `ipympl`, otherwise inline frames. `render_mode=` overrides this, and `inline_every_n=` thins the frames of an animation.
* **Swift** is shown in a frame of the current cell, or in a browser window with `notebook=False`. The browser showing the notebook must be on the machine running the kernel.
* **`block=True`** waits for the window to be closed. It matters only for a script; in a notebook leave it alone.
* **Several robots, or one robot in several poses**, in one scene: `plot` returns the scene, so pass it back as `env=`:

  ```python
  env = panda.plot(q1)
  panda.plot(q2, env=env)
  ```

* **`view="xy"`, `"xz"` or `"yz"`** starts with a flat view of that plane (PyPlot). It is not locked: the plot can still be rotated. `teach` accepts it too.

## MATLAB-like environment

To create an environment similar to what you see when installing the Robotics Toolbox for MATLAB

```python
from spatialmath import *
from spatialmath.base import *
from roboticstoolbox import *
```

This provides familiar functionality like:

```
>>> a = SE3(1, 2, 3)
>>> T = transl(1, 2, 3)
>>> R = rotx(0.3)
```

and other functions like `jtraj`, `ctraj`.
