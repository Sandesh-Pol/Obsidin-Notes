
# TCS NQT - Number Pattern Notes

## Index 

1. [Palindrome Number](#1-palindrome-number)
2. [Armstrong Number](#2-armstrong-number)
3. [Strong Number](#3-strong-number)
4. [Perfect Number](#4-perfect-number)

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
