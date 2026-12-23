# Speed, Time and Distance

**Quantitative Aptitude | TCS NQT & Banking Exams | Study Notes**

> Preparation guide for TCS NQT, IBPS, SBI and other banking aptitude examinations. Based on the supplied study material; not an official exam syllabus.

## Contents

1. Basic concepts and unit conversions
2. Average speed
3. Stoppages and halts
4. Relative speed
5. Speed ratios and percentage changes
6. Boats and streams
7. Problems on trains
8. Circular tracks
9. Data sufficiency
10. Formula cheat sheet and shortcuts
11. Practice questions and answers

---

## 1. Basic Concepts and Unit Conversions

- **Speed (S):** Distance travelled per unit of time.
- **Distance (D):** Length of the journey.
- **Time (T):** Duration of the journey.

| Quantity | Formula |
|---|---|
| Speed | `S = D / T` |
| Distance | `D = S × T` |
| Time | `T = D / S` |

### Unit conversions

| Conversion | Operation |
|---|---|
| km/h to m/s | Multiply by 5/18 |
| m/s to km/h | Multiply by 18/5 |
| Minutes to hours | Divide by 60 |
| Hours to seconds | Multiply by 3,600 |
| Kilometres to metres | Multiply by 1,000 |

| km/h | 18 | 36 | 54 | 72 | 90 |
|---|---:|---:|---:|---:|---:|
| m/s | 5 | 10 | 15 | 20 | 25 |

### Solved examples

**Example 1 — Find speed:** A person covers 2.4 km in 18 minutes.

- Time = 18/60 = 0.3 h
- Speed = 2.4/0.3 = **8 km/h**

**Example 2 — Find distance:** An object moves at 6 m/s for 12 minutes.

- Time = 12 × 60 = 720 s
- Distance = 6 × 720 = **4,320 m = 4.32 km**

**Example 3 — Find time:** A car travels 168 km at 56 km/h.

- Time = 168/56 = **3 hours**

**Example 4 — Convert speed:** 54 km/h = 54 × 5/18 = **15 m/s**. In 50 seconds it covers **750 m**. Similarly, 20 m/s = **72 km/h**.

> Common mistake: 1 hour 24 minutes is 1.4 hours, not 1.24 hours. Covering 35 km in this time gives 25 km/h.

---

## 2. Average Speed

**Average speed = Total distance / Total elapsed time**

| Situation | Formula |
|---|---|
| Equal distances at speeds u and v | `2uv / (u + v)` |
| Equal times at speeds u and v | `(u + v) / 2` |
| Unequal time intervals | `Σ(speed × time) / Σ(time)` |
| General journey | `Σ(distance) / Σ(time)` |

### 2.1 Equal distances

Let each distance be d. Total distance = 2d and total time = d/u + d/v. Dividing gives `2uv/(u+v)`.

**Example:** Half a route at 40 km/h and half at 60 km/h.

Average speed = (2 × 40 × 60)/(40 + 60) = **48 km/h**, not 50 km/h.

**Round trip:** Going at 54 km/h and returning over the same distance at 36 km/h gives **43.2 km/h**.

### 2.2 Equal and unequal times

Equal time at 40 and 60 km/h gives (40 + 60)/2 = **50 km/h**.

**Example:** 2 hours at 45 km/h and 3 hours at 60 km/h.

Average speed = (90 + 180)/(2 + 3) = **54 km/h**.

### 2.3 Multiple journey stages

| Stage | Distance (km) | Speed (km/h) | Time (h) |
|---|---:|---:|---:|
| 1 | 90 | 60 | 1.5 |
| 2 | 120 | 80 | 1.5 |
| 3 | 150 | 100 | 1.5 |
| Total | 360 | — | 4.5 |

Average speed = 360/4.5 = **80 km/h**.

Another example: 120 km at 60 km/h and 180 km at 90 km/h take 2 hours each. Average speed = 300/4 = **75 km/h**.

---

## 3. Stoppages and Halts

Running speed excludes stops; overall average speed includes them.

Let R = running speed, A = overall average speed, and m = minutes stopped per clock hour.

- `A = R × (60 − m)/60`
- `m = 60 × (1 − A/R)`
- `Total stoppage time = Total elapsed time − Distance/R`

**Example 1:** A bus runs at 54 km/h and stops for 8 minutes per clock hour.

Average speed = 54 × 52/60 = **46.8 km/h**.

**Example 2:** Running speed = 60 km/h; average speed = 45 km/h.

Stoppage = 60 × (1 − 45/60) = **15 minutes per hour**.

**Example 3:** A vehicle covers 300 km in 5 hours at a running speed of 75 km/h. Running time = 4 hours; stoppage = **1 hour**.

**Example 4:** A vehicle travels 150 km at 75 km/h, halts for 30 minutes, then travels 150 km at 50 km/h.

