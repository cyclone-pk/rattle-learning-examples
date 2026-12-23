# Rattle cheat sheet

Unofficial. Rattle is experimental, and we have not compiled these lines. When something does not match, believe the official repository.

## Files

| File | Holds |
|---|---|
| `BUILD.bazel` | The build rule |
| `src/main.rt`, `src/lib.rt` | Code and contracts |
| `specs/Lib.antt` | Definitions that contracts use |
| `proofs/Invariants.antt` | Loop invariants and measures |
| `proofs/Lib.antt` | Proofs and the default tactic |

## Commands

| Do this | Command |
|---|---|
| Build and prove | `bazel build //PACKAGE:NAME` |
| Recheck what changed | `bazel run //PACKAGE:NAME.dev` |
| Only some functions | `bazel run //PACKAGE:NAME.dev -- --only PREFIX` |
| Run tests | `bazel test //PACKAGE:NAME_test`, if a `rattle_test` has that name |

## Two dialects

| | Plain Rattle | Rust dialect |
|---|---|---|
| How | the default in `.rt` | `#![dialect(Rust)]`, or a `.rs` file |
| `a + b` too large | must be proved impossible | panics |
| Index out of range | must be proved impossible | panics |
| Dropping your own type | needs `#[derive(Drop)]` | automatic |

## Contracts

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

| Write | Meaning |
|---|---|
| `requires { .. }` | The caller has to prove it |
| `ensures { .. }` | Holds when the function returns |
| `total_if { .. }` | It ends if this holds |
| `panics_only_if { .. }` | It panics only in this case |
| `canceled { .. }` | For an `async fn` that is dropped early |
| `always io { .. }` | Holds after each system call |
| `#[never_panics]` | No panic |
| `#[total]` | No panic, and it ends |
| `#[unconfined]` | May do any input and output, such as `println!` |
| `x.now` | What a `&` points to |
| `x.old`, `x.new` | What a `&mut` points to, before and after |

## AnTT signs

| Sign | Meaning |
|---|---|
| `≡`, `≢` | equal, not equal |
| `×`, `⊎`, `¬` | and, or, not |
| `(i : ℕ) → P i` | for every `i` |
| `(i : ℕ) × P i` | there is an `i` |
| `ℕ`, `ℤ` | natural numbers, whole numbers |
| `[]`, `x ∷ xs`, `++` | empty list, first item and rest, append |
| `λ x. e` | a function |
| `f x y` | a call, with no parentheses or commas |
| `?` | a hole, which prints its goal |

Put spaces around every sign. `a+b` is one name.

## Tactics

| Tactic | For |
|---|---|
| `omega` | linear facts about whole numbers |
| `grind (a, b)` | a mix, with these lemmas |
| `grind_qf` | the same, quicker, only with facts at hand |
| `simp e` | rewrite with equations until nothing changes |
| `rw p rest` | rewrite once with `p` |
| `refl` | both sides compute to the same |

## Names of goals

| Name | About |
|---|---|
| `f-returns` | the `ensures` of `f` |
| `overflow_add-x` | an addition that fits |
| `g-requires` | what a call of `g` needs |
| `loop-i-init` | the invariant before the first turn |
| `loop-i-preserved` | each turn keeps the invariant |

## Does not exist

`static mut`, `union`, `repr(packed)`, `asm!`, `core::arch`, procedural macros, build scripts, a package manager, and any target besides x86-64 Linux.
