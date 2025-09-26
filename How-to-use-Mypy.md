Mypy is a static type checker for Python and checks programs for type annotations conforming to [PEP 484](https://www.python.org/dev/peps/pep-0484/). In order to get useful diagnostics from Mypy, type annotations must be added to the code. More information on Mypy can be found [here](https://mypy.readthedocs.io/en/stable/).

## Installation

Mypy requires Python 3.9 or later to run. You can install mypy using pip:
`python3 -m pip install mypy`

## Usage

To run mypy against the entire codebase, navigate to the root directory (fprime_python_model) and run:
```
mypy .
```

To run type checking for the body of functions that are not annotated, include the `--check-untyped-defs` flag;
```
mypy . --check-untyped-defs
```

To run mypy against a specific file (for instance, the translators/ast_translator.py file), run:
```
mypy translators/ast_translator.py
```
