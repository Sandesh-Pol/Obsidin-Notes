# TCS NQT – HCF and LCM Complete Notes

> **Subject:** Quantitative Aptitude | **Topic:** Number System – HCF & LCM  
> **Goal:** Learn concepts, recognise question patterns, solve quickly and revise before the exam.  
> **Preparation level:** Foundation to advanced aptitude.

---

## Table of Contents

1. [Fundamentals: factors, multiples and divisibility](#1-fundamentals-factors-multiples-and-divisibility)
2. [HCF and LCM: how to choose](#2-hcf-and-lcm-how-to-choose)
3. [Methods for calculating HCF and LCM](#3-methods-for-calculating-hcf-and-lcm)
4. [Important properties and shortcuts](#4-important-properties-and-shortcuts)
5. [Product relation and missing numbers](#5-product-relation-and-missing-numbers)
6. [Co-prime numbers, ratios, sums and differences](#6-co-prime-numbers-ratios-sums-and-differences)
7. [HCF and LCM of fractions](#7-hcf-and-lcm-of-fractions)
8. [HCF and LCM of decimals](#8-hcf-and-lcm-of-decimals)
9. [Maximum identical groups](#9-maximum-identical-groups)
10. [Equal lengths, tiles and cubical blocks](#10-equal-lengths-tiles-and-cubical-blocks)
11. [Repeating events, bells, trains and runners](#11-repeating-events-bells-trains-and-runners)
12. [Wheels and gears](#12-wheels-and-gears)
13. [Common multiples within a range](#13-common-multiples-within-a-range)
14. [Least addition or subtraction](#14-least-addition-or-subtraction)
15. [Remainder-based LCM problems](#15-remainder-based-lcm-problems)
16. [Remainder-based HCF problems](#16-remainder-based-hcf-problems)
17. [Number of common divisors](#17-number-of-common-divisors)
18. [Number of pairs with given HCF and LCM](#18-number-of-pairs-with-given-hcf-and-lcm)
19. [Quick revision formula sheet](#19-quick-revision-formula-sheet)
20. [Common mistakes and exam approach](#20-common-mistakes-and-exam-approach)
21. [Practice questions](#21-practice-questions)
22. [Answer key and short solutions](#22-answer-key-and-short-solutions)

---

## 1. Fundamentals: factors, multiples and divisibility

### 1.1 Factors

A **factor** of a positive integer is a positive integer that divides it exactly.

Example: Factors of 24 are 1, 2, 3, 4, 6, 8, 12 and 24.

- 1 is a factor of every positive integer.
- Every positive integer is a factor of itself.
- Every factor is less than or equal to the original positive integer.

### 1.2 Multiples

A positive multiple of a number is obtained by multiplying it by 1, 2, 3, ... .

Example: Multiples of 6 are 6, 12, 18, 24, 30, ... .

### 1.3 Prime, composite and co-prime numbers

| Concept | Meaning | Examples |
|---|---|---|
| Prime | Exactly two positive factors | 2, 3, 5, 7, 11 |
| Composite | More than two positive factors | 4, 6, 8, 9, 12 |
| Co-prime | Two integers whose HCF is 1 | 8 and 9; 14 and 25 |

**Remember:** 1 is neither prime nor composite. Co-prime numbers do not have to be prime themselves.

### 1.4 Division formula

$$
N = dq + r, \qquad 0 \le r < d
$$

- $N$: dividend, $d$: positive divisor, $q$: quotient, $r$: remainder.
- Exact divisibility means $r=0$.
- If a remainder is given, $N-r$ is divisible by $d$.

### 1.5 Quick divisibility rules

| Divisor | Test |
|---|---|
| 2 | Last digit is even |
| 3 | Sum of digits is divisible by 3 |
| 4 | Last two digits form a multiple of 4 |
| 5 | Last digit is 0 or 5 |
| 6 | Divisible by both 2 and 3 |
| 8 | Last three digits form a multiple of 8 |
| 9 | Sum of digits is divisible by 9 |
| 10 | Last digit is 0 |
| 11 | Difference between alternating digit sums is 0 or a multiple of 11 |
| 12 | Divisible by both 3 and 4 |
| 15 | Divisible by both 3 and 5 |

Use these tests to factor numbers faster and eliminate incorrect MCQ options.

---

## 2. HCF and LCM: how to choose

### Highest Common Factor (HCF)

Also called **GCD (Greatest Common Divisor)**. It is the largest positive integer that divides all the given integers exactly.

Example: Common factors of 12 and 18 are 1, 2, 3 and 6. Therefore, HCF = **6**.

### Least Common Multiple (LCM)

It is the smallest positive integer that is divisible by all the given positive integers.

Example: Multiples of 6 are 6, 12, 18, 24, ... . Multiples of 8 are 8, 16, 24, ... . Therefore, LCM = **24**.

### Recognition table

| Question pattern | Use |
|---|---|
| Maximum number of identical groups without leftovers | HCF |
| Largest equal measuring container, piece or tile side | HCF |
| Greatest divisor that divides several numbers | HCF |
| Greatest divisor leaving stated remainders | HCF of adjusted numbers |
| Smallest total divisible by several group sizes | LCM |
| Bells, buses or runners coincide at the starting point | LCM |
| Minimum distance for complete wheel rotations | LCM |
| Least or greatest common multiple within a range | LCM followed by a range calculation |
| Number leaving the same specified remainder for several divisors | LCM followed by remainder adjustment |

> **Golden rule:** If the answer must divide all the given numbers, think HCF. If the given numbers must divide the answer, think LCM. Do not choose solely by the words “greatest” or “least”.

---

## 3. Methods for calculating HCF and LCM

### Method 1: Listing (small numbers only)

Find HCF and LCM of 4 and 10.

- Factors of 4: 1, 2, 4; factors of 10: 1, 2, 5, 10.
- Greatest common factor = **2**.
- Multiples of 4: 4, 8, 12, 16, 20; multiples of 10: 10, 20.
- Least common multiple = **20**.

### Method 2: Prime factorisation

Write every number as a product of prime powers.

- **HCF:** take the minimum exponent of every prime common to all numbers (a missing prime has exponent zero).
- **LCM:** take the maximum exponent of every prime appearing in any number.

**Example:** Find HCF and LCM of 24 and 36.

$$
24=2^3\times3,\qquad 36=2^2\times3^2
$$

| Prime | In 24 | In 36 | HCF exponent | LCM exponent |
|---|---:|---:|---:|---:|
| 2 | 3 | 2 | 2 | 3 |
| 3 | 1 | 2 | 1 | 2 |

$$
\boxed{HCF=2^2\times3=12}
$$

$$
\boxed{LCM=2^3\times3^2=72}
$$

**Example with three numbers:** 15, 20 and 24.

- 15 = 3 × 5; 20 = 2² × 5; 24 = 2³ × 3.
- No prime divides all three, so HCF = **1**.
- LCM = 2³ × 3 × 5 = **120**.

### Method 3: Ladder/division method

For LCM, divide by a prime that divides at least one current number. Carry down non-divisible numbers unchanged. Continue until all become 1.

Find LCM of 12, 18 and 30.

| Prime divisor | First | Second | Third |
|---:|---:|---:|---:|
| 2 | 12 | 18 | 30 |
| 2 | 6 | 9 | 15 |
| 3 | 3 | 9 | 15 |
| 3 | 1 | 3 | 5 |
| 5 | 1 | 1 | 5 |
| — | 1 | 1 | 1 |

LCM = 2 × 2 × 3 × 3 × 5 = **180**.

For HCF, divide only by factors that divide **all** the current numbers; stop when no common prime remains. For 12, 18 and 30, the common divisions are by 2 and then 3, so HCF = **6**.

### Method 4: Euclidean algorithm (best for large HCF calculations)

Divide the larger number by the smaller. Replace the pair with the previous divisor and remainder until the remainder is zero. The last nonzero divisor is the HCF.

**Example:** HCF of 396 and 252.

$$
\begin{aligned}
396 &=252\times1+144\\
252 &=144\times1+108\\
144 &=108\times1+36\\
108 &=36\times3+0
\end{aligned}
$$

**HCF = 36.**

For three or more numbers, combine two at a time:

$$
HCF(a,b,c)=HCF(HCF(a,b),c)
$$

The same pairwise rule works for LCM.

### Method selection

| Situation | Recommended approach |
|---|---|
| Small numbers | Listing or mental calculation |
| Several numbers with easy prime factors | Ladder or prime factorisation |
| Large values | Euclidean algorithm for HCF, then product relation for LCM of two |
| One number divides all others / one is a multiple of all others | Inspect first; direct shortcut |

---

## 4. Important properties and shortcuts

For positive integers $a,b$ and HCF $h$, LCM $L$:

1. $h\le\min(a,b)$ and $L\ge\max(a,b)$.
2. HCF divides each given number; each given number divides the LCM.
3. HCF always divides LCM.
4. If $a$ divides $b$, HCF = $a$ and LCM = $b$.
5. If $a=b$, HCF = LCM = $a$.
6. If $a,b$ are co-prime, HCF = 1 and LCM = $ab$.
7. Consecutive positive integers always have HCF 1.
8. If one number is 1, HCF = 1 and LCM is the other number.
9. Scaling: $HCF(ka,kb)=k\,HCF(a,b)$ and $LCM(ka,kb)=k\,LCM(a,b)$, for positive integer $k$.
10. HCF of a pair does not change when one number is replaced by the difference: $HCF(a,b)=HCF(a,b-a)$ for $b>a$.
11. For multiple pairwise co-prime numbers, LCM is their product. A group HCF of 1 alone is not sufficient.

**Examples:**

- HCF(14, 70) = **14**, LCM = **70**.
- HCF(8, 15) = **1**, LCM = **120**.
- HCF(6, 10, 15) = 1, but LCM = **30**, not 900 (they are not pairwise co-prime).

---

## 5. Product relation and missing numbers

For exactly **two positive integers**:

$$
\boxed{a\times b=HCF(a,b)\times LCM(a,b)}
$$

| Find | Formula |
|---|---|
| Missing second number | $b=hL/a$ |
| HCF | $h=ab/L$ |
| LCM | $L=ab/h$ |

**Example:** The HCF is 18, LCM is 630, and one number is 90. Find the other.

$$
b=\frac{18\times630}{90}=\frac{630}{5}=\boxed{126}
$$

**Shortcut:** Cancel before multiplying.

### Checking whether given values are possible

- Given HCF $h$ and LCM $L$, a pair exists exactly when $h$ divides $L$.
- Given product $P$ and HCF $h$, $L=P/h$ must be a positive integer divisible by $h$ (equivalently, $h^2$ divides $P$).
- If one original number $a$ is also given, check that the calculated second number is an integer and that both numbers actually have the stated HCF and LCM.

**Example:** Product = 31,104; HCF = 24.

$$
L=31104/24=1296
$$

1296 is divisible by 24, so the values are possible. One pair is 24 and 1296.

> Do not apply the two-number product formula directly to three or more numbers.

---

## 6. Co-prime numbers, ratios, sums and differences

### 6.1 Reduced forms

If two numbers have HCF $h$, write:

$$
a=hx,\quad b=hy,\quad HCF(x,y)=1
$$

Then:

$$
L=hxy,\qquad xy=\frac{L}{h}
$$

### 6.2 Ratio and HCF given

For a reduced ratio $x:y$, the numbers are $hx$ and $hy$.

**Example:** Two numbers are in the ratio 4:6, and their HCF is 15.

1. Reduce 4:6 to 2:3.
2. Numbers = 15 × 2 and 15 × 3 = **30 and 45**.
3. LCM = 15 × 2 × 3 = **90**.

### 6.3 Ratio and LCM given

For a reduced two-number ratio $x:y$:

$$
h=\frac{L}{xy}
$$

**Example:** Ratio = 3:5; LCM = 180.

HCF = 180/(3 × 5) = 12. Numbers = **36, 60**.

### 6.4 Ratio of three or more numbers

Reduce the whole ratio by the HCF of its parts. If the ratio is $x:y:z$ with group HCF 1:

$$
a=hx,\ b=hy,\ c=hz;\quad L=h\times LCM(x,y,z)
$$

**Example:** Ratio 2:3:5; HCF = 14.

The numbers are 28, 42 and 70. LCM = 14 × 30 = **420**.

### 6.5 HCF and sum/difference

If HCF is $h$ and sum is $S$, then $x+y=S/h$. If difference is $D$, then $|x-y|=D/h$.

Use any other given conditions to determine co-prime reduced forms.

**Example:** HCF = 12; sum = 180; the reduced forms are consecutive.

- $x+y=180/12=15$.
- The consecutive values are 7 and 8.
- Numbers = **84 and 96**.

**Example:** HCF = 6, LCM = 144, find the pair whose difference is smallest.

- $xy=144/6=24$.
- Co-prime factor pairs: (1,24), (3,8).
- The closer pair is (3,8), giving **18 and 48**.

**Shortcut:** When a pair must have the minimum sum or difference for fixed HCF and LCM, look for the closest co-prime factor pair of $L/h$.

---

## 7. HCF and LCM of fractions

**Always reduce every positive fraction to its lowest terms first.**

$$
\boxed{HCF=\frac{HCF(\text{numerators})}{LCM(\text{denominators})}}
$$

$$
\boxed{LCM=\frac{LCM(\text{numerators})}{HCF(\text{denominators})}}
$$

For positive rational numbers, the HCF divides each fraction with an integer quotient; the LCM is an integer multiple of every fraction.

**Example:** Find HCF and LCM of 2/3, 5/6 and 7/9.

- HCF of numerators = HCF(2,5,7) = 1.
- LCM of denominators = LCM(3,6,9) = 18.
- **Fraction HCF = 1/18.**
- LCM of numerators = LCM(2,5,7) = 70.
- HCF of denominators = HCF(3,6,9) = 3.
- **Fraction LCM = 70/3.**

**Memory trick:** For HCF, use HCF on top and LCM below. For LCM, use LCM on top and HCF below.

---

## 8. HCF and LCM of decimals

1. Count the maximum number of decimal places $d$.
2. Multiply **every** value by $10^d$.
3. Calculate integer HCF or LCM.
4. Divide the answer by $10^d$.

**Example:** Find HCF and LCM of 1.2, 1.8 and 3.0.

Multiply each by 10 to get 12, 18, 30.

- HCF = 6, so actual HCF = 6/10 = **0.6**.
- LCM = 180, so actual LCM = 180/10 = **18**.

**Example with unequal decimal places:** Find HCF of 0.24, 1.2 and 0.36.

Multiply all by 100: 24, 120, 36. HCF = 12. Answer = **0.12**.

---

## 9. Maximum identical groups

When several types of objects must be divided into the maximum number of identical groups with no leftovers:

$$
\text{Maximum groups}=HCF(\text{all quantities})
$$

$$
\text{Each item per group}=\frac{\text{original item quantity}}{\text{number of groups}}
$$

**Example:** Make the maximum identical kits with 84 sensors, 126 relays and 210 fuses.

- HCF(84,126,210) = **42 kits**.
- Each kit: 84/42 = 2 sensors, 126/42 = 3 relays, 210/42 = 5 fuses.
- Total components per kit = 2 + 3 + 5 = **10**.

**Question trap:** Maximum kits and total items per kit are different answers. Calculate exactly what is requested.

---

## 10. Equal lengths, tiles and cubical blocks

### 10.1 Longest equal pieces

$$
\text{Maximum piece length}=HCF(\text{lengths})
$$

$$
\text{Total pieces}=\sum\frac{\text{individual length}}{\text{piece length}}
$$

**Example:** Ropes measuring 9.6 m, 14.4 m and 16.8 m are cut without waste.

- Convert to 96, 144, 168 tenths of a metre.
- HCF = 24; longest piece = **2.4 m**.
- Total pieces = 4 + 6 + 7 = **17**.

If asked for the number of individual cuts and each rope is cut separately, cuts = total pieces − original number of ropes. Here, 17 − 3 = **14 cuts**.

### 10.2 Largest square tile

$$
s=HCF(\text{length, breadth})
$$

$$
\text{Number of tiles}=\frac{\text{length}}{s}\times\frac{\text{breadth}}{s}
$$

**Example:** Floor = 8.4 m × 6 m.

- HCF(84,60)/10 = **1.2 m** (largest tile side).
- Tile count = 7 × 5 = **35**.

### 10.3 Largest cube inside a cuboid (exact packing)

For a cuboid of dimensions $l,b,h$:

$$
s=HCF(l,b,h),\quad \text{cubes}=\frac{lbh}{s^3}
$$

**Example:** A 24 cm × 36 cm × 60 cm cuboid is divided into largest equal cubes.

HCF = 12 cm. Cubes = 2 × 3 × 5 = **30**.

**Important:** Convert measurements to the same unit before calculating.

---

## 11. Repeating events, bells, trains and runners

When repeated events begin together:

$$
\boxed{\text{Next common interval}=LCM(\text{individual intervals})}
$$

### 11.1 Bells, buses and lights

**Example:** Buses leave every 18, 24 and 30 minutes, starting together at 8:00 a.m.

LCM = 360 minutes = 6 hours. They next depart together at **2:00 p.m.**

### 11.2 Circular tracks

**Example:** Three runners complete one lap in 48, 60 and 72 seconds.

LCM = 2⁴ × 3² × 5 = 720 seconds = **12 minutes**.

This gives their next simultaneous return to the **starting line**, not necessarily their first meeting elsewhere on the track. A meeting at any point is a relative-speed problem.

### 11.3 Counting occurrences

Let the common interval be $L$, and elapsed observation time be $T$.

- Count after the starting moment, up to and including $T$: $\lfloor T/L\rfloor$.
- Count including the starting moment and endpoint: $\lfloor T/L\rfloor+1$.
- $n$th occurrence including the start: start time + $(n-1)L$.
- $n$th recurrence after the start: start time + $nL$.

**Example:** Trains leave every 20, 30 and 45 minutes, first together at 6:00 a.m.

LCM = 180 minutes = 3 hours.

| Occurrence | Time |
|---:|---|
| 1st | 6:00 a.m. |
| 2nd | 9:00 a.m. |
| 3rd | 12:00 noon |
| 4th | 3:00 p.m. |

### 11.4 Different starting times (advanced)

If two events begin at different times, do not simply add the LCM to one starting time. First find a simultaneous occurrence satisfying both schedules. Thereafter, common events repeat every LCM of their intervals.

Example: One bell rings at minute 0 and every 6 minutes; another starts at minute 2 and rings every 8 minutes. First common ringing is at **minute 18** (18 is divisible by 6 and 18 − 2 is divisible by 8). They next coincide 24 minutes later, at minute 42.

---

## 12. Wheels and gears

### 12.1 Complete wheel rotations

Distance covered in one full rotation = circumference.

$$
\text{Least common distance}=LCM(\text{circumferences})
$$

$$
\text{Rotations}=\frac{\text{common distance}}{\text{circumference}}
$$

**Example:** Wheel circumferences = 1.5 m and 2 m.

LCM(15,20)/10 = **6 m**. Rotation counts: **4 and 3**.

### 12.2 Gears with marked teeth

If two marked teeth initially touch and gears mesh normally, the number of tooth engagements until the marked teeth next touch is the LCM of the gear tooth counts.

**Example:** Gears have 24 and 36 teeth.

LCM = 72 tooth engagements. Rotations of the smaller gear = 72/24 = **3**; larger gear = 72/36 = **2**.

---

## 13. Common multiples within a range

Let $L$ be the LCM of the given integers. Every positive common multiple is $kL$ for a positive integer $k$.

| Requirement | Formula |
|---|---|
| Least multiple at or above $A$ | $L\lceil A/L\rceil$ |
| Greatest multiple at or below $B$ | $L\lfloor B/L\rfloor$ |
| Greatest multiple strictly below integer $B$ | $L\lfloor(B-1)/L\rfloor$ |
| Least multiple strictly above integer $A$ | $L(\lfloor A/L\rfloor+1)$ |
| Count common multiples from $A$ through $B$ (inclusive, positive integers) | $\lfloor B/L\rfloor-\lfloor(A-1)/L\rfloor$ |

Here, floor means round down and ceiling means round up.

### 13.1 Least four-digit number divisible by given integers

**Example:** Find the least four-digit number divisible by 18 and 24.

1. LCM = 72.
2. Smallest four-digit number = 1000.
3. 1000 = 72 × 13 + 64.
4. Add 72 − 64 = 8.

**Answer: 1008.**

### 13.2 Greatest number below a limit

**Example:** Greatest number less than 1000 divisible by 16 and 24.

LCM = 48. 1000 = 48 × 20 + 40. Answer = 1000 − 40 = **960**.

If the limit itself is divisible by the LCM and the wording says “less than”, subtract one full LCM.

### 13.3 Count divisible numbers

**Example:** How many three-digit numbers are divisible by both 12 and 15?

LCM = 60. Count from 100 to 999:

$$
\lfloor999/60\rfloor-\lfloor99/60\rfloor=16-1=\boxed{15}
$$

### 13.4 Digit limits

| Digits | Smallest number | Largest number |
|---:|---:|---:|
| 2 | 10 | 99 |
| 3 | 100 | 999 |
| 4 | 1000 | 9999 |
| 5 | 10000 | 99999 |

---

## 14. Least addition or subtraction

If a number $N$ must become divisible by all given divisors:

1. Find their LCM $L$.
2. Find $r=N\bmod L$.
3. Least subtraction = $r$.
4. Least non-negative addition = $(L-r)\bmod L$.

If $r=0$, both answers are zero. If strictly positive addition/subtraction is required, use $L$ when $r=0$ (provided the resulting value meets the problem's conditions).

**Example:** Least number to add to 12,345 to make it divisible by 72, 90 and 120.

- LCM = 360.
- 12345 = 360 × 34 + 105.
- Addition = 360 − 105 = **255**.
- Least subtraction = **105**.

Quick check: 12600 and 12240 are both multiples of 360.

---

## 15. Remainder-based LCM problems

### 15.1 Same given remainder for several divisors

If $N$ leaves the same remainder $r$ when divided by $a,b,c$:

$$
N-r=kL,\quad N=kL+r,\quad L=LCM(a,b,c)
$$

**If the question asks for the smallest number greater than all the divisors**, the standard answer is $L+r$.

**Example:** Least number greater than 12, 15 and 20 that leaves remainder 8 in each division.

LCM = 60; answer = 60 + 8 = **68**.

Conditions:

- $0\le r<\min(a,b,c)$.
- If no lower bound is specified and $r>0$, the number $r$ itself also satisfies the remainder conditions.
- For exact divisibility ($r=0$), the least positive answer is $L$.

### 15.2 Remainders differ but deficits are the same

If each divisor minus its associated remainder is a constant $d$, adding $d$ makes all divisions exact.

$$
N+d=kL\quad\Rightarrow\quad N=kL-d
$$

**Example:** Find the least positive number leaving remainders 3, 5 and 7 when divided by 5, 7 and 9 respectively.

- Deficits: 5 − 3 = 7 − 5 = 9 − 7 = 2.
- LCM(5,7,9) = 315.
- Number = 315 − 2 = **313**.

Special case: When every remainder is one less than its divisor, answer = LCM − 1.

### 15.3 Remainder constraints with upper/lower limits

If $N=kL+r$, to find the greatest such number at or below $B$:

$$
N=L\left\lfloor\frac{B-r}{L}\right\rfloor+r
$$

For $N=kL-d$, the greatest value at or below $B$ is:

$$
N=L\left\lfloor\frac{B+d}{L}\right\rfloor-d
$$

For a strictly smaller integer limit, replace $B$ by $B-1$.

**Example:** Greatest number below 5000 that is 7 less than a common multiple of 12, 18 and 30.

LCM = 180. Use $B=4999$.

$$
N=180\lfloor(4999+7)/180\rfloor-7=180\times27-7=\boxed{4853}
$$

### 15.4 Different remainders without a common deficit (advanced)

Find a number matching one remainder, then add multiples of that divisor until the other remainder conditions are met.

**Example:** Least positive number leaving remainder 2 on division by 5 and remainder 3 on division by 7.

Candidates from the first condition: 2, 7, 12, 17, ... . The first with remainder 3 on division by 7 is **17**. All positive solutions are 17 + 35k for non-negative integers k.

**Feasibility check:** For two divisors $a,b$ with remainders $r,s$, a common solution exists exactly when $HCF(a,b)$ divides $r-s$. For more divisors, the conditions must be compatible for every pair. Once found, solutions recur every LCM of all the divisors.

---

## 16. Remainder-based HCF problems

### 16.1 Greatest divisor with different stated remainders

If an unknown divisor $d$ gives remainders $r_1,r_2,\ldots$ for numbers $N_1,N_2,\ldots$:

$$
\boxed{d_{\max}=HCF(N_1-r_1,N_2-r_2,\ldots)}
$$

Check that $d_{\max}$ is greater than every remainder. If not, no valid positive divisor exists (assuming at least one adjusted number is positive).

**Example:** Greatest number that divides 985 and 1435 leaving remainders 5 and 7.

- Adjusted numbers = 980 and 1428.
- HCF = **28**.
- 5 and 7 are both less than 28; answer is valid.

**Example:** 122, 183 and 244 leave remainders 2, 3 and 4.

HCF(120,180,240) = **60**.

### 16.2 Greatest divisor leaving the same unknown remainder

Subtract pairs of the original numbers. The greatest common divisor of their differences is the required divisor (for distinct values, and with no extra remainder condition).

$$
d_{\max}=HCF(|N_2-N_1|,|N_3-N_1|,\ldots)
$$

**Example:** Greatest number that divides 123, 183 and 243 leaving the same remainder.

Differences = 60 and 120. HCF = **60**. Common remainder = 123 mod 60 = **3**.

**Why it works:** Subtracting two divisions with the same remainder cancels that remainder.

### 16.3 Difference shortcuts

For two distinct numbers leaving an equal unknown remainder, the greatest divisor is their absolute difference. If the equal remainder is specifically required to be nonzero, verify the remainder; the difference method may instead give remainder zero, in which case check smaller divisors.

---

## 17. Number of common divisors

All common positive divisors of given integers are divisors of their HCF.

For a positive integer:

$$
N=p_1^{a_1}p_2^{a_2}\cdots p_k^{a_k}
$$

$$
\boxed{\text{Number of positive divisors}=(a_1+1)(a_2+1)\cdots(a_k+1)}
$$

**Example:** How many numbers divide both 72 and 120?

- HCF = 24 = 2³ × 3¹.
- Number of common divisors = (3 + 1)(1 + 1) = **8**.
- These are 1, 2, 3, 4, 6, 8, 12, 24.

**Extra:** If asked how many common divisors are greater than 1, subtract 1 from the count.

---

## 18. Number of pairs with given HCF and LCM

Given HCF $h$ and LCM $L$, first check that $h$ divides $L$.

Let positive integers be $hx$ and $hy$, where $x$ and $y$ are co-prime.

$$
xy=L/h
$$

If $L/h$ has $k$ **distinct prime factors**, assign each whole prime-power block to either $x$ or $y$.

| Pair type | Count |
|---|---:|
| Ordered pairs | $2^k$ |
| Unordered pairs, when $L>h$ | $2^{k-1}$ |
| When $L=h$ | Exactly 1 pair: $(h,h)$ |
| When $h$ does not divide $L$ | 0 |

**Example:** HCF = 12; LCM = 720.

- $xy=720/12=60=2^2\times3\times5$.
- Distinct prime factors = 3.
- Ordered pairs = **8**; unordered pairs = **4**.

| Co-prime reduced pair | Original pair |
|---|---|
| 1, 60 | 12, 720 |
| 3, 20 | 36, 240 |
| 4, 15 | 48, 180 |
| 5, 12 | 60, 144 |

> Do not split a prime-power block across the reduced numbers. For example, 6 and 10 are not co-prime even though their product is 60.

---

## 19. Quick revision formula sheet

Use this section for revision immediately before the exam. Here $h$ = HCF and $L$ = LCM.

| Pattern | Formula / shortcut |
|---|---|
| HCF using prime factors | Minimum exponents of common primes |
| LCM using prime factors | Maximum exponents of all primes |
| Product of two numbers | $ab=hL$ |
| Missing second number | $b=hL/a$ |
| HCF and LCM feasibility | $h$ divides $L$ |
| Reduced two-number forms | $hx,hy$; $HCF(x,y)=1$ |
| Reduced two-number ratio | $L=hxy$ |
| Ratio with HCF given | Multiply each reduced ratio part by HCF |
| Ratio with LCM given | $h=L/LCM(\text{reduced ratio parts})$ |
| Co-prime pair | HCF = 1, LCM = product |
| Fractions: HCF | HCF(numerators) / LCM(denominators) |
| Fractions: LCM | LCM(numerators) / HCF(denominators) |
| Decimals | Scale all equally, calculate, then undo scale |
| Maximum identical groups | HCF of quantities |
| Items per group | Quantity / HCF |
| Longest rope piece | HCF(lengths) |
| Largest tile side | HCF(length, breadth) |
| Next simultaneous event | LCM of intervals, if they start together |
| Complete wheel rotations | LCM(circumferences) / respective circumference |
| Greatest multiple at or below $N$ | $N-(N\bmod L)$ |
| Least non-negative addition | $(L-(N\bmod L))\bmod L$ |
| Least non-negative subtraction | $N\bmod L$ |
| Same given remainder $r$ | $N=kL+r$ |
| Same deficit $d$ | $N=kL-d$ |
| Greatest divisor with stated remainders | $HCF(N_i-r_i)$ |
| Same unknown remainder | HCF of differences |
| Common divisor count | Number of factors of HCF |
| Ordered pair count | $2^k$, where $k$ = distinct primes in $L/h$ |
| Unordered pair count | $2^{k-1}$ for $L>h$ |

---

# TCS NQT 2027 Preparation – HCF & LCM: 40 PYQ-Based MCQs

**Research window:** 2021–2026 | **Focus:** Numerical Ability (Number System) | **Format:** Question → 4 options → answer → fast solution → reusable trick

## Read this before practising

This workbook contains **40 distinct question patterns**, not 40 authenticated official past-paper questions. I searched public recalled papers, slot analyses and question banks in the requested 2021–2026 period. Some sources give inconsistent years, malformed questions or wrong answer keys. Rather than invent dates, I have paraphrased the usable questions, independently worked out their answers, and filled uncovered subtopics with original MCQs.

- **R — Reported / recalled:** the numerical structure is found in a published recollection or compilation; the source's year/slot label is provided when available. Not an official TCS paper.
- **B — Bank:** adapted from a TCS-focused preparation question bank; no verified exam date is claimed.
- **P — Practice:** original questions extending the same HCF/LCM syllabus and covering gaps. Not PYQs.
- The PrepInsta pages titled **2023** display a publication date of **27 Aug 2022**. They are labelled as the 2022 publication / 2023 cycle, not independently confirmed calendar-year shifts.
- I could not establish distinct actual 2022, 2025 or 2026 exam sittings for all questions; the 2026 resource is a prep quiz, not proof of a 2026 exam appearance. For 2025 a preparation resource was found, but I did not assign a 2025 exam date to any question.
- All four-option sets are newly arranged. For the two inconsistent source answers, the mathematically correct result replaces the reported key. Q4 uses the legible values from an imperfectly transcribed source.

**Suggested strategy:** First attempt each question. Then read its fast solution and memorise its *condition-based trick*. For a timed session, attempt sets of 10 with 12–15 minutes each; this is a practice target, not an official TCS timing.

## Quick revision: recognise the pattern before calculating

| If the question asks for | Use |
|---|---|
| Greatest equal divisor, size, group count, measuring length | HCF |
| Smallest shared total or repeat cycle | LCM |
| Missing number in a pair | Product = HCF × LCM |
| Given HCF h and LCM L | Reduced forms h×x and h×y; xy = L/h; HCF(x,y)=1 |
| Fraction HCF / LCM | Reduce each fraction; HCF(num)/LCM(den) or LCM(num)/HCF(den) |
| Decimal HCF/LCM | Equal scaling to integers; undo scaling |
| Same given remainder r | N = k×LCM + r |
| Same deficit d | N = k×LCM − d |
| Unknown divisor with given remainders | HCF of dividend − associated remainder |
| Unknown divisor with same unknown remainder | HCF of differences |
| Least addition / subtraction | Find remainder r after dividing by LCM; add (L−r) mod L or subtract r |
| Number of common factors | Count positive divisors of HCF; multiply (prime exponent+1) |
| Pair counting | 2^k ordered, 2^(k−1) unordered if L>h; k is distinct primes in L/h |
| Count range multiples [A,B] | floor(B/L) − floor((A−1)/L) |
| Time and work | Set total work to LCM of completion times |

---

## Questions with fast solutions

## A. Fundamental calculations and properties
### Q01. Prime-factor powers

**Source status:** P

**Question:** Calculate the HCF and LCM of 84, 126 and 180, respectively.

- **A.** 6 and 1260
- **B.** 18 and 1260
- **C.** 6 and 2520
- **D.** 12 and 1260

**Correct answer: A. 6 and 1260**

**How to solve fast:**
1. 84 = 2² × 3 × 7; 126 = 2 × 3² × 7; 180 = 2² × 3² × 5.
2. Use smallest shared powers for HCF: 2 × 3 = 6.
3. Use the largest powers present for LCM: 2² × 3² × 5 × 7 = 1260.

> **Shortcut / trick:** HCF = common primes with minimum powers; LCM = all primes with maximum powers. Do both from the same factorisation.

---
### Q02. Large-number HCF (Euclidean algorithm)

**Source status:** P

**Question:** What is the greatest common divisor of 867 and 255?

- **A.** 51
- **B.** 17
- **C.** 102
- **D.** 34

**Correct answer: A. 51**

**How to solve fast:**
1. 867 = 255 × 3 + 102.
2. 255 = 102 × 2 + 51.
3. 102 = 51 × 2 + 0. The last nonzero divisor is 51.

> **Shortcut / trick:** Instead of factorising large numbers, repeatedly replace the larger number by its remainder.

---
### Q03. Group co-primality versus pairwise co-primality

**Source status:** P

**Question:** For the numbers 6, 10 and 15, select the correct HCF–LCM pair.

- **A.** 1 and 30
- **B.** 2 and 30
- **C.** 5 and 90
- **D.** 1 and 900

**Correct answer: A. 1 and 30**

**How to solve fast:**
1. No prime is common to all three numbers, so HCF = 1.
2. 6 = 2 × 3, 10 = 2 × 5, 15 = 3 × 5. LCM = 2 × 3 × 5 = 30.
3. Check: 30 is divisible by each. The product shortcut is not valid here.

> **Shortcut / trick:** For three or more numbers, their group HCF being 1 does not mean they are pairwise co-prime. Only pairwise co-prime numbers can be multiplied directly to get their LCM.

---
### Q04. LCM and HCF inside a remainder expression

**Source status:** R • S3, 2022 publication / 2023-cycle label

**Question:** Let L = LCM(4, 6, 12, 15) and h = HCF(51, 119, 323). Calculate the remainder of L² ÷ h².

- **A.** 132
- **B.** 134
- **C.** 130
- **D.** 136

**Correct answer: A. 132**

**How to solve fast:**
1. L = 60; 51 = 3 × 17, 119 = 7 × 17, 323 = 19 × 17, so h = 17.
2. 60² = 3600 and 17² = 289.
3. 289 × 12 = 3468; 3600 − 3468 = 132.

> **Shortcut / trick:** Calculate the HCF and LCM first, then apply powers and remainder. Do not divide before squaring.

---
### Q05. Number of common divisors

**Source status:** P

**Question:** How many positive integers are factors of both 144 and 216?

- **A.** 10
- **B.** 12
- **C.** 24
- **D.** 8

**Correct answer: B. 12**

**How to solve fast:**
1. HCF(144,216) = 72 = 2³ × 3².
2. The number of divisors of 72 is (3 + 1)(2 + 1) = 12.

> **Shortcut / trick:** All common factors are factors of the HCF. If N = pᵃqᵇ, the divisor count is (a+1)(b+1).

---

## B. Ratios, products and unknown numbers
### Q06. Reduced ratio and LCM

**Source status:** R • S1, 12 Sep 2021 (reported)

**Question:** A pair of integers has ratio 3:4 and LCM 480. Determine its smaller member.

- **A.** 180
- **B.** 160
- **C.** 240
- **D.** 120

**Correct answer: D. 120**

**How to solve fast:**
1. Write the integers as 3x and 4x. Since 3 and 4 are co-prime, LCM = 12x.
2. 12x = 480 gives x = 40; the smaller member = 3 × 40 = 120.

> **Shortcut / trick:** For a reduced ratio a:b, HCF = LCM/(a×b), then multiply by the required ratio part.

---
### Q07. Unreduced three-number ratio and HCF

**Source status:** P

**Question:** Three positive integers have ratio 12:18:30 and HCF 14. What is the LCM of those integers?

- **A.** 210
- **B.** 630
- **C.** 420
- **D.** 2520

**Correct answer: C. 420**

**How to solve fast:**
1. Reduce the ratio by 6: 2:3:5. Multiply by 14 to obtain 28, 42 and 70.
2. LCM of reduced parts = 30; multiply by HCF = 14 × 30 = 420.

> **Shortcut / trick:** Always reduce the whole ratio. LCM = HCF × LCM(reduced ratio parts), even if the parts are not pairwise co-prime.

---
### Q08. Missing second number

**Source status:** B • S8, 2026 preparation quiz

**Question:** Two positive integers have HCF 36 and LCM 1296. If the first integer is 144, identify the second.

- **A.** 288
- **B.** 216
- **C.** 252
- **D.** 324

**Correct answer: D. 324**

**How to solve fast:**
1. Product of two integers = HCF × LCM.
2. Second = (36 × 1296)/144 = 1296/4 = 324.
3. Check: HCF(144,324) = 36.

> **Shortcut / trick:** Cancel the known number against HCF before multiplying. This identity applies only to two numbers.

---
### Q09. Difference using HCF and LCM

**Source status:** R • S4, 2022 publication / 2023-cycle label

**Question:** Two quantities have HCF 7 and LCM 245. One quantity equals 49. Find the absolute difference of the quantities.

- **A.** 7
- **B.** 21
- **C.** 35
- **D.** 14

**Correct answer: D. 14**

**How to solve fast:**
1. Other quantity = (7 × 245)/49 = 245/7 = 35.
2. Absolute difference = 49 − 35 = 14.

> **Shortcut / trick:** Find the other number with hL/a, then subtract the smaller from the larger. Do not confuse the other value with the requested difference.

---
### Q10. Ratio, product of HCF and LCM, digit sum

**Source status:** B • S9, undated question bank

**Question:** The numbers are in the ratio 2:3, and HCF × LCM = 12,150. Find the digit sum of the larger number.

- **A.** 7
- **B.** 8
- **C.** 9
- **D.** 12

**Correct answer: C. 9**

**How to solve fast:**
1. Write 2x and 3x; their product = 6x² = 12,150.
2. x² = 2025, so x = 45. The larger number is 135.
3. Digit sum = 1 + 3 + 5 = 9.

> **Shortcut / trick:** If ratio a:b and product P are given, x = √(P/(ab)). Finish the final requested operation.

---
### Q11. Known product and HCF

**Source status:** B • S8, 2026 preparation quiz

**Question:** The product of two positive integers is 4107, and their HCF equals 37. What is the greater integer?

- **A.** 111
- **B.** 101
- **C.** 185
- **D.** 107

**Correct answer: A. 111**

**How to solve fast:**
1. Let the numbers be 37x and 37y with co-prime x, y.
2. xy = 4107/37² = 3, so the reduced pair is 1 and 3.
3. The original pair is 37 and 111.

> **Shortcut / trick:** Divide the product by HCF², not merely by HCF, to get the product of the reduced forms.

---
### Q12. Feasibility of HCF and LCM

**Source status:** P

**Question:** Which of the following could be the HCF and LCM of a pair of positive integers?

- **A.** 18 and 100
- **B.** 16 and 70
- **C.** 18 and 126
- **D.** 24 and 138

**Correct answer: C. 18 and 126**

**How to solve fast:**
1. The LCM must be divisible by the HCF.
2. 126/18 = 7, an integer; the other ratios are not integers.
3. One valid pair is 18 and 126 itself.

> **Shortcut / trick:** In an MCQ, divide LCM by HCF first. If not an integer, reject immediately.

---
### Q13. Least missing third number

**Source status:** R • S1, 12 Sep 2021 (reported)

**Question:** The numbers 48, 144 and p have overall HCF 24 and LCM 720. Find the minimum possible positive p.

- **A.** 192
- **B.** 180
- **C.** 120
- **D.** 360

**Correct answer: C. 120**

**How to solve fast:**
1. LCM(48,144) = 144 = 2⁴ × 3². Target 720 = 2⁴ × 3² × 5; p must supply factor 5.
2. The required HCF is 24 = 2³ × 3, so p must be a multiple of 24.
3. The smallest multiple containing the missing 5 is 24 × 5 = 120; check HCF(48,144,120) = 24 and LCM = 720.

> **Shortcut / trick:** Find which prime-power block the existing numbers lack; combine it with the required HCF, then verify both conditions.

---
### Q14. Pairwise HCF of four numbers

**Source status:** R • S2/S6, reported compilation 2021–22 and 2024 study guide; exact year uncertain

**Question:** Every pair among four positive integers has HCF 3; the LCM of all four is 198. What is their product?

- **A.** 32076
- **B.** 2673
- **C.** 16038
- **D.** 5346

**Correct answer: D. 5346**

**How to solve fast:**
1. Write the numbers as 3a, 3b, 3c, 3d. The reduced values are pairwise co-prime.
2. Their LCM equals their product, so abcd = 198/3 = 66.
3. Original product = 3⁴ × 66 = 5346 (equivalently 3³ × 198).

> **Shortcut / trick:** When every pair has the same HCF h, the reduced numbers are pairwise co-prime. For n such numbers, product = h^(n−1) × LCM. This is a special condition, not the general product rule.

---
### Q15. Counting ordered and unordered pairs

**Source status:** P

**Question:** With HCF 18 and LCM 3780, how many ordered pairs and unordered pairs of positive integers are possible?

- **A.** 16 ordered, 8 unordered
- **B.** 16 ordered, 16 unordered
- **C.** 8 ordered, 4 unordered
- **D.** 32 ordered, 16 unordered

**Correct answer: A. 16 ordered, 8 unordered**

**How to solve fast:**
1. Reduced product = L/h = 3780/18 = 210 = 2 × 3 × 5 × 7.
2. Four distinct prime-power blocks give 2⁴ = 16 ordered pairs.
3. Because L > h, reversing each pair gives a different ordered pair; unordered count = 16/2 = 8.

> **Shortcut / trick:** Count DISTINCT primes in L/H. Ordered = 2^k; unordered = 2^(k−1) when L > H. If L = H, there is just one pair.

---
### Q16. Minimum sum and difference under fixed HCF and LCM

**Source status:** P

**Question:** Two positive integers have HCF 12 and LCM 2520. Which pair has the smallest sum?

- **A.** 72 and 420
- **B.** 168 and 180
- **C.** 120 and 252
- **D.** 84 and 360

**Correct answer: B. 168 and 180**

**How to solve fast:**
1. Reduced product = 2520/12 = 210. Find co-prime factor pairs closest to √210 ≈ 14.49.
2. 14 × 15 = 210 and HCF(14,15) = 1.
3. Multiply each by 12 to get 168 and 180. They have minimum sum (348) and minimum difference (12).

> **Shortcut / trick:** For a fixed product, the closest valid factor pair minimises both sum and difference. Check co-primality before restoring the HCF.

---
### Q17. Algebraic relation between smaller number and HCF

**Source status:** B • S10, undated TCS NQT practice-bank question

**Question:** For a pair a < b, a − HCF(a,b) = 4 and LCM(a,b) = 2b. What is a?

- **A.** 4
- **B.** 8
- **C.** 16
- **D.** 2

**Correct answer: B. 8**

**How to solve fast:**
1. Let the HCF be h. Then ab = h(2b). Cancel b: a = 2h.
2. Use the first condition: 2h − h = 4, so h = 4 and a = 8.

> **Shortcut / trick:** Use the identity ab = hL and cancel the shared unknown when the LCM is expressed as a multiple of one number.

---

## C. Fractions, decimals and reduced forms
### Q18. Sum of fractional HCF and LCM

**Source status:** R • S3, 19 Aug slot 1, 2022 publication / 2023-cycle label

**Question:** Evaluate HCF(5/18, 35/9, 15/63) + LCM(5/18, 35/9, 15/63).

- **A.** 1475/252
- **B.** 625/126
- **C.** 625/252
- **D.** 1475/126

**Correct answer: D. 1475/126**

**How to solve fast:**
1. Reduce 15/63 = 5/21 first. Numerators: 5,35,5; denominators: 18,9,21.
2. Fraction HCF = HCF(5,35,5)/LCM(18,9,21) = 5/126.
3. Fraction LCM = LCM(5,35,5)/HCF(18,9,21) = 35/3.
4. Sum = 5/126 + 1470/126 = 1475/126.

> **Shortcut / trick:** Reduce each fraction. HCF uses HCF on top and LCM below; LCM uses the opposite. Use a common denominator for the final sum.

---
### Q19. Consecutive reduced forms and sum

**Source status:** P

**Question:** Two integers have HCF 9, their sum is 171, and their reduced forms (after dividing by HCF) are consecutive. Find the numbers.

- **A.** 72 and 99
- **B.** 90 and 99
- **C.** 63 and 108
- **D.** 81 and 90

**Correct answer: D. 81 and 90**

**How to solve fast:**
1. Let the integers be 9x and 9(x+1). Their reduced sum = 171/9 = 19.
2. The consecutive integers adding to 19 are 9 and 10.
3. Restore the HCF: 81 and 90.

> **Shortcut / trick:** Divide the total by HCF. For consecutive reduced values with sum S, they equal (S−1)/2 and (S+1)/2.

---
### Q20. Difference of decimal LCM and HCF

**Source status:** R • S5, 2022 publication / 2023-cycle label; corrected arithmetic

**Question:** Let L and h be the LCM and HCF, respectively, of 1.3, 2.6, 0.39 and 0.078. Calculate L − h.

- **A.** 0.767
- **B.** 7.787
- **C.** 7.774
- **D.** 7.670

**Correct answer: C. 7.774**

**How to solve fast:**
1. Scale every number by 1000: 1300, 2600, 390, 78.
2. Their integer HCF is 26 and LCM is 7800.
3. Undo the scaling: h = 0.026, L = 7.8.
4. L − h = 7.8 − 0.026 = 7.774.

> **Shortcut / trick:** Always scale using the largest number of decimal places, not individual scales. The recalled source prints a conflicting answer; the corrected option is supplied here.

---

## D. Grouping, measuring and packing
### Q21. Maximum identical kits

**Source status:** P

**Question:** A warehouse has 72 cables, 108 adapters and 180 clips. All items must be used to make the greatest possible number of identical kits. How many kits and total items per kit?

- **A.** 72 kits; 5 items
- **B.** 36 kits; 5 items
- **C.** 36 kits; 10 items
- **D.** 18 kits; 20 items

**Correct answer: C. 36 kits; 10 items**

**How to solve fast:**
1. Maximum kits = HCF(72,108,180) = 36.
2. Each kit contains 72/36 = 2, 108/36 = 3 and 180/36 = 5 items.
3. Total per kit = 2 + 3 + 5 = 10.

> **Shortcut / trick:** For maximum identical groups, compute HCF first; then divide each quantity by HCF and add if the question asks for the number of items per group.

---
### Q22. Longest equal rope pieces and cut count

**Source status:** P

**Question:** Ropes of lengths 8.4 m, 12.6 m and 15.4 m are cut separately into equal pieces of maximum length without waste. How long is each piece, and how many individual cuts are required?

- **A.** 1.4 m; 23 cuts
- **B.** 2.1 m; 15 cuts
- **C.** 0.7 m; 49 cuts
- **D.** 1.4 m; 26 cuts

**Correct answer: A. 1.4 m; 23 cuts**

**How to solve fast:**
1. Scale lengths by 10: HCF(84,126,154) = 14, so each piece = 1.4 m.
2. Piece counts = 6 + 9 + 11 = 26.
3. Each separate rope needs one fewer cut than its piece count, so cuts = 26 − 3 = 23.

> **Shortcut / trick:** Pieces = total length / HCF. Individual cuts = pieces − number of original ropes, assuming each rope is cut separately.

---
### Q23. Square tiles and mixed units

**Source status:** B • S11, 2026 preparation quiz (adapted wording)

**Question:** A rectangular surface measures 10 m 73 cm by 6 m 67 cm. Find the minimum number of identical square tiles with whole-centimetre sides that cover it completely without cutting.

- **A.** 1073
- **B.** 667
- **C.** 391
- **D.** 851

**Correct answer: D. 851**

**How to solve fast:**
1. Convert to centimetres: 1073 and 667.
2. Largest tile side = HCF(1073,667) = 29 cm.
3. Tiles along the two sides = 1073/29 = 37 and 667/29 = 23.
4. Minimum tiles = 37 × 23 = 851.

> **Shortcut / trick:** Largest square side = HCF of dimensions. Number of tiles = (length/side) × (breadth/side). Convert mixed units before calculating.

---
### Q24. Largest cube from a cuboid

**Source status:** P

**Question:** A cuboid of dimensions 48 cm × 72 cm × 108 cm is divided into identical cubes of maximum possible side. How many cubes are obtained?

- **A.** 108
- **B.** 288
- **C.** 216
- **D.** 72

**Correct answer: C. 216**

**How to solve fast:**
1. HCF(48,72,108) = 12 cm, the cube side.
2. Number of cubes = (48/12) × (72/12) × (108/12) = 4 × 6 × 9 = 216.

> **Shortcut / trick:** For largest cube, find HCF of all three dimensions. Count cubes by multiplying the three dimension-to-side ratios.

---

## E. Repeating cycles, clocks, rotations
### Q25. Next clock time

**Source status:** P

**Question:** Three buses depart every 14, 21 and 30 minutes. They leave together at 8:20 a.m. When do they next depart together?

- **A.** 10:50 a.m.
- **B.** 11:20 a.m.
- **C.** 11:50 a.m.
- **D.** 12:20 p.m.

**Correct answer: C. 11:50 a.m.**

**How to solve fast:**
1. LCM(14,21,30) = 210 minutes.
2. 210 minutes = 3 hours 30 minutes.
3. 8:20 a.m. + 3:30 = 11:50 a.m.

> **Shortcut / trick:** When cycles start together, their next common occurrence is after the LCM of intervals. Convert to clock units only after calculating.

---
### Q26. Circular tracks and simultaneous event count

**Source status:** P

**Question:** Three runners start together and complete laps in 42, 56 and 72 seconds. In a 42-minute session, how many times are all three simultaneously at the starting line, counting the initial and final instants if applicable?

- **A.** 5
- **B.** 6
- **C.** 4
- **D.** 7

**Correct answer: B. 6**

**How to solve fast:**
1. Common interval = LCM(42,56,72) = 504 seconds.
2. 42 minutes = 2520 seconds = 5 × 504.
3. There are 5 returns after the start; count the initial occurrence too: 5 + 1 = 6.

> **Shortcut / trick:** For events that start together, count including the start = floor(total time / LCM) + 1. Meeting elsewhere on a track may need relative speed instead.

---
### Q27. Different starting times

**Source status:** P

**Question:** Bell A first rings at minute 0 and then every 10 minutes. Bell B first rings at minute 4 and then every 12 minutes. At what minute do they first ring together?

- **A.** 34
- **B.** 40
- **C.** 60
- **D.** 24

**Correct answer: B. 40**

**How to solve fast:**
1. A rings at 0, 10, 20, 30, 40, ... .
2. For B, check (time − 4) mod 12 = 0.
3. At 40, 40 − 4 = 36, divisible by 12. No earlier candidate from A satisfies B.

> **Shortcut / trick:** When cycles have different starting offsets, find the first number satisfying both remainder conditions. The LCM gives the repeat interval after that, not necessarily the first meeting.

---
### Q28. Complete wheel rotations with decimals

**Source status:** P

**Question:** Two wheels have circumferences 1.8 m and 2.4 m. Find the least positive distance for which both have completed whole rotations.

- **A.** 7.2 m
- **B.** 3.6 m
- **C.** 12 m
- **D.** 9.6 m

**Correct answer: A. 7.2 m**

**How to solve fast:**
1. Scale by 10 to obtain 18 and 24.
2. LCM(18,24) = 72; undo scaling to get 7.2 m.
3. Check: the wheels make 4 and 3 complete rotations.

> **Shortcut / trick:** The common travel distance must be divisible by both circumferences. Use LCM, not HCF.

---
### Q29. Meshing gears with marked teeth

**Source status:** P

**Question:** Two gears with 36 and 48 teeth are initially touching at marked teeth. How many complete rotations does the 36-tooth gear make before the same marked teeth meet again?

- **A.** 6
- **B.** 4
- **C.** 12
- **D.** 3

**Correct answer: B. 4**

**How to solve fast:**
1. Common tooth engagements = LCM(36,48) = 144.
2. Rotations of the 36-tooth gear = 144/36 = 4.
3. The 48-tooth gear completes 3 rotations.

> **Shortcut / trick:** Find LCM of tooth counts, then divide by the tooth count of the gear asked for.

---

## F. Digit limits, multiples and adjustment
### Q30. Least four-digit common multiple

**Source status:** P

**Question:** What is the smallest four-digit integer divisible by 18, 30 and 42?

- **A.** 1890
- **B.** 1080
- **C.** 1050
- **D.** 1260

**Correct answer: D. 1260**

**How to solve fast:**
1. LCM(18,30,42) = 630.
2. The first four-digit multiple is 630 × ceiling(1000/630) = 630 × 2 = 1260.

> **Shortcut / trick:** For smallest d-digit common multiple, calculate L × ceiling(10^(d−1)/L). This avoids checking individual numbers.

---
### Q31. Greatest multiple strictly below a limit

**Source status:** P

**Question:** Find the greatest integer strictly below 3000 that is divisible by 24, 30 and 50.

- **A.** 3000
- **B.** 2700
- **C.** 2500
- **D.** 2400

**Correct answer: D. 2400**

**How to solve fast:**
1. LCM(24,30,50) = 600.
2. 3000 itself is a multiple, but is excluded by the word strictly.
3. The previous multiple is 3000 − 600 = 2400.

> **Shortcut / trick:** For a strict upper bound B, use L × floor((B−1)/L). Subtract one full LCM when the excluded bound itself is a multiple.

---
### Q32. Count of common multiples in an inclusive range

**Source status:** P

**Question:** How many integers from 200 through 1000 (both inclusive) are divisible by 6, 8 and 15?

- **A.** 9
- **B.** 7
- **C.** 6
- **D.** 8

**Correct answer: B. 7**

**How to solve fast:**
1. LCM(6,8,15) = 120.
2. Multiples up to 1000: floor(1000/120) = 8.
3. Multiples below 200: floor(199/120) = 1. Count = 8 − 1 = 7.

> **Shortcut / trick:** Number of common multiples in [A,B] = floor(B/L) − floor((A−1)/L). Do not divide range length by L without checking boundaries.

---
### Q33. Minimum addition and subtraction

**Source status:** P

**Question:** What are the least non-negative amounts to add to and subtract from 11,235, respectively, to make the result divisible by 72, 90 and 120?

- **A.** 75 and 285
- **B.** 255 and 105
- **C.** 285 and 75
- **D.** 360 and 75

**Correct answer: C. 285 and 75**

**How to solve fast:**
1. LCM(72,90,120) = 360.
2. 11235 = 360 × 31 + 75, so remainder = 75.
3. Addition = 360 − 75 = 285; subtraction = 75.

> **Shortcut / trick:** If r = N mod L, least non-negative subtraction is r; addition is (L−r) mod L. When r=0, both are zero.

---

## G. Remainders and advanced applications
### Q34. Same remainder within a digit limit

**Source status:** P

**Question:** Find the smallest four-digit number that leaves remainder 7 upon division by each of 12, 18 and 30.

- **A.** 1077
- **B.** 1267
- **C.** 1007
- **D.** 1087

**Correct answer: D. 1087**

**How to solve fast:**
1. LCM(12,18,30) = 180.
2. The number has form 180k + 7; subtract 7 from the lower bound: 1000−7 = 993.
3. First multiple of 180 at or above 993 is 1080. Restore 7: 1087.

> **Shortcut / trick:** With a common remainder r, use N=kL+r. Adjust the lower or upper bound by subtracting r before rounding. Check r is smaller than each divisor.

---
### Q35. Different remainders with a common deficit

**Source status:** P

**Question:** Find the least positive integer that leaves remainders 8, 10 and 12 on division by 11, 13 and 15, respectively.

- **A.** 2148
- **B.** 2142
- **C.** 2145
- **D.** 2144

**Correct answer: B. 2142**

**How to solve fast:**
1. Each divisor exceeds its remainder by 3: 11−8 = 13−10 = 15−12 = 3.
2. Adding 3 makes the number divisible by all three. LCM = 11 × 13 × 15 = 2145.
3. First positive solution = 2145 − 3 = 2142.

> **Shortcut / trick:** When divisor − remainder is identical for every division, the first positive solution is LCM − common deficit.

---
### Q36. Greatest unknown divisor with specified remainders

**Source status:** B • S12, undated topic quiz

**Question:** A single divisor leaves remainders 4, 6 and 11 when dividing 148, 246 and 623, respectively. What is the largest such divisor?

- **A.** 12
- **B.** 48
- **C.** 20
- **D.** 6

**Correct answer: A. 12**

**How to solve fast:**
1. Subtract associated remainders: 148−4=144; 246−6=240; 623−11=612.
2. HCF(144,240,612) = 12.
3. The maximum remainder 11 is smaller than 12, so all divisions are valid.

> **Shortcut / trick:** Unknown common divisor + known remainders → HCF of adjusted dividends. Always ensure divisor > every remainder.

---
### Q37. Greatest divisor with the same unknown remainder

**Source status:** P

**Question:** Find the greatest positive divisor that leaves the same remainder on division of 159, 231 and 303. What is the common remainder?

- **A.** 72; remainder 15
- **B.** 72; remainder 0
- **C.** 36; remainder 15
- **D.** 144; remainder 15

**Correct answer: A. 72; remainder 15**

**How to solve fast:**
1. Subtract the first dividend from the others: 231−159=72, 303−159=144.
2. The greatest divisor of the differences is HCF(72,144) = 72.
3. Common remainder = 159 mod 72 = 15; verify 231 and 303 also give 15.

> **Shortcut / trick:** For an unknown equal remainder, subtraction cancels it. HCF of differences gives the largest divisor, then take the remainder of any original number.

---
### Q38. Different remainders and sum of values in a range

**Source status:** R • S7, 2023–2024 question bank; corrected answer

**Question:** An integer n satisfies n mod 9 = 6 and n mod 21 = 12. What is the sum of all solutions strictly between 250 and 400?

- **A.** 1044
- **B.** 633
- **C.** 666
- **D.** 855

**Correct answer: B. 633**

Fast Step-by-Step Method

- **Find the common step size (LCM):**  
    The divisors are \(9\) and \(21\). Their Least Common Multiple is:  
    LCM(9,21)=63
    This means valid solutions repeat every **\(63\)** numbers.
- **Find the smallest positive solution:**  
    Start with the larger divisor (\(21\)) and list numbers that leave a remainder of \(12\) (\(21k + 12\)) until you hit one that leaves a remainder of \(6\) when divided by \(9\):
    
    - \(k = 0 \rightarrow 12\) (\(12 \div 9\) leaves remainder \(3\) — no)
    - \(k = 1 \rightarrow 21(1) + 12 = \mathbf{33}\) (\(33 \div 9\) leaves remainder \(6\) — **yes**)
    
    So, every valid number \(n\) follows the formula:  
    \(n=63m+33\)
- **Find solutions strictly between 250 and 400:**  
    Plug in values for \(m\) to land inside \((250, 400)\):
    63(3) + 33 = 189 + 33 = 222
    63(4) + 33 = 252 + 33 = 285
    - m = 5 285 + 63 = 348
    - m = 6  348 + 63 = 411
- **Add the valid solutions:**  
    285+348=633

---

> **Shortcut / trick:** Solve one congruence first; test candidates until they satisfy the other. Further solutions repeat by the LCM. The published answer conflicts with its stated range, so use the verified result.

---
### Q39. Same remainder plus an extra exact divisibility condition

**Source status:** R • S13, 13 Sep 2021 slot 1 (reported)

**Question:** Let n be the least positive multiple of 47 that gives remainder 1 upon division by each of 12, 15, 18, 20, 27 and 30. Calculate the sum of the digits of n.

- **A.** 11
- **B.** 10
- **C.** 13
- **D.** 9

**Correct answer: B. 10**

**How to solve fast:**
1. LCM(12,15,18,20,27,30) = 540. Thus n = 540k + 1.
2. k=0 gives 1, not divisible by 47. k=1 gives 541, not divisible by 47.
3. k=2 gives 1081 = 47 × 23. Digit sum = 1 + 0 + 8 + 1 = 10.

> **Shortcut / trick:** Turn equal-remainder conditions into LCM×k + remainder, then test the extra divisor. Do not assume k=1 works.

---
### Q40. LCM as total work (cross-topic)

**Source status:** R • S14, 2024 recollection-based placement compilation

**Question:** Three workers individually finish the same task in 12, 15 and 20 days. With constant rates, how long do they take working together?

- **A.** 4 days
- **B.** 6 days
- **C.** 5 days
- **D.** 8 days

**Correct answer: C. 5 days**

**How to solve fast:**
1. Assume total work = LCM(12,15,20) = 60 units.
2. Daily rates are 60/12 = 5, 60/15 = 4 and 60/20 = 3 units/day.
3. Total rate = 12 units/day; time = 60/12 = 5 days.

> **Shortcut / trick:** In time-and-work questions, use the LCM of individual times as total work. Divide by each time to obtain integer rates, then divide total work by combined rate.

---

## Answer key

| Q | Answer | Q | Answer | Q | Answer | Q | Answer |
|---:|:---:|---:|:---:|---:|:---:|---:|:---:|
| 01 | A | 11 | A | 21 | C | 31 | D |
| 02 | A | 12 | C | 22 | A | 32 | B |
| 03 | A | 13 | C | 23 | D | 33 | C |
| 04 | A | 14 | D | 24 | C | 34 | D |
| 05 | B | 15 | A | 25 | C | 35 | B |
| 06 | D | 16 | B | 26 | B | 36 | A |
| 07 | C | 17 | B | 27 | B | 37 | A |
| 08 | D | 18 | D | 28 | A | 38 | B |
| 09 | D | 19 | D | 29 | B | 39 | B |
| 10 | C | 20 | C | 30 | D | 40 | C |

## Topic coverage checklist

- [ ] Q01 — Prime-factor powers
- [ ] Q02 — Large-number HCF (Euclidean algorithm)
- [ ] Q03 — Group co-primality versus pairwise co-primality
- [ ] Q04 — LCM and HCF inside a remainder expression
- [ ] Q05 — Number of common divisors
- [ ] Q06 — Reduced ratio and LCM
- [ ] Q07 — Unreduced three-number ratio and HCF
- [ ] Q08 — Missing second number
- [ ] Q09 — Difference using HCF and LCM
- [ ] Q10 — Ratio, product of HCF and LCM, digit sum
- [ ] Q11 — Known product and HCF
- [ ] Q12 — Feasibility of HCF and LCM
- [ ] Q13 — Least missing third number
- [ ] Q14 — Pairwise HCF of four numbers
- [ ] Q15 — Counting ordered and unordered pairs
- [ ] Q16 — Minimum sum and difference under fixed HCF and LCM
- [ ] Q17 — Algebraic relation between smaller number and HCF
- [ ] Q18 — Sum of fractional HCF and LCM
- [ ] Q19 — Consecutive reduced forms and sum
- [ ] Q20 — Difference of decimal LCM and HCF
- [ ] Q21 — Maximum identical kits
- [ ] Q22 — Longest equal rope pieces and cut count
- [ ] Q23 — Square tiles and mixed units
- [ ] Q24 — Largest cube from a cuboid
- [ ] Q25 — Next clock time
- [ ] Q26 — Circular tracks and simultaneous event count
- [ ] Q27 — Different starting times
- [ ] Q28 — Complete wheel rotations with decimals
- [ ] Q29 — Meshing gears with marked teeth
- [ ] Q30 — Least four-digit common multiple
- [ ] Q31 — Greatest multiple strictly below a limit
- [ ] Q32 — Count of common multiples in an inclusive range
- [ ] Q33 — Minimum addition and subtraction
- [ ] Q34 — Same remainder within a digit limit
- [ ] Q35 — Different remainders with a common deficit
- [ ] Q36 — Greatest unknown divisor with specified remainders
- [ ] Q37 — Greatest divisor with the same unknown remainder
- [ ] Q38 — Different remainders and sum of values in a range
- [ ] Q39 — Same remainder plus an extra exact divisibility condition
- [ ] Q40 — LCM as total work (cross-topic)

## Source audit

| Category | Questions | Meaning |
|---|---:|---|
| Reported / recalled (R) | 10 | Paraphrased from third-party recalled papers or compilations; not officially authenticated |
| Question-bank adaptations (B) | 6 | Exam-preparation sources, no guaranteed actual exam date |
| Original gap-filling practice (P) | 24 | Constructed to cover the rest of the topic |
| **Total** | **40** | All have four options and an independently derived solution |

### Reference links

The sources support numerical patterns and recalled-paper labels, not independent confirmation that each problem appeared in TCS NQT. All linked resources were consulted through public search on 24 Dec 2026.

- **S1 — 12 Sep 2021 reported paper:** [FreshersNow question paper PDF](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-12th-September-2021-Slot-3-Question-Paper.pdf), Q6 and Q13 above. Slot number differs across other public copies; the linked PDF filename says slot 3.
- **S2 — 2021–22 compilation:** [All-slot question collection](https://www.scribd.com/document/840477713/FINAL-TCS-Ninja-All-Slots-Questions-2021-22), 15 Sep slot 2 label; Q14 above. Exact calendar year not clear.
- **S3 — 2022 publication, titled 2023:** [PrepInsta day 1 slot analysis](https://prepinsta.com/tcs-nqt-all-slot-analysis-2023-day-1/), Q4 and Q18 above. The slot 2 expression includes a stray comma in the published version; Q4 uses the displayed numeric values. Also cross-check [Placement Lelo's 2023-labelled compilation](https://backend.talentd.in/wp-content/uploads/2024/11/TCS_NQT_Previous_Year_Papers_with_Solutions_by_Placement_Lelo.pdf).
- **S4 — 2022 publication, titled 2023:** [PrepInsta day 3 slot analysis](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-3/), Q9 above.
- **S5 — 2022 publication, titled 2023:** [PrepInsta day 4 slot analysis](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-4/), Q20 above. The source marks 7.67; independent calculation using its displayed values gives 7.774.
- **S6 — 2024-labelled study guide:** [TCS NQT guide on Studocu](https://www.studocu.com/in/document/bharat-institute-of-engineering-and-technology/computer-science-sl/tcs-nqt-2024-comprehensive-study-guide-practice-materials/158051461), also contains Q14's numerical pattern, which does not settle its original year.
- **S7 — 2023–2024 labelled numerical bank:** [Talent Battle – Numerical Ability](https://talentbattle.in/tcs/numerical-ability), Q38 above. The source's key is 855, which includes 222 outside its stated interval; the valid sum is 633.
- **S8 — 2026 preparation quiz:** [GeeksforGeeks – Time and Work, HCF & LCM](https://www.geeksforgeeks.org/quizzes/tcs-nqt-2026-time-and-work-hcf-lcm/), Q8 and Q11 above. The quiz is dated Feb 24, 2026, but does not establish the original exam dates.
- **S9 — TCS question bank, year unconfirmed:** [Testbook TCS NQT aptitude questions](https://testbook.com/questions/tcs-nqt-aptitude-questions--64c9018a8ea921b7c0ab3b8c), Q10 above.
- **S10 — TCS question bank, year unconfirmed:** [GeeksforGeeks Number System, HCF and LCM Q24](https://www.geeksforgeeks.org/questions/the-difference-between-smaller-of-the-two-number-and/), Q17 above.
- **S11 — 2026 preparation quiz:** [GeeksforGeeks mensuration practice](https://www.geeksforgeeks.org/quizzes/tcs-nqt-2026-pyq-aptitude-mensuration-2d-3d-hw/), Q23 above, adapted wording.
- **S12 — Undated exam-sitting attribution:** [PrepInsta Number System and HCF/LCM quiz](https://prepinsta.com/tcs/aptitude/number-system-and-hcf-and-lcm/quiz-1/), Q36 above.
- **S13 — 13 Sep 2021 slot 1 (reported):** [Publicly uploaded solved paper](https://www.scribd.com/document/546902224/TCS-NQT-Solved-Paper), Q39 above.
- **S14 — 2024-labelled recollection compilation:** [Placement Papers 2024](https://placementpapers.app/tcs/2024/), Q40 above. Not an independently verified official paper.
- **2025 additional prep lead:** [TCS NQT 2025 HCF and LCM Questions video](https://www.youtube.com/watch?v=ZruBWk3HG_Y). Its available description establishes a preparation resource, not exact recalled question text or dates; no questions here are claimed to be from a verified 2025 sitting.

---

### Final practice tip

Write down the question *type* whenever you get an answer wrong. Rework the problem without looking at the formula the next day. Prioritise ratio/product, remainder, fractions/decimals, and grouping/repetition patterns, and then review advanced variants. The topic coverage is comprehensive for this study plan, not a guarantee of every possible future TCS question.