# TCS NQT - Number Pattern Notes

## Index

1. [Palindrome Number](#1-palindrome-number)
2. [Armstrong Number](#2-armstrong-number)
3. [Strong Number](#3-strong-number)
4. [Perfect Number](#4-perfect-number)
5. [Harshad Number](#5-harshad-number)
6. [Replace Zeros With Ones](#6-replace-zeros-with-ones)
7. [Digit Sum](#7-digit-sum)

---

## 1. Palindrome Number

**Problem Name:** Check if a number is a Palindrome

**Pattern Name:** Reverse and Compare (Digit Extraction)

**Code:**
```python
class Solution:
    def isPalindrome(self, x: int) -> bool:
        if x < 0:
            return False

        original = x
        rev = 0

        while x > 0:
            digit = x % 10
            rev = rev * 10 + digit
            x = x // 10

        return original == rev
```

**Time Complexity:** O(d) where d = number of digits (i.e. O(log₁₀n))

**Trick:**
- Negative numbers are never palindromes → early return `False`
- Reverse the number by extracting digits (`% 10`) and rebuilding (`rev * 10 + digit`)
- Compare reversed number with the original

---

## 2. Armstrong Number

**Problem Name:** Check if a number is an Armstrong Number

**Pattern Name:** Digit Power Sum (Each digit raised to total digit count)

**Code:**
```python
def check_armstrong(n):

    temp = n
    pow = len(str(n))

    total = 0

    while n > 0:
        d = n % 10
        total+= d ** pow
        n = n // 10
    return temp == total

print(check_armstrong(113))
```

**Time Complexity:** O(d) where d = number of digits

**Trick:**
- Armstrong number = sum of each digit raised to the power of total number of digits equals the number itself
- Example: 153 → 1³ + 5³ + 3³ = 1 + 125 + 27 = 153 ✓
- Store original in `temp`, get digit count with `len(str(n))`, then extract and sum each digit

---

## 3. Strong Number

**Problem Name:** Check if a number is a Strong Number

**Pattern Name:** Digit Factorial Sum (Each digit's factorial summed)

**Code:**
```python
def strong_number(n):
    org = n

    total = 0

    if n <= 0:
        return False

    while n > 0:
        d = n % 10
        fact = 1

        for i in range(1,d+1):
            fact *= i

        total+=fact
        n = n // 10

    return org == total

print(strong_number(145))
```

**Time Complexity:** O(d × k) where d = number of digits and k = max digit value (≤9, so effectively O(d))

**Trick:**
- Strong number = sum of factorial of each digit equals the number itself
- Example: 145 → 1! + 4! + 5! = 1 + 24 + 120 = 145 ✓
- Compute factorial of each digit using a simple loop, then sum all factorials

---

## 4. Perfect Number

**Problem Name:** Check if a number is a Perfect Number

**Pattern Name:** Divisor Sum (Sum of proper divisors equals the number)

**Code:**
```python
def check_perfact(num):
    if num <= 1:
        return False

    total = 1
    i = 2

    # here we only iterate to square of i
    while i * i <= num:
        if num % i == 0:
            total+=i

            # to avoid the numbe twice if it is prefact square
            if num != num // i:
                total += num // i
        i+=1
    return total == num


print(check_perfact(28))
```

**Time Complexity:** O(√n) — loop runs only up to square root of num

**Trick:**
- Perfect number = sum of its proper divisors (excluding itself) equals the number
- Example: 28 → 1 + 2 + 4 + 7 + 14 = 28 ✓
- Only iterate `i` up to `√num`, and add both `i` and `num // i` as divisor pairs
- Guard against perfect squares (`num != num // i`) so a divisor isn't added twice
- Start `total = 1` (1 is always a proper divisor), skip `num <= 1` early

---

## 5. Harshad Number

**Problem Name:** Check if a number is a Harshad (Niven) Number

**Pattern Name:** Digit Sum Divisibility (Number divisible by sum of its digits)

**Code:**
```python
def harshad_number(n):
    num = n
    sum = 0

    while num > 0:
        sum += num % 10
        num//= 10

    if n % sum == 0:
        return True
    else:
        return False

print(harshad_number(21))
```

**Time Complexity:** O(d) where d = number of digits

**Trick:**
- Harshad number = number divisible by the sum of its digits
- Example: 21 → 2 + 1 = 3, and 21 % 3 == 0 ✓
- Extract digits with `% 10` and sum them, then check `n % sum == 0`
- Note: after the digit loop `num` becomes 0, so the divisibility check must use the original `n`, not `num`

---

## 6. Replace Zeros With Ones

**Problem Name:** Replace every digit `0` in a number with `1`

**Pattern Name:** String Manipulation (Convert → Replace → Convert back)

**Code:**
```python
class Solution:
    def replaceZerosWithOnes(self, N: int) -> int:
        return int(str(N).replace('0','1'))
```

**Time Complexity:** O(d) where d = number of digits

**Trick:**
- Convert the number to a string, replace `'0'` with `'1'`, then convert back to `int`
- Example: 10203 → 11213 ✓
- One-liner instead of looping through digits

---

## 7. Digit Sum

**Problem Name:** Repeated digit sum until a single digit remains (Digital Root)

**Pattern Name:** Digital Root (Repeated Reduction)

**Code:**
```python
def digit_sum(num):
    while num >= 10:
        digit_sum = 0
        while num > 0:
            digit_sum += num % 10
            num //= 10
        num = digit_sum
    return num

print(digit_sum(126219))
```

**Time Complexity:** O(d²) worst case (each pass strips digits and the number shrinks)

**Trick:**
- Keep summing the digits until `num < 10` — the result is the digital root
- Example: 126219 → 1+2+6+2+1+9 = 21 → 2+1 = 3 ✓
- Shortcut formula for `n > 0`: `1 + (n - 1) % 9` (and `0` stays `0`)
