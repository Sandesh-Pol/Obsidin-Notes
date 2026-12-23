
**Section:** Numerical Ability / Quantitative Aptitude  
**Target:** TCS NQT 2027 preparation  
**Source:** Uploaded study material, reorganized for exam revision. The examples are practice examples, not verified previous-year questions.

---

## Contents

1. [Digits, place value and types of numbers](#1-digits-place-value-and-types-of-numbers)
2. [Fractions and decimals](#2-fractions-and-decimals)
3. [Factors, multiples and prime numbers](#3-factors-multiples-and-prime-numbers)
4. [Division and divisibility](#4-division-and-divisibility)
5. [Counting multiples and finding required numbers](#5-counting-multiples-and-finding-required-numbers)
6. [HCF and LCM](#6-hcf-and-lcm)
7. [Exponents and unit digit](#7-exponents-and-unit-digit)
8. [Modular arithmetic](#8-modular-arithmetic)
9. [Perfect squares and cubes](#9-perfect-squares-and-cubes)
10. [Number series and identities](#10-number-series-and-identities)
11. [Counting divisors](#11-counting-divisors)
12. [Trailing zeros and factorials](#12-trailing-zeros-and-factorials)
13. [Successive division](#13-successive-division)
14. [Formula cheat sheet](#14-formula-cheat-sheet)
15. [Common mistakes](#15-common-mistakes)
16. [Revision practice](#16-revision-practice)

---

## 1. Digits, place value and types of numbers

### Digits and place value

- Digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9.
- Face value: the digit itself.
- Place value: digit × value of its position.
- Example: in 347, the face value of 3 is 3; its place value is 300.

| Concept | Formula |
|---|---|
| Two-digit number | $10a+b$ |
| Reversed two-digit number | $10b+a$ |
| Reverse − original | $9(b-a)$ |
| Three-digit number | $100a+10b+c$ |
| Smallest $n$-digit number | $10^{n-1}$ |
| Largest $n$-digit number | $10^n-1$ |

### Solved example: digit reversal

A two-digit number has digit sum 9. Its reverse is 27 greater. Find the number.

- $a+b=9$
- $9(b-a)=27$ ⇒ $b-a=3$
- Adding the equations: $2b=12$ ⇒ $b=6$, $a=3$.

**Answer: 36**

**Shortcut:** Any difference between a two-digit number and its reverse is divisible by 9.

### Types of numbers

| Type | Definition | Examples |
|---|---|---|
| Natural | Counting numbers (using convention starting at 1) | 1, 2, 3, … |
| Whole | Natural numbers and zero | 0, 1, 2, … |
| Integer | Negative and positive whole numbers, and zero | −3, −2, −1, 0, 1 |
| Rational | Expressible as $p/q$, where $q\ne0$ and $p,q$ are integers | 1/2, −4, 0.125, repeating decimals |
| Irrational | Not expressible as an exact ratio of integers | $\sqrt{2}$, $\pi$ |
| Real | Rational and irrational numbers together | All numbers on the real number line |
| Even | Divisible by 2 | $2k$ |
| Odd | Remainder 1 modulo 2 | $2k+1$ |

### Consecutive numbers

- Consecutive integers: $x,x+1,x+2,\ldots$
- Consecutive even or odd integers: $x,x+2,x+4,\ldots$
- Sum of two consecutive integers is odd.
- Product of two consecutive integers is always even.

**Example:** Two consecutive odd numbers sum to 32. Their average is 16, so the numbers are 15 and 17. Product = **255**.

---

## 2. Fractions and decimals

A fraction $a/b$ has numerator $a$ and denominator $b$ (nonzero).

### Quick conversion

For a terminating decimal with $k$ places, remove the decimal point, divide by $10^k$ and simplify.

Example: $0.125=125/1000=1/8$.

| Fraction | Decimal | Percentage |
|---|---:|---:|
| 1/2 | 0.5 | 50% |
| 1/3 | 0.333… | 33⅓% |
| 1/4 | 0.25 | 25% |
| 1/5 | 0.2 | 20% |
| 1/6 | 0.1666… | 16⅔% |
| 1/8 | 0.125 | 12.5% |
| 1/10 | 0.1 | 10% |
| 1/20 | 0.05 | 5% |
| 3/4 | 0.75 | 75% |
| 3/8 | 0.375 | 37.5% |

**Extra shortcut:** A rational fraction in lowest terms has a terminating decimal exactly when its positive denominator contains no prime factors other than 2 and 5.

---

## 3. Factors, multiples and prime numbers

- **Factor:** Divides a number exactly. Example: 8 is a factor of 72.
- **Multiple:** Obtained by multiplying a number by an integer. Example: 6, 12, 18, … are positive multiples of 6.
- **Prime:** Integer greater than 1 with exactly two positive factors: 1 and itself.
- **Composite:** Integer greater than 1 with more than two positive factors.
- 1 is neither prime nor composite. 2 is the only even prime.

### Prime numbers below 100

`2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97`

### Checking primality

For an integer $n>1$, check divisibility by prime numbers up to $\sqrt{n}$.

**Example:** Is 97 prime? Since $\sqrt{97}<10$, test 2, 3, 5 and 7. None divides 97. Therefore, **97 is the largest two-digit prime**.

### Prime factorization

Express a positive integer as a product of prime powers.

$$72=2^3\times3^2$$

Used in HCF, LCM, divisors, perfect powers and trailing zeros.

---

## 4. Division and divisibility

### Division algorithm

$$N=dq+r,\qquad 0\le r<d$$

Here $N$ = dividend, $d$ = positive divisor, $q$ = quotient, $r$ = remainder.

| Requirement | Shortcut |
|---|---|
| Remainder | $r=N\bmod d$ |
| Nearest multiple at or below $N$ | $N-r$ |
| Least nonnegative subtraction for divisibility | $r$ |
| Least nonnegative addition for divisibility | $(d-r)\bmod d$ |

**Examples**

- 347 ÷ 9: $347=9(38)+5$. Excess over the lower multiple = **5**.
- 458 ÷ 13: remainder 3. Subtract **3** to get 455.
- 123 ÷ 8: remainder 3. Add $8-3=\mathbf{5}$ to get 128.

### Divisibility rules

| Divisor | Rule |
|---|---|
| 2 | Last digit is 0, 2, 4, 6 or 8 |
| 3 | Sum of digits is divisible by 3 |
| 4 | Last two digits form a multiple of 4 |
| 5 | Last digit is 0 or 5 |
| 6 | Divisible by both 2 and 3 |
| 7 | Subtract twice the last digit from the remaining prefix; repeat if useful. Result must be divisible by 7 |
| 8 | Last three digits form a multiple of 8 |
| 9 | Sum of digits is divisible by 9 |
| 10 | Last digit is 0 |
| 11 | Difference between alternate digit sums is 0 or a multiple of 11 |
| 12 | Divisible by both 3 and 4 |

### Missing digit questions

1. Smallest digit $x$ such that 25x8 is divisible by 3: digit sum = $15+x$. Possible digits: 0, 3, 6, 9. **Answer: 0**.
2. Find $x$ if 5x2 is divisible by 9: $7+x=9$. **Answer: 2**.
3. Remainder when a 50-digit number repeating 12 is divided by 9: 25 blocks, digit sum = $25(1+2)=75$. Remainder = **3**.

**Shortcut:** A number and its digit sum have the same remainder modulo 3 and modulo 9.

---

## 5. Counting multiples and finding required numbers

For positive integers $d,L,U$, with $L\le U$:

$$\text{Multiples of }d\text{ from 1 to }N=\left\lfloor\frac{N}{d}\right\rfloor$$

$$\text{Multiples in }[L,U]=\left\lfloor\frac{U}{d}\right\rfloor-\left\lfloor\frac{L-1}{d}\right\rfloor$$

- Both endpoints are included.
- Divisible by both $a$ and $b$: count multiples of $\operatorname{LCM}(a,b)$.
- Divisible by either $a$ or $b$ (inclusive): count multiples of each, then subtract common multiples.

**Examples**

- Multiples of 6 from 1 to 100: $\lfloor100/6\rfloor=\mathbf{16}$.
- Numbers from 100 to 200 divisible by both 4 and 6: LCM = 12. Count = $\lfloor200/12\rfloor-\lfloor99/12\rfloor=16-8=\mathbf{8}$.

### Smallest or greatest required number

| Requirement | Formula |
|---|---|
| Smallest multiple of $d$ at or above $L$ | $d\lceil L/d\rceil$ |
| Greatest multiple of $d$ at or below $U$ | $d\lfloor U/d\rfloor$ |
| Number with fixed remainder $r$ | $dk+r$ |
| Greatest number at or below $U$ with remainder $r$ | $U-((U-r)\bmod d)$ |

**Examples**

- Smallest three-digit multiple of 7: $7\times15=\mathbf{105}$.
- Smallest four-digit multiple of 11: $1000+1=\mathbf{1001}$.
- Greatest integer strictly below 500 with remainder 3 upon division by 7: use upper bound 499. $499-((499-3)\bmod7)=\mathbf{493}$.

---

## 6. HCF and LCM

- **HCF (GCD):** Greatest positive common divisor.
- **LCM:** Smallest positive common multiple.
- **Co-prime numbers:** HCF = 1. They do not have to be prime; e.g., 8 and 9.

### Prime-factorization method

For HCF take the minimum exponent of every prime; for LCM take the maximum exponent (an absent prime has exponent zero).

Example: $12=2^2\times3$, $18=2\times3^2$.

- HCF = $2\times3=6$.
- LCM = $2^2\times3^2=36$.

### Euclidean algorithm

Replace $(a,b)$ with $(b,a\bmod b)$ until the second value is zero; the remaining positive value is the HCF.

### Important formula (two positive integers only)

$$a\times b=\operatorname{HCF}(a,b)\times\operatorname{LCM}(a,b)$$

### Ratio-based questions

For a reduced ratio $m:n$ and HCF $h$, the two numbers are $mh$ and $nh$; their LCM is $mnh$.

**Example:** Ratio = 4:5, HCF = 6. Numbers = 24 and 30. LCM = $4\times5\times6=\mathbf{120}$.

### Finding number of possible pairs

If HCF = $h$ and product = $P$:

1. Write the numbers as $hx$ and $hy$.
2. Compute $xy=P/h^2$. It must be a positive integer.
3. Factorize $xy$ into $k$ distinct prime-power blocks.
4. Allocate every block completely to either $x$ or $y$ so the parts stay co-prime.

For $xy>1$:

- Ordered pairs: $2^k$.
- Unordered pairs: $2^{k-1}$.

If $xy=1$, there is exactly one pair $(h,h)$.

**Example:** HCF = 6, product = 5040.

$xy=5040/36=140=2^2\times5\times7$. Three blocks ⇒ $2^{3-1}=\mathbf{4}$ unordered pairs.

Co-prime pairs: (1,140), (4,35), (5,28), (7,20). Original pairs: (6,840), (24,210), (30,168), (42,120).

---

## 7. Exponents and unit digit

### Laws of exponents

| Rule | Formula |
|---|---|
| Same-base multiplication | $a^m a^n=a^{m+n}$ |
| Same-base division | $a^m/a^n=a^{m-n}$, $a\ne0$ |
| Power of a power | $(a^m)^n=a^{mn}$ |
| Power of product | $(ab)^n=a^nb^n$ |
| Zero exponent | $a^0=1$, $a\ne0$ |
| Negative exponent | $a^{-n}=1/a^n$, $a\ne0$ |

Example: $2^5+3^3=32+27=\mathbf{59}$.

### Unit-digit cyclicity table

For **positive integer exponents**, only the unit digit of the base matters.

| Base ends in | Unit-digit cycle | Cycle length |
|---:|---|---:|
| 0 | 0 | 1 |
| 1 | 1 | 1 |
| 2 | 2, 4, 8, 6 | 4 |
| 3 | 3, 9, 7, 1 | 4 |
| 4 | 4, 6 | 2 |
| 5 | 5 | 1 |
| 6 | 6 | 1 |
| 7 | 7, 9, 3, 1 | 4 |
| 8 | 8, 4, 2, 6 | 4 |
| 9 | 9, 1 | 2 |

**Method**

1. Take the last digit of the base.
2. Divide the exponent by the cycle length.
3. If remainder is 0, select the last element; otherwise select the remainder-th element.

**Examples**

- $13^{27}$: use base digit 3, cycle length 4. $27\bmod4=3$ ⇒ third value = **7**.
- $9^{16}$: even exponent, cycle (9,1) ⇒ **1**.

---

## 8. Modular arithmetic

$a\equiv b\pmod d$ means that $a$ and $b$ have the same remainder when divided by $d$.

Let $a\bmod d=r$ and $b\bmod d=s$.

- $(a+b)\bmod d=(r+s)\bmod d$
- $(a-b)\bmod d=(r-s)\bmod d$
- $(ab)\bmod d=(rs)\bmod d$

Use least nonnegative remainders. Reduce intermediate computations before multiplication.

**Example 1:** Remainder of $2^{10}$ modulo 7.

$2^1\equiv2$, $2^2\equiv4$, $2^3\equiv1\pmod7$. Cycle length 3. Since $10\bmod3=1$, answer = **2**.

**Example 2:** If $n$ leaves remainder 2 modulo 5, find the remainder of $3n+1$.

$3(2)+1=7\equiv2\pmod5$. Answer = **2**.

**Caution:** A modular power sequence may have a nonrepeating initial segment. Apply exponent-cycle shortcuts only after establishing the repeating pattern and its starting point.

---

## 9. Perfect squares and cubes

| Property | Perfect square | Perfect cube |
|---|---|---|
| Form | $n^2$ | $n^3$ |
| Prime exponents | All even | All multiples of 3 |
| Minimum multiplier | Complete each exponent to the next even value if needed | Complete each exponent to the next multiple of 3 if needed |

These prime-exponent tests apply to positive integers; zero is also a square and cube.

**Example:** Next perfect square greater than 150: $12^2=144$, $13^2=169$. Answer = **169**.

**Example:** Find the smallest integer multiplying 3675 to make a perfect cube.

$3675=3^1\times5^2\times7^2$.

Missing prime factors: $3^2\times5\times7=\mathbf{315}$.

Check: $3675\times315=(3\times5\times7)^3=105^3$.

### Square root by long division

Find $\sqrt{2025}$:

1. Group digits from right: 20 | 25.
2. Largest square at most 20 is $4^2=16$; remainder 4.
3. Bring down 25 to obtain 425.
4. Double current root 4 to get 8; find $x$ such that $(80+x)x\le425$.
5. $x=5$: $85\times5=425$. Therefore, root = **45**.

### Memorization tables

| n | Square | n | Square | n | Square |
|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 11 | 121 | 21 | 441 |
| 2 | 4 | 12 | 144 | 22 | 484 |
| 3 | 9 | 13 | 169 | 23 | 529 |
| 4 | 16 | 14 | 196 | 24 | 576 |
| 5 | 25 | 15 | 225 | 25 | 625 |
| 6 | 36 | 16 | 256 | 26 | 676 |
| 7 | 49 | 17 | 289 | 27 | 729 |
| 8 | 64 | 18 | 324 | 28 | 784 |
| 9 | 81 | 19 | 361 | 29 | 841 |
| 10 | 100 | 20 | 400 | 30 | 900 |

| n | Cube | n | Cube |
|---:|---:|---:|---:|
| 1 | 1 | 6 | 216 |
| 2 | 8 | 7 | 343 |
| 3 | 27 | 8 | 512 |
| 4 | 64 | 9 | 729 |
| 5 | 125 | 10 | 1000 |

---

## 10. Number series and identities

| Series / expression | Formula |
|---|---|
| First $n$ natural numbers | $n(n+1)/2$ |
| First $n$ odd numbers | $n^2$ |
| First $n$ positive even numbers | $n(n+1)$ |
| First $n$ squares | $n(n+1)(2n+1)/6$ |
| First $n$ cubes | $[n(n+1)/2]^2$ |
| Consecutive product | $n^2-n=n(n-1)$ |

**Examples**

- Sum of first 25 odd numbers = $25^2=\mathbf{625}$.
- For $n=18$, $n^2-n=18(17)=\mathbf{306}$.

Since one of two consecutive integers is even, $n^2-n$ is always even for integer $n$.

---

## 11. Counting divisors

For $N=p_1^{a_1}p_2^{a_2}\cdots p_k^{a_k}$:

$$d(N)=\prod_{i=1}^{k}(a_i+1)$$

Each exponent can be selected from zero through its maximum.

**Example 1:** $72=2^3\times3^2$ ⇒ number of positive factors = $(3+1)(2+1)=\mathbf{12}$.

**Example 2:** $2^A\times3^4$ has 25 divisors.

$(A+1)(4+1)=25$ ⇒ **A = 4**.

**Example 3:** Find the smallest $N=2^a3^b$ where $a>b\ge0$ and N has 15 divisors.

Factor pairs of 15 give:
- $(a,b)=(14,0)$ ⇒ 16384.
- $(a,b)=(4,2)$ ⇒ 144.

**Answer: 144**.

**Extra tips**

- Odd factors: ignore the power of 2; multiply the remaining exponent choices.
- Perfect squares have an odd number of positive factors; all other positive integers have an even number.
- Sum of positive factors: $\prod_i(1+p_i+\cdots+p_i^{a_i})$.

---

## 12. Trailing zeros and factorials

A trailing zero requires one pair of 2 and 5, because $10=2\times5$.

$$\text{Trailing zeros in }N=\min(v_2(N),v_5(N))$$

$v_p(N)$ denotes the exponent of prime $p$ in the positive integer $N$.

Example: $2^{50}\times5^{30}$ has **30** trailing zeros.

### Factorial questions

$$v_p(n!)=\left\lfloor\frac np\right\rfloor+\left\lfloor\frac n{p^2}\right\rfloor+\left\lfloor\frac n{p^3}\right\rfloor+\cdots$$

In an ordinary factorial, factors of 2 are at least as numerous as factors of 5, so trailing zeros = $v_5(n!)$.

**Example:** Find trailing zeros in $60!/(30!\times30!)$.

- $v_5(60!)=12+2=14$.
- $v_5(30!)=6+1=7$.
- Remaining factors of 5 = $14-2(7)=0$.

**Answer: 0 trailing zeros.**

For factorial quotients that are positive integers, calculate both $v_2$ and $v_5$ by subtracting denominator counts, then take the minimum. Counting only 5s is not always sufficient for quotients.

---

## 13. Successive division

If $N$ is divided by $a$ giving remainder $r_1$ and the quotient is divided by $b$ giving remainder $r_2$:

$$N=a(bp+r_2)+r_1=abp+ar_2+r_1$$

Thus, remainder of $N$ upon division by $ab$ is $ar_2+r_1$.

**Example:** A number is successively divided by 5 and then 3, leaving remainders 3 and 1.

$$N=5(3p+1)+3=15p+8$$

Remainder upon dividing by 15 = **8**.

**Remember:** The second division operates on the first quotient, not the original number.

---

## 14. Formula cheat sheet

| Question type | Fast method |
|---|---|
| Two-digit number / reverse | $10a+b$ / $10b+a$ |
| Reversal difference | $9(b-a)$ |
| Check prime | Test primes up to $\sqrt n$ |
| Remainder | $N\bmod d$ |
| Least add / subtract | $(d-r)\bmod d$ / $r$ |
| Count multiples up to N | $\lfloor N/d\rfloor$ |
| Count in inclusive range | $\lfloor U/d\rfloor-\lfloor(L-1)/d\rfloor$ |
| Common multiples | Multiples of LCM |
| HCF × LCM | $ab$ (two positive integers) |
| Reduced ratio with HCF h | Numbers $mh,nh$; LCM $mnh$ |
| Number of divisors | $\prod(a_i+1)$ |
| Co-prime unordered pairs | $2^{k-1}$ for $k\ge1$ distinct prime blocks |
| Unit digit | Last-digit cycle; zero remainder means last element |
| Perfect square / cube | Exponents divisible by 2 / 3 |
| Sum of first n odd numbers | $n^2$ |
| Trailing zeros in a number | $\min(v_2,v_5)$ |
| Trailing zeros in factorial | $\lfloor n/5\rfloor+\lfloor n/25\rfloor+\cdots$ |
| Successive division remainder | $ar_2+r_1$ |

## 15. Common mistakes

- Calling 1 a prime number.
- Forgetting that zero is a valid missing digit except when it removes a required leading digit.
- Adding the divisor when the remainder is already zero; the minimum addition is zero.
- Confusing HCF with LCM or applying HCF × LCM = product to three or more integers.
- Forgetting the inclusive boundary in a range.
- Treating remainder zero as the first value of the positive-exponent unit-digit cycle.
- Splitting a prime-power block between co-prime parts.
- Counting only one factor of 5 in multiples of 25, 125, etc.
- Assuming a quotient of factorials always contains more 2s than 5s.
- Applying successive-division rules to independent divisions.

---


**Section:** Numerical Ability / Quantitative Aptitude  
**Practice goal:** 40 questions in 50 minutes; aim for 36+ correct.  
**Updated:** 24 December 2026

### A1. Dated 2025 memory-based questions

**Q1. HCF and remainders** — 15 March 2025, shift 1 (recalled) [S1]

Find the greatest divisor that leaves remainder 4 for both 556 and 2028.

A) 92 | B) 138 | C) 184 | D) 276

**General shortcut:** Whenever the question asks for the greatest divisor leaving specified remainders, subtract the remainders first and take the HCF.

**Step-by-step solution:**

1. Subtract 4 from both numbers: 556 − 4 = 552 and 2028 − 4 = 2024.
2. Use quick HCF division: 2024 = 552×3 + 368; 552 = 368×1 + 184; 368 = 184×2.
3. The last nonzero remainder is 184. Check that 184 is greater than 4.

**Answer: C) 184.**

> **Exam tip:** Greatest divisor → HCF of adjusted numbers, not their LCM.

---

**Q2. Number properties** — 15 March 2025, shift 1 (recalled) [S1]

Two positive integers have product 845; the first equals five times the second. Find their sum.

A) 78 | B) 80 | C) 82 | D) 84

**General shortcut:** If one positive number is k times the other and their product is P, the smaller number is √(P/k). Their sum is (k+1)√(P/k).

**Step-by-step solution:**

1. Let the smaller number be x and the larger be 5x.
2. 5x² = 845, so x² = 845/5 = 169.
3. √169 = 13; the larger number is 65. Sum = 6×13 = 78.

**Answer: A) 78.**

> **Exam tip:** Find the square root of product ÷ multiplier, then multiply by the sum of ratio parts.

---

**Q3. LCM of decimals** — 9 April 2025 (recalled) [S2]

Find LCM(11.9, 0.016).

A) 23.8 | B) 47.6 | C) 95.2 | D) 11.9

**General shortcut:** For decimal LCM, count the maximum number of decimal places in either number. Multiply both by the same power of 10, find the integer LCM, then divide by the same power.

**Step-by-step solution:**

1. 11.9 has one decimal place; 0.016 has three. Multiply both by 1000 → 11900 and 16.
2. 11900 = 4×2975, where 2975 is odd, so HCF(11900,16) = 4.
3. LCM = 11900×16/4 = 47600. Restore decimals: 47600/1000 = 47.6.

**Answer: B) 47.6.**

> **Exam tip:** Never shift each decimal independently. Use one common scale.

---

**Q4. LCM of decimals** — 9 April 2025 (recalled) [S2]

Find LCM(0.9, 0.091).

A) 8.19 | B) 0.819 | C) 81.9 | D) 819

