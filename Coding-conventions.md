
# Style

[PEP 8](https://www.python.org/dev/peps/pep-0008/) rules

We aspire to the [Zen of Python](https://www.python.org/dev/peps/pep-0020)

# docstrings

see [detailed doc string conventions here](https://github.com/petercorke/robotics-toolbox-python/wiki/Documentation-convention)

# Package imports

At the top of each file we import packages in the following order

- Standard Python packages
- NumPy: `import numpy as np`
- SciPy: `import script as sp`
- Matplotlib
  - `import matplotlib as mpl`
  - `import matplotlib.pyplot as ppt`
  - `import mpl_toolkits.mplot3d` as mpl3d`
- Spatial Math Toolbox
  - `import spatialmath as sm`
  - `from spatialmath import base`
- Robotics Toolbox
  - for toolbox code, to avoid circular imports always just import the required class, eg. `from roboticstoolbox.module import class`
  - for application code, `import roboticstoolbox as rtb`
- all other imports


# Unit testing

We use [pytest](https://docs.pytest.org/en/stable)

# Code quality

We use [codecov](https://codecov.io) to analyse and display unit test coverage, we aim for over 90% coverage.

We use [LGTM](https://lgtm.com) to analyse and display code quality, we aim for an A rating.

# Coding patterns

We strive to be Pythonic rather than MATLABish.

- we prefer ``for x in X`` rather than ``for i in range()`` and indexing.  If ``X`` is a NumPy array then ``x`` iterates over matrix rows.  If we do need an index as well as the object, then use `enumerate()`.
- we test arguments for appropriateness and raise a `ValueError` or `TypeError`
- for argument checking we use `spatialmath.base.argcheck`
  - we test for a scalar argument using `isscalar`
  - we test for a vector argument using `isvector` which accepts a Python list, tuple or NumPy array