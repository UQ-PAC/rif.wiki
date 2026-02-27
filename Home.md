# rif
A tool to uncover and resolve the effects of weak memory on an aarch64 binary executable.

## Map
- `bin/lifter/`: files that manage the intake of a binary file
    - `lifter_ir.ml`: the IR & basic utilities.
        - `var` is a CPU register / program counter / stack pointer
        - `instruction` is a list of read, written, loaded, and stored `var`s, ASLp semantics, and other info
        - `block` is a list of instructions with control-flow edges
    - `lifter_elf.ml`: GTIRB input.
        Spelunking through the GTIRB files to find all the basic blocks from the desired function.
    - `lifter_disassembly.ml`: ASLp input.
        Taking GTIRB code blocks and turning them into `lifter_ir` types from above.
    - `lifter.ml`: Top-level.
        Exposes `parse (filename: string) : IR`. Exposes a few other useful things.

- `bin/spec/`: files that manage the formal specification.
    - `spec_lang.ml`: the IR for the spec

        Constraints over pre- and post- states; (secret(x) ==> secret(x'))

        Functions from pre- to post- states; (x -> x' + 1)
    - `spec_parse.ml`: Angstrom parser for the spec language
    - `spec_analysis.ml`: Basic analysis for the spec. Not much happens here.
    - `spec.ml`: Top-level.
        Exposes `input : (string * string -> spec * spec)`

- `bin/solver/`: files that interact with cvc5.
    - `solver_state.ml`: custom state type
        - `state` is a map of aliasing, a map of terms, and some constraints.
        - `state_function` is `state -> string -> term option`
        - `state_constraint` is `state -> state -> term list`
        - Defines `apply` that takes a state and a state function and makes a new state
        - Defines `assert_over` that takes a state, a state function, and constraints; applies the state function and asserts that the constraints hold.
        - Also a bunch of other stuff.
    - `solver_utils.ml`: utilities
        Pretty printing, setting up solver environments & TermManagers
    - `solver_instruction.ml`: Turns ASLp semantics into a `state_function`
    - `solver_spec.ml`: Turns spec IR into either a `state_function` or `state_constraint`
    - `solver.ml`: Top-level.
        Exposes `solve_all (... instruction * instruction list -> failure list)`. Filters possibly-reordered pairs down to specific conditions where reordering will fail.

- `bin/reorderRules.dl` and `bin/datalog.ml`: files that interact with Datalog.

    `reorderRules.dl` define the memory model (when can instructions reorder) and `datalog.ml` has code to read and process those rules.

    Exposes `compute_reorderable_pairs : (basic blocks -> list of pair IDs)`.

- `bin/main.ml`: read command-line flags and call into everything else.

- `lib/`: external-ish stuff
    - `lib/gtirb/`: submodule for GTIRB protobuf definitions.
    - `lib/ocaml_cvc5/`: submodule for bindings to CVC5's C++ API https://github.com/formalsec/ocaml-cvc5
    - `lib/llvm_disass/`: folder with some code taken from gtirb-semantics PR#6, hooks to LLVM to provide human-readable disassembly
    - `option.ml`: a helper for Option types that's just `get` with a better (non-generic) error message.
