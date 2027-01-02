# F* proof checker challenges

Contribute SMT-LIB formulas whose Z3 proofs the F* proof checkers cannot yet certify,
and earn points on the [contributor scoreboard](https://z3prover.github.io/coz3/pulse-proof-checker.html#scoreboard).

## Submitting a challenge

1. Add `<your-github-login>/<name>.smt2` under this directory in a pull request.
   The directory name must match the GitHub account opening the pull request.
2. Each file is a plain SMT-LIB 2 script, as you would pass to `z3`, with at least one
   `(check-sat)` that Z3 answers `unsat`. The checkers run Z3 with proof generation
   themselves, so no proof options are needed. Incremental scripts (push/pop) are fine.
3. Keep each file under 1 MB, and make sure it solves within 10 seconds per check and
   60 seconds per file.

Every run of the [Pulse native checker regressions](https://github.com/Z3Prover/bench/actions/workflows/pulse-checker-regressions.yml)
checks every challenge with both the OCaml and Cherry checkers in interactive mode.
The dashboard records each challenge's first outcome and its current outcome.

## Scoring

- Submitting a challenge that a checker cannot yet certify (PARTIAL, REJECT, UNKNOWN): 2 points.
- When a checker change turns a challenge into ACCEPT, the submitter is credited with a solved
  challenge, and the authors of the `fstar/` commits in that checker revision window share 5 points.

## Reproducing locally

Download the checker binaries named on the dashboard's task board, then run:

```
checker --definition-replay --diagnostics --stats --interactive < <login>/<name>.smt2   # OCaml
checker --readable --stats --interactive < <login>/<name>.smt2                          # Cherry
```

`obligation` lines on stderr name each proof rule and term shape that is still pending.