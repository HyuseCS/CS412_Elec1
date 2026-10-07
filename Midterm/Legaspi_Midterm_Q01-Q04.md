# CS412 Introduction to Data Mining: Midterm (Oct 2026)

Name: Christian John L. Legaspi

USTP ID: 2023302600

## Q 01: Mean, mode, and standard deviation

L = {2, 1, 2, 3, 3, 3, 5, 4, 4}, n = 9

**Mean**

x̄ = (1/n) Σ xᵢ = (2 + 1 + 2 + 3 + 3 + 3 + 5 + 4 + 4) / 9 = 27 / 9 = 3

**Mode (value with the highest frequency)**

| Value | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Frequency | 1 | 2 | 3 | 2 | 1 |

Mode = 3

**Variance**

σ² = (1/n) Σ (xᵢ − x̄)²

σ² = [(2 − 3)² + (1 − 3)² + (2 − 3)² + 3(3 − 3)² + (5 − 3)² + 2(4 − 3)²] / 9

σ² = (1 + 4 + 1 + 0 + 4 + 2) / 9 = 12 / 9 = 1.3333

**Standard deviation**

σ = √σ² = √1.3333 = 1.1547

**Answer: Mean = 3, Mode = 3, Standard deviation = 1.1547**

## Q 02: Cosine similarity of d1 and d2

d₁ = (2, 0, 3, 0, 2, 1, 0, 2)

d₂ = (2, 0, 2, 3, 1, 2, 0, 2)

**Dot product**

d₁ · d₂ = 2(2) + 0(0) + 3(2) + 0(3) + 2(1) + 1(2) + 0(0) + 2(2)

d₁ · d₂ = 4 + 0 + 6 + 0 + 2 + 2 + 0 + 4 = 18

**Length of d1**

‖d₁‖ = √(2² + 0² + 3² + 0² + 2² + 1² + 0² + 2²) = √22 = 4.6904

**Length of d2**

‖d₂‖ = √(2² + 0² + 2² + 3² + 1² + 2² + 0² + 2²) = √26 = 5.0990

**Cosine similarity**

cos(d₁, d₂) = (d₁ · d₂) / (‖d₁‖ × ‖d₂‖) = 18 / (4.6904 × 5.0990) = 18 / 23.9165 = 0.7526

**Answer: Cosine similarity = 0.7526. The two documents are quite similar.**

## Q 03: Z-score normalization

l = (2, 2, 3, 3, 10, 2, 3), n = 7

**Mean**

Ā = (2 + 2 + 3 + 3 + 10 + 2 + 3) / 7 = 25 / 7 = 3.5714

**Variance**

σ²\_A = (1/n) Σ (vᵢ − Ā)²

σ²\_A = [3(2 − 3.5714)² + 3(3 − 3.5714)² + (10 − 3.5714)²] / 7

σ²\_A = [3(2.4694) + 3(0.3265) + 41.3265] / 7 = 49.7143 / 7 = 7.1020

**Standard deviation**

σ\_A = √7.1020 = 2.6650

**Z-score formula**

vᵢ′ = (vᵢ − Ā) / σ\_A

**Z-score of each distinct value**

v = 2: (2 − 3.5714) / 2.6650 = −0.5897

v = 3: (3 − 3.5714) / 2.6650 = −0.2144

v = 10: (10 − 3.5714) / 2.6650 = 2.4123

| Original | 2 | 2 | 3 | 3 | 10 | 2 | 3 |
|---|---|---|---|---|---|---|---|
| Normalized | −0.5897 | −0.5897 | −0.2144 | −0.2144 | 2.4123 | −0.5897 | −0.2144 |

**Answer: Normalized list = (−0.5897, −0.5897, −0.2144, −0.2144, 2.4123, −0.5897, −0.2144)**

## Q 04: Do stocks A and B rise or fall together?

A = (2, 3, 5, 4, 6), B = (2, 4, 10, 8, 12), n = 5

**Expected value (mean) of A**

E(A) = (2 + 3 + 5 + 4 + 6) / 5 = 20 / 5 = 4

**Expected value (mean) of B**

E(B) = (2 + 4 + 10 + 8 + 12) / 5 = 36 / 5 = 7.2

**Covariance**

Cov(A, B) = (1/n) Σ aᵢbᵢ − E(A) × E(B)

Cov(A, B) = [2(2) + 3(4) + 5(10) + 4(8) + 6(12)] / 5 − (4)(7.2)

Cov(A, B) = (4 + 12 + 50 + 32 + 72) / 5 − 28.8 = 170 / 5 − 28.8 = 34 − 28.8 = 5.2

**Answer: Cov(A, B) = 5.2 > 0. The covariance is positive, so the stock prices of A and B rise together (and fall together).**
