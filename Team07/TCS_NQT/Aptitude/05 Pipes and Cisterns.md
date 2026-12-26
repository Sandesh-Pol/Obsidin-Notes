
> Pattern-wise revision notes | Formulas, shortcuts, and worked illustrations | Numerical Ability

These notes cover the supplied material and additional useful variations of the same topic. All numerical illustrations are for understanding the methods; they are not claimed to be verified previous-year questions. There is no separate question bank.

---

## 1. Fundamental Concepts

Pipes and Cisterns is an application of **Time and Work**. The work is the amount of water added to or removed from a tank.

| Term | Meaning | Rate |
|---|---|---|
| Inlet / filling pipe | Adds water | Positive |
| Outlet / drain / leak | Removes water | Negative |
| Cistern | Container or tank | Total capacity |
| Efficiency | Amount of water changed per unit time | Work ÷ time |
| Net rate | Total inward rate minus total outward rate | Sum of signed rates |

### Three master formulas

- **Work = Rate × Time**
- **Rate = Work / Time**
- **Time = Work / Rate**

If the tank is treated as one unit:

- A pipe filling the tank in `a` hours has rate `+1/a`.
- A pipe emptying a full tank in `b` hours has rate `−1/b`.

For multiple pipes:

```text
Net rate = Sum of filling rates − Sum of emptying rates
Final water level = Initial water level + Net rate × Time
Required time = (Target level − Initial level) / Net rate
```

The last formula applies when the signed rate moves towards the target, stays constant, and no boundary is reached earlier.

| Net rate | Result |
|---|---|
| Positive | Water level increases |
| Zero | Water level stays unchanged |
| Negative | Water level decreases |

**Important:** A tank cannot go below empty or above full. In ordinary exam problems, assume constant pipe rates unless the question explicitly says otherwise. If an outlet runs when the tank is empty, there is no water available for it to drain beyond any incoming water.

---

## 2. The Two Best Calculation Methods

### Method A — Fraction method

Treat the full tank as 1.

Illustration: A fills a tank in 12 hours and B in 18 hours.

- A's rate = 1/12
- B's rate = 1/18
- Combined rate = 1/12 + 1/18 = 5/36
- Time = 1 ÷ (5/36) = 36/5 = **7 hours 12 minutes**

Best for direct questions involving fractions, percentages and unknown rates.

### Method B — LCM or efficiency method (recommended for speed)

Treat the full tank capacity as the LCM of the given full-tank times. This turns fractional rates into convenient integers.

For the same 12-hour and 18-hour pipes:

| Quantity | Value |
|---|---:|
| Assumed tank capacity | LCM(12, 18) = 36 units |
| A's efficiency | 36/12 = 3 units/hour |
| B's efficiency | 36/18 = 2 units/hour |
| Combined efficiency | 5 units/hour |
| Filling time | 36/5 = 7.2 hours |

**Shortcut workflow:**

1. Take the LCM of the given full-tank times.
2. Divide capacity by each pipe's time to find efficiency.
3. Assign + to inlets and − to outlets.
4. Add the signed efficiencies.
5. Divide remaining capacity by the required net efficiency.

The LCM capacity is an **assumed work unit**, not an actual number of litres.

---

## 3. Pattern-wise Notes and Shortcuts

### Pattern 1 — Two filling pipes working together

**Recognise:** "A alone", "B alone", "both opened together".

If A fills in `a` hours and B in `b` hours:

```text
Combined time = ab / (a + b)
```

Illustration: 10 hours and 15 hours.

- Time = 10 × 15 / 25 = **6 hours**.

**Trick:** For two genuine positive inlets, the combined time is always less than either individual time. Eliminate options that are too large.

### Pattern 2 — One inlet and one outlet (or leak)

**Recognise:** "fills in a hours", "empties in b hours", "both opened".

```text
Net rate = 1/a − 1/b
Filling time = ab / (b − a), provided b > a.
```

Illustration: Inlet = 10 hours; outlet = 15 hours.

- Filling time = 150/(15 − 10) = **30 hours**.

**Trick:** Use product ÷ difference for opposite-flow pipes. Filling takes longer than the inlet's original time.

If the outlet is faster, the same product ÷ difference gives the time to **empty a full tank**: `ab/(a−b)` when `a>b`. If the tank begins empty, it cannot fill with this net rate.

### Pattern 3 — Three or more pipes

**Recognise:** Several inlets/outlets operating simultaneously.

Use LCM instead of memorising different formulas.

Illustration: A fills in 10 hours, B in 15 hours, C empties in 30 hours.

| Pipe | Efficiency (capacity = 30) |
|---|---:|
| A | +3 |
| B | +2 |
| C | −1 |
| Net | +4 |

Time = 30/4 = **7 hours 30 minutes**.

**Trick:** Write all signed efficiencies in one line before doing arithmetic.

### Pattern 4 — Several outlets emptying together

Add the sizes of all emptying rates, then divide the volume actually present by the resulting rate.

For two outlets:

