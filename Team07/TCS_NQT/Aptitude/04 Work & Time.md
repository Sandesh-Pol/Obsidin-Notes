# Time and Work — TCS NQT 2027

**Quantitative Aptitude | Pattern-wise notes, formulas, shortcuts and solved examples**

**Scope:** Time and Work, Efficiency, Men–Days–Hours, Wages, Pipes and Cisterns, and related mixed problems.

Prepared from the supplied study material and expanded with additional NQT-style question patterns. The examples and practice questions are for preparation, not claimed to be verified previous-year questions. The priority labels are study recommendations, not official TCS weightage predictions.

---

## 1. Pattern checklist

Use this checklist to track preparation.

| No. | Question pattern | Best method | Priority |
|---:|---|---|---|
| 1 | Partial work and total time | Fraction / unit rate | Core |
| 2 | Two workers together | Product ÷ sum / LCM | Core |
| 3 | Three or more workers together | LCM | Core |
| 4 | Missing worker's individual time | Subtract rates | Core |
| 5 | Pairwise combined times (AB, BC, CA) | Add pair rates and halve | High |
| 6 | Work completed and remaining | LCM / stage work | Core |
| 7 | Workers working one after another | Stage table | Core |
| 8 | Worker joins or leaves midway | Stage table | Core |
| 9 | Unknown joining/leaving time | Total-work equation | High |
| 10 | Efficiency and time ratio | Inverse ratio | Core |
| 11 | Efficiency factor and time difference | Ratio units | High |
| 12 | Percentage change in efficiency or time | Multiplier | Core |
| 13 | Workers and days | Man-days | Core |
| 14 | Deadline, additional or reduced workers | Remaining man-days | Core |
| 15 | Workers, days, hours, work quantity | MDH cross multiplication | Core |
| 16 | Machines and production | Machine-hours | High |
| 17 | Men, women and children equivalence | Common efficiency unit | High |
| 18 | Different group combinations | Simultaneous rate equations | Extension |
| 19 | Wages and contribution | Rate × time ratio | High |
| 20 | Positive and negative work | Net rate | High |
| 21 | Pipes filling together | LCM / combined rate | Core |
| 22 | Inlet and outlet / leakage | Signed rates | Core |
| 23 | Unknown leak or pipe rate | Difference of rates | Core |
| 24 | Pipes opened/closed at different times | Stage table | High |
| 25 | Partially filled tank / given litres | Remaining capacity | High |
| 26 | Rest days and working shifts | Cycle counting | High |
| 27 | Alternate-day work | Cycle + remainder | High |
| 28 | Repeating schedules with different rates | Cycle + remainder | Extension |
| 29 | Changing efficiency midway | Phase-by-phase equation | High |
| 30 | Data sufficiency and consistency | Check information / rates | Extension |

---

## 2. Foundation: the only three quantities you need

| Quantity | Meaning | Formula |
|---|---|---|
| Work (W) | Total task completed, in chosen units | W = R × T |
| Rate / efficiency (R) | Work done per day or per hour | R = W / T |
| Time (T) | Time spent working | T = W / R |

If A completes a job in a days:

- A's one-day work = 1/a of the job.
- Work completed in d days = d/a.
- Remaining work = 1 − d/a, provided the job has not already finished.

For one day at a constant rate, the amount completed is the person's daily efficiency. Higher efficiency means fewer days for the same work.

### 2.1 The LCM method — the default NQT shortcut

Avoid repeatedly adding fractions. Choose total work as the LCM of the given completion times.

Example: A can complete a job in 12 days and B in 18 days.

| Worker | Individual time | Daily work |
|---|---:|---:|
| A | 12 days | 36/12 = 3 units |
| B | 18 days | 36/18 = 2 units |
| A + B | — | 5 units |

Total work = LCM(12, 18) = 36 units.

Time together = 36/5 = **7.2 days**.

**Four-step rule**

1. Take LCM of known times as total work.
2. Divide total work by each person's time to get daily efficiency.
3. Add helping rates and subtract opposing rates.
4. Divide the required work by the relevant net rate.

LCM is a convenient choice, not an actual quantity specified by the question. If rates are given directly, the ratio method may be faster. For fractional times, choose any convenient total work that simplifies the rates.

### 2.2 Quick recognition table

| If you read… | Immediately do… |
|---|---|
| Together, jointly, simultaneously | Add daily rates |
| Alone, individually | Use W / individual rate |
| Leaves, joins, starts later | Split into stages |
| Twice as efficient | Rate ratio 2:1; time ratio 1:2 |
| Fewer days / finishes earlier | Difference of individual times |
| More workers, same work | Inverse proportion |
| Different hours / quantities | Worker-hours equation |
| Wages, payment, share | Contribution ratio |
| Leakage, removes, destroys | Negative rate |
| Alternate days | Find cycle output, then final part |
| Tank already filled | Compute only remaining required volume |

---

# Part A — Basic Work and Combined Rates

## Pattern 1 — Partial work and full completion time

**Identify:** A completes a fraction of a job in a given number of days, or completes only part of the job.

### Formulas

- If full completion takes a days, fraction done in d days = d/a.
- If fraction f is done in d days, full time = d/f.
- If remaining fraction is r, completed fraction = 1 − r.

### Solved example

A completes 3/8 of a job in 9 days. How long will the whole job take?

- 3 parts take 9 days.
- 1 part takes 3 days.
- 8 parts take 24 days.

**Answer: 24 days.**

**Shortcut:** Full time = 9 × 8/3 = 24.

**Trap:** Divide by the fraction completed, not by the remaining fraction.

## Pattern 2 — Two workers together

**Identify:** A alone takes a days, B alone takes b days. Both work throughout.

$$T=\frac{ab}{a+b}$$

### Solved example

A takes 15 days and B takes 20 days. How long together?

- Total work = 60 units.
- A = 4 units/day; B = 3 units/day.
- Combined time = 60/7.

**Answer: 8 4/7 days.**

**Fast way:** 15 × 20 / (15 + 20) = 300/35 = 60/7.

**Check:** The combined time must be smaller than 15 days if both contribute positively.

## Pattern 3 — Three or more workers together

$$T=\frac{1}{\frac1a+\frac1b+\frac1c}$$

For three workers, the equivalent formula is abc/(ab + bc + ca), but LCM is usually easier.

### Solved example

A, B and C complete a task alone in 12, 18 and 36 days.

- Work = 36 units.
- Daily rates = 3, 2 and 1.
- Combined daily work = 6.
- Time = 36/6.

**Answer: 6 days.**

**Shortcut:** If n identical workers each take d days, together they take d/n days.

## Pattern 4 — Find an unknown worker's time

**Identify:** A alone takes a days, and A+B together take t days.

$$R_B=\frac1t-\frac1a,\qquad T_B=\frac{at}{a-t}$$


This formula assumes positive rates and t < a.

### Solved example

A alone takes 30 days; A and B together take 20 days.

- Work = LCM(30, 20) = 60.
- A = 2 units/day.
- A+B = 3 units/day.
- B = 3 − 2 = 1 unit/day.

**Answer: B alone takes 60 days.**

### Three-worker variation

A takes 12 days, B takes 18 days, and A+B+C take 5 days.

- Work = LCM(12, 18, 5) = 180.
- A = 15; B = 10; A+B+C = 36.
- C = 36 − 15 − 10 = 11 units/day.

**Answer: C takes 180/11 days.**

**Trap:** Subtract rates, not times.

## Pattern 5 — Given pairwise combined times: AB, BC, CA

If A+B finish in x days, B+C in y days, C+A in z days:

$$R_{ABC}=\frac12\left(\frac1x+\frac1y+\frac1z\right)$$

Each worker appears twice in the sum of the pair rates.

### Solved example

A+B take 12 days; B+C take 15 days; C+A take 20 days. Find the time for all three and A alone.

- Total work = 60.
- AB = 5, BC = 4, CA = 3 units/day.
- ABC = (5 + 4 + 3)/2 = 6 units/day.
- A = ABC − BC = 6 − 4 = 2.
- B = ABC − CA = 3.
- C = ABC − AB = 1.

**Answers: All three = 10 days; A alone = 30 days.**

**Fast way:** Add all pair rates, halve, and subtract the opposite pair to find an individual.

**Check:** Negative individual rates indicate contradictory data unless opposing work is intended.

---

# Part B — Work Completed, Joining and Leaving

## Pattern 6 — Find completed or remaining work

### Solved example

A takes 18 days and B takes 24 days. Both work for 4 days. Find the remaining fraction.

- Work = 72 units.
- A = 4; B = 3 units/day.
- Work done = 4 × 7 = 28 units.
- Remaining = 72 − 28 = 44 units.

**Answer: Remaining fraction = 44/72 = 11/18.**

**Fast way:** Once the rates are integers, multiply by days and subtract from total work.

## Pattern 7 — One worker starts, another finishes

### Solved example

A can finish a job in 30 days. A works for 12 days, and B (40 days alone) completes the remaining work.

- Work = 120 units.
- A = 4; B = 3.
- A completes 12 × 4 = 48.
- Remaining = 72.
- B needs 72/3 = 24 days.

**Answer: Total time = 12 + 24 = 36 days.**

**Direct shortcut:** If A works d days, B's remaining time = b(1 − d/a), provided A has not completed the job.

## Pattern 8 — One worker joins or leaves midway

Use a small table instead of a long equation.

### Example A: A leaves

A takes 20 days and B takes 30 days. They work together for 8 days, then A leaves.

- Work = 60.
- A = 3; B = 2.

| Stage | Workers | Time | Work |
|---|---|---:|---:|
| 1 | A+B | 8 days | 5 × 8 = 40 |
| 2 | B | 20/2 = 10 days | 20 |

