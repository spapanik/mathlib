# Installation

# Using uv

[uv] is an extremely fast Python package installer.
You can use it to install `mathlib` and try it out:

```console
$ uv pip install mathlib
```

# Using a PEP 621 compliant build backend

[PEP 621] is the standard way to store your dependencies in a `pyproject.toml` file.
You can add `mathlib` to your `pyproject.toml` file:

```toml
[project]
dependencies = [
    "mathlib~=0.6",
    ....
]
```

## Python Version Requirement

`mathlib` requires Python 3.11 or higher.

[uv]: https://github.com/astral-sh/uv
[PEP 621]: https://peps.python.org/pep-0621/