Total time = 2 + 0.5 + 3 = 5.5 hours. Average speed = 300/5.5 = **54.55 km/h (approx.)**.

---

## 4. Relative Speed

| Direction | Relative speed |
|---|---|
| Towards each other | `u + v` |
| Away from each other in opposite directions | `u + v` |
| Same direction | `abs(u − v)` |

`Meeting or catching time = Initial gap / Closing speed`

**Example 1 — Meeting:** Two people 500 m apart approach at 6 m/s and 4 m/s. Time = 500/(6 + 4) = **50 seconds**.

**Example 2 — Separation:** Two cyclists start together in opposite directions at 28 and 32 km/h. After 2 hours, separation = (28 + 32) × 2 = **120 km**.

**Example 3 — Overtaking:** A vehicle at 54 km/h is 24 km behind another at 42 km/h. Time = 24/(54 − 42) = **2 hours**.

**Example 4 — Unknown speed:** Two objects start together. The slower moves at 18 km/h and the faster is 27 km ahead after 3 hours. Faster speed = 18 + 27/3 = **27 km/h**.

---

## 5. Speed Ratios and Percentage Changes

For a fixed distance, speed and time are inversely proportional.

`S₁ : S₂ = T₂ : T₁`

**Example:** A and B have speeds in the ratio 5:6. A takes 72 minutes. B takes 72 × 5/6 = **60 minutes**.

If speeds are in the ratio 7:9 and the faster speed is 90 km/h, the slower speed is **70 km/h**. If times are in the ratio 4:5 for the same distance, speeds are in the ratio **5:4**.

| Speed change | Time change for the same distance |
|---|---|
| Increase by p% | Decrease by `100p/(100+p)%` |
| Decrease by p% (p < 100) | Increase by `100p/(100−p)%` |

**Example:** Speed increases by 25%. Time decreases by 2500/125 = **20%**.

---

## 6. Boats and Streams

Let b = speed in still water, c = current speed, D = downstream speed, U = upstream speed.

| Quantity | Formula |
|---|---|
| Downstream speed | `D = b + c` |
| Upstream speed | `U = b − c` |
| Still-water speed | `b = (D + U)/2` |
| Current speed | `c = (D − U)/2` |
| Upstream from downstream | `U = D − 2c` |

For upstream progress, b must exceed c.

**Example 1:** Downstream = 24 km/h, upstream = 16 km/h. Boat speed = **20 km/h**; current = **4 km/h**.

**Example 2:** Boat speed = 18 km/h, current = 3 km/h. Time for 84 km downstream = 84/21 = **4 hours**.

**Example 3:** Downstream speed = 30 km/h, current = 5 km/h. Upstream speed = 30 − 10 = **20 km/h**.

**Example 4:** Boat speed = 20 km/h, current = 4 km/h. Time for 64 km upstream = 64/16 = **4 hours**.

---

## 7. Problems on Trains

Convert speeds to m/s when lengths are in metres and time is in seconds.

| Crossing situation | Distance to cover | Effective speed |
|---|---|---|
| Stationary pole/person | Train length | Train speed |
| Platform/bridge | Train length + object length | Train speed |
| Two trains, opposite directions | Sum of train lengths | Sum of speeds |
| Two trains, same direction | Sum of train lengths | Absolute difference of speeds |

`Crossing time = Crossing distance / Effective speed`

**Example 1:** A train at 72 km/h passes a pole in 18 seconds. Length = 20 × 18 = **360 m**.

**Example 2:** A 210 m train passes a pole in 14 seconds. Speed = 15 m/s = **54 km/h**.

**Example 3:** A 180 m train at 54 km/h crosses a platform in 30 seconds. Platform length = 15 × 30 − 180 = **270 m**.

**Example 4:** A 160 m train crosses a 200 m bridge in 18 seconds. Speed = 360/18 = 20 m/s = **72 km/h**.

---

## 8. Circular Tracks

For runners starting at the same point on a track of length L, at constant speeds:

- Same direction: `Meeting time = L / abs(u − v)` (different speeds).
- Opposite directions: `Meeting time = L / (u + v)`.

**Example 1:** A 720 m track, speeds 8 and 6 m/s in the same direction. Next meeting = 720/2 = **360 seconds**.

**Example 2:** A 600 m track, speeds 7 and 5 m/s in opposite directions. Next meeting = 600/12 = **50 seconds**.

---

## 9. Data Sufficiency

The goal is to decide whether the information is sufficient, not necessarily to calculate an exact value.

1. Identify the target quantity or comparison.
2. Identify required variables.
3. Test each statement independently.
4. Combine statements if neither is sufficient alone.

**Example 1:** Is average speed greater than 60 km/h?

- Statement I: Total distance = 180 km.
- Statement II: Total time is less than 3 hours.
- Conclusion: Neither alone is sufficient. Together, 180/T > 60, so **both together are sufficient**.

**Example 2:** Find river current speed.

