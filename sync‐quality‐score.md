## Metric: `sync` (Sync Quality Score)

---

### Executive Summary
The `sync` score (0–100) measures how perfectly a frame’s hardware presentation aligns with the monitor's VSync heartbeat. It is the definitive metric for "Phase Alignment."

* **90–100 (High Score):** The frame landed exactly on or just before the VSync pulse. This is the goal for both high-stability FIFO and low-latency "Late-Latch" strategies.
* **Stable 50–70:** Indicates an intentional **Software Offset**. The compositor is likely holding the frame for a fixed duration (e.g., 2ms) to trade a tiny amount of latency for a guaranteed safety buffer.
* **Fluctuating Score:** Indicates **System Jitter**. Frames are "sliding" across the VSync window, causing inconsistent delivery even if the FPS remains stable.

---

### The Formula
The score is derived from `drift_ms` (the signed distance to the nearest pulse) relative to the maximum possible deviation (half of a VSync interval).

$$sync = 100 \times \left( 1 - \frac{|drift\_ms|}{ideal\_ms / 2} \right)$$



---

### Understanding the "Late-Latch" Goal
A common misconception is that rendering "Just-in-Time" results in a lower score. In reality:

1.  **High-Performance Late-Latching:** The engine aims to finish the frame ~0.5ms to 1ms before the VSync. Because this is very close to the pulse, the `drift_ms` is small, resulting in a **High Score (90-95)**.
2.  **The Mid-Frame Trap (Score ~0):** If the frame lands exactly in the middle of the refresh cycle (e.g., 4.16ms away from a pulse at 120Hz), the score hits **0**. This is the **worst-case latency state**, as the frame sits idle for half a cycle before scan-out begins.

---

### Troubleshooting with Sync Score

* **100 → 0 → 100 (Frametime Borderlining):** The GPU is teetering on the edge of the VSync deadline. Frame A finishes just in time and hits the pulse (100). Frame B misses the deadline by a fraction of a millisecond, "falling" into the middle of the next cycle (0) while it waits for the subsequent pulse. This creates a "sawtooth" latency pattern perceived as micro-stutter.



* **The "Slow Crawl" (Drifting Score):** If the score slowly counts down from 100 toward 0 over several minutes, you are witnessing **Software Timer Drift**. The application's internal clock is slightly out of sync with the hardware display clock. Eventually, the compositor will be forced to perform a "step correction" to realign them.

* **Mailbox Mode (Shifting Score):**
In Mailbox mode, a shifting or lower score is **expected behavior**. Because the GPU is uncapped and producing frames faster than the display, the compositor simply grabs the most recent completed frame. The `sync` score here represents the "age" of the frame; a shifting score simply means the GPU and monitor are not running at an even integer multiple of each other.



---