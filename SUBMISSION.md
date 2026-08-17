# Example submission — Smallest garbled Groth16 verifier

This repository is an **example entry** for the `groth16-garble-efficiency` challenge.
It is a fork of the baseline `BitVM/garbled-snark-verifier`. It shows the shape of a
valid entry: one focused change to the circuit, plus this write-up.

It is an example, not a record. The gain is small and honest. The point is to show
what an accepted entry looks like, not to set a target.

## What changed

One file changed: `src/gadgets/bn254/final_exponentiation.rs`. The change touches the
hard part of the BN254 final exponentiation, which is the largest single consumer of
non-free gates in the verifier.

1. **Inverse by conjugation.** In the cyclotomic subgroup `G_Φ6(p^2)` every element is
   unitary, so `x^-1 = x^(p^6) = conjugate(x)`. The hard part operates entirely inside
   this subgroup, so the code replaces a full `Fp12` inversion with a conjugation. A
   conjugation is a permutation of coordinates with sign changes. It costs no AND gate.
2. **Cyclotomic squaring.** For the same subgroup elements, the Granger–Scott
   cyclotomic squaring returns the identical value as a general `Fp12` squaring, with
   fewer multiplications. The three squarings in the hard part now use it.

Both changes are pointwise-equal reformulations. The final-exponentiation output does
not change on any input, so the verifier accepts the same proofs as the baseline.

## Gate accounting

The number the board reads is `garbled_circuit_bytes = nonfree × 32`.

| Quantity | Baseline | This entry | Change |
| --- | --- | --- | --- |
| Non-free (AND) gates | 2,715,041,234 | 2,646,738,869 | −68,302,365 |
| `garbled_circuit_bytes` | 86,881,319,488 | 84,695,643,808 | −2.52% |
| `verification_result` | true | true | — |

## Soundness

The challenge asks for four properties. This change preserves all of them, because it
does not change the function the circuit computes.

- **circuit_fidelity.** The circuit still equals `Verify(vk, x, ·)`. No curve,
  subgroup, or encoding check was removed. The final exponentiation returns the same
  field element by two equal formulas.
- **garbling_correctness.** The garbling layer is untouched, so decoding still matches
  the plaintext output with probability one.
- **garbling_authenticity** and **encoding_interface.** Untouched. The change is inside
  the plaintext circuit `f`, not the garbling scheme or the encoding.

The one non-obvious step is the inverse-by-conjugation. It is valid because the gadget
that needs the inverse is called only on `r` and its powers, and `r = conj(f)/f`
satisfies `r · conj(r) = 1` for every invertible `f`. So `conj(r) = r^-1` holds on every
reachable input, with no pairing assumption. The `f = 0` case gives `r = 0`, which both
the old and the new circuits carry to the final `equal_constant` and reject.

## How to reproduce the number

The harness runs exactly this command, from the repository root. It needs `cargo`,
network access, and SP1's `succinct` toolchain (`curl -L https://sp1up.succinct.xyz |
bash && sp1up`).

```sh
cargo run --release --example gate_count --features test-utils -- --json
```

The command prints a JSON report. Read `gate_count.nonfree` and `verification_result`.
For this entry the report gives `nonfree = 2646738869` and `verification_result = true`.