```text
Full-tank emptying time = ab / (a+b)
Partial emptying time = Filled fraction × Full-tank emptying time
```

Illustration: Outlets take 12 and 20 hours individually; tank is 3/5 full.

- Combined full-tank time = 240/32 = 7.5 hours.
- Time for present water = 3/5 × 7.5 = **4.5 hours**.

### Pattern 5 — Identical pipes and number of pipes

If one pipe takes T hours, n identical pipes take:

```text
T(n pipes) = T(one pipe)/n
n1 × t1 = n2 × t2  (same work, identical pipes)
```

Illustration: Six identical taps fill a tank in eight hours. Four taps need 6 × 8/4 = **12 hours**.

For identical taps of rate r and identical drains of rate s:

```text
Net efficiency = Number of taps × r − Number of drains × s
```

**Trick:** Pipe count and completion time are inversely proportional only when individual efficiencies and total work remain fixed.

### Pattern 6 — Partially filled tank / filling only a fraction

**Recognise:** "Already 1/4 full", "half empty", "fill 75%".

```text
Remaining capacity to full = 1 − Initial filled fraction
Required work = Target fraction − Initial fraction
Time for fraction p = p × Full-tank time at the same rate
```

Illustration: Tank starts 1/4 full. An inlet alone fills the whole tank in 12 hours.

- Remaining part = 3/4.
- Time = 3/4 × 12 = **9 hours**.

**Trick:** “3/5 empty” means “2/5 full”; to fill completely, use 3/5 as the required work.

### Pattern 7 — Water level after a given time

```text
Water change = Net rate × Time
Final filled fraction = Initial fraction + Water change
Percentage filled = Final filled fraction × 100
```

Illustration: A fills in 10 hours; the tank is initially 20% full. After 4 hours:

- Added fraction = 4/10 = 40%.
- Final level = 20% + 40% = **60% full**.

**Trick:** For "percentage empty", subtract the final filled percentage from 100.

These equations apply up to the physical capacity limits; if the tank fills or empties before the requested time, check what happens afterward.

### Pattern 8 — Full time from percentage or fraction completed

```text
If p% of the tank is filled/emptied in t hours:
Full-tank time = (100 × t)/p

If fraction f is changed in time t:
Full-tank time = t/f
```

Illustration: A drain removes 40% in 6 hours.

- Full emptying time = 100 × 6/40 = **15 hours**.

**Trick:** Use the percentage actually changed, not necessarily the percentage left.

### Pattern 9 — Unknown pipe from combined filling time

**Recognise:** A and B together take T hours; A alone takes a hours; find B.

```text
B's rate = 1/T − 1/a
B's time = aT/(a−T), provided a > T.
```

Illustration: Both take 8 hours; A takes 12 hours.

- B = 12 × 8/(12 − 8) = **24 hours**.

**Trick:** Combined time must be faster than either individual inlet time. If the unknown signed rate is negative, it acts as an outlet, not an inlet.

### Pattern 10 — Hidden leak / delay caused by leakage

**Recognise:** Normally fills in a hours, but with a leak takes T hours.

```text
Leak rate = 1/a − 1/T
Leak's full-tank emptying time = aT/(T−a), provided T > a.
```

Illustration: Normal time = 8 hours; with leak = 10 hours.

- Leak time = 8 × 10/(10 − 8) = **40 hours**.

If delay is d hours, T = a+d:

```text
Leak time = a(a+d)/d
```

**Trick:** Delay is not the leak's emptying time. The leak's rate equals the difference between normal and observed filling rates.

### Pattern 11 — Hidden leak with an initially partly full tank

When the filling time is measured for only the remaining fraction, the observed rate is not 1/T.

```text
Observed net rate = Remaining fraction / Observed time
Leak rate = Normal inlet rate − Observed net rate
Leak emptying time = 1 / Leak rate
```

Illustration: Tank begins 1/4 full; an inlet normally fills the complete tank in 8 hours. With a leak, the remaining 3/4 fills in 9 hours.

- Observed rate = (3/4)/9 = 1/12.
- Leak rate = 1/8 − 1/12 = 1/24.
- Leak time = **24 hours**.

### Pattern 12 — Actual volume, flow rate and tank capacity

**Recognise:** Litres, litres/minute (L/min), gallons, capacity.

```text
Capacity = Flow rate × Full filling time
Net flow = Inward flow − Outward flow
Time = Required volume / Net flow in the required direction
```

Illustration: Tank = 1,800 L; inlet = 40 L/min; outlet = 25 L/min.

- Net flow = 15 L/min.
- Time = 1,800/15 = 120 minutes = **2 hours**.

**Mixed information shortcut:** If capacity C litres and a pipe's full time is T minutes, actual flow = C/T L/min.

Example: A 2,400 L tank fills in 40 min, so flow = **60 L/min**.

### Pattern 13 — Finding capacity from the rate of water lost

When a leak's actual flow is known but the normal/observed times are given, first calculate the leak's full-tank emptying time.

