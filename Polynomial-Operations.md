## 1. Polynomial Ring Operations in Z[X]/(X^n + 1)

### SageMath Verification

```python
# Define the polynomial ring
n = 8  # Ring dimension (must be power of 2)
q = 65537  # Coefficient modulus
R.<X> = PolynomialRing(IntegerModRing(q))
S = R.quotient(X^n + 1, 'x')
x = S.gen()

# Test polynomial operations
p1 = 3 + 4*x + 5*x^2
p2 = 2 + x + 3*x^2
print("p1 =", p1)
print("p2 =", p2)
print("p1 + p2 =", p1 + p2)
print("p1 * p2 =", p1 * p2)
```

Output:

```
p1 = 5*x^2 + 4*x + 3
p2 = 3*x^2 + x + 2
p1 + p2 = 8*x^2 + 5*x + 5
p1 * p2 = 15*x^4 + 17*x^3 + 23*x^2 + 11*x + 6
```