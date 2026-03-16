## Metric: `ipc_delta_ms` (Inter-Frame Jitter)

---

### Executive Summary
`ipc_delta_ms` (Inter-Process Communication Delta) measures the **change in delivery timing** between the current frame and the previous one. While `delta_ms` tells you the duration of a single frame, `ipc_delta_ms` tells you how much the "beat" of the animation shifted.

* **Zero (0.0ms):** Perfect consistency. Every frame is arriving at the exact same interval.
* **Positive Value (+):** This frame arrived later than the previous one (the "beat" slowed down).
* **Negative Value (-):** This frame arrived sooner than the previous one (the "beat" sped up).

---

### The "Metronome" Concept
Think of your monitor’s refresh rate like a metronome. 
* **Stable Pacing:** The metronome clicks every 8.33ms. `ipc_delta_ms` is 0.
* **Jittery Pacing:** The metronome clicks at 7ms, then 10ms, then 8ms. Even if you get 120 clicks in a second, the rhythm is broken.

[Image of a timeline showing frame delivery intervals with varying delta gaps]

---

### The "Ping-Pong" Phenomenon
One of the most important uses for this metric is identifying **Buffer Ping-Pong**. This occurs when the compositor and the application fall out of sync, alternating between deep and shallow queues.

**The Signal:**
* Frame N: `ipc_delta_ms` = **+8.0ms**
* Frame N+1: `ipc_delta_ms` = **-8.0ms**
* Frame N+2: `ipc_delta_ms` = **+8.0ms**

If you see the metric flipping between positive and negative values of the same magnitude, the compositor is struggling to maintain a consistent "latch" on the VSync signal. The animation will look "vibratory" or "nervous" to the user.

---

### Relationship with other Metrics

| Metric | Focus | Role |
| :--- | :--- | :--- |
| **delta_ms** | Absolute | How long *this* frame took. |
| **ipc_delta_ms** | Relative | How much *less or more* time this frame took compared to the last. |
| **vblank_mul** | Compliance | Did we miss the hardware deadline? |

---

### Troubleshooting with `ipc_delta_ms`
* **Sudden Large Positive Spike:** Indicates a "Hitch." The GPU or CPU was likely interrupted by a background task.
* **Small Constant Jitter (e.g., +/- 0.1ms):** Normal noise. This is usually just the variation in how the Linux Kernel handles the VSync interrupt.
* **Growing Positive Values:** Indicates the system is slowly losing ground and a `vblank_mul` jump (stutter) is likely about to happen.

---