```text
Capacity = Leak flow × Leak full-tank emptying time
```

Illustration: Without a leak, a tank fills in 12 hours; with a leak, 15 hours. The leak drains 2 L/min.

- Leak time = 12 × 15/(15 − 12) = 60 hours.
- Capacity = 2 × 60 × 60 = **7,200 L**.

**Trick:** Convert hours into minutes before multiplying by L/min.

### Pattern 14 — Efficiency ratio / relative speed

For filling-rate ratio A:B = m:n:

```text
Individual time ratio A:B = n:m
If combined time = T:
A alone = T(m+n)/m
B alone = T(m+n)/n
```

Illustration: A:B efficiency = 3:2; combined time = 10 hours.

- A alone = 10 × 5/3 = **16 hours 40 minutes**.
- B alone = 10 × 5/2 = **25 hours**.

Common language translations:

| Statement | Rate ratio A:B | Time ratio A:B |
|---|---|---|
| A is twice as fast as B | 2:1 | 1:2 |
| A is 50% more efficient than B | 3:2 | 2:3 |
| A is 25% less efficient than B | 3:4 | 4:3 |
| A takes 25% less time than B | 4:3 | 3:4 |

**Trick:** "More efficient" refers to rate; "less time" refers to time. Never mix them.

### Pattern 15 — Pairwise combination of three pipes

**Recognise:** A+B, B+C, C+A times are given; find all three or an individual pipe.

Let x, y and z represent their respective combined rates:

```text
A+B = x, B+C = y, C+A = z
A+B+C = (x+y+z)/2
A = (x+z−y)/2
B = (x+y−z)/2
C = (y+z−x)/2
```

Here A, B and C denote **rates**, not times.

Illustration: A+B = 6 h, B+C = 8 h, C+A = 12 h.

- Use a capacity of 48 units.
- Pair efficiencies = 8, 6, 4.
- All three = (8+6+4)/2 = 9 units/h.
- Total time = 48/9 = **5 hours 20 minutes**.
- A's efficiency = 9−6 = 3; A alone = 48/3 = **16 hours**.

### Pattern 16 — Pipes opening late or closing early

**Recognise:** "After 2 hours B is opened", "C is closed after 3 hours".

Divide the schedule into stages; use a separate efficiency for each.

Illustration: A fills in 15 h, B in 20 h. Both work for 4 hours, then B closes. Capacity = 60 units.

| Stage | Efficiency | Duration | Water added |
|---|---:|---:|---:|
| A+B | 4+3=7 | 4 h | 28 |
| A only | 4 | (60−28)/4=8 h | 32 |

Total time = 4+8 = **12 hours**.

**Trick:** Write the changing active pipes in a timeline. Do not use their combined rate for the whole duration.

### Pattern 17 — Outlet opened at a particular water level

**Recognise:** "When tank is half full, the outlet is opened".

Illustration: Inlet fills in 8 h. Outlet empties in 12 h and opens when the tank is half full.

- First half: 8/2 = 4 hours.
- Net rate afterward = 1/8 − 1/12 = 1/24.
- Second half: (1/2)/(1/24) = 12 hours.
- Total = **16 hours**.

**Trick:** If a stage starts at 50% full, use the remaining 50% in the second stage, not the whole tank. Before moving forward, confirm the net rate still moves toward the target.

### Pattern 18 — Unknown opening/closing time

**Recognise:** "Tank fills in T hours. One pipe was closed after x hours" or "opened x hours later".

Use the total work equation and assign each pipe its actual operating duration.

Illustration: A fills in 10 h, B in 15 h. Both start together. A stays open for the entire 8-hour filling duration; B is closed after x hours.

Capacity = 30 units. A = 3 units/h, B = 2 units/h.

```text
3 × 8 + 2 × x = 30
24 + 2x = 30
x = 3 hours
```

**Trick:** If B joins x hours after the start of a total T-hour schedule, B works for T−x hours. If B closes x hours after the start, B works for x hours. For an outlet, use a negative efficiency.

### Pattern 19 — Alternating filling pipes (cycle method)

**Recognise:** "A and B are opened alternately for one hour each", "starting with A".

1. Find the work in one complete cycle, considering the order.
2. Find the number of whole cycles before completion.
3. Check each stage in the final cycle separately.
4. Stop as soon as the tank reaches full.

Illustration: A fills in 6 h, B fills in 12 h; they alternate every hour starting with A.

- Capacity = 12 units; A adds 2/h; B adds 1/h.
- One 2-hour cycle adds 3 units.
- After 3 cycles (6 h), capacity filled = 9.
- Next A hour adds 2 → 11.
- Next B hour adds 1 → 12.
- Total = **8 hours**.

**Final-cycle shortcut for positive-rate stages:** With remaining work W and work per complete cycle C, use `ceil(W/C)−1` complete cycles, then solve the remaining stages. This leaves the final cycle for checking, even if W is a multiple of C.

### Pattern 20 — Alternating inlet and outlet

