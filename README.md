# MATH 3B Reel 7: Hill Cipher, Coded

A Hill cipher in Python, built on my own determinant, RREF and matrix inverse, with every result checked against NumPy.

This is Reel 7 ("Code It") of the MATH 3B Group 2 Hill cipher reels.

## What it does

- **Determinant:** cofactor expansion, written from scratch.
- **RREF and rank:** Gauss-Jordan elimination with exact fractions, so there is no 0.9999 rounding.
- **Inverse:** row-reduces `[A | I]` into `[I | A⁻¹]`. For a singular matrix it returns `None` and doesn't crash.
- **Hill cipher:** encrypts with the key matrix mod 26 and decrypts with the key's inverse mod 26.
- **Myth check:** shows that a nonzero determinant isn't enough. In mod 26 the key only works when `gcd(det, 26) = 1`.

## The shared example

```
Key A = [[2, 1, 1],
         [1, 2, 0],
         [1, 0, 1]]

DOG = [3, 14, 6]          (A = 0, B = 1, ..., Z = 25)
A × DOG = [26, 31, 9]
mod 26  = [0, 5, 9]  →  AFJ
```

Decrypting AFJ with A⁻¹ mod 26 gives back DOG.

## Run it

You need Python 3.8 or newer.

```
pip install -r requirements.txt
python hill_cipher_reel7.py
```

## Output

```
=== Shared key A ===
our det(A)   = 1 | numpy: 1
our rank(A)  = 3 | numpy: 3
our A^-1 =
    ['2', '-1', '-2']
    ['-1', '1', '1']
    ['-2', '1', '3']
matches numpy inv? True
A x A^-1 = I?      True
RREF of [A|b] gives x = [3, 14, 6] | pivots: [0, 1, 2] | numpy solve: [3, 14, 6]

=== Singular case S ===
our det(S) = 0 | rank: 2 | numpy rank: 2
our inverse(S) -> None (no crash, just no inverse)

=== Hill cipher mod 26 ===
A^-1 mod 26 =
    ['2', '25', '24']
    ['25', '1', '1']
    ['24', '1', '3']
encrypt DOG -> AFJ
decrypt AFJ -> DOG

Myth check: det != 0 is NOT enough for mod 26
det(B) = 2 | inverse mod 26: None -> can't decrypt

All tests passed.
```

## Tests

The script checks itself at the end:

- `det(A) = 1` and `rank(A) = 3`
- RREF of `[A | b]` solves for `x = [3, 14, 6]`
- DOG encrypts to AFJ and decrypts back to DOG
- MATH, CIPHER and ZEAN survive a round trip in blocks of 3
- The singular matrix has no inverse
- A key with `det = 2` has no inverse mod 26

NumPy is only used to check the answers. All the math is done by the functions in the file.

## Takeaway

No inverse, no decrypt.
