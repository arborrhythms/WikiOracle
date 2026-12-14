# Logic

## Feelings and facts

A greeting, poem or preference can matter to a reply without asserting a proposition. WikiOracle associates this with *neither* in the Buddhist tetralemma. Feelings have no XML Degree of Truth (DoT). An unknown **fact** has DoT zero and can affect deductions.

Runtime enforcement is narrower. The evaluator accepts inline feelings, the operand validator passes entries through and training agreement compares raw values by ID. The merge skips standalone feelings. See [Freedom](Freedom.md) for the knowledge and news distinction.

## Strong Kleene evaluation

WikiOracle extends ternary true, unknown and false (+1, 0, −1) to signed degrees in [−1, +1]. Magnitude measures commitment. The first three operators agree with Strong Kleene on ternary inputs.

| Operator | Rule | Example |
|---|---|---|
| `and` | Minimum of two or more values | `and(0, 0.8) = 0` |
| `or` | Maximum of two or more values | `or(0, -0.8) = 0` |
| `not` | Reverse polarity | `not(0.9) = -0.9` |
| `non` | Measure openness | `non(0.9) = -0.8` |

For example, two premises at +1 (“All humans are mortal” and “Socrates is human”) give their conjunction +1. The rule linking the premises to the conclusion must still be supplied. A general claim “Most birds fly” at +0.8 and “Penguins fly” at −0.9 can coexist. The latter gives `not(penguins_fly) = +0.9`. No automatic specificity rule follows from min and max.

Material implication can be written `or(not(A), B)`. The [state examples](State.md) show reference operands. In `bin/truth.py`, `compute_derived_truth()` starts from stored values and updates operator entries in order. Missing references leave the previous value in place. Iteration stops when no change exceeds 1e-9 or after 100 passes. Cycles need not converge.

## Non: non-affirming negation

For a belief of +0.9, `not` yields −0.9. It reverses direction and preserves strength. `non` discards direction and measures openness. Both +0.9 and −0.9 yield −0.8.

| Input a | \|a\| | non(a) = 1 − 2\|a\| | Reading |
| ------- | ----- | ------------------- | -------------------------------------------- |
| ±1.0 | 1.0 | −1.0 | Full certainty → fully closed |
| ±0.9 | 0.9 | −0.8 | Strong certainty → strongly closed |
| ±0.7 | 0.7 | −0.4 | More closed than open |
| ±0.5 | 0.5 | 0.0 | Moderate certainty → neither open nor closed |
| ±0.3 | 0.3 | 0.4 | More open than closed |
| ±0.1 | 0.1 | 0.8 | Weak certainty → strongly open |
| 0.0 | 0.0 | 1.0 | Ignorance → fully open |

Complement the strength `abs(a)` on [0, 1], then rescale by `2x − 1`. This gives `1 − 2 × abs(a)`, symmetric in belief and disbelief, with zero crossings at ±0.5.

## Philosophical motivation

The design borrows a distinction from Buddhist discussions of negation. An affirming negation (*paryudāsa*) can suggest another color when one denies that a pot is blue. A non-affirming negation (*prasajya*) removes an attribution without supplying a replacement. Denying inherent existence need not posit emptiness as another inherent property.

WikiOracle translates this distinction into polarity and commitment. Measuring openness still asserts a quantity. It leaves open the Madhyamaka question of whether negation can avoid positing anything at all.

For the network, `non` can express openness about an attributed claim. It cannot tell whether the speaker saw the event. A certain eyewitness and a certain relay both give `non(+1) = −1`. [The two truths in a network](Spirit.md#the-two-truths-in-a-network) explains why the source of a judgment matters independently of its strength.

## Expressive necessity

Without constants, every expression built from `and`, `or` and `not` returns zero on all-zero input. Each primitive preserves zero and composition preserves that property. Since `non(0) = 1`, no such expression defines `non`.

### Detection functions

On discrete inputs T, U and F, these formulas test for each value.

| Detector | Formula | T | U | F |
|---|---|---|---|---|
| J_T | `and(x, not(non(x)))` | T | F | F |
| J_U | `non(x)` | F | T | F |
| J_F | `and(not(x), not(non(x)))` | F | F | T |

Select one of three definite results A, B and C with `or(and(J_T(x), A), and(J_U(x), B), and(J_F(x), C))`.

### The completeness result

For one or more inputs, these operators express every function from ternary tuples to **definite** outputs. For each tuple mapped to T, conjoin its coordinate detectors. Disjoin those terms. A single term needs no disjunction, and the empty case uses `and(J_T(x), J_F(x))`, always F.

This result concerns discrete inputs only. All four operators preserve definiteness on definite inputs, so they cannot generate U from those inputs alone.

## See also

* [Philosophy](../basicmodel/doc/Philosophy.md) -- pramana theory, tetralemma, and the Buddhist motivation for non-affirming negation.
