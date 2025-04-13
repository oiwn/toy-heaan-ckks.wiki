```python
# Parameters (ensure these are the same as before)
n = 8
q = (1 << 60) - 1  # 2^60 - 1
# Ensure q is positive
if q <= 0:
    raise ValueError("Modulus q must be positive")

# Define the base ring Z_q
Zq = Integers(q)

# Define the polynomial ring Z_q[X] and then the quotient ring Z_q[X]/(X^n + 1)
R.<x> = PolynomialRing(Zq)
f = x^n + 1
if f == 0:
     raise ValueError("Modulus polynomial f cannot be zero")
Rq = R.quotient(f, 'xbar')
xbar = Rq.gen()

# --- Define the input polynomials based on user's log ---

# poly_sum = values1 + values2 (using user's provided coefficients)
# Note: Inputting negative numbers directly is fine, Sage handles the mod q conversion.
poly_sum = Rq(4294967286 - 301002127*xbar - 1073741818*xbar^2 + 837873063*xbar^3 \
              - 1073741822*xbar^4 + 837873043*xbar^5 - 1073741824*xbar^6 - 301002139*xbar^7)

# poly3 = values3
poly3 = Rq(2550136832 - 245407334*xbar - 671088640*xbar^2 + 513842790*xbar^3 \
           - 671088640*xbar^4 + 513842790*xbar^5 - 671088640*xbar^6 - 245407334*xbar^7)

print("Polynomial 1 (Sum):", poly_sum)
print("Polynomial 2 (poly3):", poly3)
print("-" * 30)

# --- Multiplication in the quotient ring ---
product_poly = poly_sum * poly3

print("Multiplication Result")
print("-" * 30)

# --- Output Formatting ---

# Print the default result (coefficients in [0, q-1])
print("Result (standard Zq representation):", product_poly)
print("-" * 30)

# Function to convert a polynomial to centered coefficient representation string
# (Using the function defined previously)
# Function to convert a polynomial to centered coefficient representation string
def poly_to_centered_str(poly, Rq_gen, modulus):
    """
    Converts a polynomial in a quotient ring Rq over Zq
    to a string representation with coefficients in the centered
    range (-q/2, q/2].
    """
    if poly == 0:
        return "0"

    # Check if modulus is valid
    if modulus <= 0:
        raise ValueError("Modulus must be positive")
    q_half = (modulus - 1) // 2

    # Lift to polynomial in R=Zq[X] before getting coefficients
    poly_rep = poly.lift()
    coeffs = poly_rep.coefficients(sparse=False)

    # Ensure degree consistency (pad up to n-1)
    # Get n from the modulus polynomial f (which defines the quotient ring size)
    # f should be defined globally or passed as an argument if needed, here assuming global f
    try:
        n_mod = f.degree() # Use the degree of f = x^n + 1
    except NameError:
        # Fallback or error if f is not accessible
        # For this specific script, n=8 is known
        print("Warning: Global polynomial f not found, assuming n=8")
        n_mod = 8 # Or raise an error if f should always be available

    if n_mod <= 0:
         raise ValueError("Degree of modulus polynomial f must be positive")

    coeffs.extend([Zq(0)] * (n_mod - len(coeffs))) # Pad using n_mod

    poly_str_parts = []
    gen_name = str(Rq_gen)

    # Loop up to n_mod (coefficients for degree 0 to n-1)
    for i in range(n_mod):
        # Make sure coefficient is treated as element of Zq before lifting
        # Check if coeffs[i] is already a Zq element, otherwise convert
        if not isinstance(coeffs[i], Zq.element_class):
             c_zq = Zq(coeffs[i])
        else:
             c_zq = coeffs[i]

        c_int = c_zq.lift() # Get integer representation in [0, q-1]

        # Convert to centered representation [- (q-1)/2, (q-1)/2 ]
        centered_coeff = c_int
        if c_int > q_half:
            centered_coeff = c_int - modulus

        if centered_coeff == 0:
            continue # Skip zero terms

        # Format the term
        term = ""
        # Sign and coefficient part
        if i == 0: # Constant term
            term = str(centered_coeff)
        else:
            if centered_coeff > 0:
                sign = " + " if poly_str_parts else "" # Add "+" if not first term
                coeff_part = str(centered_coeff) if centered_coeff != 1 else ""
            else: # centered_coeff < 0
                sign = " - " if poly_str_parts else "-" # Add "-" if not first term or handle leading "-"
                coeff_part = str(abs(centered_coeff)) if abs(centered_coeff) != 1 else ""

            # Variable part
            var_part = ""
            # Add "*" if coefficient is shown and not constant term and not 1/-1
            if coeff_part != "" and i > 0:
                 coeff_part += "*"
            if i == 1:
                 var_part = gen_name
            elif i > 1:
                 var_part = f"{gen_name}^{i}"

            term = sign + coeff_part + var_part

        poly_str_parts.append(term)

    return "".join(poly_str_parts) if poly_str_parts else "0"

# Print the centered result
centered_product_str = poly_to_centered_str(product_poly, xbar, q)
print("Result (centered representation):", centered_product_str)
print("-" * 30)

# --- Comparison with User's Target Result ---
target_coeffs_str = [
    "44189654", "2274026792", "1233451738", "1184331536",
    "1466356414", "1612657406", "983654727", "770446314"
]
target_coeffs = [int(c) for c in target_coeffs_str]

# Get SageMath result coefficients in standard [0, q-1] representation
sage_coeffs_zq = product_poly.lift().coefficients(sparse=False)
# Pad with zeros
sage_coeffs_zq.extend([Zq(0)] * (n - len(sage_coeffs_zq)))
sage_coeffs = [c.lift() for c in sage_coeffs_zq] # Get integers

# Compare
print("Comparison with Target Coefficients:")
match = True
for i in range(n):
    print(f"  Degree {i}: Target = {target_coeffs[i]:<12} | Sage = {sage_coeffs[i]:<20}", end="")
    if Zq(target_coeffs[i]) != Zq(sage_coeffs[i]): # Compare within Zq
         print(" <-- MISMATCH")
         match = False
    else:
         print(" (Match)")

if match:
    print("\nResult: SageMath calculation matches the target coefficients.")
else:
    print("\nResult: SageMath calculation DOES NOT match the target coefficients.")
```