This pattern needs extra care because tank level may reach full in the middle of a cycle or reach empty during an outlet stage.

Illustration: A fills in 6 h, B empties in 12 h. A and B alternate one hour each, starting with A.

- Tank = 12 units; A = +2 units/h, B = −1 unit/h.
- One full two-hour cycle adds 1 unit.
- After 10 completed cycles (20 h), tank has 10 units.
- A adds the final 2 units in the next hour.
- Total = **21 hours**, not 24 hours.

**Trick:** Check the highest water level reached within each cycle, not just the end-of-cycle net work. Never run an outlet stage after the tank has already reached the requested full level. If the tank starts empty, do not allow an outlet-only stage to create a negative water level.

### Pattern 21 — Pipe working only part of every hour / periodic schedule

**Recognise:** "Open for 15 minutes every hour", "leak works on the second half of every hour".

```text
Work in one cycle = Sum of (signed rate × active duration)
```

Illustration: Inlet fills in 4 h and stays open. Outlet empties in 12 h but opens only for the second 30 minutes of each hour.

- Inlet adds 1/4 per hour.
- Outlet drains (1/12) × (1/2) = 1/24 per hour.
- Net per complete hourly cycle = 1/4 − 1/24 = 5/24.
- After three complete hours = 15/24 = **5/8 full**.

**Trick:** Calculate the average cycle rate only for whole cycles. For exact completion time, check each part of the last cycle; a boundary can be reached before the cycle ends.

### Pattern 22 — Leak at a certain height / outlet above the base

If an outlet starts draining only after water reaches its level, model it as a stage transition.

Illustration: A tank has uniform cross-section. An inlet fills it in 12 h. A side outlet at one-third of its height begins draining once the water reaches that level; its constant drain rate, while active, is 1/24 tank per hour.

- To reach outlet level: (1/3) × 12 = 4 hours.
- Water above the level rises at 1/12 − 1/24 = 1/24 per hour.
- Remaining capacity = 2/3.
- Remaining time = (2/3) × 24 = 16 hours.
- Total = **20 hours**.

**Trick:** Height fraction equals capacity fraction only for a uniform cross-section. Follow the question's stated drain behaviour; real flow may depend on water pressure and height.

### Pattern 23 — Comparing tanks with different capacities

```text
For equal constant flow: Time ratio = Capacity ratio
For equal capacity: Time ratio = Inverse flow-rate ratio
For different capacities and rates: T1/T2 = (C1/R1)/(C2/R2)
```

Illustration: A pipe fills a 600 L tank in 20 minutes. At the same flow rate, a 900 L tank takes 20 × 900/600 = **30 minutes**.

**Trick:** A pipe's full-tank time depends on tank capacity. Do not reuse a fractional tank/hour rate unchanged for a differently sized tank.

### Pattern 24 — Finding a rate that keeps the level constant

**Recognise:** "Water level remains unchanged", "inflow balances outflow".

```text
Total inlet flow = Total outlet flow
Net rate = 0
```

Illustration: One inlet fills in 10 h and each identical drain empties in 30 h. Three drains balance the inlet:

- 1/10 − n/30 = 0 → n = **3**.

**Trick:** With balanced rates there is no finite filling or emptying time to a different level.

---

## 4. Quick Formula Sheet

| Situation | Shortcut |
|---|---|
| Rate of pipe taking a hours | 1/a tank/h |
| Two inlets | ab/(a+b) |
| Two outlets | ab/(a+b) for full-tank emptying |
| Inlet a, outlet b, b>a | ab/(b−a) to fill |
| Inlet a, outlet b, a>b | ab/(a−b) to empty a full tank |
| n identical inlets | T/n |
| Unknown inlet, A alone a, both T | aT/(a−T), a>T |
| Leak, normal a, actual T | aT/(T−a), T>a |
| Leak causes delay d | a(a+d)/d |
| Fill fraction f | f × T at the same rate |
| Tank initially f full | Remaining fraction = 1−f |
| p% changed in time t | Full time = 100t/p |
| Capacity from actual flow | Q = R × t |
| Rate ratio m:n and together T | A: T(m+n)/m; B: T(m+n)/n |
| Pairwise combinations | Total rate = half sum of pair rates |
| Staged schedule | Sum of signed rate × actual duration |
| Repeating schedule | Work per cycle = sum of stage work |
| Zero net flow | Inflow equals outflow |

---

## 5. Which Method Should You Use?

| Question wording | Best method |
|---|---|
| Two pipes fill together | Product ÷ sum |
| One fills, one empties | Product ÷ difference; check direction |
| Three or more pipes | LCM efficiency method |
| Leak causes delay | Difference of normal and observed rates |
| Given litres or L/min | Actual volume and flow |
| Given percentage / fraction | Required work ÷ rate |
| Efficiency ratio | Invert ratio for individual times |
| A+B, B+C, C+A | Pairwise rate equations |
| After x hours, pipe opens/closes | Timeline |
| Unknown opening/closing time | Total work equation |
| Alternately / every hour | Cycle method, last-stage check |
| Outlet starts from a height | Divide into water-level stages |

