## Metric: MSD (Missed Frames / Macro-Stutter)

---

### Executive Summary
**MSD** tracks severe application stalls and macro-stutters. Unlike standard jitter metrics, it only increments when a frame's duration exceeds a specific performance floor (defaulting to **25.0ms**).

* **0:** The application is maintaining a "playable" cadence above the threshold.
* **> 0:** A frame took longer than the allowed limit, resulting in a calculated number of dropped presentation beats.

---

### Why the 25ms Threshold?
In a high-precision simulation, `vblank_mul` handles the "micro" timing of VSync alignment. **MSD** is the "macro" safety net. By setting the threshold to 25ms (by default), the tool ignores minor 120Hz/60Hz fluctuations and only logs events that represent a significant break in the user's immersion.

1. **Filtering Noise:** Prevents the counter from exploding due to minor OS scheduling noise that doesn't actually "feel" like a stall.
2. **User Impact:** 25ms represents the point where most users begin to perceive a distinct "hitch" in motion.


---

### CLI Configuration
You can tune the sensitivity of this counter to match your specific performance targets:

` --threshold 16.6`  (Flags any frame slower than 60 FPS)
` -t 8.33`           (Flags any frame slower than 120 FPS)

---

### How to interpret the count
The MSD counter represents the **total presentation beats lost** to stalls.

| State | Result |
| :--- | :--- |
| **Below Threshold** | Frame is ignored by MSD (even if it missed a VSync). |
| **Above Threshold** | MSD += (total_lost_time / ideal_ms). |

---

### Troubleshooting

* **MSD increments but SYN is high:** You are hitting your VSync targets generally, but a periodic heavy task (like disk I/O or a massive cube spawn) is causing a massive single-frame spike.
* **MSD is 0 but motion feels oily:** Your frames are consistently slow or jittery but staying just under the 25ms limit. Lower your `--threshold` to see the true extent of the pacing issues.

---

### The Goal
For a production environment, **MSD should always be 0.** While minor `drift_ms` is inevitable, an MSD increment means your simulation has fundamentally failed to provide a responsive experience.