**General shortcut:** To find the LCM of decimals, convert both to integers using the same scale. If the scaled integers are coprime, their LCM is their product.

**Step-by-step solution:**

1. Multiply both by 1000: 0.9 → 900 and 0.091 → 91.
2. 91 = 7×13; neither divides 900, so their HCF is 1.
3. LCM = 900×91 = 81900. Divide by 1000 → 81.9.

**Answer: C) 81.9.**

> **Exam tip:** Check small prime factors before doing a lengthy HCF calculation.

---

**Q5. Product of numbers** — 9 April 2025 (recalled) [S2]

Two positive integers have product 4205 and one is five times the other. Find their sum.

A) 164 | B) 168 | C) 172 | D) 174

**General shortcut:** For numbers in ratio m:n with product P, the common multiplier is √(P/(mn)). Their sum is (m+n) times that multiplier.

**Step-by-step solution:**

1. The ratio is 1:5. Let the numbers be x and 5x.
2. x² = 4205/5 = 841. Since 29² = 841, x = 29.
3. Sum = 29×(1+5) = 174.

**Answer: D) 174.**

> **Exam tip:** Memorise squares up to 30. No need to calculate 145 separately.

---

### A2. March 2026 exam-review questions and examples

**Q6. Unit digit** — 20–21 March 2026 exam discussion [S3]

