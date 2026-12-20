# 02. Latches and Flip-Flops (Giving Redstone a Memory)

In the first doc, we built the basic logic gates. They were great, except for one tiny problem: **they have the memory of a goldfish.** Flip the input levers off, and the output immediately vanishes. That kind of circuitry is called **combinational logic** - the output *only* depends on the current inputs.

To build anything resembling a real computer (registers, counters, RAM), we need **sequential logic**. The secret ingredient is surprisingly simple: **feedback**. Instead of signals just flowing straight from left to right, we loop the output *back* into the input. That tiny loop allows a circuit to trap a 1 or a 0 and hold onto it, even after we stop touching the levers.

#### Quick Cheat Sheet: What’s the Difference?
Before we start wiring things up (and probably losing our minds over timing issues), here is the simplest way to keep the two main terms apart:

* **Latch (Level-triggered):** Transparent while the control signal is ON. As long as the "enable" lever is active, the output keeps following the input.
* **Flip-Flop (Edge-triggered):** Only updates its state at the exact *moment* the clock signal switches (e.g., from OFF to ON - called the **rising edge**). This prevents chaos and keeps multi-step circuits in sync.

#### Note to Self
Honestly, coming from textbook theory, seeing all the different latch and flip-flop types wired up in 3D space looks way more confusing than it did on paper. So in this doc, we won't try to build every single exotic variation - just the core building blocks that actually matter for computer architecture: the **SR-Latch**, the **D-Latch**, and the **D-Flip-Flop** (plus maybe a **T-Flip-Flop** if my brain survives).

### 02.1. SR-Latch

This latch is known to be the simplest latch of all, but don't take my word for it as I didn't say it :)

In the "SR", S means Set and R means Reset, and they will be the inputs of our SR-Latch.

Its output will be Q (Q is like a universal letter in digital circuits used as the output, so we may see it quite regularly going on) and Q' (pronounced either "Q bar" when written with an overhead line, or "Q prime" when written with an apostrophe). Q and Q' are *always* the opposite of each other, so when Q = 1 (aka True) then it must be Q' = 0 (aka False) and vice versa.

Let's see its behavior through its truth table, maybe we can get some clearance:

| S | R | *Bonus: What happens* | Q | Q' |
|---|---|---|---|---|
| 0 | 0 | Nothing is switched, **it remembers** | stays the same | stays the same |
| 1 | 0 | Set mode | 1 | 0 |
| 0 | 1 | Reset mode | 0 | 1 |
| 1 | 1 | Both pressed at once, **invalid** | invalid | invalid |

<img width="250" height="142" alt="image" src="https://github.com/user-attachments/assets/1590045c-c9a1-4c94-8c5e-3dc6223f883e" />

Hold up, hold up. What do you mean ***invalid***?

Yes it is confusing, but let's back up a few steps first to find the problem.

The SR-Latch can be built with either 2 NAND gates or 2 NOR gates that listen to the others' output. I would recommend using the NOR gates because we are working in Minecraft and NOR gates are simpler to build, in my opinion :)

```
         ┌───────┐
R ───────┤       │
         │  NOR  ├──────┬─────────── Q
     ┌───┤       │      │
     │   └───────┘      │
     │                  │
     └───────┐  ┌───────┘
              ╲╱        (feedback wires cross, not intersect)
              ╱╲
     ┌───────┘  └───────┐
     │   ┌───────┐      │
     └───┤       │      │
         │  NOR  ├──────┴─────────── Q'
 S ──────┤       │
         └───────┘
```
