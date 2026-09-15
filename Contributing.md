Contributions are welcome, and there is lots to do.

# What a contribution is

A contribution is ideally

- submitted as a pull request, which means it can be tested by the build system before it is merged, and adheres to the [coding conventions](https://github.com/petercorke/robotics-toolbox-python/wiki/Coding-conventions)
- well documented, using Sphinx + ReStructured Text and adheres to the [documentation style guide](https://github.com/petercorke/robotics-toolbox-python/wiki/Documentation-Style-Guide)
- tested before submission, and has unit tests for the new functionality

If you want to contribute, and you're thinking about a big chunk of work, post an issue with new feature tag, and we can discuss the approach before you invest too much time.

# What needs doing

Open, unscoped feature/enhancement ideas are tracked as GitHub issues rather than listed here,
so they can be picked up, discussed and closed individually rather than going stale on a wiki
page. See issues labeled
[`enhancement`](https://github.com/petercorke/robotics-toolbox-python/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) —
in particular the clustered wishlists for
[kinematics](https://github.com/petercorke/robotics-toolbox-python/issues/673),
[dynamics](https://github.com/petercorke/robotics-toolbox-python/issues/674),
a [CoppeliaSim backend](https://github.com/petercorke/robotics-toolbox-python/issues/675),
[backend API polish](https://github.com/petercorke/robotics-toolbox-python/issues/676), and
[misc housekeeping](https://github.com/petercorke/robotics-toolbox-python/issues/677)
(Dynamixel backend already exists, see [Backends](https://github.com/petercorke/robotics-toolbox-python/wiki/Backends)).

## Mobile robotics

Mobile robotics support (`roboticstoolbox.mobile`: vehicle models, planners, EKF/particle-filter
localization, SLAM) has landed on `main`, with tests (`tests/test_mobile.py`,
`tests/test_mobile_planner.py`) and Sphinx docs. If you're looking for something to
contribute here, check open issues rather than assuming it's greenfield work.