Find the unit digit of:

$$27^{48}+35^{125}+63^{19}$$

A) 1 | B) 3 | C) 5 | D) 7

**General shortcut:** For a unit-digit question, ignore every digit except the last digit of each base. Reduce each positive exponent using its unit-digit cycle.

**Step-by-step solution:**

1. 7 has cycle 7, 9, 3, 1. Since 48 mod 4 = 0, use the last entry → 1.
2. 5 always ends in 5. For base 3 the cycle is 3, 9, 7, 1; 19 mod 4 = 3 → 7.
3. Add the unit digits: 1+5+7 = 13. Its unit digit is 3.

**Answer: B) 3.**

> **Exam tip:** An exponent remainder of zero selects the final entry, NOT the first.

---

**Q7. HCF and ratio** — March 2026 exam-review example [S3]

The ratio of two positive integers is 5:6 and their HCF is 9. Find their LCM.

A) 180 | B) 240 | C) 270 | D) 360

**General shortcut:** For a reduced ratio m:n and HCF h, the two integers are mh and nh. Because m,n are coprime, LCM = m×n×h.

**Step-by-step solution:**

1. 5 and 6 share no factor other than 1.
2. Apply formula directly: 5×6×9 = 270.

**Answer: C) 270.**

> **Exam tip:** Reduce the ratio first. Do not multiply by HCF again after finding the LCM.

