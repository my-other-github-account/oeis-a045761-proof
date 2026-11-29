# A045761: the radius is the Somos threshold

Lean proof for both strict sides of Jean-François Alcover's conjecture connecting [A045761](https://oeis.org/A045761) and [A268107](https://oeis.org/A268107). No assertion about the critical orbit or coefficient asymptotics. Sequence: James Boudinot. Threshold: Michael Somos; description: Steven Finch. Numerical work: Vaclav Kotesovec and Jon E. Schoenfield. Exact [Lean statement by @jsnider3](https://github.com/lefttosolve2/open-math-agents/blob/d00f7855a1e0f87ae6bd76614611c040b8462df0/statements/oeis-a045761.lean). Proof implementation: Hermes, gpt-6.2-astra; route developed in the fast-solve collaboration. No worldwide priority claim.

Put E_j=P_(2j), D_j=P_(2j+1). Then E_(j+1)=E_j+D_j and D_(j+1)=E_(j+1)D_j. Divisibility of D_j by X^(j+1) makes each coefficient stabilize. At nonnegative x the evaluated E_j are bounded exactly when the limit series converges: each polynomial is dominated by the series, and every finite prefix is dominated by a stabilized polynomial. These evaluations are precisely Finch's orbit. At positive x a bounded orbit never exceeds one: after crossing one its strictly positive increments could no longer decrease, contradicting their convergence to zero. If k lies strictly below the radius, pick a convergent y>k. From the recurrences, E_j(y)-E_j(k)≥y-k for j≥1, so the increasing k-orbit converges below one. Above the radius it is increasing and unbounded.

## Replay
With Lean 4.33.1 and Mathlib `0df444a360eaa60ab8c11dca51a86af692955474` available on LEAN_PATH, from this directory:

```sh
mkdir -p OMAStatements
curl -fsSL https://raw.githubusercontent.com/lefttosolve2/open-math-agents/d00f7855a1e0f87ae6bd76614611c040b8462df0/statements/oeis-a045761.lean -o OMAStatements/S_oeis_a045761.lean
export LEAN_PATH="$PWD:$LEAN_PATH"
lean -o OMAStatements/S_oeis_a045761.olean OMAStatements/S_oeis_a045761.lean
lean -o Solution.olean Solution.lean
lean Verify.lean
```

The statement has the upstream placeholder. `OMA.solution` does not use it: focused kernel check reports only `propext`, `Classical.choice`, `Quot.sound`. This is not a hosted verdict. SHA256 of Solution.lean: `78965f41f0dc490e550d50ee8f2c6880d836240c8d5d2842c3becf33eff92ff4`.