---

## 6. Fast Unit Conversion

### Time

- 1 hour = 60 minutes = 3,600 seconds.
- 15 minutes = 1/4 hour.
- 20 minutes = 1/3 hour.
- 30 minutes = 1/2 hour.
- 45 minutes = 3/4 hour.
- Convert a decimal hour into minutes by multiplying its fractional part by 60.

| Decimal hours | Minutes represented by the decimal part |
|---|---:|
| 0.1 | 6 |
| 0.2 | 12 |
| 0.25 | 15 |
| 0.3 | 18 |
| 0.4 | 24 |
| 0.5 | 30 |
| 0.6 | 36 |
| 0.75 | 45 |
| 0.8 | 48 |

Example: 5.625 h = 5 h + 37.5 min = **5 h 37 min 30 sec**.

### Fractions and percentages

| Fraction | Percentage |
|---|---:|
| 1/2 | 50% |
| 1/3 | 33⅓% |
| 2/3 | 66⅔% |
| 1/4 | 25% |
| 3/4 | 75% |
| 1/5 | 20% |
| 2/5 | 40% |
| 3/5 | 60% |
| 4/5 | 80% |
| 1/8 | 12.5% |
| 3/8 | 37.5% |
| 5/8 | 62.5% |
| 7/8 | 87.5% |

---

## 7. Common Mistakes and Option-Elimination Tricks

| Common mistake | Correct approach |
|---|---|
| Adding individual filling times | Add rates, not times. |
| Adding a leak's rate | Subtract its rate. |
| Using 1 for an already partly full tank | Use the actual remaining fraction. |
| Treating 75% filled in 9 h as 1/9 per hour | Use (3/4)/9. |
| Assuming 7.2 hours = 7 h 20 min | 7.2 h = 7 h 12 min. |
| Confusing rate ratio with time ratio | They are inversely related for equal work. |
| Using combined rate after one pipe closes | Build separate stages. |
| Multiplying L/min by hours | Convert hours to minutes first. |
| Completing every cycle even after the tank is full | Stop exactly at the target level. |
| Allowing negative water quantity | Empty tank is a physical lower boundary. |
| Using real litres as an arbitrary LCM capacity | Use LCM as work units unless actual capacity is given. |

### Eliminate impossible answers quickly

- Two positive inlets together must finish faster than the faster individual inlet.
- An inlet slowed by a continuously active outlet must take longer than the inlet alone to fill the same tank.
- If the net rate is zero or negative, a starting empty tank cannot fill under that unchanged schedule.
- For partial work at a constant rate, the duration must be proportional to the fraction changed.
- In a stage equation, an unknown opening or closing time must lie inside the stated total duration.

---

## 8. Recommended Revision Order for TCS NQT

The tiers below are suggested study priorities, not measured question frequencies.

| Priority | Patterns |
|---|---|
| First | 1–8: basic rates, two/multiple pipes, partial tank, percentages |
| Next | 9–14: unknown pipe, leak, actual volume, ratios |
| Advanced | 15–21: pairwise, delayed operation, alternating and periodic schedules |
| Additional variations | 22–24: side outlet, changing capacity, equilibrium |

### Final 30-second revision checklist

1. Identify whether each pipe fills or empties.
2. Convert all times and flow rates to matching units.
3. Use the LCM method whenever it simplifies fractions.
4. Calculate the required amount of work, not automatically the whole tank.
5. Split into stages or cycles if the schedule changes.
6. Divide required work by the appropriate net rate.
7. Check physical direction, boundaries, and the final time conversion.

**Remember:** Nearly every Pipes and Cisterns question is solved using one idea — **work = rate × time**, with the correct sign and the correct operating duration.

# TCS NQT — Pipes and Cisterns: 30 Sourced MCQs

> Target exam window: 2021–2026 | Numerical Ability | Questions + 4 options + answer key

## Section A — Dated shift-paper reports (Q1–Q3)

### Q01.

Two inlet taps A and B need 40 and 60 minutes individually. Both begin at 5:00 a.m. B runs until the tank is full at 5:36 a.m. At what clock time must A be shut?

- A) 5:12 a.m.
- B) 5:18 a.m.
- C) 5:16 a.m.
- D) 5:22 a.m.

*Source: 12 Sep 2021, Slot 3 — dated recalled paper [S1]*

---

### Q02.

A supplies 2/5 of a tank in 6 hours, B supplies 3/8 in 4.5 hours, and C drains 1/5 in 10 hours. Starting empty with all three active, how many hours (rounded to the nearest whole hour) will filling require?

- A) 6 hours
- B) 8 hours
- C) 7 hours
- D) 9 hours

*Source: 13 Sep 2021, Slot 1 — dated recalled paper [S2]; rounding made explicit because the exact result is 100/13 hours.*

---

### Q03.