---

### A3. 2025 preparation-bank questions (exam dates unconfirmed)

**Q8. Least divisible number** [S4]

Find the smallest four-digit positive integer divisible by 12, 15, 25 and 30.

A) 1800 | B) 1020 | C) 1120 | D) 1200

**General shortcut:** If one number is divisible by several divisors, it must be a multiple of their LCM. For the smallest value above a boundary L, round L/LCM upward.

**Step-by-step solution:**

1. 12=2²×3; 15=3×5; 25=5²; 30=2×3×5. LCM=2²×3×5²=300.
2. The smallest four-digit number is 1000. 1000/300=3 remainder 100, so take multiplier 4.
3. 300×4=1200.

**Answer: D) 1200.**

> **Exam tip:** Do not round normally; use ceiling when searching for the smallest multiple.

---

**Q9. Remainder theory** [S4]

Two integers leave remainders of 7 and 9 when divided by a common positive divisor. Their sum leaves remainder 4 with the same divisor. Find the divisor.

A) 13 | B) 14 | C) 11 | D) 12

**General shortcut:** When two numbers leave remainders r₁,r₂ modulo d, their sum leaves remainder (r₁+r₂) mod d. Thus d divides r₁+r₂−r_sum.

**Step-by-step solution:**

1. Add the remainders: 7+9=16.
2. Subtract the stated remainder of the sum: 16−4=12, so d must divide 12.
3. Every valid divisor must be greater than both remainders (d>9). The only divisor of 12 greater than 9 is 12.

**Answer: D) 12.**

> **Exam tip:** Check the remainder must be strictly smaller than the divisor.

---

**Q10. Fractional exponents** [S4]

Simplify:

$$5^{1/4}\times125^{1/4}$$

A) 5 | B) 25 | C) 50 | D) 10

**General shortcut:** When bases are powers of the same number, rewrite them using that common base. Multiply powers by adding exponents; a power raised to another power multiplies the exponents.

**Step-by-step solution:**

1. 125=5³, so 125^(1/4)=5^(3/4).
2. 5^(1/4)×5^(3/4)=5^(1/4+3/4).
3. The exponent becomes 1, giving 5.

**Answer: A) 5.**

> **Exam tip:** Avoid calculating fourth roots individually.

