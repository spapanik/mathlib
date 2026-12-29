# mathlib: a pure python maths library

[![build][build_badge]][build_url]
[![lint][lint_badge]][lint_url]
[![tests][tests_badge]][tests_url]
[![license][licence_badge]][licence_url]
[![codecov][codecov_badge]][codecov_url]
[![readthedocs][readthedocs_badge]][readthedocs_url]
[![pypi][pypi_badge]][pypi_url]
[![downloads][pepy_badge]][pepy_url]
[![build automation: yam][yam_badge]][yam_url]
[![Lint: ruff][ruff_badge]][ruff_url]

`mathlib` is a maths library written in pure python, so that it can be
used when there is no other option.

## Installation

Use Python 3.11 or newer. In your virtual environment, run

```console
$ python -m pip install mathlib
```

## Usage

Count the ways to choose three items from ten with `binomial`.
To read the first eight terms of the Fibonacci sequence, use
`islice` to limit the infinite iterator returned by `fibonacci_numbers`.

```python
from itertools import islice

from mathlib.numbers import binomial, fibonacci_numbers

print(binomial(10, 3))  # 120
print(list(islice(fibonacci_numbers(), 8)))  # [0, 1, 1, 2, 3, 5, 8, 13]
```

## Links

- [Documentation]
- [Changelog]

[build_badge]: https://github.com/spapanik/mathlib/actions/workflows/build.yml/badge.svg
[build_url]: https://github.com/spapanik/mathlib/actions/workflows/build.yml
[lint_badge]: https://github.com/spapanik/mathlib/actions/workflows/lint.yml/badge.svg
[lint_url]: https://github.com/spapanik/mathlib/actions/workflows/lint.yml
[tests_badge]: https://github.com/spapanik/mathlib/actions/workflows/tests.yml/badge.svg
[tests_url]: https://github.com/spapanik/mathlib/actions/workflows/tests.yml
[licence_badge]: https://img.shields.io/pypi/l/mathlib
[licence_url]: https://mathlib.readthedocs.io/en/stable/LICENSE/
[codecov_badge]: https://codecov.io/github/spapanik/mathlib/graph/badge.svg?token=Q20F84BW72
[codecov_url]: https://codecov.io/github/spapanik/mathlib
[readthedocs_badge]: https://app.readthedocs.org/projects/mathlib/badge/?version=latest
[readthedocs_url]: https://mathlib.readthedocs.io/en/latest/
[pypi_badge]: https://img.shields.io/pypi/v/mathlib
[pypi_url]: https://pypi.org/project/mathlib
[pepy_badge]: https://pepy.tech/badge/mathlib
[pepy_url]: https://pepy.tech/project/mathlib
[yam_badge]: https://img.shields.io/badge/build%20automation-yamk-success
[yam_url]: https://github.com/spapanik/yamk
[ruff_badge]: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v1.json
[ruff_url]: https://github.com/charliermarsh/ruff
[Documentation]: https://mathlib.readthedocs.io/en/stable/
[Changelog]: https://mathlib.readthedocs.io/en/stable/CHANGELOG/