A takes 20 minutes to fill a reservoir; B takes x minutes; C drains it in 60 minutes. With all three operating, the empty reservoir becomes full in 15 minutes. Find x.

- A) 40 minutes
- B) 30 minutes
- C) 20 minutes
- D) 45 minutes

*Source: 14 Sep 2021, Slot 1 — dated recalled paper [S3]*

---

## Section B — Other reported or PYQ-labelled questions (Q4–Q11)
These sources are less conclusive than a dated shift paper; the original exam year or shift can be unconfirmed.

### Q04.

An inlet needs 12 hours, another inlet 16 hours, and a drain 24 hours for a full tank. What is the exact filling time if all are operating?

- A) 10 hours
- B) 9 hours 36 minutes
- C) 16 hours
- D) 24 hours

*Source: Tagged TCS 2023 by a third-party guide; no shift supplied [S4]. Exact answer substituted for the source’s rounded 10 hours.*

---

### Q05.

A and B individually fill a reservoir in 4 and 6 hours. Determine their joint completion time.

- A) 2.4 hours
- B) 3 hours
- C) 2 hours
- D) 3.5 hours

*Source: Reported 2025 by a preparation channel; no shift supplied [S5]*

---

### Q06.

Two inlets need 12 and 18 hours individually. A third pipe drains a full tank in 24 hours. Find the exact total filling time with the three pipes active.

- A) 9 hours
- B) 72/7 hours
- C) 12 hours
- D) 14 hours

*Source: 2025 placement-paper listing, third-party attribution; no shift supplied [S6]*

---

### Q07.

An empty rectangular tank measures 200 m by 150 m at its base. Water travels at 20 km/h through a pipe with cross-section 0.3 m × 0.2 m. When will water depth reach 8 m?

- A) 50 hours
- B) 120 hours
- C) 150 hours
- D) 200 hours

*Source: 2026-branded PYQ quiz, Q3; actual examination year not confirmed [S7]*

---

### Q08.

A 6 cm diameter supply pipe is to be replaced by several 1.5 cm diameter pipes. To maintain the same discharge at equal water velocity, how many small pipes are required?

- A) 8
- B) 12
- C) 16
- D) 20

*Source: 2026-branded PYQ quiz, Q8; actual examination year not confirmed [S7]*

---

### Q09.

An inlet fills a tank in 25 minutes; a drain empties it in 20 minutes. Starting with no water, when will the tank become full if both operate continuously?

- A) 15 minutes
- B) 18 minutes
- C) 13 minutes
- D) It will not fill

*Source: March 2022 compilation of earlier TCS/Ninja questions; actual exam year unspecified [S8]*

---

### Q10.

An inlet has a six-hour filling time and an outlet has an eight-hour draining time. If both operate from empty, when is the tank full?

- A) 12 hours
- B) 18 hours
- C) 24 hours
- D) 30 hours

*Source: 2026-labelled previous-question compilation, Q8; original exam year unspecified [S9]*

---

### Q11.

A 10-hour inlet and a 15-hour outlet are used concurrently. Determine the time for an initially empty tank to fill.

- A) 25 hours
- B) 30 hours
- C) 20 hours
- D) 12 hours

*Source: BharatNQT PYQ-tagged poll; original exam year unspecified [S10]*

---

## Section C — Additional sourced TCS NQT preparation questions (Q12–Q30)
**Not verified PYQs.** Included only to make up the requested 30-question total; skip this section if you want exclusively reported past questions.

### Q12.

Full-tank times: A fills in 16 h, B fills in 32 h, C drains in 20 h. The active-pipe schedule is A+B for 2x hours, B+C for x hours, and A+C for (6x+2) hours. At the end the tank is full. Find the total elapsed time.

- A) 38 hours
- B) 22 hours
- C) 42 hours
- D) 35 hours

*Source: 2021-hosted NQT old/practice paper compilation, Q62; exam occurrence unverified [S11]*

---

### Q13.

An inlet needs 56 minutes and a drain needs 70 minutes for a full tank. Both operate for 10 minutes, then only the inlet continues. How much additional time is required?

- A) 54 minutes
- B) 53 minutes
- C) 51 minutes
- D) 48 minutes

*Source: 2024 college NQT preparation book, item 161; exam occurrence unverified [S12]*

---

### Q14.

A alone fills in 24 h. Six hours after A starts, B joins. The tank reaches capacity 16 h after A began. Find B's individual filling time.

- A) 36 hours
- B) 30 hours
- C) 40 hours
- D) 25 hours

*Source: 2024 college NQT preparation book, item 163; exam occurrence unverified [S12]*

---

### Q15.

A and B are inlets with full-tank times of 24 h and 30 h. Together with drain C, they fill the tank in 20 h. How long does C need to discharge 5/8 of a full tank?

- A) 24 hours
- B) 25 hours
- C) 30 hours
- D) 20 hours

*Source: 2024 college NQT preparation book, item 164; exam occurrence unverified [S12]*

---

### Q16.

Full-tank times of two inlets are 7 h and 9 h. With a third, draining pipe also operating, filling takes 6 h 18 min. Find the drain’s individual emptying time.

