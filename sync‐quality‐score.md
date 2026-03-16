## Metric: `sync` (Sync Quality Score)

---

### Executive Summary
The `sync` score (0–100) measures how perfectly a frame’s hardware presentation aligns with the monitor's VSync heartbeat. It is the definitive metric for **Phase Alignment**.

* **90–100 (High Score):** The frame landed exactly on or just before the VSync pulse. This is the goal for both high-stability FIFO and low-latency "Late-Latch" strategies.
* **Stable 50–70:** Indicates an intentional **Software Offset**. The compositor is likely holding the frame for a fixed duration to trade a tiny amount of latency for a guaranteed safety buffer.
* **Fluctuating Score:** Indicates **System Jitter**. Frames are "sliding" across the VSync window, causing inconsistent delivery even if the FPS remains stable.

---

### The Formula
The score is derived from `drift_ms` relative to the maximum possible deviation (half of a VSync interval).

$$sync = 100 \times \left( 1 - \frac{|drift\_ms|}{ideal\_ms / 2} \right)$$

* **ideal_ms:** The display's VSync interval (e.g., 8.33ms at 120Hz, 16.67ms at 60Hz).
* **Clamping:** Scores are clamped to [0, 100]. Values that would be negative (indicating a major deadline miss) are reported as 0.



---

### Effect in Different Modes

#### 1. FIFO (VSync Locked)
In FIFO mode, the `sync` score should be high and stable. A low or bouncing score in this mode is a direct indicator of internal pipeline jitter.

#### 2. Mailbox (Fast / Uncapped)
In Mailbox mode, the score reflects the temporal offset of the presented frame, not a pacing target. Because the GPU is producing frames as fast as possible, a shifting score is expected and **not a performance concern**. In this mode, focus on `slack_ms` and raw latency instead.

---

### Troubleshooting with Sync Score

* **100 → 0 → 100 (Frametime Borderlining):** The GPU is teetering on the edge of the VSync deadline. One frame hits (100), the next misses by a hair and lands mid-cycle (0). This creates a "sawtooth" latency pattern perceived as micro-stutter.



* **The "Slow Crawl" (Drifting Score):** If the score slowly counts down toward 0 over several minutes, you are witnessing **Software Timer Drift**. This often occurs when the application uses system time for frame pacing instead of querying the display's hardware refresh timeline.

---

### Quick Reference Table

| Sync Score | Likely State | Action |
| :--- | :--- | :--- |
| **90–100** | Perfect phase alignment | Maintain current pipeline |
| **70–89** | Minor jitter or intentional offset | Check for background thread interference |
| **50–69** | Software-imposed delay | Verify intentional pacing logic |
| **0–49** | Significant drift or missed VSync | Profile CPU/GPU submission timing |
| **0 ↔ 100** | Frame-time borderlining | Reduce complexity or check for spikes |

---

### Diagnostic: High Slack + Low FPS
This pattern indicates the GPU is finishing rendering quickly, yet the overall frame rate is low. If unintentional, this points to a **CPU-side bottleneck**. 

Before concluding "the GPU has more power to give," confirm:
1. Is VSync or a fixed frame-rate cap enabled?
2. Is CPU submission time high relative to GPU execution time?
3. Is GPU utilization % (from hardware counters) low?


### Important Distinction: Sync ≠ Timeliness

A high `sync` score means the frame landed cleanly on *a* VSync pulse, not necessarily the *intended* pulse.

| Scenario | `sync` | `vblank_mul` | Interpretation |
| :--- | :--- | :--- | :--- |
| **Perfect JIT** | 95+ | 1 | **High-Performance:** Aligned + On-time. Minimum possible latency. |
| **Clean Stall** | 95+ | 2+ | **Upstream Delay:** Phase-lock worked, but a CPU/GPU stall forced a skip to the next slot. |
| **Safety Offset** | 50 | 1 | **Conservative:** Intentional 50% phase shift. Maximizes stability at the cost of half a frame of lag. |
| **Unstable** | < 20 | 1 | **Poor Alignment:** Random drift or broken timer logic. No consistent scheduling strategy detected. |



**Why this happens:** `sync` uses modulo math against the *nearest* pulse. A frame can be 24ms late at 120Hz (`vblank_mul=3`) but still have `drift_ms ≈ 0` if it lands near pulse #3.

**Diagnostic tip:** If `sync > 90` but `vblank_mul > 1`, check `cpu_frame_ms` and `gpu_time_ms` for the upstream stall that caused the initial delay. The high `sync` tells you the *presentation* was clean, the high `vblank_mul` tells you the *pipeline* was late.

*See [Metric Interaction Patterns](https://github.com/killown/cube-simulator/wiki/Metric-Interaction-Patterns) for more multi-metric scenarios.*