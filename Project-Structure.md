The `fprime-python-model` repository is organized as follows:

`fprime_python_model`: Root of the project, contains all source files

## API
- `fprime_python_model/model.py`: Main interface to the project. Calls translators for converting `fpp-to-json` output to Python data structures.

## AST
- `fprime_python_model/fpp_ast`: Directory containing the Python representation of FPP AST, AST Nodes, and Locations

## Semantics
- `fprime_python_model/semantics`: Directory containing the Python representation of FPP semantics (data structures only, no semantic checking is done).

## Translators
- `fprime_python_model/translators` 
   - Translators for converting `fpp-to-json` output to the Python representation. Each `fpp-to-json` file (i.e., AST JSON, analysis JSON, and location map JSON) has a python file containing the translation for that file type.

# Utils
   - Utility for constructing the dictionary from AST ID to AST node (used in the analysis translator).
- `fprime_python_model/utils`: Directory containing exceptions, the FPP AST Visitor, an FPP AST Writer, and line utilities (used in FPP AST Writer).
