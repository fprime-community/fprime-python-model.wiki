Compare current supported version of FPP with version we are updating to (GitHub diff view helps). Check for any of the following changes and update the Python implementation accordingly:

## FPP Version
Update the minimum FPP version located at [`fprime_python_model/model.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/model.py). The version string must match the PEP 440 standard. For example, `3.1.0a10` is acceptable, while `v3.1.0a10-46-g5b2da7ca1` is not.

## New Lexical Elements
If any new keywords were added to FPP, update the list of keywords in [`fprime_python_model/fpp_ast/fpp_reserved_words.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/fpp_ast/fpp_reserved_words.py).

## Updated/New Syntax
Check for new AST and changes to existing AST data structures and update [`fprime_python_model/fpp_ast/fpp_ast.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/fpp_ast/fpp_ast.py).
If the AST visitor was updated, update the AST visitor at [`fprime_python_model/utils/fpp_ast_visitor.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/utils/fpp_ast_visitor.py).

If any of the syntax-specific code generators were updated, update the python implementation to match:
- AST writer at [`fprime_python_model/utils/fpp_ast_writer.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/utils/fpp_ast_writer.py)
- FPP writer at [`fprime_python_model/utils/fpp_writer.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/utils/fpp_writer.py)

Update the AST translator located at [`fprime_python_model/translators/ast_translator.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/translators/ast_translator.py).

Update the AST visitor for constructing the AST to ID map to include the new AST [`fprime_python_model/translators/construct_ast_id_map.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/translators/construct_ast_id_map.py)

## Updated/New Semantics
Check for new semantics or changes to existing semantic data structures. Note: We can ignore changes to analyzers/semantic checks since we do not handle these in the Python utility.

Update the analysis translator located at [`fprime_python_model/translators/analysis_translator.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/translators/analysis_translator.py).

## Updated JSON Encoding
If the `fpp-to-json` JSON format has been updated (under codegen/JsonEncoder), update the JSON to Python translators:
- AST translator [`fprime_python_model/translators/ast_translator.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/translators/ast_translator.py)
- Location map translator [`fprime_python_model/translators/loc_map_translator.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/translators/loc_map_translator.py)
- Analysis translator [`fprime_python_model/translators/analysis_translator.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/translators/analysis_translator.py)

## Type Annotation and Formatting
Run mypy on the `fprime_python_model` directory (i.e., `mypy --check-untyped-defs fprime_python_model`) and ensure that all type annotation warnings are addressed.

Run the `black` code formatter in the root directory (i.e., `black .`).

## Tests
Test reference files are generated based on FPP fpp-to-json's tests. Before running the reference file generator script, clone the FPP repo and checkout the version of FPP we are updating to. Compile FPP and make sure all tools are located at `compiler/bin`.

To regenerate test reference files, run the following:
`python3 tests/generate_ref_files.py <path to FPP repo>`

If `fpp-to-json` test reference JSON files were updated, copy the reference AST, location map, and analysis JSON to the appropriate test case at [`tests`](https://github.com/fprime-community/fprime-python-model/tree/main/tests). 

If `fpp-to-json` source FPP files were updated, update the FPP file for the test (for example, if `types.fpp` was updated, update the FPP reference file in [`/tests/types/types.fpp`](https://github.com/fprime-community/fprime-python-model/blob/main/tests/types/types.fpp).

If new tests were added to `fpp-to-json`, do the following:
- Create a new directory under [`tests`](https://github.com/fprime-community/fprime-python-model/tree/main/tests) and name it after the test source FPP (for example, if the test case is called `types.fpp`, create a directory `types`).
- Copy the reference AST, location map, and analysis JSON to three separate files and ensure they are named accordingly:
  - AST JSON: suffix with `_ast.json` (for example, `types_ast.json`)
  - Location map JSON: suffix with `_locations.json` (for example, `types_locations.json`)
  - Analysis JSON: suffix with `_analysis.json` (for example, `types_analysis.json`)
- Run `fpp-format` on the `fpp-to-json` source FPP model and copy it to an FPP file in the test directory (name of file should match test name, for example, `types.fpp`.

Ensure that all test JSON files have the correct FPP version in the `fppVersion` field.

Once tests have been updated, in the root directory run `pytest` and ensure all tests pass.