**Answer: 10 more days; 18 days from the start.**

### Example B: B joins later

A takes 12 days and B takes 18 days. A works alone for 4 days, then B joins.

- Work = 36; A = 3; B = 2.
- A completes 4 × 3 = 12.
- Remaining = 24.
- Together they need 24/5 = 4.8 days.

**Answer: 8.8 days from the start.**

**Trap:** Distinguish "more days" from "total days."

## Pattern 9 — Find the unknown joining or leaving time

When total duration is known, assign a variable to the period in which both workers are active.

### Solved example

A alone can finish in 12 days and B alone in 18 days. They start together, but B leaves after x days. The work finishes in 10 days.

- Work = 36; A = 3; B = 2.
- A works for all 10 days, producing 30 units.
- B must contribute the remaining 6 units.

$$3(10)+2x=36 \Rightarrow x=3$$


**Answer: B leaves after 3 days.**

**Fast way:** Ignore the stages and count each person's actual total working time.

### Late-joining variation

A takes 15 days, B takes 30 days, and A begins first. The job finishes in 12 days. B joins after x days.

- Work = 30; A = 2; B = 1.
- A contributes 24, B contributes 6, so B worked 6 days.

**Answer: B joins after 12 − 6 = 6 days.**

---

# Part C — Efficiency and Percentage Shortcuts

## Pattern 10 — Ratio of efficiencies and times

For the same work:

$$E_A:E_B=m:n \Rightarrow T_A:T_B=n:m$$

If times are in ratio p:q:r, efficiencies are in ratio 1/p : 1/q : 1/r. For three or more workers, take reciprocals, then simplify; do not merely reverse the order.

### Solved example

Efficiency of A:B is 3:2. B takes 30 days. Find A's time and combined time.

- Rate units: A = 3, B = 2.
- Total work = B's rate × time = 2 × 30 = 60.
- A alone = 60/3 = 20 days.
- Together = 60/5 = 12 days.

**Answers: 20 days and 12 days.**

**Fast way:** Use the given efficiency ratio directly as daily work units.

## Pattern 11 — Efficiency factor and difference in completion times

If A is k times as efficient as B (k > 1) and finishes d days earlier:

$$T_A=\frac{d}{k-1},\quad T_B=\frac{kd}{k-1}$$


Their combined time = kd/[(k−1)(k+1)].

### Solved example

A is three times as efficient as B and finishes 24 days earlier.

- Efficiency ratio A:B = 3:1.
- Time ratio A:B = 1:3.
- Difference of 2 parts = 24 days.
- One part = 12 days.
- A = 12 days, B = 36 days.

Together: work = 36 units; rate = 3 + 1 = 4.

**Answer: Together = 9 days.**

**Remember:** "Twice as efficient" means 2 times the rate, or 100% more efficient.

## Pattern 12 — Percentage increase or decrease in efficiency

For the same work:

$$text{New time}=\frac{\text{Old time}}{\text{New rate multiplier}}$$

| Change | New time | Time change |
|---|---|---|
| Efficiency rises by p% | Old time × 100/(100+p) | Decreases by 100p/(100+p)% |
| Efficiency falls by p% | Old time × 100/(100−p) | Increases by 100p/(100−p)% |
| Time decreases by p% | New rate = old rate × 100/(100−p) | Rate rises by 100p/(100−p)% |
| Time increases by p% | New rate = old rate × 100/(100+p) | Rate falls by 100p/(100+p)% |

For a decrease, p must be less than 100.

### Quick multiplier table

| Efficiency change | New time : old time |
|---|---|
| +10% | 10:11 |
| +20% | 5:6 |
| +25% | 4:5 |
| +50% | 2:3 |
| +100% | 1:2 |
| −20% | 5:4 |
| −25% | 4:3 |
| −50% | 2:1 |

### Example A

A takes 24 days. B is 20% more efficient.

New time = 24 × 100/120 = **20 days**.

### Example B

A takes 20% less time than B. By what percentage is A more efficient?

- Time ratio A:B = 80:100 = 4:5.
- Efficiency ratio A:B = 5:4.
- Increase = (5−4)/4 × 100 = **25%**.

**Trap:** A 25% increase in efficiency does not mean a 25% decrease in time; it means a 20% decrease.

---

# Part D — Workers, Days, Hours and Production

## Pattern 13 — More or fewer workers

For identical workers doing the same work with equal daily hours:

$$M_1D_1=M_2D_2$$

### Solved example

6 workers can finish a job in 20 days. How many days for 10 workers?

- Total effort = 6 × 20 = 120 worker-days.
- Required time = 120/10.

**Answer: 12 days.**

**Quick check:** More workers must mean fewer days, all else equal.

## Pattern 14 — Deadline changes and additional workers

### Solved example

20 workers plan to finish a job in 30 days. After 12 days, the remaining work must finish in 10 more days.

- Total effort = 20 × 30 = 600 worker-days.
- Completed effort = 20 × 12 = 240.
- Remaining effort = 360.
- Required total workers = 360/10 = 36.
- Additional workers = 36 − 20.

**Answer: 16 additional workers (36 total).**

### Variation — a fraction already completed

12 workers complete 2/5 of a job in 10 days. How many workers are required to complete the rest in 9 days?

- 2 parts of work require 120 worker-days.
- 1 part requires 60; remaining 3 parts require 180.
- Workers = 180/9 = **20 workers**.

### Variation — workers leave

15 workers can finish in 24 days. After 8 days, 5 leave.

- Remaining worker-days = 15 × (24−8) = 240.
- Remaining workforce = 10.
- Further time = 240/10 = 24 days.

**Answer: 32 days total.**

**Shortcut:** Treat worker-days as a fixed stock of effort. Subtract effort already used.

**Trap:** If a required workforce is fractional, round up to the next whole worker when the question asks for the minimum number required to meet a deadline.

## Pattern 15 — Men–Days–Hours–Work (MDH)

Let M = workers, D = working days, H = hours/day, E = output per worker per hour, W = work quantity.

$$W=M\times D\times H\times E$$

$${M_1D_1H_1E_1}{W_1}=\frac{M_2D_2H_2E_2}{W_2}$$

If efficiency is the same, cancel E.

### Solved example

18 workers, working 6 hours/day, produce 24 units in 8 days. How many days will 12 workers, working 9 hours/day, need to produce 36 units?

$$D_2=8\times\frac{36}{24}\times\frac{18}{12}\times\frac69
=12$$

**Answer: 12 days.**

### How to remember the direction

When finding new days:

- More work → multiply by W₂/W₁.
- More workers → multiply by M₁/M₂.
- More hours/day → multiply by H₁/H₂.
- More efficiency → multiply by E₁/E₂.

### Variation — find hours/day

15 workers complete a job in 12 days working 8 hours/day. Find the hours per day for 20 workers to finish the same work in 18 days.

15 × 12 × 8 = 20 × 18 × H

**Answer: H = 4 hours/day.**

## Pattern 16 — Machines and production

Use the same principle as worker-hours.

$$Q=M\times T\times\text{output per machine per hour}$$

### Solved example

5 machines make 300 products in 6 hours. How many products will 8 identical machines make in 5 hours?

- One machine produces 300/(5×6) = 10 products/hour.
- Output = 8 × 5 × 10.

**Answer: 400 products.**

**Fast ratio:** 300 × 8/5 × 5/6 = 400.

### Variation — same production, different machine efficiency

4 machines produce a batch in 10 hours. If 5 replacement machines each work at 80% of the original machine rate, time = 4×10/(5×0.8) = **10 hours**.

## Pattern 17 — Men, women and children equivalence

**Identify:** One type of worker does as much work as a certain number of another type.

Choose the smallest convenient common unit.

### Solved example

3 men and 5 women complete a task in 18 days. One man does as much work per day as two women. How many days will 4 men and 6 women take?

- Set 1 woman = 1 rate unit; 1 man = 2.
- Old group rate = 3×2 + 5 = 11.
- New group rate = 4×2 + 6 = 14.
- Total work = 11 × 18 = 198.

**Answer: 198/14 = 99/7 = 14 1/7 days.**

### Three-type variation

1 man = 2 women, 1 woman = 3 children (in work rate).

Taking 1 child = 1 unit:

- Child = 1, woman = 3, man = 6.
- 2 men + 3 women + 4 children = 12 + 9 + 4 = 25 child-equivalent units/day.

**Shortcut:** Convert before using any worker-day formula. Do not simply add headcounts with unequal rates.

## Pattern 18 — Different groups with unknown individual efficiencies

If two combinations of different worker types complete the same work, write their daily rates as algebraic sums.

### Solved example

2 men and 3 women finish a task in 12 days. 3 men and 2 women finish it in 10 days. Find the time for one man and one woman together.

Let m and w be daily rates. Choose total work = 60 units.

$$2m+3w=5,\qquad 3m+2w=6$$

Add: 5m + 5w = 11, so m+w = 11/5.

Time = 60/(11/5) = **300/11 days**.

**Fast way:** If the required combination can be formed by adding/subtracting given groups, avoid solving each rate separately.

---

# Part E — Work and Wages

## Pattern 19 — Wages proportional to contribution

For equal payment per unit of work:

$$text{Wage ratio}=E_A T_A:E_B T_B:E_C T_C$$

If all work for the same duration, divide wages according to efficiencies. If rates are equal, divide according to working durations.

### Example A — same days

A, B and C individually take 10, 15 and 30 days. They work together and earn ₹6,600.

- Work = 30; rates = 3:2:1.
- Total ratio = 6.
- C receives 6,600 × 1/6.

