# Infinitely many primitive solutions for k = 9/7

Nenad Mićić · [Seed and verification instructions](README.md)

We seek nonzero integers with $e>0$ and $\gcd(a,b,c,d,e)=1$ such that

$$
a^4+b^4+c^4+d^4=e^4,\qquad e=a+k^3(b+c+d),\qquad k=9/7.
$$

We specialize the construction of [Veselovac and Piezas, Sections 3 and 4](https://arxiv.org/abs/2610.12181).
The three entries $b,c,d$ can be permuted without changing either equation.
For the proof take the following ordering of the [seed](README.md#the-seed):

$$
(a,b,c,d,e)=(-9429145,9511740,-5884542,6325290,11723519).
$$

## 1. A conic and a square condition

Normalize by $a$, writing $(X,Y,Z,E)=(b,c,d,e)/a$. Put

$$
p=X+Y,\quad q=X-Y,\quad s=p+k,\quad h=(p+Z)/s.
$$

Use a subscript 0 for seed values. Fix $h=-19208/16397$ at its seed
value, and put $u=h-1$ and $v=k^3h$. Then $Z=k+us$ and $E=1+vs$.
Since $8(X^4+Y^4)=p^4+6p^2q^2+q^4$, the fourth-power equation becomes

$$
(3p^2+q^2)^2=8(p^4-Z^4-1+E^4).
$$

For $s\ne0$, set $D=(3p^2+q^2)/(2s)$. Expanding in $s$, the constant
and linear terms on the right vanish. This gives

$$
D^2=As^2+Bs+C,\qquad q^2=2sD-3(s-k)^2,
$$

where

$$
A=2(1-u^4+v^4),\quad B=8(-k-ku^3+v^3),\quad C=12(k^2(1-u^2)+v^2).
$$

These two equations also imply the original normalized equation.

## 2. Two points on a quartic

Intersect the conic with the line $D=ts+R$ through the seed, where
$R=D_0-ts_0$. Put

$$
L=t^2-A,\quad S=B-2tR-s_0L,\quad J=tS+RL.
$$

The sum of the two roots in $s$ gives the other intersection as
$(s,D)=(S/L,J/L)$ when $L\ne0$. The cubic terms in $J$ cancel.
Writing $w=qL$ now gives the quartic

$$
w^2=F(t)=2SJ-3(S-kL)^2.
$$

The tangent slope $t_0=(2As_0+B)/(2D_0)$ returns the seed. In this ordering,

$$
t_0=\frac{1382407705016051476}{142343535277089673}.
$$

The [checker](verify_9_7.py) verifies $D_0\ne0$, $w_0=q_0L(t_0)\ne0$
and $F(t_0)=w_0^2$. Thus $(t_0,w_0)$ and $(t_0,-w_0)$ are distinct
rational points. They exchange $X$ and $Y$, so at this stage they still
describe the same unsigned solution.

## 3. Two good reductions

Translate by $r=t-t_0$ and write $f(r)=F(t_0+r)$. The coefficients,
in order from the constant term to the fourth power, reduce as follows:

| Prime | Coefficients of f | Affine points | Points at infinity | Total |
| ---: | --- | ---: | ---: | ---: |
| 17 | 1, 4, 13, 0, 12 | 16 | 0 | 16 |
| 29 | 5, 19, 23, 24, 17 | 21 | 0 | 21 |

At each prime the coefficients are integral locally, the leading coefficient
is a unit and the discriminant is nonzero modulo the prime. One can
check squarefreeness by taking the gcd of $f$ and its derivative.
The checker instead computes the discriminant using the quartic invariants.

The charts $w^2=f(r)$ and $y^2=x^4f(1/x)$, where $x=1/r$ and
$y=w/r^2$, give a smooth proper double cover of the projective line.
The four simple branch points give genus one by Riemann-Hurwitz.
The same charts give good reduction at both primes. At infinity the
equation is $y^2=f_4$, where $f_4$ is the leading coefficient; it is a
nonsquare in both fields.

Choose $(t_0,w_0)$ as origin. This makes the smooth projective curve an
elliptic curve over the rationals. A rational point of prime order
$\ell$ retains that order upon reduction at a good prime different
from $\ell$ by [prime-to-p torsion reduction](https://public.websites.umich.edu/asnowden/teaching/2013/679/L08.html).

- For $\ell$ other than 17 and 29, the order would divide both 16 and 21.
- Order 17 is excluded by the count 21 at 29.
- Order 29 is excluded by the count 16 at 17.

No prime order is possible, hence there is no nontrivial rational torsion.
The other sign $(t_0,-w_0)$ therefore has infinite order.

## 4. Returning to integer solutions

For a rational point with $L\ne0$ take $s=S/L$, $q=w/L$, and recover

$$
(1,X,Y,Z,E)=\left(1,\frac{s-k+q}{2},\frac{s-k-q}{2},k+us,1+vs\right).
$$

The function $s$ is nonconstant because
$s-s_0=(B+2As_0-2tD_0)/L$ has nonzero linear numerator and quadratic
denominator. Hence each value of $s$ has only finitely many preimages.
Discard poles, points with $s=0$ and points where any coordinate vanishes.
Only finitely many are discarded, since all coordinates are defined and
nonzero at the seed.

Infinitely many distinct normalized tuples remain. Clear denominators,
divide by the common gcd and choose the overall sign so $e>0$.
This preserves both equations. Each unsigned sorted tuple has only
finitely many signed orderings, so there are infinitely many distinct
primitive solutions even after that identification.

## Additional checks

The proof above uses only the first ordering. The checker repeats the
construction for the other two choices of $d$. In each row the counts
are coprime and neither prime divides the count at the other prime.

| Signed d | Prime: count | Second prime: count | Digits in the generated e |
| ---: | ---: | ---: | ---: |
| 6325290 | 17: 16 | 29: 21 | 107 |
| 9511740 | 17: 16 | 41: 35 | 130 |
| -5884542 | 17: 24 | 23: 23 | 131 |

To generate an example, let $f_i$ denote the coefficient of $r^i$.
Choose $m=f_1/(2w_0)$ and $n=(f_2-m^2)/(2w_0)$.
The square of $w_0+mr+nr^2$ agrees with $f(r)$ through degree two.
The remaining intersection is at $r=(f_3-2mn)/(n^2-f_4)$.
The checker maps it back and verifies each primitive tuple directly.
The [full output](certificate.txt) records all three examples.