- A) 10 hours
- B) 10 hours 45 minutes
- C) 10 hours 10 minutes
- D) 10 hours 30 minutes

*Source: 2024 college NQT preparation book, item 165; exam occurrence unverified [S12]*

---

### Q17.

Inlets A+B fill in 33⅓ h. Drain C alone empties in 30 h. Water added by A in 12 h is removed by C in 6 h. How long does B alone take to fill the tank?

- A) 75 hours
- B) 80 hours
- C) 60 hours
- D) 45 hours

*Source: 2024 college NQT preparation book, item 166; exam occurrence unverified [S12]*

---

### Q18.

P and Q individually fill in 3 h and 4 h. With drain R also operating, half the capacity is reached in 72 minutes. Find R’s full-tank emptying time.

- A) 7.2 hours
- B) 4 hours
- C) 3.75 hours
- D) 6 hours

*Source: 2024 college NQT preparation book, item 167; exam occurrence unverified [S12]*

---

### Q19.

A water supply of 20 cusecs for 60 minutes serves 5,000 households. The number increases to 6,000. Assuming identical household consumption, what flow must be supplied for 40 minutes?

- A) 30 cusecs
- B) 36 cusecs
- C) 24 cusecs
- D) 40 cusecs

*Source: 2024 college NQT preparation book, item 168; related flow-rate problem; exam occurrence unverified [S12]*

---

### Q20.

Fill times of A and B are 20 h and 30 h. C drains in 15 h. After 25 h of simultaneous operation, C is shut. How many more hours must A and B run?

- A) 7 hours
- B) 5 hours
- C) 8.5 hours
- D) 7.5 hours

*Source: 2024 college NQT preparation book, item 169; exam occurrence unverified [S12]*

---

### Q21.

Tap A fills 75% in 42 min. A and B together fill the whole tank in 96 min. Find the time needed by tap B alone to drain 75% of a full tank.

- A) 100.8 minutes
- B) 112.8 minutes
- C) 80.8 minutes
- D) 120.8 minutes

*Source: 2021-hosted NQT practice paper 3, Q60; exam occurrence unverified [S13]*

---

### Q22.

Pipes with individual filling times of 6 h and 9 h run simultaneously. What is their total filling time?

- A) 3 hours
- B) 3 hours 36 minutes
- C) 4 hours
- D) 4 hours 30 minutes

*Source: NQT topic archive, Pipes and Cisterns item 1; exam occurrence unverified [S14]*

---

### Q23.

An inlet needs 12 hours to fill a tank, but the outlet can drain a full tank in 8 hours. With both running from empty, determine the completion time.

- A) 24 hours
- B) 20 hours
- C) 4 hours
- D) The tank cannot fill

*Source: NQT topic archive, Pipes and Cisterns item 2; exam occurrence unverified [S14]*

---

### Q24.

Filling normally takes 8 hours. A leaking tank instead fills in 10 hours. How long can the leak alone take to drain the full capacity?

- A) 40 hours
- B) 30 hours
- C) 20 hours
- D) 45 hours

*Source: NQT topic archive, Pipes and Cisterns item 3; exam occurrence unverified [S14]*

---

### Q25.

A tap requires 8 h to fill; another needs 16 h to drain. Both are opened from empty. Find the filling time.

- A) 8 hours
- B) 10 hours
- C) 16 hours
- D) 24 hours

*Source: 2026 NQT class practice quiz, Q8; not established as PYQ [S15]*

---

### Q26.

Two taps fill a cistern individually in 12 and 15 minutes. When a drain is also open, filling takes 20 minutes. How long does the drain need on its own?

- A) 12 minutes
- B) 10 minutes
- C) 8 minutes
- D) 16 minutes

*Source: 2026 NQT class practice quiz, Q9; not established as PYQ [S15]*

---

### Q27.

A fills a tank in 12 h and B drains it in 20 h. With both working, what duration is required to fill an initially empty tank to 50%?

- A) 12 hours
- B) 15 hours
- C) 10 hours
- D) 18 hours

*Source: 2026 NQT class practice quiz, Q10; not established as PYQ [S15]*

---

### Q28.

A and B fill in 20 h and 30 h respectively, while C drains in 15 h. If the three remain open throughout, determine the filling time of an empty tank.

- A) 30 hours
- B) 45 hours
- C) 60 hours
- D) 75 hours

*Source: 2025–2026 NQT top-25 preparation material; exam occurrence unverified [S16]*

---

### Q29.

Two inlet pipes have individual full-tank times of 10 and 15 hours. Starting from an empty tank, how much time is needed with both operating?

- A) 5 hours
- B) 8 hours
- C) 6 hours
- D) 12 hours

*Source: 2025 NQT paper website’s sample numerical question, Q3; not established as PYQ [S17]*

---

### Q30.

A and B can fill a tank in 10 and 20 minutes. C can drain it in 12.5 minutes. At 8 a.m., A and C are opened on an empty tank. At 8:30 a.m., A is replaced by B, while C remains active. At what time is it empty again?