**Answer: C's share = ₹1,100.**

### Example B — different days

A can finish in 20 days and works 10 days. B can finish in 30 days and works 15 days. Total wages = ₹5,400.

- A's contribution = 10/20 = 1/2.
- B's contribution = 15/30 = 1/2.
- Work ratio = 1:1.

**Answer: Each gets ₹2,700.**

### Example C — helper joins midway

A and B alone need 12 and 24 days. A works 4 days alone, then B joins until completion. Total wage = ₹3,000.

- Work = 24; A = 2, B = 1.
- Phase 1: A does 8 units.
- Remaining 16 units; both work 16/3 days.
- A contribution = 8 + 2×16/3 = 56/3.
- B contribution = 16/3.
- Ratio = 56:16 = 7:2.

**Answer: A earns ₹7,000/3; B earns ₹2,000/3** (approximately ₹2,333.33 and ₹666.67).

**Trap:** Use actual work contributed, not just the number of workers or the ratio of individual completion times.

---

# Part F — Pipes and Cisterns

The same Time and Work model applies. Total work becomes tank capacity, and rate becomes volume filled or emptied per hour/minute.

| Pipe type | Rate sign |
|---|---|
| Inlet / filling pipe | Positive |
| Outlet / emptying pipe | Negative |
| Leak | Negative |

## Pattern 20 — Positive and negative work

A person can build a wall in a days; another destroys it in b days.

$$text{Net rate}=\frac1a-\frac1b,\quad T=\frac{ab}{b-a}$$

This completion formula assumes b > a, constant rates, and a positive net rate.

### Solved example

A builds a wall in 12 days; B destroys the same wall in 36 days.

- Work = 36 units.
- A = +3, B = −1.
- Net rate = 2 units/day.

**Answer: 18 days.**

If the opposing rate equals the building rate, no net progress occurs. If it exceeds the building rate, an initially unbuilt wall cannot be completed while both act.

## Pattern 21 — Two or more inlets filling together

### Solved example

A pipe fills a tank in 10 hours and another fills it in 15 hours.

- Capacity = 30 units.
- Rates = 3 and 2 units/hour.
- Net = 5.

**Answer: 6 hours.**

**Fast formula for two inlets:** ab/(a+b).

## Pattern 22 — Inlet and outlet open together

### Solved example

A fills a tank in 6 hours, B fills it in 8 hours, and C empties it in 24 hours. All are open.

- Capacity = 24.
- Rate A = +4, B = +3, C = −1.
- Net = +6 units/hour.

**Answer: 4 hours.**

### One inlet and one outlet shortcut

If inlet takes a hours and outlet takes b hours, filling time = ab/(b−a), when b > a.

Example: Inlet 8 hours, outlet 12 hours → 96/4 = **24 hours**.

**Check:** With a leak active, filling must take longer than with the same inlet(s) alone.

## Pattern 23 — Find the unknown leakage time

### Solved example

A pipe fills a tank in 8 hours, but because of a leak it takes 12 hours.

- Capacity = 24.
- Healthy rate = 3 units/hour.
- Actual rate = 2 units/hour.
- Leak rate magnitude = 3−2 = 1 unit/hour.

**Answer: The leak alone empties the full tank in 24 hours.**

**Direct formula:** If normal fill time = a and delayed fill time = t (> a), leakage time = at/(t−a).

## Pattern 24 — Pipes open or close partway

### Example A — pipe closes

A fills a tank in 10 hours; B fills it in 15 hours. Both run for 4 hours and B is then closed.

- Capacity = 30; A = 3, B = 2.
- Filled in 4 hours = 4×5 = 20.
- Remaining = 10.
- A needs 10/3 hours = 3 h 20 min more.

**Answer: 7 h 20 min total.**

### Example B — different opening times

A fills an empty tank in 12 hours; B fills it in 18 hours. A opens at 8:00 AM, B at 10:00 AM.

- Capacity = 36; A = 3, B = 2.
- From 8 to 10, A fills 6 units.
- Remaining = 30; combined rate = 5.
- Remaining time = 30/5 = 6 hours.

**Answer: Tank fills at 4:00 PM.**

**Important:** If the tank becomes full or empty before the next scheduled event, stop that stage at the boundary and follow the question's stopping rule. A tank cannot have negative volume or exceed capacity.

## Pattern 25 — Partially filled tank and actual litres

### Example A — tank partially filled

A tank is initially 1/4 full. An inlet fills the tank in 12 hours and an outlet empties it in 24 hours. Both are open.

- Capacity = 24.
- Net rate = 2−1 = 1 unit/hour.
- Initially filled = 6; remaining = 18.

**Answer: 18 hours.**

### Example B — actual rates in litres/minute

A 600-litre tank is initially 120 litres full. An inlet supplies 30 L/min, and an outlet drains 10 L/min.

- Remaining volume = 480 L.
- Net fill = 20 L/min.
- Required time = 480/20.

**Answer: 24 minutes.**

### Example C — net drain

A 200-litre tank contains 150 litres. Inflow = 5 L/min and outflow = 20 L/min.

- Net drainage = 15 L/min.
- Emptying time = 150/15.

**Answer: 10 minutes.**

---

# Part G — Alternate Days, Breaks and Variable Rates

## Pattern 26 — Working days vs calendar days

### Solved example

A needs 16 working days. A works 4 days, takes a 2-day break, then resumes continuously.

- Active working days = 16.
- Total calendar elapsed time = 16 + 2.

**Answer: 18 days.**

### Repeated rest-day variation

A needs 10 working days and works 3 days, then rests 1 day, repeating.

- 3 full blocks of 3 working days = 9 workdays.
- Three rest days are taken before the 10th working day.
- The work finishes on calendar day 13.

**Answer: 13 calendar days.**

**Trap:** Do not count a rest day after the job has finished.

## Pattern 27 — Alternate-day working

### Solved example

A alone needs 12 days, B alone needs 18 days. They work on alternate days, starting with A.

- Work = 36 units.
- A = 3/day; B = 2/day.
- One 2-day cycle completes 5 units.
- After 7 full cycles (14 days): 35 units.
- Remaining = 1 unit.
- Next turn is A; time needed = 1/3 day.

**Answer: 14 1/3 days.**

### If B starts instead

After 14 days, 35 units are completed. B works next, taking 1/2 day for the final unit.

**Answer: 14 1/2 days.**

**Fast algorithm:**

1. Find the output of one entire cycle.
2. Count complete cycles without passing the target.
3. Finish the leftover work using the exact order of turns.
4. The last partial day = remaining units / current worker rate.

**Trap:** Multiplying the average combined rate by time can give a wrong final fractional day. If the final stage falls exactly at a work-cycle boundary, stop immediately.

## Pattern 28 — Repeating schedules with 3 or more workers

### Solved example

A, B, C work in order, one day each, repeating. Their individual times are 12, 15 and 20 days.

- Work = 60; A = 5, B = 4, C = 3.
- One 3-day cycle produces 12 units.
- 5 complete cycles finish exactly 60 units.

**Answer: 15 days.**

### Different-shift example

A works 2 days, then B works 1 day; repeat. A takes 12 days and B takes 24 days.

- Work = 24; A = 2, B = 1.
- One 3-day cycle: 2×2 + 1 = 5 units.
- After 4 cycles (12 days), 20 units are done.
- A completes 4 remaining units in 2 days.

**Answer: 14 days.** No final B day is needed.

## Pattern 29 — Efficiency changes during the work

### Solved example

A can complete a job in 20 days at normal efficiency. A works normally for 8 days, then works 50% faster.

- Work = 20 units; normal rate = 1 unit/day.
- First stage completes 8 units.
- Remaining = 12.
- New rate = 1.5 units/day.
- New-stage time = 12/1.5 = 8 days.

**Answer: 16 days total.**

### Efficiency changes for a group

10 workers complete a job in 18 days at their normal rate. After 6 days, their individual output falls by 20%. They continue with the same number of workers.

- Total work = 180 normal worker-days.
- Completed = 60; remaining = 120.
- New group rate = 10 × 0.8 = 8 normal worker-day units/day.
- Remaining time = 120/8 = 15 days.

**Answer: 21 days total.**

## Pattern 30 — Data sufficiency and consistency

Question: Can B finish a job in less than 30 days?

Statement I: A+B can finish in 12 days.

Statement II: A alone can finish in 20 days.

- I alone: Many different A and B rates can produce the same combined rate. Insufficient.
- II alone: No information about B. Insufficient.
- Both: B = 1/12−1/20 = 1/30. B takes exactly 30 days. The answer to the question is "No."

**Answer: Both statements together are sufficient; neither alone is sufficient.**

**Remember:** In a data-sufficiency question, a definite "No" is sufficient. Use the option scheme printed in the exam; option letters can vary.

### Consistency checks

- Helping workers together should take less time than each alone.
- A positive unknown worker cannot have a negative calculated rate.
- Work already completed in a stage cannot exceed the total if the task is supposed to end during that stage.
- A positive net inlet is necessary to fill an initially not-full tank under a constant schedule.

---

# Part H — Master Formula Sheet

Use a, b, c for individual completion times; t for a combined time; E for efficiency; M for number of workers; D for days; H for hours/day; W for work.