---

### A4. 2026 preparation-bank questions (exam dates unconfirmed)

**Q11. HCF, LCM and ratio** [S5]

The ratio of two positive integers is 5:7 and their LCM is 105. Find the difference between their squares.

A) 216 | B) 210 | C) 72 | D) 840

**General shortcut:** For reduced ratio m:n, HCF = LCM/(mn). To find the difference of squares, use h²(n²−m²) or the identity (b−a)(b+a).

**Step-by-step solution:**

1. HCF=105/(5×7)=3.
2. The numbers are 15 and 21. Difference = 21−15=6; sum=36.
3. Difference of squares = 6×36=216.

**Answer: A) 216.**

> **Exam tip:** A faster direct shortcut is 3²×(7−5)×(7+5)=9×2×12.

---

**Q12. Multiple remainders** [S5]

Find the smallest positive integer leaving remainder 3 for each of the divisors 4, 5, 6 and 7, and divisible exactly by 9.

A) 1683 | B) 417 | C) 843 | D) 423

**General shortcut:** When every division leaves the same remainder r, all solutions have form LCM×k+r. Check any additional divisibility condition on these candidates.

**Step-by-step solution:**

1. LCM(4,5,6,7)=2²×3×5×7=420.
2. N=420k+3. k=0 gives 3, not divisible by 9.
3. Try k=1: N=423. Digit sum 4+2+3=9, so it is divisible by 9. This is the first valid candidate.

**Answer: D) 423.**

> **Exam tip:** If the first LCM-plus-remainder fails, test successive multiples or use modular arithmetic.

---

**Q13. HCF–LCM product** [S5]

Two positive integers have HCF 36 and LCM 1296. One is 144. Find the other.

A) 288 | B) 324 | C) 216 | D) 252

**General shortcut:** For exactly two positive integers: first×second = HCF×LCM. If one is given, the missing number is HCF×LCM/known number.

**Step-by-step solution:**

1. Write missing number = (36×1296)/144.
2. Cancel 1296/144=9 first.
3. 9×36=324. Check HCF(144,324)=36.

**Answer: B) 324.**

> **Exam tip:** Cancel common factors before multiplying; avoid unnecessarily large products.

---

**Q14. HCF and prime factors** [S5]

Two positive integers have product 4107 and HCF 37. Find the larger integer.

A) 101 | B) 107 | C) 111 | D) 185

**General shortcut:** If HCF=h, express the numbers as hx and hy where x,y are coprime. The reduced product is P/h².

**Step-by-step solution:**

1. 37²=1369. Divide 4107 by 1369 → 3.
2. The only positive unordered coprime factor pair of 3 is (1,3).
3. Multiply both by 37: 37 and 111. Larger=111.

**Answer: C) 111.**

> **Exam tip:** Divide the original product by HCF squared, not just HCF.

---

**Q15. Divisor–remainder difference** [S6]

Find the least positive integer satisfying all four conditions:

| Divisor | Remainder |
|---:|---:|
| 15 | 7 |
| 25 | 17 |
| 35 | 27 |
| 45 | 37 |

A) 1567 | B) 1575 | C) 1583 | D) 1557

**General shortcut:** If each divisor exceeds its corresponding remainder by the same constant c, the number is c less than a common multiple. N=LCM−c for the smallest positive solution in this case.

**Step-by-step solution:**

1. 15−7=25−17=35−27=45−37=8.
2. LCM(15,25,35,45)=3²×5²×7=1575.
3. Subtract the common gap: 1575−8=1567.

**Answer: A) 1567.**

> **Exam tip:** Notice the constant gap first; it avoids solving four separate remainder equations.

---

**Q16. Count co-prime pairs** [S6]

The sum of two positive integers is 528 and their HCF is 33. How many distinct unordered pairs satisfy this?

A) 2 | B) 3 | C) 4 | D) 5

**General shortcut:** When the sum and HCF are given, divide the sum by HCF. Count positive coprime pairs adding to the reduced sum, counting each unordered pair once.

**Step-by-step solution:**

1. Reduced sum = 528/33=16.
2. Check pairs with first part 1 through 8. Valid coprime pairs are (1,15),(3,13),(5,11),(7,9).
3. There are 4 pairs; multiplying each part by 33 restores the original numbers.

**Answer: C) 4.**

> **Exam tip:** For a reduced sum s>2 the count is φ(s)/2; here φ(16)=8, giving 4.

---

**Q17. Fractions** [S6]

When a fraction's numerator increases by 20% and denominator decreases by 10%, the resulting fraction is 16/21. Find the original fraction.

A) 3/5 | B) 4/7 | C) 5/7 | D) 2/3

**General shortcut:** For a numerator increase of p% and denominator decrease of q%, new fraction = old fraction × (100+p)/(100−q). Reverse the multiplier to recover the old fraction.

**Step-by-step solution:**

1. Here the multiplier is 120/90=4/3.
2. Original fraction = (16/21)×(3/4).
3. Cancel 16/4=4 and 3/21=1/7 → 4/7.

**Answer: B) 4/7.**

> **Exam tip:** Percentage changes to a fraction's numerator and denominator must be handled as a ratio, not added.

---

**Q18. Unit digit cyclicity** [S6]

Find the unit digit of:

$$2467^{153}\times341^{72}$$

A) 1 | B) 3 | C) 7 | D) 9

**General shortcut:** For products of large powers, find the last digit of each power separately and multiply just those digits.

**Step-by-step solution:**

1. 2467 ends in 7. Cycle is 7,9,3,1; 153 mod 4=1 → 7.
2. 341 ends in 1, so every positive power ends in 1.
3. 7×1=7.

**Answer: C) 7.**

> **Exam tip:** Any factor ending in 1 does not change the unit digit of a product.

---

**Q19. Factorials and zeros** — 2025–2026 preparation compilation [S7]

How many trailing zeros are in 100!?

A) 20 | B) 22 | C) 24 | D) 25

**General shortcut:** One trailing zero requires a pair of factors 2 and 5. In n!, factors of 2 are more numerous, so count factors of 5 including higher powers.

**Step-by-step solution:**

1. Multiples of 5 contribute ⌊100/5⌋=20 factors of 5.
2. Multiples of 25 contribute an extra ⌊100/25⌋=4 factors. There are no multiples of 125.
3. 20+4=24.

**Answer: C) 24.**

> **Exam tip:** Always add the contributions of 25,125,625, etc., until the quotient becomes zero.

---

**Q20. Advanced unit digit** [S8]

Find the unit digit of:

$$251^{98}+21^{29}-106^{100}+705^{35}-16^4+259$$

A) 1 | B) 4 | C) 5 | D) 6

**General shortcut:** For sums or differences of huge powers, replace every term with its unit digit. Keep all plus/minus signs and take the final result modulo 10.

**Step-by-step solution:**

1. 251^98 → 1; 21^29 → 1; 106^100 → 6.
2. 705^35 → 5; 16^4 → 6; 259 → 9.
3. Combine signs: 1+1−6+5−6+9=4.

**Answer: B) 4.**

> **Exam tip:** If the final result is negative, add 10 repeatedly until it lies between 0 and 9.

---

## 3. Set B — 20 Selected Questions from the Original Set

