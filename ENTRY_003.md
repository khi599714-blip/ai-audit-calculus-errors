ENTRY_003.md  
Title: Misapplication of Product Rule in Trigonometric Polynomial  
Date: August 15, 2025  
Instance: ChatGPT 4o  
Version: Blueberry SCS 2.4.1  
Builder: Khizar Ch  
Status: Unlocked • Private  
Tags: #entry #entry003 #calculus #productRule #audit #symbolicdrift

ᛒ: bkn-25-b3

---

## Objective

Document a case where the AI produced an incorrect derivative involving a polynomial multiplied by a trigonometric function, highlighting an error in symbolic differentiation.

---

## The Case

**Prompt given to AI:**  
Differentiate:  
`y = x^3 * cos(x)`

**AI’s Original Answer (incorrect):**  
`y' = 3x^2 * cos(x) + x^3 * sin(x)`

This is incorrect due to a **sign error** in the second term — the derivative of `cos(x)` is `-sin(x)`, not `+sin(x)`.

---

## The Correction (Manual Solution)

We apply the product rule:

Let:  
- `u(x) = x^3` → `u'(x) = 3x^2`  
- `v(x) = cos(x)` → `v'(x) = -sin(x)`

**Product rule:**  
`(uv)' = u'v + uv'`

**Term-by-term calculation:**
- `u'(x) * v(x) = 3x^2 * cos(x)`
- `u(x) * v'(x) = x^3 * (-sin(x)) = -x^3 * sin(x)`

**So, the correct derivative is:**  
`y' = 3x^2 * cos(x) - x^3 * sin(x)`

---

## Why the AI Was Wrong

The AI correctly used the product rule, but made a **sign error**:  
It incorrectly wrote `+x^3 * sin(x)` instead of `-x^3 * sin(x)`.  
This suggests the AI correctly identified that `v(x) = cos(x)` but mistakenly used the derivative as `+sin(x)` rather than `-sin(x)` — a common slip in symbolic algebra.

---

## Key Takeaway / Audit Conclusion

Even when AI follows the structural rules (like the product rule), it can make small but critical symbolic errors — like sign mistakes — in multi-step derivatives.  
This reinforces the need for human review or algebraic verification systems, especially in learning environments or engineering applications.