| Situation | Formula / shortcut |
|---|---|
| Fundamental relationship | W = Rate × Time |
| Individual one-day work | 1/a of full job |
| Work done in d days | d/a of full job |
| Full time if fraction f done in d days | d/f |
| Two workers together | ab/(a+b) |
| Three workers together | abc/(ab+bc+ca) |
| Unknown B, given A in a and AB in t | at/(a−t) |
| All three given pair times x,y,z | 2/(1/x+1/y+1/z) |
| A and B opposing, net positive | ab/(b−a), b>a |
| Unknown leak (normal a, delayed t) | at/(t−a) |
| LCM setup | W = LCM(times); each rate = W/time |
| Remaining work | W − sum of completed work |
| Same work: efficiency ratio m:n | Time ratio n:m |
| A k times B; d days earlier | A=d/(k−1), B=kd/(k−1) |
| Efficiency increases p% | New time = old time × 100/(100+p) |
| Efficiency decreases p% | New time = old time × 100/(100−p) |
| Equal workers, same work and hours | M₁D₁=M₂D₂ |
| General production formula | W=MDHE |
| Additional workers | Required total − existing workers |
| Wages | Rate × actual time contribution |
| Tank initially fraction f full | Remaining fill = (1−f) × capacity |
| Positive net rate | Sum of all signed rates |
| Alternating days / rest cycles | Cycle work + exact remainder |
| Final partial period | Remaining work/current rate |

## Fast unit conversions

| Decimal/fraction of an hour | Minutes |
|---|---:|
| 1/6 | 10 |
| 1/4 | 15 |
| 1/3 | 20 |
| 1/2 | 30 |
| 2/3 | 40 |
| 3/4 | 45 |
| 0.1 | 6 |
| 0.2 | 12 |
| 0.8 | 48 |

A fractional **working day** represents that fraction of the working day's duration. Do not automatically convert it to 24 hours if a daily work shift is specified.

---

# Part I — Exam Strategy: solve faster

## A 4-step decision process

1. **Identify:** Is it a rate, ratio, workforce, wage, pipe or repeating-schedule problem?
2. **Represent:** Choose total work using LCM, or use the given rate ratio directly.
3. **Calculate:** Write only the active rates and actual working time.
4. **Check:** Does the answer match physical meaning and requested units?

## Which method should I use?

- Two individual times, both throughout: direct formula or LCM.
- Three workers, missing person or mixed phases: LCM.
- Relative efficiency without individual times: ratio units.
- Group size/hours/production changed: worker-hours.
- Inlet and outlet: signed rate, not positive headcount.
- A repeating schedule: cycle method, never blindly average.
- Wages: contribution = actual rate × actual duration.

## Common exam traps

| Trap | Correct habit |
|---|---|
| Adding completion times | Add rates instead |
| Forgetting a reciprocal | Time = work/rate |
| Subtracting time percentages directly | Use reciprocal rate multiplier |
| Applying inverse ratio to different workloads | Include work quantity |
| Counting a worker who has already left | Use actual active days |
| Answering extra days when total days were asked | Add completed stages |
| Ignoring original tank contents | Compute remaining volume |
| Assuming a leakage is positive | Subtract its rate |
| Incorrectly rounding time | Keep exact fraction until the answer |
| Rounding down required workers | Round up when meeting a deadline |
| Missing final partial shift | Finish using the next active rate |
| Counting rest after completion | Stop when the work ends |
| Dividing wages by time alone | Include efficiencies |
| Treating all workers as identical | Convert to equivalent units |
| Mixing minutes and hours | Convert to one time unit first |

# TCS NQT 2027 — Time and Work: Top 30 Reported PYQs

**Quantitative Aptitude | Multiple-choice quiz | 30 questions | Suggested time: 40 minutes**

**Note:** The same 30 reported PYQ questions are retained; the options are arranged or reconstructed for this quiz and are not necessarily the original exam choices. The questions come from third-party exam reconstructions and collections, not an official TCS paper. 27 are attributed to 2020–2025 exams or batches, and Q12, Q17 and Q30 are undated reported PYQs. Q30 has weaker provenance. The answer key uses independently calculated answers where published keys were inaccurate.

---

# Questions

### Q01.

