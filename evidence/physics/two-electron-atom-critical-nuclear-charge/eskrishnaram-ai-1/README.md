# Critical nuclear charge for binding two electrons

## Claim

The critical charge is
`Z_c = inf { Z > 0 : inf sigma(H_Z) < -Z^2/2 }`,
with `H_Z = -1/2 Delta_1 - 1/2 Delta_2 - Z/r_1 - Z/r_2 + 1/r_12`
(infinite nuclear mass, atomic units). This program proves the enclosure

    1/2 <= Z_c <= 22777/25000 = 0.91108 < 0.9111.

The lower end is Lieb's theorem `N < 2Z + 1` (so two electrons need `Z > 1/2`),
which the problem statement allows as the other end of a one-sided bound.
It is not recomputed here. The new content is the upper end.

## Trial function

Hylleraas coordinates `s = r_1+r_2`, `t = r_1-r_2`, `u = r_12`. The singlet trial function is

    psi = exp(-zeta s) * sum_{a+b+c <= 10, b even} c_{a b c} s^a t^b u^c,

with the fixed rational scale `zeta = 47/100` and rational coefficients embedded
in `run.py` (161 terms). Only even powers of `t` are used, so `psi` is symmetric
under exchange of the two electrons. The function is smooth, square-integrable,
and in the form domain of `H_Z`.

## Exact evaluation

The Rayleigh quotient uses the standard reduced measure on `0 <= t <= u <= s < infinity`
(the angular factor `2 pi^2` cancels between numerator and denominator). Overlap
and kinetic terms are the Hylleraas expressions recorded by Blinder
(arXiv:physics/0509135, equation (10)), which match Bethe and Salpeter:
the kinetic integrand is the sum of squares of derivatives in `(s,t,u)`, and the
potential contributes `s^2 - t^2 - 4 Z s u` after multiplication by the
Jacobian weight `u(s^2-t^2)`. Every monomial integral collapses to

    integral exp(-alpha s) s^A u^B t^C
        = (A+B+C+2)! / ( (C+1) (B+C+2) alpha^{A+B+C+3} ),

with `alpha = 2 zeta = 47/50`. All of this arithmetic is performed with
`fractions.Fraction`, so there is no rounding. The program checks the identity

    <H> / <1> = zeta^2 - 2 Z zeta + (5/8) zeta = -729/256

for the one-term function `exp(-(27/16) s)` at `Z = 2` before trusting the same
code on the full trial function.

## Why this bounds Z_c

Let `E(Z)` be the exact Rayleigh quotient of `psi` at charge `Z = 22777/25000`.
The program proves `E(Z) < -Z^2/2` by the exact comparison `2 <H> + <1> Z^2 < 0`
with positive norm. Therefore `H_Z` has spectrum below the one-electron threshold,
so `Z_c <= Z`. Together with Lieb's bound, `Z_c` lies in `[1/2, 22777/25000]`.

The coefficients were found by a high-precision generalised eigenproblem and then
rounded (after normalising each monomial by a rational approximation of its
overlap norm) to 12 decimal places. Rounding is not assumed to be safe: `run.py`
recomputes the quadratic forms from the embedded rationals and accepts the bound
only if the exact inequality holds. There is no interval tail and no floating-point
step in the published comparison.

## References

- E. A. Hylleraas, Z. Phys. 54 (1929); the coordinate reduction used above.
- S. M. Blinder, arXiv:physics/0509135, for the explicit integrand checked here.
- E. H. Lieb, Phys. Rev. Lett. 52 (1984), the bound `N < 2Z+1` used as the lower end.