- A) 9:10 a.m.
- B) 8:45 a.m.
- C) 9:00 a.m.
- D) 8:50 a.m.

*Source: 2025-labelled NQT preparation guide, Q7; exam occurrence unverified [S18]*

---

## Answer Key

| Question | Option | Correct answer |
|---:|:---:|---|
| 01 | C | 5:16 a.m. |
| 02 | B | 8 hours |
| 03 | B | 30 minutes |
| 04 | B | 9 hours 36 minutes |
| 05 | A | 2.4 hours |
| 06 | B | 72/7 hours |
| 07 | D | 200 hours |
| 08 | C | 16 |
| 09 | D | It will not fill |
| 10 | C | 24 hours |
| 11 | B | 30 hours |
| 12 | A | 38 hours |
| 13 | A | 54 minutes |
| 14 | B | 30 hours |
| 15 | B | 25 hours |
| 16 | D | 10 hours 30 minutes |
| 17 | A | 75 hours |
| 18 | D | 6 hours |
| 19 | B | 36 cusecs |
| 20 | A | 7 hours |
| 21 | A | 100.8 minutes |
| 22 | B | 3 hours 36 minutes |
| 23 | D | The tank cannot fill |
| 24 | A | 40 hours |
| 25 | C | 16 hours |
| 26 | B | 10 minutes |
| 27 | B | 15 hours |
| 28 | C | 60 hours |
| 29 | C | 6 hours |
| 30 | D | 8:50 a.m. |

## References

- **S1** — [FreshersNow: 12 September 2021 Slot 3, numerical Q13](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-12th-September-2021-Slot-3-Question-Paper.pdf#page=4)
- **S2** — [13 September 2021 Slot 1 recalled paper, numerical Q15](https://www.scribd.com/document/646885463/TCS-NQT-13th-September-2021-Slot-1-Question-Paper)
- **S3** — [FreshersNow: 14 September 2021 Slot 1, numerical Q13](https://files.freshersnow.com/wp-content/uploads/2023/01/TCS-NQT-14th-September-2021-Slot-1-Question-Paper.pdf#page=3)
- **S4** — [TCS Aptitude guide, Numerical PYQs — Q1 tagged 2023](https://www.scribd.com/document/1018240192/Tcs-Aptitude)
- **S5** — [Campus Monk, Part 2 TCS NQT PYQ questions, Q1 tagged 2025](https://t.me/s/rachityoutube?before=7393)
- **S6** — [JobHuntDaily, 2025 TCS placement paper](https://jobhuntdaily.com/placement-papers/tcs/2025)
- **S7** — [GeeksforGeeks, 2026-branded PYQ mensuration class quiz, Q3 and Q8](https://www.geeksforgeeks.org/quizzes/tcs-nqt-2026-pyq-apitude-mensuration-2d-3d-class/)
- **S8** — [Desi QnA, TCS/Ninja previous-year compilation published March 2022, Q72](https://www.desiqna.in/4829/tcs-aptitude-questions-from-previous-years-ninja-prep-2022)
- **S9** — [TCS NQT 2026-labelled Previous Year Questions with Solutions, Q8](https://www.scribd.com/document/1094617511/Tcs-Nqt-apptitude-pdf)
- **S10** — [BharatNQT channel, PYQ-tagged pipes poll](https://t.me/s/BharatNQT)
- **S11** — [FreshersNow, NQT Old Paper 1, Q62 (hosted 2021, file named practice paper)](https://files.freshersnow.com/wp-content/uploads/2021/12/TCS-NQT-Practice-Paper-1.pdf#page=101)
- **S12** — [Asansol Engineering College, 2024 NQT Numerical Ability book, items 161, 163–169](https://www.scribd.com/document/760261387/TCS-NQT-Numerical-Ability-Book-AEC-2024)
- **S13** — [FreshersNow, Practice Paper 3, Q60, hosted 2021](https://files.freshersnow.com/wp-content/uploads/2021/12/TCS-NQT-Practice-Paper-3.pdf#page=73)
- **S14** — [TCS NQT Aptitude Questions topic archive, Pipes and Cisterns items 1–3](https://www.scribd.com/document/844107821/TCS-NQT-Aptitude-Questions)
- **S15** — [GeeksforGeeks, 2026 NQT class practice quiz, Q8–Q10](https://www.geeksforgeeks.org/quizzes/tcqnqt2026classtimeworkpipecisternlcmhcf/)
- **S16** — [TCS NQT Top25 Aptitude 2025–2026](https://www.scribd.com/document/1024038339/TCS-NQT-Top25-Aptitude-2025-2026)
- **S17** — [PlacementPapers, 2025 NQT papers — sample numerical question](https://placementpapers.app/tcs/2025/)
- **S18** — [TCS NQT Exam Preparation Guide 2025, numerical Q7](https://www.scribd.com/document/853360893/tcs-nqt2)