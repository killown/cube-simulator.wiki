## Metric: `vblank_mul` (The Delivery Multiplier)

---

### Executive Summary
`vblank_mul` is a high-fidelity stability metric that counts how many hardware refresh intervals (VSyncs) a single frame occupied. It is the "source of truth" for frame pacing because it is derived directly from the Linux Kernel's DRM subsystem.

* **1.0 (The Ideal):** The frame was delivered exactly on the next available heartbeat. Motion is perfectly fluid.
* **2.0 (The Miss):** The frame took two heartbeats to arrive. The user perceives a "hitch" or "stutter."
* **3.0+ (Sustained Pressure):** The system is struggling to keep up with the rendering load, often resulting in a halved or tripled effective framerate.

---

### How it is Calculated
Unlike "Average FPS," which hides stutters by averaging them out over a full second, `vblank_mul` is calculated per-frame:

$$vblank\_mul = \max\left(1, \text{round}\left(\frac{\Delta \text{Presentation Time}}{\text{Ideal VSync Interval}}\right)\right)$$

This calculation identifies exactly how many "slots" the display engine used to show your work.



---

### Why it Matters: Throughput vs. Pacing
A standard FPS counter can be deceptive. For example, if you are on a **120Hz** screen:
* **Scenario A:** 120 FPS with `vblank_mul` always at **1.0**. (Perfectly smooth).
* **Scenario B:** 115 FPS with `vblank_mul` occasionally jumping to **2.0**. (Visible micro-stutter).

`vblank_mul` allows the OSD to trigger visual alerts (like the **Yellow Ring**) the very instant a single frame deviates from the target rhythm, long before a traditional FPS counter would notice a drop.

---

### The Relationship with Slack
`vblank_mul` and `slack_ms` work together to tell the full story of your GPU's performance:

| vblank_mul | Slack | Status |
| :--- | :--- | :--- |
| **1.0** | **High** | **Efficient:** Plenty of room to add more cubes/complexity. |
| **1.0** | **Low** | **Peak Performance:** The GPU is fully utilized and perfectly timed. |
| **2.0+** | **High** | **Rescheduling:** A frame was late, and the system successfully recovered by providing a larger safety cushion. |

---

### Understanding the Visual Triggers
In the Cube Simulator, `vblank_mul` drives the two primary OSD warnings:

1.  **The Yellow Hollow Ring:** Triggered by any single instance where `vblank_mul > 1`. This highlights transient "hiccups" caused by background OS tasks or minor complexity spikes.
2.  **The Red Filled Diamond:** Triggered when the Exponential Moving Average (EMA) of `vblank_mul` stays above **1.15**. This indicates a sustained inability to hit the target refresh rate, signaling that the current cube count is too high for the hardware.

---