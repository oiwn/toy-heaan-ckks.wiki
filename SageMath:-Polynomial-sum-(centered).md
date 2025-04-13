```python
# Parameters
n = 8
q = (1 << 60) - 1  # 2^60 - 1

# Define the base ring Z_q
Zq = Integers(q)

# Define the polynomial ring Z_q[X] and then the quotient ring Z_q[X]/(X^8 + 1)
R.<x> = PolynomialRing(Zq)
f = x^n + 1
Rq = R.quotient(f, 'xbar')
xbar = Rq.gen()

# Input polynomials
# SageMath handles the negative signs correctly by converting them
# to their representation mod q internally.
# If your u64 source already has q-k for -k, just inputting
# the large positive u64 value would also work, e.g., Zq(q-178298470)
# is the same element as Zq(-178298470). Using negative signs is often clearer.
poly1 = Rq(3019898880 - 178298470*xbar - 738197504*xbar^2 + 580951654*xbar^3 \
           - 738197504*xbar^4 + 580951654*xbar^5 - 738197504*xbar^6 - 178298470*xbar^7)

poly2 = Rq(1275068416 - 122703667*xbar - 335544320*xbar^2 + 256921395*xbar^3 \
           - 335544320*xbar^4 + 256921395*xbar^5 - 335544320*xbar^6 - 122703667*xbar^7)

# Addition in the quotient ring
sum_poly = poly1 + poly2

# --- Output Formatting ---

# Print the default result (coefficients in [0, q-1])
print("Sum (standard Zq representation):", sum_poly)
print("-" * 30)

# Function to convert a polynomial to centered coefficient representation string
def poly_to_centered_str(poly, Rq_gen, modulus):
    """
    Converts a polynomial in a quotient ring Rq over Zq
    to a string representation with coefficients in the centered
    range (-q/2, q/2].
    """
    if poly == 0:
        return "0"

    q_half = (modulus - 1) // 2 # Integer division for the threshold
    coeffs = poly.lift().coefficients(sparse=False) # Get coefficients of representative poly in R
    # Pad with zeros up to degree n-1 (since it's R/(x^n+1))
    n_ring = poly.parent().ngens() # Should be n=8 based on f=x^n+1
    coeffs.extend([0] * (n_ring - len(coeffs)))

    poly_str_parts = []
    gen_name = str(Rq_gen) # e.g., "xbar"

    for i in range(len(coeffs)):
        c_zq = Zq(coeffs[i]) # Ensure it's an element of Zq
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
            if coeff_part != "" and i > 0: # Add "*" if coefficient is shown and not constant
                 coeff_part += "*"
            if i == 1:
                 var_part = gen_name
            elif i > 1:
                 var_part = f"{gen_name}^{i}"

            term = sign + coeff_part + var_part

        poly_str_parts.append(term)

    return "".join(poly_str_parts) if poly_str_parts else "0"

# Print the centered result
centered_sum_str = poly_to_centered_str(sum_poly, xbar, q)
print("Sum (centered representation):", centered_sum_str)
```