Compare current supported version of FPP with version we are updating to (GitHub diff view helps)
Identify any changes made to the following:

## New Lexical Elements
If any new keywords were added to FPP, update the list of keywords in 
Updated list of keywords in [`fprime_python_model/fpp_ast/fpp_reserved_words.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/fpp_ast/fpp_reserved_words.py).

## Updated/New Syntax
Check for new AST and changes to existing AST data structures and update [`fprime_python_model/fpp_ast/fpp_ast.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/fpp_ast/fpp_ast.py).
If the AST visitor was updated, update the AST visitor at [`fprime_python_model/utils/fpp_ast_visitor.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/utils/fpp_ast_visitor.py).

If any of the syntax-specific code generators were updated, update the python implementation to match:
- AST writer at [`fprime_python_model/utils/fpp_ast_writer.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/utils/fpp_ast_writer.py)
- FPP writer [`fprime_python_model/utils/fpp_writer.py`](https://github.com/fprime-community/fprime-python-model/blob/main/fprime_python_model/utils/fpp_writer.py)

## Updated/New Semantics
Check the analysis/Semantics directory for any changes to data structures or semantic additions. 
Note: We can ignore any changes to semantic checks since we do not handle these in the python utility.

## Updated JSON Encoding

* AST - Check for new AST and changes to existing AST data structures
* Semantics - Check the analysis/Semantics directory for any changes to data structures or semantic additions. Can ignore any changes to semantic checks since we do not handle these in the python utility.
* AST Visitor
* FPP Writer
* fpp-to-json's JSON encoding (under codegen/JsonEncoder)
