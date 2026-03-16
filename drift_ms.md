## Metric: drift_ms (The Sync Error)

---

### Executive Summary
**drift_ms** is the "Sync Error." It tells you exactly how much your frame missed the monitor's heartbeat.

* **0.0:** Perfect alignment.
* **Positive (+):** The frame was **LATE**. It arrived after the monitor started its refresh cycle.
* **Negative (-):** The frame was **EARLY**. It finished before the monitor was ready for it.

---

### Why this number matters
An FPS counter is a liar, it averages everything out. **drift ms** tells you the truth about how the motion actually *feels*.

* **If the number is STABLE (e.g., always 1.2):** This is great. The system is in a "groove." Even if it's not zero, the consistency makes the motion look perfectly smooth.
* **If the number is BOUNCING (e.g., -0.5, 1.2, -0.8):** This is bad. This is **Jitter**. Even at 120 FPS, the movement will look "nervous" or "shaky" because the timing is inconsistent.
* **If the number is DRIFTING (e.g., 0.1, 0.2, 0.3...):** This is **Clock Skew**. Your GPU and your Monitor are running at slightly different hardware speeds.



---

### Troubleshooting

| What you see | What is happening | The Fix |
| :--- | :--- | :--- |
| **Bouncing wildly** | Background jitter | Close apps (Chrome, Spotify) stealing CPU time. |
| **High positive numbers** | GPU is struggling | Lower your settings or cube count. |
| **Stable non-zero** | Strategic offset | **Do nothing.** This is a healthy, synced state. |

---

### The Goal
You aren't chasing 0.0. You are chasing **STABILITY**. 

A stable **1.5** is a success. A "Perfect 0" that constantly jumps to **0.5** is a failure because that jump creates a micro-stutter.