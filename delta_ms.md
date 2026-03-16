## Metric: delta ms (Frame Time)

---

### Executive Summary
**delta ms** is the most basic measurement of performance. It represents the total time that elapsed between the current frame and the previous one. It is the raw data used to calculate your FPS.

* **Low delta:** High performance (e.g., 4.1ms = 240 FPS).
* **High delta:** Low performance (e.g., 33.3ms = 30 FPS).
* **Consistent delta:** Smooth motion.

---

### Why this number matters
While `ideal ms` is what you *want*, **delta ms** is what you are actually *getting*. 

1. **The Performance Ceiling:** If your **delta ms** is consistently higher than your `ideal ms`, you are lagging. 
2. **The Stutter Detector:** If your average is 8.3ms but you see a sudden spike to 16.6ms, that is a "hitch." Even a single spike in **delta ms** will be visible to the human eye as a stutter.



---

### Delta ms vs. FPS
FPS (Frames Per Second) is an average that can hide problems. **delta ms** is the truth of every single moment.

* **The FPS Trap:** You can have 60 FPS, but if one frame takes 50ms and the rest take 5ms, the game will feel broken. 
* **The Delta Truth:** By watching the raw milliseconds, you see the exact moment the CPU or GPU struggled to keep up.

---

### Troubleshooting

| If delta ms is... | It means... | The Fix |
| :--- | :--- | :--- |
| **Higher than ideal ms** | Your hardware is over-budget. | Lower resolution, reduce cube count, or simplify shaders. |
| **Jumping randomly** | Background interference. | Check for OS updates or background apps stealing resources. |
| **Locked to ideal ms** | You are VSync limited. | This is the "perfect" state for stability. |

---

### The Goal
For a professional simulation, you want **delta ms** to be as close to `ideal ms` as possible with zero fluctuations. If your **delta ms** is rock-solid, your animation will look like a physical object moving in the real world.