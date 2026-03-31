The solver is the "most interesting" component of `rif`.

The solver has a custom internal `state` type. This is a record:

```ocaml
module S = Map.Make (String)

type state = {
  aliasing : string S.t;
  terms : Term.term S.t;
  predicates : Term.term S.t S.t;
}
```

In which `aliasing` is a map from spec variable names to term names, `terms` is a map from term names to the actual CVC5 terms, and `predicates` is a map from term name to predicate name to boolean value.

The solver then takes in spec / instructions and has a few functions that partially evaluate down to be functions of `state -> state`.
The idea is:
- `Lifter.IR.instruction` (containing ASLp semantics)
- Into `SolverInst.translate` (and add a TermManager) gives you a `SolverState.state_function`
- Into `SolverState.apply_inst` (and add a TermManager, Solver, etc), partially evaluates to some `state -> state` function
- Chain a bunch of these together to get your state transitions.

Chaining them together lets you express stuff like
```ocaml
(* Feed the IR instruction into a translator and then partially apply it *)
let instruction_one = i1 |> SolverInst.translate tm |> SolverState.apply_inst tm solver sort in

(* imagine everything else is defined here *)
...

(* Chain together a bunch of `state -> state` functions in order to get your final state. *)
let final_state = initial_state |> rely |> instruction_one |> rely |> instruction_two |> rely
```
which is very nice and convenient.

# Other state applications
The state has different behaviour for specification and instructions. E.g. Getting `None` in an instruction is a failure, because the instruction is trying to find a term that the state doesn't have (which should be impossible). This made sense at the time but should be made more explicit.

However, getting `None` in a specification indicates that the solver should create a new arbitrary variable. This allows expressing stuff like "If the lock is locked, nothing happens, otherwise, X goes to some arbitrary unknown value".

There's also a specific extra state behaviour which is the ability to express predicates over two states. This allows stuff like
```ocaml
let guarantee_over = SolverState.assert_over tm solver sort guarantee in

let final_state = initial_state |> rely |> guarantee_over instruction_one |> rely |> ...
```
in which the state transitions over instruction one, but with the additional constraints of the guarantee.

# Predicates
Note also that the state predicates are actually "evaluated" in ocaml code, not passed down to the solver.
This limits the behaviour that we can account for (it gives up as soon as you get anything that isn't a straight assignment)
but it is necessary to get around a behaviour in CVC5.

Effectively, if we tell CVC5 "There exists x and f such that f(x) is true", it treats this primarily as a constraint on `x`, not a constraint on `f`. So it thinks X is the special value for which F is true, not that f is the function that is true for `x`. Which means "f(x) is true for all x" doesn't actually make a function that's always true, it just constrains X in a totally meaningless way.

Essentially, if "f(x)" is true for all x, then "f(x) is *not* true for all *y*", because the assumption isn't that "f" is always true.

This is a fairly annoying limitation of cvc5. We get around this by implementing the predicates as a full lookup from term name to predicate name to boolean.
So, whenever we execute code where e.g. `str r0, [r1]` (storing the value r0 into memory at r1), the code also does a corresponding replacement where every predicate for `R0` overwrites every predicate for `MR1`. This way we don't actually inject any "secret(x) is true" assumptions into the model, because they don't work as you'd expect.

# Constraints vs Asserts
The only really-core problem with the solver as it currently stands is that there's no ability to express "things that must be true always" without this modifying the actual problem.
Because it's trying to create a state that meets the constraints, if you add the guarantees as constraints, CVC5 will succeed if it can create a state that suits the guarantees. This is different to requiring that *all* state suit the guarantees.
CVC5 has assertions but they don't work in SyGuS mode.

It is probably possible to express the problem in just the right way that this doesn't matter. Something along the lines of how
we need to show that for all out-of-order execution there exists a corresponding in-order execution.
This may actually already be expressed correctly but I haven't thought too hard about it.