The parenthesised original number identifies the question in the earlier 40-question chat. Original questions without a cited source are PYQ-style practice, not date-confirmed PYQs.

**Q21. Digit reversal** (Original Q1; practice)

A two-digit number has digit sum 12. Its reverse exceeds it by 36. Find the number.

A) 39 | B) 48 | C) 57 | D) 84

**General shortcut:** For a reversed two-digit number, the absolute numerical difference is 9 times the gap between the digits. If the reverse is greater, the units digit of the original is bigger.

**Step-by-step solution:**

1. Divide the difference by 9 to get the digit gap:

   $$\text{Digit gap}=\frac{36}{9}=4$$

   Digit sum = 12.
2. Calculate the two digits:

   $$\text{Larger}=\frac{12+4}{2}=8,\qquad \text{Smaller}=\frac{12-4}{2}=4$$
3. The reversed number is greater, so place the larger digit in the units position: 48. Verify 84−48=36.

**Answer: B) 48.**

> **Exam tip:** Reverse smaller → tens digit is bigger. Reverse greater → units digit is bigger.

---

**Q22. Types of numbers** (Original Q3; practice)

Which number is irrational?

A) √49 | B) 0.333… | C) 22/7 | D) √50

**General shortcut:** Rational numbers can be written as p/q with integers p,q and q≠0. Terminating and recurring decimals are rational. The square root of a positive integer that is not a perfect square is irrational.

**Step-by-step solution:**

1. √49=7, so rational.
2. 0.333…=1/3 and 22/7 is already a ratio of integers.
3. 50 is not a perfect square; √50=5√2 is irrational.

**Answer: D) √50.**

> **Exam tip:** Check for perfect squares rather than calculating long decimal expansions.

---

**Q23. Recurring decimals** (Original Q5; practice)

Express 0.272727… as a fraction in lowest terms.

A) 2/11 | B) 27/100 | C) 3/11 | D) 3/10

**General shortcut:** A purely recurring decimal with k repeating digits equals the repeating block divided by a number made of k nines.

**Step-by-step solution:**

1. The repeated block is 27 (two digits), so denominator=99.
2. Write 27/99 and divide numerator and denominator by 9.
3. 27/99=3/11.

**Answer: C) 3/11.**

> **Exam tip:** For mixed recurring decimals, account for the non-repeating prefix; the all-nines rule is for purely recurring blocks.

---

**Q24. Prime numbers** (Original Q8; practice)

Which number is prime?

A) 91 | B) 119 | C) 143 | D) 137

**General shortcut:** To test whether n>1 is prime, divide only by primes up to √n. For MCQs, eliminate options with obvious common factors first.

**Step-by-step solution:**

1. 91=7×13; 119=7×17; 143=11×13. Eliminate A,B,C.
2. √137 lies between 11 and 12; test 2,3,5,7,11.
3. 137 is odd, digit sum=11, ends in 7, is 4 above 7×19 and 5 above 11×12. None of the primes divides it.

**Answer: D) 137.**

> **Exam tip:** Do not test numbers greater than √n. A composite number must have at least one prime factor at or below √n.

---

**Q25. Missing digits** (Original Q11; 14 September 2021, slot 1, reported) [S9]

The five-digit number 776xy is divisible by 3, 7 and 11. Find 5x+3y.

A) 13 | B) 21 | C) 23 | D) 26

**General shortcut:** A number divisible by 3,7,11 must be divisible by their LCM. Since these are distinct primes, LCM=3×7×11=231. For a fixed prefix, start with the largest possible number.

**Step-by-step solution:**

1. Largest candidate is 77699. Divide by 231: 231×3=693, remainder 83 from 776; bring down 9 to get 839. 231×3=693, remainder 146; bring down 9 to get 1469. 231×6=1386, remainder 83.
2. Therefore 77699=231×336+83. Subtract 83 → 77616. The interval 77600–77699 contains only one such multiple.
3. Read x=1 and y=6; 5x+3y=5+18=23.

**Answer: C) 23.**

> **Exam tip:** For a missing suffix, find the greatest multiple at or below the maximum candidate, then check it is in range.

---

**Q26. Divisibility by 99** (Original Q12; 12 September 2021, slot 1, reported) [S10]

A nine-digit number 807x6y9z8 is divisible by 99. Determine √(x+y+z).

A) 4 | B) 3√3 | C) 6 | D) √5

**General shortcut:** Since 99=9×11 and 9,11 are coprime, the number must satisfy both divisibility tests. Group unknown digits into a single sum whenever possible.

**Step-by-step solution:**

1. Let s=x+y+z. Odd-position digits sum to 8+7+6+9+8=38; even-position digits sum to s.
2. Divisibility by 11: 38−s must be a multiple of 11. Since 0≤s≤27, possible s are 5,16,27.
3. Divisibility by 9: total=38+s must be divisible by 9. Only s=16 gives 54, so √s=4.

**Answer: A) 4.**

> **Exam tip:** Do not solve all three unknown digits when only their sum is requested.

---

**Q27. Large repeated digits** (Original Q15; practice)

A 40-digit number consists of 20 consecutive copies of 37. Find its remainder upon division by 9.

A) 0 | B) 2 | C) 4 | D) 7

**General shortcut:** For divisibility or remainder questions involving 3 or 9, any integer has the same remainder as its digit sum.

**Step-by-step solution:**

1. The 40-digit number consists of 20 blocks of 37.
2. One block has digit sum 3+7=10. Total digit sum=20×10=200.
3. 200=9×22+2, so remainder=2.

**Answer: B) 2.**

> **Exam tip:** Avoid writing the entire 40-digit number or performing long division.

---

**Q28. Count common multiples** (Original Q16; 21 August 2023, slot 2, reported) [S11]

Count the integers between 6000 and 8000 divisible by all of 40, 48, 60 and 72.

A) 2 | B) 3 | C) 5 | D) 4

**General shortcut:** Numbers divisible by several divisors are multiples of their LCM. To count multiples in an inclusive interval [L,U], subtract floor((L−1)/d) from floor(U/d).

**Step-by-step solution:**

1. 40=2³×5; 48=2⁴×3; 60=2²×3×5; 72=2³×3². LCM=2⁴×3²×5=720.
2. First multiple above 6000: 720×9=6480. Continue: 7200,7920; next=8640, outside range.
3. There are 3 valid multiples. Equivalently floor(8000/720)−floor(5999/720)=11−8=3.

**Answer: B) 3.**

> **Exam tip:** Use floor counts for large intervals; list the multiples only when there are a few.

---

**Q29. Count multiples of either divisor** (Original Q17; practice)

How many integers from 1 to 240 are divisible by 8 or 12, including common multiples?

A) 30 | B) 50 | C) 40 | D) 45

**General shortcut:** For questions asking divisibility by A OR B, use inclusion–exclusion: Count(A)+Count(B)−Count(LCM). Common multiples are otherwise counted twice.

**Step-by-step solution:**

1. Count multiples of 8: 240/8=30.
2. Count multiples of 12: 240/12=20.
3. LCM(8,12)=24 (12×2). There are 240/24=10 common multiples.
4. Combine the counts and subtract the overlap:

   $$30+20-10=40$$

**Answer: C) 40.**

