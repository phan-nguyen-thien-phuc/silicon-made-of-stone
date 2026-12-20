# 02. Latches and Flip-Flops (Giving Redstone a Memory)

In the first doc, we built the basic logic gates. They were great, except for one tiny problem: **they have the memory of a goldfish.** Flip the input levers off, and the output immediately vanishes. That kind of circuitry is called **combinational logic** - the output *only* depends on the current inputs.

To build anything resembling a real computer (registers, counters, RAM), we need **sequential logic**. The secret ingredient is surprisingly simple: **feedback**. Instead of signals just flowing straight from left to right, we loop the output *back* into the input. That tiny loop allows a circuit to trap a 1 or a 0 and hold onto it, even after we stop touching the levers.

#### Quick Cheat Sheet: What’s the Difference?
Before we start wiring things up (and probably losing our minds over timing issues), here is the simplest way to keep the two main terms apart:

* **Latch (Level-triggered):** Transparent while the control signal is ON. As long as the "enable" lever is active, the output keeps following the input.
* **Flip-Flop (Edge-triggered):** Only updates its state at the exact *moment* the clock signal switches (e.g., from OFF to ON—called the **rising edge**). This prevents chaos and keeps multi-step circuits in sync.

#### Note to Self
Honestly, coming from textbook theory, seeing all the different latch and flip-flop types wired up in 3D space looks way more confusing than it did on paper. So in this doc, we won't try to build every single exotic variation—just the core building blocks that actually matter for computer architecture: the **SR-Latch**, the **D-Latch**, and the **D-Flip-Flop** (plus maybe a **T-Flip-Flop** if my brain survives).
