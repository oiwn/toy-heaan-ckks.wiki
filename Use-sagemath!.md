SageMath is a free [open-source](https://github.com/sagemath/sage/) mathematics software system licensed under the GPL. It builds on top of many existing open-source packages: [NumPy](https://numpy.org/), [SciPy](https://scipy.org/), [matplotlib](https://matplotlib.org/), [Sympy](https://www.sympy.org/), [Maxima](http://maxima.sourceforge.net/), [GAP](https://www.gap-system.org/), [FLINT](http://www.flintlib.org/), [R](http://www.r-project.org/) [and many more](https://doc.sagemath.org/html/en/reference/spkg). Access their combined power through a common, Python-based language or directly via interfaces or wrappers.

```ipython
sage: S.<Y> = R.quotient(X^4 + 1)
sage: R.<x> = PolynomialRing(QQ)
sage: p1 = 8*x^3 + 7*x^2 + 6*x + 5
sage: p2 = 4*x^3 + 3*x^2 + 2*x + 1
sage: print(p1 * p2)
32*x^6 + 52*x^5 + 61*x^4 + 60*x^3 + 34*x^2 + 16*x + 5
sage: S.<xbar> = R.quotient(X^4 + 1)
sage: p1_mod = S(p1)
sage: p2_mod = S(p2)
sage: print(p1_mod, p2_mod)
8*xbar^3 + 7*xbar^2 + 6*xbar + 5 4*xbar^3 + 3*xbar^2 + 2*xbar + 1
sage: result = p1_mod * p2_mod
sage: print(result)
60*xbar^3 + 2*xbar^2 - 36*xbar - 56
sage: is_prime(100003)
True
```