> **Exam tip:** If the question says exactly one divisor (not both), subtract the overlap twice.

---

**Q30. HCF/LCM pairs** (Original Q24; practice)

Two positive integers have HCF 8 and LCM 1680. Count their distinct unordered pairs.

A) 4 | B) 6 | C) 8 | D) 16

**General shortcut:** If HCF=h and LCM=L, the reduced numbers are coprime and multiply to L/h. Every distinct prime-power block must belong to exactly one reduced number. With k≥1 prime blocks, unordered pair count=2^(k−1).

**Step-by-step solution:**

1. L/h=1680/8=210=2×3×5×7.
2. There are 4 distinct prime blocks. Each can go to either reduced number, giving 2⁴ ordered assignments.
3. Swap order does not create a new unordered pair: 16/2=8.

**Answer: C) 8.**

> **Exam tip:** Count distinct prime factors, not total exponents. If L=h, there is only (h,h).

---

**Q31. Exponent equation** (Original Q25; 13 September 2021, slot 2, reported) [S12]

Find x:

$$16^{10}\times2^x=8^8\times32^4$$

A) 5 | B) 2 | C) 4 | D) 3

**General shortcut:** For equations involving different powers, convert each base to a common prime base and compare the exponents.

**Step-by-step solution:**

1. 16=2⁴; 8=2³; 32=2⁵.
2. Left side=2^(40+x). Right side=2^(24+20)=2^44.
3. Equate exponents: 40+x=44 → x=4.

**Answer: C) 4.**

> **Exam tip:** Never evaluate huge powers when the bases are powers of the same integer.

---

**Q32. Remainder of large power** (Original Q28; 13 September 2021, slot 2, reported) [S12]

Evaluate the remainder of 13^83 divided by 11.

A) 6 | B) 3 | C) 8 | D) 5

**General shortcut:** For a large power modulo m, reduce the base first, then look for a short cycle that returns to 1.

**Step-by-step solution:**

1. 13 mod 11=2, so evaluate 2^83 mod 11.
2. 2⁵=32≡−1 mod 11; squaring gives 2¹⁰≡1 mod 11.
3. 83=10×8+3. The cycle leaves 2³=8, so the remainder is 8.

**Answer: C) 8.**

> **Exam tip:** The source key lists 3, but modular calculation proves 8. Exponent remainder 3 is not the final answer.

---

**Q33. Modular expression** (Original Q30; practice)

If n leaves remainder 4 on division by 9, find the remainder of n²+3n+5 upon division by 9.

A) 3 | B) 5 | C) 6 | D) 8

**General shortcut:** When an expression contains only integer sums, differences, products and nonnegative powers, replace each variable by its remainder before evaluation.

**Step-by-step solution:**

1. n≡4 mod 9.
2. Replace n by 4: 4²+3×4+5=16+12+5=33.
3. 33=9×3+6, so remainder=6.

**Answer: C) 6.**

> **Exam tip:** Reduce after each operation if the intermediate number becomes large.

---

**Q34. Perfect square by division** (Original Q31; TCS preparation bank) [S13]

Find the smallest positive integer by which 2088 must be divided to obtain an integer perfect square.

A) 58 | B) 20 | C) 28 | D) 29

**General shortcut:** For a positive integer to be a perfect square, every prime exponent must be even. For minimum division, remove one copy of each prime with an odd exponent.

**Step-by-step solution:**

1. 2088=8×261=2³×3²×29.
2. The odd exponents are 3 for prime 2 and 1 for prime 29. Remove one of each.
3. Required divisor=2×29=58. Check 2088/58=36=6².

**Answer: A) 58.**

> **Exam tip:** For multiplication to a square, the same odd-exponent primes must be supplied instead of removed.

---

**Q35. Perfect cube by multiplication** (Original Q32; practice)

Find the smallest positive integer multiplier that makes 756 a perfect cube.

A) 42 | B) 49 | C) 98 | D) 126

**General shortcut:** A perfect cube has every prime exponent divisible by 3. Multiply by the smallest factor that completes each exponent to the next multiple of 3.

**Step-by-step solution:**

1. 756=2²×3³×7¹.
2. 2² needs one extra 2; 3³ is complete; 7¹ needs two extra 7s.
3. Multiply the missing factors: 2×7²=98. Check 756×98=74088=42³.

**Answer: C) 98.**

> **Exam tip:** The missing exponent is (3−e mod 3) mod 3, so an exponent already divisible by 3 needs no extra factor.

---

**Q36. Series** (Original Q34; practice)

Find the sum of the first 35 positive even integers.

A) 1225 | B) 1190 | C) 1260 | D) 1296

**General shortcut:** The first n positive even numbers are 2,4,…,2n. Their sum is twice 1+2+…+n, or n(n+1).

**Step-by-step solution:**

1. Here n=35.
2. Sum=35×36.
3. Calculate mentally: 35×(30+6)=1050+210=1260.

**Answer: C) 1260.**

> **Exam tip:** Remember three forms: natural n(n+1)/2, odd n², and even n(n+1).

---

**Q37. Algebraic identity** (Original Q35; 12 September 2021, slot 3, reported) [S14]

Simplify:

$$\frac{216^2+216\times194+194^2}{216^3-194^3}$$

A) 1/11 | B) 2/11 | C) 1/22 | D) 1/33

**General shortcut:** Recognise the identity a³−b³=(a−b)(a²+ab+b²). If the numerator matches the quadratic factor, cancel it before calculating.

**Step-by-step solution:**

1. Set a=216 and b=194. The numerator is a²+ab+b².
2. The denominator is (a−b)(a²+ab+b²); cancel the common nonzero factor.
3. The expression becomes 1/(216−194)=1/22.

**Answer: C) 1/22.**

> **Exam tip:** Look for algebraic identities before expanding squares or cubes.

---

**Q38. Counting factors** (Original Q36; practice)

How many positive factors does 1260 have?

A) 24 | B) 30 | C) 36 | D) 48

**General shortcut:** For N=p₁^a₁×p₂^a₂×…, the number of positive divisors is the product of (exponent+1) for every prime.

**Step-by-step solution:**

1. 1260=126×10=2²×3²×5×7.
2. Exponent choices: for 2 there are 3; for 3 there are 3; for 5 and 7 each has 2.
3. Total factors=3×3×2×2=36.

**Answer: C) 36.**

> **Exam tip:** Include exponent 0 in each count; that is why we add 1.

---

**Q39. Trailing zeros of a product** (Original Q39; 2026 preparation bank) [S8]

Find the number of trailing zeros of:

$$(3^{123}-3^{122}-3^{121})(2^{121}-2^{120}-2^{119})$$

A) 1 | B) 0 | C) 119 | D) 120

**General shortcut:** Trailing zeros of an integer product equal the smaller exponent of prime factors 2 and 5. Factor out the smallest common power before simplifying.

**Step-by-step solution:**

1. First bracket = 3^121(3²−3−1)=5×3^121.
2. Second bracket = 2^119(2²−2−1)=2^119.
3. The product has 119 factors of 2 but only one factor of 5. min(119,1)=1 trailing zero.

**Answer: A) 1.**

> **Exam tip:** For a product involving subtraction, factor each bracket before counting prime factors.

---