*Source: [25 March 2025; Q4](https://onlinestudy4u.in/tcs-nqt-2025-actual-asked-questions/).*

A job requires 14 days if two equally efficient men work on it. Determine the workforce needed to complete it in four days.

- **A.** 6 workers
- **B.** 7 workers
- **C.** 8 workers
- **D.** 10 workers
Answer : 
1. **Calculate total man-days required:**
$$2\text{ men} \times 14\text{ days} = 28\text{ man-days}$$

2. **Divide by the new target days (4):**
$$\text{Workforce needed} = \frac{28}{4} = \mathbf{7}\text{ workers}$$

---
### Q02.

*Source: [2024 collection; Q2](https://placementpapers.app/tcs/2024/).*

The individual completion periods of A, B and C are 12, 15 and 20 days. Calculate the completion period if all three begin and work together.

- **A.** 4 days
- **B.** 6 days
- **C.** 5 days
- **D.** 7 days

---

### Q03.

*Source: [12 September 2021, morning slot; Q48](https://www.scribd.com/document/555061403/TCS-NQT-Solved-Paper-12th-Sept-2021-Morning-Slot).*

The daily efficiencies of A, B and C are proportional to 3:7:5. Their joint completion time is 21 days. Determine how long B would require on his own.

- **A.** 45 days
- **B.** 30 days
- **C.** 42 days
- **D.** 28 days
1. **Find their combined daily efficiency:**  
    $$ 3+7+5=15\text{\ units/day}$$
2. **Calculate total work (Combined Efficiency × Joint Time):**  
    $$text{Total\ Work}=15\times 21\text{\ units}$$
    _(Tip: Do not multiply \(15 ** 21\) yet—leaving it factored makes division instant.)_
    
3. **Divide Total Work by B's daily efficiency (\(7\)):**  
    $$text{Time\ for\ B}=\frac{15\times 21}{7}=15\times 3=\mathbf{45}\text{\ days}$$

---

### Q04.

*Source: [26 October 2020, afternoon slot; Q6](https://www.scribd.com/document/1090805968/TCS-NQT-26th-Oct-12-30-pm-to-3-30-pm-Slot-Analysis-pdf).*

A's individual task duration is 26 days. B's output rate exceeds A's by 30%. Find B's individual completion time.

- **A.** 24 days
- **B.** 23 days
- **C.** 18 days
- **D.** 20 days
1. **Set daily efficiencies:**
    $$text{A's efficiency} = 100\text{ units/day}$$
    $$text{B's efficiency} = 130\text{ units/day}$$
2. **Calculate total work (A's Efficiency × A's Time):**  
    $$text{Total\ Work}=100\times 26\text{\ units}$$
3. **Divide Total Work by B's efficiency (\(130\)):**  
    $$text{Time\ for\ B}=\frac{100\times 26}{130}=\frac{100\times 2}{10}=\mathbf{20}\text{\ days}$$$
---

---

### Q05.

*Source: [25 October 2020, morning slot; Q14](https://www.scribd.com/document/505097916/FACE-25th-Oct-8-am-to-11-am).*

B requires ten days longer than A when each performs the same task alone. Their joint work is completed after twelve days. What is B's solo completion period?

- **A.** 20 days
- **B.** 30 days
- **C.** 24 days
- **D.** 36 days
1. **Set variables for their times:**
    - Let A's time = \(x\) days.
    - Let B's time = \((x + 10)\) days.
2. **Set up the 1-day work equation:**  
    $$frac{1}{x}+\frac{1}{x+10}=\frac{1}{12}$$
3. **Combine the left side:**  
    $$frac{2x+10}{x(x+10)}=\frac{1}{12}$$
4. **Cross-multiply to form a quadratic equation:**  
    \$$$12(2x+10)=x^{2}+10x$$
    $$24x+120=x^{2}+10x$$
    $$x^{2}-14x-120=0$$
5. **Factor the quadratic (find two numbers that multiply to \(-120\) and add to \(-14\)):**  
    $$(x-20)(x+6)=0$$
    - Since days cannot be negative, \(x = 20\) (A's time).
6. **Calculate B's time:**  
    $$B=x+10=20+10=\mathbf{30}\text{\ days$$
---

### Q06.

*Source: [24 October 2020, morning slot; Q17](https://pdfcoffee.com/tcs-nqt-24th-oct-8-am-to-11-am-slot-analysis-1-1-pdf-free.html).*

X's work rate equals four times Y's. A task takes sixteen days when both participate. Calculate the time Y needs on his own for 50% of that task.

- **A.** 40 days
- **B.** 80 days
- **C.** 60 days
- **D.** 20 days
1. **Set daily efficiencies:**
    $$text{Y's efficiency} = 1\text{ unit/day}$$
    $$text{X's efficiency} = 4\text{ units/day}$$
    $$text{Combined efficiency} = 4 + 1 = 5\text{ units/day}$$
2. **Find 50% of the Total Work:**
    $$text{Full Work} = 5\text{ units/day} \times 16\text{ days} = 80\text{ units}$$
    $$text{50\% of Work} = \frac{80}{2} = 40\text{ units}$$
3. **Divide by Y's efficiency (\(1\text{ unit/day}\)):**  
    $$text{Time\ for\ Y}=\frac{40\text{\ units}}{1\text{\ unit/day}}=\mathbf{40}\text{\ days}$$

---

### Q07.

*Source: [26 October 2020, afternoon slot; Q1](https://www.scribd.com/document/1090805968/TCS-NQT-26th-Oct-12-30-pm-to-3-30-pm-Slot-Analysis-pdf).*

| Team  | Time needed |
| ----- | ----------: |
| A + B |     60 days |
| B + C |    100 days |
| A + C |     75 days |

Using these team completion periods, determine B's standalone time.

- **A.** 100 days
- **B.** 75 days
- **C.** 200 days
- **D.** 150 days
1. **Assume Total Work = LCM(60, 100, 75) = 300 units.**

2. **Find the combined daily efficiency of each pair:**
   $$A + B = \frac{300}{60} = 5\text{ units/day}$$
   $$B + C = \frac{300}{100} = 3\text{ units/day}$$
   $$A + C = \frac{300}{75} = 4\text{ units/day}$$

3. **Add all three equations to find (A + B + C):**
   $$2(A + B + C) = 5 + 3 + 4 = 12\text{ units/day}$$
   $$A + B + C = \frac{12}{2} = 6\text{ units/day}$$

4. **Isolate B's daily efficiency:**
   Subtract $(A + C)$ from $(A + B + C)$:
   $$B = 6 - 4 = 2\text{ units/day}$$

5. **Calculate B's standalone time:**
   $$\text{Time for B} = \frac{\text{Total Work}}{\text{B's efficiency}} = \frac{300}{2} = \mathbf{150}\text{ days}$$

---

### Q08.

*Source: [27 October 2020, morning slot; Q22](https://www.scribd.com/document/505097935/TCS-NQT-27th-Oct-8-am-to-11-am-Slot-Analysis).*

A's standalone duration is 72 days. A contributes for eight days and B subsequently completes the balance without A in 48 days. Find the duration if both work together throughout instead.

- **A.** 30 1/7 days
- **B.** 30 5/7 days
- **C.** 30 6/7 days
- **D.** 30 2/7 days
1. **Find A's remaining work in days:**
   * A can finish the whole job in $72$ days, and worked for $8$ days.
   $$\text{Remaining work for A} = 72 - 8 = 64\text{ days}$$

2. **Compare A and B on that remaining work:**
   * A's $64$ days of work = B's $48$ days of work.
   * Simplify the ratio ($64 : 48$ divided by $16$):
   $$4\text{ days of A} = 3\text{ days of B}$$
   * This gives their daily efficiency ratio directly:
   $$A : B = 3 : 4$$

3. **Calculate Total Work and Joint Time:**
   $$\text{Combined efficiency} = 3 + 4 = 7\text{ units/day}$$
   $$\text{Total Work} = \text{A's efficiency} \times \text{A's standalone days} = 3 \times 72 = 216\text{ units}$$
   $$\text{Joint Time} = \frac{216}{7} = \mathbf{30\frac{6}{7}}\text{ days}$$

---

### Q09.

*Source: [reported 2025 cycle; numerical ability Q1](https://careerscan.in/blog/how-to-crack-tcs-nqt-2026).*

A and B have solo completion times of 12 and 18 days. They spend the first four days working jointly; afterward, B continues without assistance. How much additional time is required?

- **A.** 8 days
- **B.** 10 days
- **C.** 12 days
- **D.** 6 days
- **Find individual work rates (per day):**
    
    - A's 1-day work = $\frac{1}{12}$
        
    - B's 1-day work = $\frac{1}{18}$
        
- **Find their combined work rate:**
    
    $$\text{Combined 1-day work} = \frac{1}{12} + \frac{1}{18} = \frac{3 + 2}{36} = \frac{5}{36}$$
- **Calculate the work done in the first 4 days:**
    
    $$\text{Work done in 4 days} = 4 \times \frac{5}{36} = \frac{20}{36} = \frac{5}{9}$$
- **Calculate the remaining work:**
    
    $$\text{Remaining work} = 1 - \frac{5}{9} = \frac{4}{9}$$
- **Find the time B takes to finish the remaining work alone:**
    
    $$\text{Time} = \frac{\text{Remaining work}}{\text{B's 1-day work}} = \frac{4/9}{1/18} = \frac{4}{9} \times 18 = 8 \text{ days}$$

---

### Q10.

*Source: [2020 memory-based paper; Q15](https://www.scribd.com/document/1054989822/TCS-NQT-Numerical-Ability-Official-Memory-Based-Paper-2020).*

The time each worker would need alone is A = 12 days, B = 15 days and C = 24 days. A starts and works by himself for two days. B then helps A for five days. C handles everything still unfinished, alone.

Find the number of days C works.

- **A.** 1 day
- **B.** 3 days
- **C.** 5 days
- **D.** 2 days
- **Find individual work rates (per day):**
    
    - A's 1-day work = $\frac{1}{12}$
        
    - B's 1-day work = $\frac{1}{15}$
        
    - C's 1-day work = $\frac{1}{24}$
        
- **Work done by A alone in the first 2 days:**
    
    $$\text{Work by A} = 2 \times \frac{1}{12} = \frac{2}{12} = \frac{1}{6}$$
- **Work done by A and B together in the next 5 days:**
    
    $$\text{Combined 1-day work of A and B} = \frac{1}{12} + \frac{1}{15} = \frac{5 + 4}{60} = \frac{9}{60} = \frac{3}{20}$$
    $$\text{Work in 5 days} = 5 \times \frac{3}{20} = \frac{15}{20} = \frac{3}{4}$$
- **Total work completed before C starts:**
    
    $$\text{Total done} = \frac{1}{6} + \frac{3}{4} = \frac{2 + 9}{12} = \frac{11}{12}$$
- **Remaining work for C:**
    
    $$\text{Remaining work} = 1 - \frac{11}{12} = \frac{1}{12}$$
- **Time taken by C to finish the remaining work alone:**
    
    $$\text{Time} = \frac{\text{Remaining work}}{\text{C's 1-day work}} = \frac{1/12}{1/24} = \frac{1}{12} \times 24 = 2 \text{ days}$$

---

### Q11.

*Source: [13 September 2021, slot 1; Q23](https://www.scribd.com/document/555061783/TCS-NQT-Solved-Paper-13th-Sept-2021-Slot-1).*

A produces half a task in the time equal to three-quarters of B's individual full-task completion period. A and B require eighteen days as a team, while C needs twenty-four days alone. All three begin together. B stops participating five days before the task ends.

Determine the elapsed time from start to finish.

- **A.** 10 days
- **B.** 12 days
- **C.** 15 days
- **D.** 16 days
- **Find the ratio of A's and B's work rates (efficiencies):**
    
    - A finishes $\frac{1}{2}$ of a task in the time B takes to finish $\frac{3}{4}$ of the task.
        
    - Since work done in the same time is directly proportional to their efficiency:
        
        $$\frac{\text{A's rate}}{\text{B's rate}} = \frac{1/2}{3/4} = \frac{1}{2} \times \frac{4}{3} = \frac{2}{3}$$
    - Let A's 1-day work = $2x$ and B's 1-day work = $3x$.
        
- **Find the exact 1-day work rates of A, B, and C:**
    
    - Together, A and B complete the task in 18 days, so their combined 1-day work is $\frac{1}{18}$:
        
        $$2x + 3x = \frac{1}{18} \implies 5x = \frac{1}{18} \implies x = \frac{1}{90}$$
    - Therefore:
        
        - **A's 1-day work** = $2 \times \frac{1}{90} = \frac{2}{90} = \frac{1}{45}$
            
        - **B's 1-day work** = $3 \times \frac{1}{90} = \frac{3}{90} = \frac{1}{30}$
            
        - **C's 1-day work** = $\frac{1}{24}$
            
- **Set up the equation for the total time ($T$ days):**
    
    - All three start together, and B stops 5 days before the task ends.
        
    - This means:
        
        - A works for $T$ days
            
        - C works for $T$ days
            
        - B works for $(T - 5)$ days
            
    - Adding their total work to equal 1 full task:
        
        $$T\left(\frac{1}{45}\right) + (T - 5)\left(\frac{1}{30}\right) + T\left(\frac{1}{24}\right) = 1$$
- **Solve for $T$:**
    
    - Find the LCM of 45, 30, and 24, which is **360**. Multiply the entire equation by 360:
        
        $$8T + 12(T - 5) + 15T = 360$$
        $$8T + 12T - 60 + 15T = 360$$
        $$35T - 60 = 360$$
        $$35T = 420$$
        $$T = \frac{420}{35} = 12 \text{ days}$$

---

### Q12.

*Source: [Talent Battle, advanced numerical PYQ Q3; exam date unspecified](https://talentbattle.in/company-specific-previous-year-questions/tcs-nqt-previous-year-questions).*

Ramesh would take 20 days working alone. Mohan produces approximately 66.67% of Ramesh's daily output (use exactly 2/3). They begin together. When Ramesh departs, Mohan needs ten further days to finish.

How long did Ramesh participate before leaving?

- **A.** 10 days
- **B.** 6.5 days
- **C.** 8 days
- **D.** 8.5 days

Step 1: Set efficiencies (skip fractions)

Mohan produces $\frac{2}{3}$ of Ramesh's output $\rightarrow$ **Ramesh = 3 units/day**, **Mohan = 2 units/day**.
Combined rate (**Ramesh + Mohan**) = $3 + 2 = \mathbf{5}$ units/day.
 
 Step 2: Find Total Work
Ramesh takes **20 days** alone:
    $$\text{Total Work} = 20 \times 3 = \mathbf{60\text{ units}}$$

Step 3: Subtract Mohan's solo work at the end

- Mohan finishes alone in **10 days**:
    
    $$\text{Mohan's solo work} = 10 \times 2 = \mathbf{20\text{ units}}$$
- Work completed together before Ramesh left:
    
    $$60 - 20 = \mathbf{40\text{ units}}$$

Step 4: Divide by their combined rate

$$\text{Days together} = \frac{40}{5} = \mathbf{8\text{ days}}$$

### Q13.

*Source: [12 September 2021, slot 1; Q16](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-12th-September-2021-Slot-1-Question-Paper.pdf#page=4).*

Rahul and Sachin have ordinary solo task durations of 60 and 45 days. For this assignment, Rahul operates at 120% of his usual rate and Sachin at 80% of his usual rate.

If both work together at those rates, determine the time to finish three-quarters of the task, rounded to two decimal places.

**A.** 25.71 days
 **B.** 17.64 days
 **C.** 16.24 days
**D.** 19.85 days

Step 1: Set Total Work & Usual Rates
- $\text{LCM}(60, 45) = \mathbf{180\text{ units}}$
- **Rahul's usual rate** = $180 \div 60 = \mathbf{3}$ units/day
- **Sachin's usual rate** = $180 \div 45 = \mathbf{4}$ units/day

Step 2: Apply the New Efficiency Percentages

- **Rahul's new rate** ($120\%$) = $3 \times 1.2 = \mathbf{3.6}$ units/day
    
- **Sachin's new rate** ($80\%$) = $4 \times 0.8 = \mathbf{3.2}$ units/day
    
- **Combined new rate** = $3.6 + 3.2 = \mathbf{6.8}$ units/day
    

Step 3: Find Three-Quarters of the Work

$$\text{Target Work} = \frac{3}{4} \times 180 = \mathbf{135\text{ units}}$$

Step 4: Divide by Combined Rate
$$\text{Time} = \frac{135}{6.8} \approx \mathbf{19.8529\text{ days}}$$
---

### Q14.

*Source: [2023-batch slot analysis, Day 1; Q11](https://prepinsta.com/tcs-nqt-all-slot-analysis-2023-day-1/).*

A crew of 540 builds a road 210 km long in 28 days. Assuming individual productivity stays unchanged, calculate the required workforce to construct 150 km in 18 days.

- **A.** 600 workers
- **B.** 300 workers
- **C.** 650 workers
- **D.** 450 workers

Using the standard **Man-Days / Work** formula:

$$M1×D1W1=M2×D2W2\frac{M_1 \times D_1}{W_1} = \frac{M_2 \times D_2}{W_2}W1​M1​×D1​​=W2​M2​×D2$$​​

Where:

$$M1=540M_1 = 540M1​=540 workers, D1=28D_1 = 28D1​=28 days, W1=210W_1 = 210W1​=210 km$$
    
$$M2=?M_2 = ?M2​=? workers, D2=18D_2 = 18D2​=18 days, W2=150W_2 = 150W2​=150 km$$

**Correct Answer:** **A. 600 workers**

---

### Q15.

*Source: [2023-batch slot analysis, Day 2; Q9](https://prepinsta.com/tcs-nqt-all-slot-analysis-2023-day-2/).*

Sangeetha completes the assignment by working 10 hours daily over 16 days. Sahithya completes it by working 8 hours daily over 18 days.

Find their joint completion time if both now work nine hours each day.

- **A.** 180/19 days
- **B.** 160/19 days
- **C.** 150/19 days
- **D.** 170/19 days
**Step 1: Calculate individual working hours**

$$text{Total Hours}=\text{Days}\times\text{Hours per day} $$
|Person|Days|Hours/day|Total hours|
|---|---|---|---|
|Sangeetha|16|10|160|
|Sahithya|18|8|144|

 **Step 2: Find total work using LCM**

$$text{Total Work}=\text{LCM}(160,144)=1440 $$

**Step 3: Calculate hourly efficiency**

 $$text{Sangeetha}=\frac{1440}{160}=9 $$
$$text{Sahithya}=\frac{1440}{144}=10 $$

Combined hourly efficiency:

$$9+10=19\text{ units/hour} $$

**Step 4: Calculate combined daily efficiency**

Both now work 9 hours daily.

$$19\times9=171\text{ units/day} $$
**Step 5: Calculate required days**
$$text{Days}=\frac{\text{Total Work}}{\text{Daily Efficiency}}$$
$$frac{1440}{171}=\boxed{\frac{160}{19}\text{ days}}$$

---

### Q16.

*Source: [2023-batch slot analysis, Day 6; Q14](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-6/).*

Twenty-six equally productive workers can finish a bridge in eight days. Four days into construction, twelve additional workers join the crew.

Calculate the time needed **after** the new workers join.

- **A.** 2 19/38 days
- **B.** 2 27/38 days
- **C.** 2 28/38 days
- **D.** 2 23/38 days

Step 1: Calculate total work

$$
\text{Total Work}=\text{Workers}\times\text{Days}
$$
$$
=26\times8=208\text{ units}
$$

Step 2: Calculate remaining work

Work completed in the first 4 days:

$$
26\times4=104\text{ units}
$$

Remaining work:

$$
208-104=104\text{ units}
$$

Step 3: Calculate the new workforce

$$
26+12=38\text{ workers}
$$

Step 4: Calculate additional time

$$
\text{Time}=\frac{\text{Remaining Work}}{\text{New Workers}}
$$

$$
=\frac{104}{38}=\boxed{2\frac{28}{38}\text{ days}}
$$

**Correct Answer: C. 2 28/38 days**

---

Super Shortcut (10 Seconds)

Workers and days are inversely proportional.

$$
M_1\times D_1=M_2\times D_2
$$

Direct calculation:

$$
D_2=\frac{26\times(8-4)}{26+12}
$$

$$
=\frac{104}{38}=\boxed{2\frac{28}{38}\text{ days}}
$$


General Shortcut Formulas

Pattern 1: Additional workers join

$$
\boxed{\text{Additional Days}=\frac{M(D-d)}{M+x}}
$$

Pattern 2: Some workers leave

$$
\boxed{\text{Additional Days}=\frac{M(D-d)}{M-x}}
$$
---

### Q17.

*Source: [Talent Battle, foundation numerical PYQ Q17; exam date unspecified](https://talentbattle.in/company-specific-previous-year-questions/tcs-nqt-previous-year-questions).*

A bridge has a 40-day deadline. Fifty workers have been working eight hours daily, but after thirty days the bridge is only halfway complete.

Using the productivity actually observed during those thirty days, how many **additional** workers are required if the crew switches to ten-hour days and must meet the original deadline?

- **A.** 65 workers
- **B.** 50 workers
- **C.** 70 workers
- **D.** 60 workers
For the same amount of work:

$$M_1 \times D_1 \times H_1=M_2 \times D_2 \times H_2$$

Where:

- \(M\) = Number of workers
- \(D\) = Number of days
- \(H\) = Working hours per day

---
### Q18.

*Source: [2023-batch slot analysis, Day 2; Q12](https://prepinsta.com/tcs-nqt-all-slot-analysis-2023-day-2/).*

A team comprising twelve women and five men has a completion time of nine days. A man requires 81 days if working alone.

Determine the individual completion time of one woman.

- **A.** 243 days
- **B.** 324 days
- **C.** 234 days
- **D.** 223 days

Take the LCM of 9 and 81.

$$text{Total work}=\text{LCM}(9,81)=81\text{ units}$$

**Step 2: Calculate daily efficiency**

|Workers|Daily efficiency|
|---|---|
|12 women + 5 men|81 ÷ 9 = 9 units|
|1 man|81 ÷ 81 = 1 unit|
|5 men|5 × 1 = 5 units|
|12 women|9 − 5 = 4 units|
|1 woman|4 ÷ 12 = 1/3 unit|

**Step 3: Calculate the time required by one woman**

$$text{Time}=\frac{\text{Total work}}{\text{Efficiency}} 
=\frac{81}{1/3}=\boxed{243\text{ days}}$$

---

### Q19.

*Source: [2023-batch slot analysis, Day 4; Q14](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-4/).*

| Team            | Completion period |
| --------------- | ----------------: |
| 4 men + 6 women |            5 days |
| 6 men + 4 women |            4 days |

Calculate the completion time of a workforce containing four men and two women.

- **A.** 12 1/2 days
- **B.** 10 1/2 days
- **C.** 9 1/4 days
- **D.** 6 1/4 days
**Step 1: Calculate total work**

$$text{Total work}=\text{LCM}(5,4)=20\text{ units}$$

**Step 2: Form efficiency equations**

Let \(M\) and \(W\) represent the daily efficiency of one man and one woman respectively.

|Team|Days|Daily efficiency|
|---|---|---|
|4M + 6W|5|20 ÷ 5 = 4|
|6M + 4W|4|20 ÷ 4 = 5|

4M+6W=4 \quad ...(1) 
6M+4W=5 \quad ...(2) 

**Step 3: Solve the equations**

Multiply equation (1) by 2 and equation (2) by 3.

8M+12W=8
18M+12W=15 

Subtract:

10M=7\Rightarrow M=0.7

Substitute into equation (1):

4(0.7)+6W=4
W=0.2

**Step 4: Calculate required time**

4M+2W=4(0.7)+2(0.2)=3.2
$$text{Time}=\frac{20}{3.2}=\boxed{6.25\text{ days}}$$

---

### Q20.

*Source: [13 September 2021, slot 1; Q13](https://www.scribd.com/document/646885463/TCS-NQT-13th-September-2021-Slot-1-Question-Paper).*

A 32-person team completes a standard assignment in 25 days, with nine working hours per day.

A new team of 40 must complete a workload equal to 2.5 standard assignments, with six working hours per day. Find its required number of days.

- **A.** 72 days
- **B.** 75 days
- **C.** 60 days
- **D.** 80 days

---

### Q21.

*Source: [2023-batch slot analysis, Day 5; Q14](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-5/).*

Three workers divide a payment of ₹621 in proportion to their contributions. Together, the contributions of A and B represent 18/23 of the task; the contributions of B and C account for 7/23.

What amount belongs to C?

- **A.** ₹189
- **B.** ₹271
- **C.** ₹135
- **D.** ₹216
**Step 1: Assume total work = 1**

Given:

$$A+B=\frac{18}{23} $$
$$B+C=\frac{7}{23}$$

**Step 2: Calculate C's contribution**

$$A+B+C=1$$
$$C=1-\frac{18}{23}$$
$$C=\frac{5}{23}$$

**Step 3: Calculate C's payment**

$$C=\frac{5}{23}\times621 $$
$$=5\times27=\boxed{₹135}$$
---

### Q22.

*Source: [13 September 2021, slot 2; Q14](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-13th-September-2021-Slot-2-Question-Paper.pdf#page=3).*

The solo durations of workers A and B are eight days and five days, respectively. They complete the task together and divide a total reward of ₹6,500 according to their work.

Calculate B's payment.

- **A.** ₹3,900
- **B.** ₹4,000
- **C.** ₹2,500
- **D.** ₹2,600

---

### Q23.

*Source: [2023-batch slot analysis, Day 6; Q3](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-6/).*

In a game, one character can construct a wall in 16 hours, while another can remove an equivalent complete wall in 40 hours. Both operate simultaneously on the unfinished wall for the initial 24 hours. The demolishing character is then removed.

Calculate the full construction time, in hours and minutes.

- **A.** 25 h 36 min
- **B.** 26 h 46 min
- **C.** 25 h 6 min
- **D.** 24 h 16 min
For construction and destruction problems where the demolisher leaves before completion:

$$text{Total time}=C+\frac{t\times C}{D}$$

Where:

- C = Construction time alone
- D= Destruction time alone
- t = Duration of simultaneous work
    
Substitute directly:

$$=16+\frac{24\times16}{40}$$
$$=16+9.6=25.6\text{ hours}$$$$boxed{25\text{ h }36\text{ min}}$$
---

### Q24.

*Source: [13 September 2021, slot 1; Q15](https://www.scribd.com/document/646885463/TCS-NQT-13th-September-2021-Slot-1-Question-Paper).*

| Pipe | Portion filled or emptied | Duration |
|---|---|---:|
| A (inlet) | 2/5 of tank capacity | 6 hours |
| B (inlet) | 3/8 of tank capacity | 4.5 hours |
| C (outlet) | 1/5 of tank capacity | 10 hours |

Starting from an empty tank, all three are opened simultaneously. Find the exact filling duration. The reconstruction lists integer-hour options, so also identify the nearest whole-hour option.

- **A.** 6 hours (6 h rounded)
- **B.** 7 hours (7 h rounded)
- **C.** 9 hours (9 h rounded)
- **D.** 100/13 hours (8 h rounded)

Pipes and Cisterns: Simultaneous Filling and Emptying

**Pipe A (Inlet):**
$$\text{Time}_A = 6 \times \frac{5}{2} = 15\text{ hours}$$

**Pipe B (Inlet):**
$$\text{Time}_B = 4.5 \times \frac{8}{3} = \frac{9}{2} \times \frac{8}{3} = 12\text{ hours}$$
 **Pipe C (Outlet):**
$$\text{Time}_C = 10 \times \frac{5}{1} = 50\text{ hours}$$


Take the LCM of $15$, $12$, and $50$ as the total tank capacity:
$$\text{Total Capacity} = \text{LCM}(15, 12, 50) = 300\text{ units}$$

Calculate the hourly efficiency of each pipe:
$$\text{Efficiency}_A = +\frac{300}{15} = +20\text{ units/hour}$$

$$\text{Efficiency}_B = +\frac{300}{12} = +25\text{ units/hour}$$

$$\text{Efficiency}_C = -\frac{300}{50} = -6\text{ units/hour}$$

Find the combined net efficiency when all three pipes are open:
$$\text{Net Efficiency} = 20 + 25 - 6 = 39\text{ units/hour}$$

Total Time to Fill the Tank

Divide the total capacity by the net hourly efficiency:
$$\text{Total Time} = \frac{300}{39} = \frac{100}{13}\text{ hours}$$

Convert to a decimal to identify the nearest whole hour:
$$\frac{100}{13} \approx 7.69\text{ hours} \rightarrow 8\text{ hours (rounded)}$$

$$\boxed{\frac{100}{13}\text{ hours } (8\text{ h rounded})}$$

---

### Q25.

*Source: [12 September 2021, slot 3 (FreshersNow label); Q13](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-12th-September-2021-Slot-3-Question-Paper.pdf#page=4).*

The standalone filling periods of taps A and B are 40 minutes and 60 minutes. Both open at 5:00 AM into an empty tank. B remains open for a total of 36 minutes.

At what clock time should A stop running so the tank finishes filling at the end of those 36 minutes?

- **A.** 5:22 AM
- **B.** 5:12 AM
- **C.** 5:16 AM
- **D.** 5:05 AM

1. Total Capacity & Individual Efficiencies (LCM Method)

2. Take the LCM of $40$ and $60$ as the total tank capacity:
$$\text{Total Capacity} = \text{LCM}(40, 60) = 120\text{ units}$$

2. Calculate the per-minute filling rate of each tap:
$$\text{Efficiency}_A = \frac{120}{40} = 3\text{ units/minute}$$

$$\text{Efficiency}_B = \frac{120}{60} = 2\text{ units/minute}$$

2. Work Done by Tap B & Remaining Work for Tap A

3. Tap B remains open for the entire $36\text{ minutes}$:
$$\text{Work}_B = 2 \times 36 = 72\text{ units}$$

2. Calculate the remaining capacity filled by Tap A:
$$\text{Work}_A = 120 - 72 = 48\text{ units}$$

3. Find the duration Tap A must remain open:
$$\text{Time}_A = \frac{48}{3} = 16\text{ minutes}$$

3. Clock Time When Tap A Stops

4. Add Tap A's active duration ($16\text{ minutes}$) to the starting time ($5:00\text{ AM}$):
$$\text{Stop Time}_A = 5:00\text{ AM} + 16\text{ minutes} = 5:16\text{ AM}$$

$$\boxed{5:16\text{ AM}}$$

---

### Q26.

*Source: [2023-batch slot analysis, Day 3; Q6](https://prepinsta.com/tcs-nqt-all-slots-analysis-2023-day-3/).*

Three inlets A, B and C take 10, 20 and 25 hours to fill a tank individually. They all open at time zero. C closes at the two-hour mark, B at the four-hour mark, and only A continues until the tank is full.

Calculate the percentage of total tank capacity supplied by A.

*Recall clarification:* The four-hour mark is measured from the initial opening.

- **A.** 72%
- **B.** 32%
- **C.** 75%
- **D.** 52%

 Take the LCM of $10$, $20$, and $25$ as the total tank capacity:
$$\text{Total Capacity} = \text{LCM}(10, 20, 25) = 100\text{ units}$$

Calculate the hourly filling rate of each pipe:
$$\text{Efficiency}_A = \frac{100}{10} = 10\text{ units/hour}$$

$$\text{Efficiency}_B = \frac{100}{20} = 5\text{ units/hour}$$

$$\text{Efficiency}_C = \frac{100}{25} = 4\text{ units/hour}$$

Water Supplied by Pipes B and C

1. **Pipe C** runs from $t = 0$ to $t = 2\text{ hours}$ ($2\text{ hours}$ total):
$$\text{Work}_C = 4 \times 2 = 8\text{ units}$$

2. **Pipe B** runs from $t = 0$ to $t = 4\text{ hours}$ ($4\text{ hours}$ total):
$$\text{Work}_B = 5 \times 4 = 20\text{ units}$$

3. Percentage Supplied by Pipe A

4. Subtract the work done by B and C from the total capacity ($100\text{ units}$) to find the amount supplied by A:
$$\text{Work}_A = 100 - (20 + 8) = 72\text{ units}$$

2. Express Pipe A's contribution as a percentage of the total tank capacity:
$$\text{Percentage}_A = \left(\frac{72}{100}\right) \times 100\% = 72\%$$

$$\boxed{72\%}$$

### Q27.

*Source: [24 October 2020, afternoon slot; Q10](https://pdfcoffee.com/tcsnqt24thoct1pmto4pmslotanalysis1pdf-pdf-free.html).*

| Pipe | Action | Individual full-tank time |
|---|---|---:|
| X | Fill | 20 hours |
| Y | Fill | 30 hours |
| Z | Empty | 40 hours |

The tank starts empty. Only one pipe operates at a time, for one hour, following X → Y → Z repeatedly. Determine when the tank first reaches full capacity.

- **A.** 49 1/4 hours
- **B.** 49 1/2 hours
- **C.** 51 3/7 hours
- **D.** 49 1/7 hours

Take the LCM of $20$, $30$, and $40$ as the total tank capacity:
$$\text{Total Capacity} = \text{LCM}(20, 30, 40) = 120\text{ units}$$
Calculate the hourly efficiency of each pipe:
$$\text{Efficiency}_X = +\frac{120}{20} = +6\text{ units/hour}$$
$$\text{Efficiency}_Y = +\frac{120}{30} = +4\text{ units/hour}$$
$$\text{Efficiency}_Z = -\frac{120}{40} = -3\text{ units/hour}$$

Net Work in One Complete Cycle (3 Hours)

In one $3\text{-hour}$ cycle ($X \rightarrow Y \rightarrow Z$), the net water filled is:
$$\text{Net Work per Cycle} = 6 + 4 - 3 = 7\text{ units in } 3\text{ hours}$$

Since the tank stops as soon as it reaches $120\text{ units}$ (before outlet $Z$ opens again), subtract the combined positive filling of $X$ and $Y$ ($6 + 4 = 10\text{ units}$) from the total capacity:
$$\text{Safe Threshold} = 120 - (6 + 4) = 110\text{ units}$$

Find the smallest whole number of $3\text{-hour}$ cycles needed to reach at least $110\text{ units}$:
$$\text{Cycles Needed} = \left\lceil \frac{110}{7} \right\rceil = \lceil 15.71 \rceil = 16\text{ cycles}$$

Calculate the time elapsed and water filled after $16\text{ cycles}$:
$$\text{Time for } 16\text{ cycles} = 16 \times 3 = 48\text{ hours}$$

$$\text{Water Filled} = 16 \times 7 = 112\text{ units}$$

Calculate the remaining capacity to fill:
$$\text{Remaining Work} = 120 - 112 = 8\text{ units}$$

Final Hours to Reach Full Capacity

**49th Hour (Pipe $X$ operates):**
$$\text{Work by } X = 6\text{ units} \quad (\text{Total} = 112 + 6 = 118\text{ units})$$
$$\text{Remaining Work} = 120 - 118 = 2\text{ units}$$
 **50th Hour (Pipe $Y$ operates):**
$$\text{Time for } Y = \frac{\text{Remaining Work}}{\text{Efficiency}_Y} = \frac{2}{4} = \frac{1}{2}\text{ hour}$$

Add all durations to find the exact time when the tank first reaches full capacity:
$$\text{Total Time} = 48 + 1 + \frac{1}{2} = 49\frac{1}{2}\text{ hours}$$

$$\boxed{49\frac{1}{2}\text{ hours}}$$
### Q28.

*Source: [21 August 2023, slot 2; Q9 (also appears in 2023-batch Day 3 analysis)](https://www.scribd.com/document/1065253524/TCS-NQT-21-August-2023-Slot-2).*

Raju needs 12 days on his own and Ramesh needs 16. The two workers take turns, one working day at a time, and Raju takes the first turn.

Find the total duration, including any fractional final day.

- **A.** 14 2/3 days
- **B.** 11 2/9 days
- **C.** 12 5/9 days
- **D.** 13 2/3 days

Take the LCM of $12$ and $16$ as the total work:
$$\text{Total Work} = \text{LCM}(12, 16) = 48\text{ units}$$

 Calculate the daily efficiency of each worker:
$$\text{Efficiency}_{\text{Raju}} = \frac{48}{12} = 4\text{ units/day}$$

$$\text{Efficiency}_{\text{Ramesh}} = \frac{48}{16} = 3\text{ units/day}$$

Work Done in One Complete Cycle (2 Days)

Since Raju works on Day 1 and Ramesh works on Day 2, the work completed in one $2\text{-day}$ cycle is:
$$\text{Work per Cycle} = 4 + 3 = 7\text{ units in } 2\text{ days}$$

Find the number of complete $2\text{-day}$ cycles needed to get close to $48\text{ units}$ without exceeding it:
$$\text{Complete Cycles} = \left\lfloor \frac{48}{7} \right\rfloor = 6\text{ cycles}$$

 Calculate the time elapsed and work completed after $6\text{ cycles}$:
$$\text{Time for } 6\text{ cycles} = 6 \times 2 = 12\text{ days}$$

$$\text{Work Completed} = 6 \times 7 = 42\text{ units}$$

Calculate the remaining work:
$$\text{Remaining Work} = 48 - 42 = 6\text{ units}$$

Final Days to Complete the Work

**13th Day (Raju's Turn):**
$$\text{Work by Raju} = 4\text{ units} \quad (\text{Total} = 42 + 4 = 46\text{ units})$$
$$\text{Remaining Work} = 48 - 46 = 2\text{ units}$$

**14th Day (Ramesh's Turn):**
$$\text{Time for Ramesh} = \frac{\text{Remaining Work}}{\text{Efficiency}_{\text{Ramesh}}} = \frac{2}{3}\text{ day}$$

Add all durations to find the total time taken:
$$\text{Total Duration} = 12 + 1 + \frac{2}{3} = 13\frac{2}{3}\text{ days}$$

$$\boxed{13\frac{2}{3}\text{ days}}$$

### Q29
Problem 1: Combined Efficiency of Men, Women, and Boys

**Men:**
   * $6\text{ men}$ complete $\frac{1}{3}$ of the task in $12\text{ days}$:
   $$\text{Time for } 6\text{ men (full task)} = 12 \times 3 = 36\text{ days}$$
   * Halving the workers ($6 \rightarrow 3\text{ men}$) doubles the required time:
   $$\text{Time for } 3\text{ men (full task)} = 36 \times 2 = 72\text{ days}$$
**Women:**
   * $4\text{ women}$ complete $\frac{1}{2}$ of the task in $27\text{ days}$:
   $$\text{Time for } 4\text{ women (full task)} = 27 \times 2 = 54\text{ days}$$
   * Halving the workers ($4 \rightarrow 2\text{ women}$) doubles the required time:
   $$\text{Time for } 2\text{ women (full task)} = 54 \times 2 = 108\text{ days}$$

3. **Boys:**
   * $9\text{ boys}$ complete $\frac{3}{4}$ of the task in $54\text{ days}$:
   $$\text{Time for } 9\text{ boys (full task)} = 54 \times \frac{4}{3} = 72\text{ days}$$
   * Dividing the workers by three ($9 \rightarrow 3\text{ boys}$) triples the required time:
   $$\text{Time for } 3\text{ boys (full task)} = 72 \times 3 = 216\text{ days}$$

Total Work & Combined Efficiency (LCM Method)

1. Take the LCM of $72$, $108$, and $216$ as the total work:
$$\text{Total Work} = \text{LCM}(72, 108, 216) = 216\text{ units}$$

2. Calculate the daily efficiency of each target subgroup:
$$\text{Efficiency}_{3\text{ men}} = \frac{216}{72} = 3\text{ units/day}$$

$$\text{Efficiency}_{2\text{ women}} = \frac{216}{108} = 2\text{ units/day}$$

$$\text{Efficiency}_{3\text{ boys}} = \frac{216}{216} = 1\text{ unit/day}$$

3. Find their combined daily efficiency:
$$\text{Combined Efficiency} = 3 + 2 + 1 = 6\text{ units/day}$$

Total Time Taken

1. Divide the total work by the combined daily efficiency:
$$\text{Total Time} = \frac{216}{6} = 36\text{ days}$$

$$\boxed{36\text{ days}}$$

### Q30
Cistern Drainage Time with a Base Leak


Take the LCM of $8$ and $10$ as the total cistern capacity:
$$\text{Total Capacity} = \text{LCM}(8, 10) = 40\text{ units}$$

Calculate the hourly efficiency of the inlet alone and the inlet with the leak:
$$\text{Efficiency}_{\text{Inlet}} = +\frac{40}{8} = +5\text{ units/hour}$$

$$\text{Efficiency}_{\text{Inlet + Leak}} = +\frac{40}{10} = +4\text{ units/hour}$$

---
 Leak Efficiency & Drain Time
Subtract the inlet efficiency from the net filling efficiency to find the leak's emptying rate:
$$\text{Efficiency}_{\text{Leak}} = 4 - 5 = -1\text{ unit/hour}$$

Calculate the time required for the leak alone to empty a full $40\text{-unit}$ cistern:
$$\text{Drain Time} = \frac{40}{1} = 40\text{ hours}$$
$$\boxed{40\text{ hours}}$$
---

# Answer key

| Question | Option | Answer |
|---:|:---:|---|
| 01 | **B** | 7 workers |
| 02 | **C** | 5 days |
| 03 | **A** | 45 days |
| 04 | **D** | 20 days |
| 05 | **B** | 30 days |
| 06 | **A** | 40 days |
| 07 | **D** | 150 days |
| 08 | **C** | 30 6/7 days |
| 09 | **A** | 8 days |
| 10 | **D** | 2 days |
| 11 | **B** | 12 days |
| 12 | **C** | 8 days |
| 13 | **D** | 19.85 days |
| 14 | **A** | 600 workers |
| 15 | **B** | 160/19 days |
| 16 | **C** | 2 28/38 days |
| 17 | **C** | 70 workers |
| 18 | **A** | 243 days |
| 19 | **D** | 6 1/4 days |
| 20 | **B** | 75 days |
| 21 | **C** | ₹135 |
| 22 | **B** | ₹4,000 |
| 23 | **A** | 25 h 36 min |
| 24 | **D** | 100/13 hours (8 h rounded) |
| 25 | **C** | 5:16 AM |
| 26 | **A** | 72% |
| 27 | **B** | 49 1/2 hours |
| 28 | **D** | 13 2/3 days |
| 29 | **C** | 36 days |
| 30 | **B** | 40 hours |

---

# 5. Pattern coverage and recommended revision

| Category | Questions | Coverage |
|---|---|---|
| Joint rates and unknown worker | 2, 7, 8 | LCM, pairwise and missing rates |
| Efficiency | 3, 4, 5, 6, 11, 12, 13 | Ratio, percentage, time differences, partial work |
| Work stages | 8, 9, 10, 11, 12, 13 | Sequential jobs, joining, leaving and changed output |
| Workers–days–hours | 1, 14, 15, 16, 17, 20 | Inverse proportion, multiple quantities, changed workforce, deadlines |
| Mixed worker types | 18, 19, 29 | Equivalence, individual/group equations and partial workloads |
| Wages | 21, 22 | Fractions and individual rates |
| Opposing work and pipes | 23–27, 30 | Positive/negative work, partial capacity rates, closed valves, alternating pipes, leak |
| Alternate schedules | 27, 28 | Cycles and final remainder |

This set covers the principal calculation methods in the companion pattern-wise notes. Separate machine output, pure rest-day calendars, an initially partly full tank, and formal Time & Work data-sufficiency questions were not located with adequate PYQ provenance during this search. They have not been invented or added under a PYQ label. Revisit the companion notes for those extra patterns.