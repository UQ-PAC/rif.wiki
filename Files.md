# bin/
## lifter/
Managing the intake of a binary file.
### lifter_ir.ml
The IR and basic utilities.

- `var` is the type for "things that this instruction touches".
- `instruction` is a list of read/written/loaded/stored `var`s, plus ASLp semantics, index information, and a LLVM-generated human-readable disassembly
- `block` is a list of instructions with control-flow edges between them
### lifter_elf.ml
GTIRB input. Reads through GTIRB files to find all basic blocks from the desired function.

Notably, the function-discovery is very overapproximate. A good improvement here would be to investigate how GDB, objdump, or other GNU tools perform their
identification of what constitutes one function.
### lifter_disassembly.ml
Takes GTIRB code blocks and feeds them to ASLp. Outputs types from lifter_ir.

A good improvement here would be to lift to a subset of bincaml IR and carry that around rather than carrying ASLp.
### lifter.ml
```ml
parse (filename : string) (component : string) : IR
```
Takes a filename, opens it, locates the function named "component", finds all of its instructions, lifts them via ASLp, and generates summaries of which `var`s are read/written/loaded/stored.
## spec/
### spec_lang.ml
### spec_parse.ml
### spec_analysis.ml
### spec.ml
## solver/
### solver_state.ml
### solver_utils.ml
### solver_instruction.ml
### solver_spec.ml
### solver.ml
## datalog.ml / reorderRules.dl
## main.ml
# lib/
## gtirb/
## ocaml_cvc5/
## llvm_disass/
## option.ml