**Q40. Successive division** (Original Q40; TCS preparation bank) [S13]

Successively dividing a positive integer by 5, 2 and 3 gives remainders 0, 1 and 2. If instead divided successively by 2, 3 and 5, what remainders result? Each step divides the preceding quotient.

A) 1, 2, 3 | B) 1, 0, 4 | C) 0, 1, 2 | D) 1, 1, 4

**General shortcut:** Successive division uses each previous quotient, not the original number. Reconstruct N from the last remainder backwards: N=a[b(ck+r₃)+r₂]+r₁.

**Step-by-step solution:**

1. N=5[2(3k+2)+1]+0=30k+25. All candidates differ by multiples of 30.
2. Use the smallest candidate, 25. Divide by 2: quotient 12, remainder 1. Divide 12 by 3: quotient 4, remainder 0.
3. Divide 4 by 5: quotient 0, remainder 4. The three remainders are 1,0,4; adding 30k changes only the final quotient.

**Answer: B) 1, 0, 4.**

> **Exam tip:** When the new order uses the same divisors, a convenient representative modulo their product is enough.

---

## 4. Answer Key (Check after attempting)

| Q | Option | Answer | Q | Option | Answer |
|---:|:---:|---|---:|:---:|---|
| 1 | C | 184 | 21 | B | 48 |
| 2 | A | 78 | 22 | D | √50 |
| 3 | B | 47.6 | 23 | C | 3/11 |
| 4 | C | 81.9 | 24 | D | 137 |
| 5 | D | 174 | 25 | C | 23 |
| 6 | B | 3 | 26 | A | 4 |
| 7 | C | 270 | 27 | B | 2 |
| 8 | D | 1200 | 28 | B | 3 |
| 9 | D | 12 | 29 | C | 40 |
| 10 | A | 5 | 30 | C | 8 |
| 11 | A | 216 | 31 | C | 4 |
| 12 | D | 423 | 32 | C | 8 |
| 13 | B | 324 | 33 | C | 6 |
| 14 | C | 111 | 34 | A | 58 |
| 15 | A | 1567 | 35 | C | 98 |
| 16 | C | 4 | 36 | C | 1260 |
| 17 | B | 4/7 | 37 | C | 1/22 |
| 18 | C | 7 | 38 | C | 36 |
| 19 | C | 24 | 39 | A | 1 |
| 20 | B | 4 | 40 | B | 1, 0, 4 |

---

## Bonus worked examples — the two additional patterns from your examples (not counted in 40)

### Consecutive odd numbers

**Question:** The average of five consecutive odd numbers is 27. Find the sum of the largest number and the average. (Reported in a 2023–2024 preparation compilation.)

A) 63 | B) 58 | C) 61 | D) 62

**General shortcut:** For equally spaced numbers, the average is the central value. If the count is odd, it is the exact middle term; if even, it lies halfway between the two middle terms. The largest number = Average + (n−1)d/2, where d is the common difference.

1. There are 5 numbers, so the third (middle) number is 27.
2. Consecutive odd numbers increase by 2 each step. Jump two steps forward from the middle: 27+2×2=31.
3. Add largest and average: 31+27=58.

**Answer: B) 58.**

> **Super shortcut:** For n consecutive odd or even numbers, largest = Average + (n−1). Here 27+4=31.

Source: [Talent Battle numerical ability questions](https://talentbattle.in/tcs/numerical-ability).

### Decimal simplification

**Question:** Evaluate the expression below (reported, 12 September 2021, slot 3 [S14]).

$$\frac{0.0217\times3.18}{0.0053\times15.5\times0.7}$$

A) 1.2 | B) 0.12 | C) 12 | D) 0.012

**General shortcut:** Count decimal places across all multiplied factors in the numerator and denominator. When the sums are equal, remove all decimal points directly. If they differ, account for the remaining power of 10.

1. Numerator contains 4+2=6 decimal places; denominator contains 4+1+1=6 decimal places. Cancel the scaling factors.

   $$\frac{217\times318}{53\times155\times7}$$

2. Cancel common factors before multiplication: 217=7×31, 318=53×6 and 155=5×31.

   $$\frac{7\times31\times53\times6}{53\times5\times31\times7}=\frac65$$

3. Convert 6/5 to decimal: 1.2.

**Answer: A) 1.2.**

> **Exam tip:** Count decimal places and factor small integers before multiplying; this often turns the entire problem into a single-digit fraction.

---

## 7. Sources and Provenance

Referenced sources from the earlier research; the questions have been expressed in concise mathematical form rather than copied verbatim.

- **S1:** [15 March 2025, shift 1 — memory-based analysis](https://www.studocu.com/in/document/jawaharlal-nehru-technological-university-hyderabad-college-of-engineering-sultanpur/information-technology/nli-tcs-nqt-2025-march-15-exam-shift-01-analysis-solutions/130782136)
- **S2:** [9 April 2025 — memory-based analysis](https://www.scribd.com/document/855619304/TCSNQT09APRIL2025)
- **S3:** [20–21 March 2026 aptitude paper discussion (CVCORP)](https://www.youtube.com/watch?v=UtPBQYqytl8) and [discussion summary](https://aishorty.com/articles/8a7fcc81-59bf-46c6-86a7-592371c0875c); the review contains recollections and pattern examples.
- **S4:** [Daily Recruitment — 2025 aptitude question bank](https://www.dailyrecruitment.in/tcs-nqt-cognitive-skills-aptitude-questions-answers/)
- **S5:** [GeeksforGeeks — 2026 HCF and LCM practice](https://www.geeksforgeeks.org/quizzes/tcs-nqt-2026-time-and-work-hcf-lcm/)
- **S6:** [BharatNQT numerical ability practice bank](https://bharatnqt.com/tcs-nqt-numerical-ability-previous-year-questions/) — pattern-based, not official exam papers.
- **S7:** [2025–2026 aptitude practice compilation](https://www.scribd.com/document/1024038339/TCS-NQT-Top25-Aptitude-2025-2026)
- **S8:** [GeeksforGeeks — 2026 number system practice](https://www.geeksforgeeks.org/quizzes/tcs-nqt-2026-pyq-apitude-number-system/)
- **S9:** [14 September 2021, slot 1 — reported paper](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-14th-September-2021-Slot-1-Question-Paper.pdf)
- **S10:** [12 September 2021, slot 1 — reported paper](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-12th-September-2021-Slot-1-Question-Paper.pdf)
- **S11:** [2023 papers, including 21 August, slot 2 — reported compilation](https://backend.talentd.in/wp-content/uploads/2024/11/TCS_NQT_Previous_Year_Papers_with_Solutions_by_Placement_Lelo.pdf#page=145)
- **S12:** [13 September 2021, slot 2 — reported paper](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-13th-September-2021-Slot-2-Question-Paper.pdf)
- **S13:** [PrepInsta — Number System practice](https://prepinsta.com/tcs-nqt/placement-papers/aptitude-questions/number-system/quiz-1/)
- **S14:** [12 September 2021, slot 3 — reported paper](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-12th-September-2021-Slot-3-Question-Paper.pdf)

> TCS NQT preparation banks may include older, adapted or original questions even if their titles mention a particular year. Use this guide for application and speed, not as a guarantee that any exact question will repeat.