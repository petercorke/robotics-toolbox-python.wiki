Each method is documented by its doctoring in [reStructuredText format for processing by Sphinx](https://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html)

We use the **standard** not Google or NumPy conventions.


The layout of the doc strings is as follows

## Header
```
Single line heading, no fullstops
```

## Parameters
The each parameter is described.  For a class put the docstring after the `class` line, not in the __init__ method.

```
:param var: description, no fullstops, keep it short
:type var: the variable type
```
Use Unicode Greek characters for `var` to enhance readability.  You will need some keyboard option to allow for Unicode input. 

- `q` is always "Joint coordinates"
- `qd` is always "Joint velocity"
- `qdd` is always "Joint acceleration"

Type is given as:

- Python native type like float, int, str
- list should specify what of, ie. "list of X"
- NumPy arrays are written as ndarray(n), ndarray(n,m), where the shape is given in the parentheses
```
:type: ndarray(3,n)
```
- `array_like`, means list, tuple or NumPy array, ie. can be given to `spatialmath.base.getvector` or NumPy
- SE3 instance

Other points:

- Don't put the types in double back ticks
- when referring to NumPy use this particular capitalisation `NumPy`
- **do not write** any of these forms
```
:type: NumPy ndarray(3,n)
:type: numpy.ndarray(3,n)
:type: np.ndarray(3,n)
:type: NumPy array with shape=(3,n)
```

## Return values

```
:return: description, no fullstops, keep it short
:rtype var: the variable type
```

The same rules for naming types as above applies here.

For example

```
:return: An SO(3) matrix
:rtype: SO3 instance
```

Do not put variable name after `return` or `rtype`.

For multiple return values, do:

```
:return: first return var
:rtype var: the variable type
:return: second return var
:rtype var: the variable type
...
```

## Exceptions

These should be listed last

```
:raises ExceptionName: reason why
```

## Use case(s)

```
``foo.bar(args)`` is a | prints | does 
```

If multiple use cases make them bullet points.  Use "as above" to reduce repetition

```
- ``foo.bar(arg1, arg2)`` is a | prints | does 
- ``foo.bar()`` as above but...
```

When you refer to variables from the argument list put them in double back ticks, ie. ` ``arg1`` `.  If they have a dimension put this
in parentheses, for example

```
If ``T`` contains ``m`` > 1 values, ie. a trajectory, then returns the
joint coordinates corresponding to each of the pose values in ``T``.
``q`` (m,n) where ``n`` is the number of robot joints. 
```

For the Robotics Toolbox, the variable ` ``n`` ` is assumed to be the number of joints.

Some MATLAB Toolbox documentation conventions are being deprecated:

- the use of (mxn) to indicate dimensions, use (m,n) instead
- the use case syntax of ``T = foo(args)``, we no longer include 

## Further explanation

More details, maybe equations.  Note that maths set using `.. math::` is always centred (which is super annoying).

## Examples

Code examples are good, use them if you can, they make the code more _real_.
Example are best done with the [sphinx-autorun extension](https://pypi.org/project/sphinx-autorun)

```
Example:

.. runblock:: pycon

        >>> line 1
        >>> line 2
```

which will run the code and insert the output into the documentation.  The code is run in a fresh Python instance, so you need to specify all dependencies, ie.

```
.. runblock:: pycon

    >>> import roboticstoolbox as rtb
    >>> robot = rtb.models.DH.Puma560()
    >>> robot.fkine(puma.qz)
```

You can also specify line numbers

```
.. runblock:: pycon
    :linenos:

    >>> line 1
    >>> line 2
```

The advantage over cutting and pasting Python console output are:

- this is way quicker
- output is always uptodate and reflects changes in formatting

## Including mathematical notation

This is to be encouraged

- follow the symbol and typographic conventions of Robotics, Vision and Control.
- for inline equation use :math:``LaTeX math expression, no $ required``
- **ensure that the docstring is a raw string**, ie. start it off with `r"""` 
- for a display equation use the directive `.. math::`, unfortunately these are always centred


## Other headings

```
**Trajectory case:**
```

creates a heading

## Notes and warnings

A single note is

```
.. note:: Note that...
```

**Do note use :notes:**

Multiple notes are 

```
.. note::
    - note 1
    - note 2
```

A warning uses `.. warning::` instead of `.. note::` and should be used for things that are likely to trip up a user, or a notable difference
from the MATLAB version.

## References

```
:reference:
```
## See also

For example:

```
:seealso: :func:`~rpy2r`, :func:`~eul2tr`, :func:`~tr2eul`
```

- This works for functions or methods.  
- If in the same module they will be found, otherwise give the fully qualified name.
- The `~` means that the documentation will have the base name, not the fully qualified name (more succinct)

## SymPy compatibility

If the function or method can handle symbolic variables, add

```
:SymPy: supported
```