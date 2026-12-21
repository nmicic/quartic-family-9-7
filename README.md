# A quartic family with k = 9/7

**Nenad Mićić** · [Zenodo v1.0.0 · DOI: 10.5281/zenodo.25508006](https://doi.org/10.5281/zenodo.25508006)

There are infinitely many primitive integer solutions with nonzero coordinates and
positive $e$ satisfying both

$$
a^4+b^4+c^4+d^4=e^4, \qquad 343(e-a)=729(b+c+d).
$$

The second equation is $e=a+k^3(b+c+d)$ with $k=9/7$.
Here *primitive* means that the five integers have no common divisor greater than one.

[Read the proof](PROOF.md) · [Check the arithmetic](verify_9_7.py) · [See the exact output](certificate.txt)

## The seed

The search produced the following identity:

```text
11723519^4 = 9429145^4 + 5884542^4 + 6325290^4 + 9511740^4
```

The signs disappear in the fourth powers but matter in the linear relation.
Choose

```text
(a, b, c, d, e) = (-9429145, -5884542, 6325290, 9511740, 11723519)

343(e - a) = 343 × 21152664 = 7255363752
729(b + c + d) = 729 × 9952488 = 7255363752
```

Applying the construction of [Matej Veselovac and Tito Piezas III](https://arxiv.org/abs/2610.12181)
to this seed gives a genus-one curve. Counting points modulo 17 and 29
gives 16 and 21, respectively. These counts rule out rational torsion,
so a second rational point gives infinitely many solutions.

## Reproduce the result

Run from the repository root with Python 3.9 or later. No external packages,
GPU or catalog download are needed.

```sh
python3 scan.py seed.csv
python3 verify_9_7.py
```

[scan.py](scan.py) recovers the signed relation from the single unsigned
row in [seed.csv](seed.csv). It also accepts other CSVs of sorted positive
primitive solutions with the same header. It checks all signs and choices
of $a$ and reports each positive rational $k$ once per input row.

[verify_9_7.py](verify_9_7.py) checks the arithmetic in the proof and
generates three further primitive solutions with 107-, 130- and 131-digit
values of $e$. These examples are derived from the seed, not additional
search hits. To compare the output with the archived calculation:

```sh
python3 verify_9_7.py | diff -u certificate.txt -
```

## Search and attribution

I found the unsigned seed in a GPU search for sums of four fourth powers.
**I plan to publish the search code and the full catalog separately soon,
after validation.** The proof depends only on the seed, not on the
completeness of the search. No claim of priority or minimality is made.

The construction follows [Veselovac and Piezas, Sections 3 and 4](https://arxiv.org/pdf/2610.12181#page=3).
I used AI assistance to identify the signed relation, develop the proof
and check the calculations.

[Citation metadata](CITATION.cff) · [Apache License 2.0](LICENSE)
