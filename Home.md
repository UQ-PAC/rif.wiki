A tool to uncover and resolve the effects of weak memory on an aarch64 binary executable.

# Approach
The approach the rif tool takes is:

- Import the binary and lift it. End with a CFG of basic-blocks for the specified function.
- Insert all instructions & basic-blocks into datalog.
    - Instructions are "ordered" based on where they fall within basic-blocks, and also by basic-block topological ordering within the control flow graph.
- Datalog generates a relation for when two instructions are "reorderable"
    - Only memory operations are considered reorderable because we don't care about non-memory-operations.
- Retrieve this relation.
- For every reorderable pair
    - Decide, based on the spec, which aspects of the state are relevant.

    E.g. for secret write, the spec is "secret(shared) ==> locked(lock)". So, the relevant aspects of the state are whether something is secret, whether something is locked, whether a memory-addressing-instruction aliases "shared", and whether a memory-addressing-instruction aliases "lock".

    - Generate all realistic combinations of these aspects of the state. E.g. both instructions will not alias the same "shared" or "lock" variable.

    - Further discharge possible precondition combinations based on an in-order execution. If the instructions do not uphold the guarantee when executing in-order, the precondition is assumed to be wrong.

    - For all the valid precondition combinations, now, perform the verification that out-of-order behaviour is a subset of in-order behaviour.

# SyGuS
SyGuS + skolemisation enables a particular approach to solving SMT problems like the ones we have here.

In general, RIF problems are of the form "For all out-of-order prestates, there exists a way for the in-order execution to still get to the same post-state(s)". The exact formal phrasing is dependent on the context, language, etc. that you're working with.

Skolemisation lets us express this as "There exists a function F, such that for all out-of-order prestates, the in-order execution gets to the same post-state(s) using F".

Now, we can use SyGuS to actually request that the solver invent the function F. In most cases, doing this (with SyGuS) will be easier than attempting to see if an SMT tool will deal with a "Forall a, Exists b" problem.