- Statement I: Downstream speed = 26 km/h.
- Statement II: Upstream speed = 18 km/h.
- Conclusion: Both together are sufficient; current = (26 − 18)/2 = **4 km/h**.

---

## 10. Formula Cheat Sheet and Shortcuts

| Topic | Formula |
|---|---|
| Basic relationship | `D = ST; S = D/T; T = D/S` |
| km/h → m/s | `× 5/18` |
| m/s → km/h | `× 18/5` |
| Average speed | `Total distance / Total elapsed time` |
| Equal distances | `2uv/(u+v)` |
| Equal times | `(u+v)/2` |
| Stoppage per hour | `60(1−A/R)` minutes |
| Opposite directions | `u+v` |
| Same direction | `abs(u−v)` |
| Fixed-distance ratio | `S₁:S₂ = T₂:T₁` |
| Boat speeds | `b+c; b−c` |
| Still-water speed | `(D+U)/2` |
| Current speed | `(D−U)/2` |
| Train and pole | `L/v` |
| Train and platform | `(L+P)/v` |
| Two trains | `(L₁+L₂)/Relative speed` |
| Circular track | `Track length / Relative speed` |

### Exam-solving checklist

- [ ] Convert units before substituting values.
- [ ] Identify equal distances versus equal times.
- [ ] Decide whether relative speeds add or subtract.
- [ ] Include both lengths for complete train crossings.
- [ ] Include halt time in overall average speed.
- [ ] Reverse speed/time ratios only for fixed distances.
- [ ] Keep fractions until the final step.
- [ ] Check that the answer is positive and physically reasonable.

**Range check:** Without halts, average speed lies between the minimum and maximum travelling speeds. With halts, it can fall below the minimum travelling speed. Upstream speed is lower than still-water speed; downstream speed is higher when the current is positive.

---

## 11. Practice Questions

*Additional self-test questions prepared for revision, not official previous-year questions. Suggested difficulty labels are editorial.*

| No. | Level | Question |
|---|---|---|
| 1 | Easy | Convert 108 km/h to m/s. |
| 2 | Easy | Find the speed for 15 km covered in 45 minutes. |
| 3 | Easy | Find average speed for equal distances at 30 and 60 km/h. |
| 4 | Easy | Find average speed for 2 hours at 40 km/h and 3 hours at 60 km/h. |
| 5 | Moderate | A bus runs at 72 km/h but averages 60 km/h. Find stoppage minutes per clock hour. |
| 6 | Moderate | Two vehicles 180 km apart approach at 40 and 50 km/h. When do they meet? |
| 7 | Moderate | A car at 80 km/h chases a car at 60 km/h with a 30 km lead. Find catching time. |
| 8 | Moderate | Speed increases by 20%. Find the percentage reduction in time for the same distance. |
| 9 | Moderate | A boat travels downstream at 28 km/h and upstream at 20 km/h. Find still-water and current speeds. |
| 10 | Moderate | A 240 m train at 72 km/h crosses a 160 m platform. Find crossing time. |
| 11 | Moderate | Trains of lengths 150 m and 250 m approach at 54 and 90 km/h. Find crossing time. |
| 12 | Moderate | Two runners start together on a 400 m track at 6 and 4 m/s in the same direction. Find next meeting time. |
| 13 | Advanced | A car travels 120 km at 60 km/h, halts for 30 minutes, then covers 180 km at 90 km/h. Find overall average speed. |
| 14 | Moderate | Two travellers cover the same distance at speeds in ratio 3:4. The slower takes 80 minutes. Find the faster traveller's time. |
| 15 | Moderate | A boat at 15 km/h in still water travels 48 km upstream against a 3 km/h current. Find time. |

### Answer key with calculations

| No. | Calculation | Answer |
|---|---|---|
| 1 | 108 × 5/18 | 30 m/s |
| 2 | 15/(45/60) | 20 km/h |
| 3 | 2 × 30 × 60/90 | 40 km/h |
| 4 | (80+180)/5 | 52 km/h |
| 5 | 60(1−60/72) | 10 min |
| 6 | 180/90 | 2 h |
| 7 | 30/20 | 1.5 h |
| 8 | 2000/120 | 16.67% approx. |
| 9 | (28+20)/2; (28−20)/2 | 24 km/h; 4 km/h |
| 10 | (240+160)/20 | 20 s |
| 11 | 400/(15+25) | 10 s |
| 12 | 400/(6−4) | 200 s |
| 13 | 300/(2+0.5+2) | 66.67 km/h approx. |
| 14 | 80 × 3/4 | 60 min |
| 15 | 48/(15−3) | 4 h |

---

**Source note:** Adapted and reorganized from the supplied “Speed, Time and Distance: Concepts, Formulas, and Clear Examples” text. Repeated explanations were consolidated, broken formulas were restored, and practice questions were added. The average-speed range check was clarified to account for stoppages.