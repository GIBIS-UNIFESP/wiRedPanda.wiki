# Tick Models

In a digital circuit simulator, a tick typically refers to a single advancement of the simulation time. However, whether it corresponds to just the **rising edge**, the **falling edge**, or a **full clock cycle (both rising and falling edges)** depends on the simulation model.

1. **Half-Tick Model**: Some simulators define a tick as either the **rising edge (low → high)** or the **falling edge (high → low)** of the clock. This means that each full clock cycle consists of two ticks.

2. **Full-Tick Model**: Other simulators consider a tick as an entire **clock cycle**, meaning both the rising and falling edges happen within one tick.

### Which Model Should You Use?
* If your simulator models **asynchronous** circuits with edge-triggered components (e.g., flip-flops triggered on the rising edge), using a **half-tick model** (tracking both rising and falling edges separately) is often better.
* If your simulator is **synchronous** and primarily works with **level-based** logic rather than edges, then a **full-tick model** might be more intuitive.

***

# Simulation Models
There are several simulation models for digital circuits, each with different trade-offs in accuracy, performance, and complexity. Here’s a breakdown of the most common types:

## 1. Immediate Propagation (Direct Evaluation)
* How it works: Components are processed one at a time, updating outputs immediately before moving to the next component.
* Pros: Simple, fast, easy to implement.
* Cons: Order-dependent, may not accurately reflect real hardware behavior (glitches, race conditions).
* Use Cases: Basic logic circuit simulators, educational tools.

## 2. Synchronous (Tick-Based) Simulation
* How it works:
   - The circuit is evaluated in discrete time steps (ticks).
   - All components compute their new state before applying any updates.
   - At the end of the tick, all updates are applied simultaneously.
* Pros:
   - Matches clocked hardware behavior.
   - No order-dependent issues.
   - Works well for synchronous circuits like FPGAs.
* Cons:
   - Less accurate for purely combinational logic.
   - May require extra logic to handle asynchronous elements.
* Use Cases:
   - Synchronous digital circuits (e.g., CPU simulation, FPGA logic).

## 3. Event-Driven Simulation
* How it works:
   - Instead of iterating through all elements, only components that receive a change are updated.
   - Changes are scheduled in a queue with timestamps.
   - Each component processes its event, potentially generating new events for later times.
* Pros:
   - Efficient—only updates elements that need to change.
   - Accurately handles propagation delays.
* Cons:
   - More complex to implement.
   - Requires a priority queue for event scheduling.
* Use Cases:
   - High-performance logic simulators (e.g., Verilog, VHDL simulators).
   - Large-scale circuit simulation (e.g., microprocessor simulations).

## 4. Levelized (Topological Order) Simulation
* How it works:
   - The circuit is analyzed first to determine the order in which elements should be evaluated.
   - Components are processed in a fixed order that guarantees correct propagation.
* Pros:
   - More accurate than immediate propagation.
   - No order-dependent issues.
* Cons:
   - Requires preprocessing to determine levels.
   - Not suitable for circuits with feedback loops (must use iteration).
* Use Cases:
   - Logic synthesis tools.
   - Gate-level simulators with strict ordering requirements.

## 5. Cycle-Based Simulation
* How it works:
   - Similar to tick-based simulation but optimized for clocked circuits.
   - Assumes all signals stabilize within a clock cycle.
* Pros:
   - Very fast for synchronous designs.
   - Simplifies logic evaluation by skipping unnecessary computations.
* Cons:
   - Does not model combinational delays accurately.
* Use Cases:
   - CPU/GPU simulation.
   - RTL (Register Transfer Level) simulation for FPGAs.

## 6. Analog/Mixed-Signal (AMS) Simulation
* How it works:
   - Models digital circuits alongside continuous analog signals.
   - Uses numerical integration to simulate real-world electrical behavior.
* Pros:
   - Can simulate real voltage levels, capacitance, and physical effects.
* Cons:
   - Computationally expensive.
   - Not needed for purely digital logic.
* Use Cases:
   - Power electronics, mixed-signal circuits (ADC/DAC).
   - SPICE-based simulators (e.g., LTSpice, Cadence Spectre).

## Which Model Should You Use?
* Basic Logic Simulator (like yours now) → Immediate Propagation
* More Realistic Digital Logic → Tick-Based or Levelized Simulation
* High-Performance Hardware Simulation → Event-Driven
* CPU/GPU/Clocked Systems → Cycle-Based Simulation
* Analog + Digital Circuits → AMS Simulation


***

# Indeterminate State
It's **highly recommended** to include an **indeterminate (X or Z) state** in your simulator for correctness and debugging. While not strictly necessary for simple circuits, it becomes crucial when handling:

## Why Include an Indeterminate State?
1. **Uninitialized State**
   - In real circuits, registers, flip-flops, and latches power on with unknown values (not always 0 or 1).
   - If you don't model this, circuits might behave too predictably, hiding potential design flaws.

2. **Propagation Bugs Detection**
   - If a gate receives undefined inputs, its output should also be undefined (X).
   - Helps detect issues where signals are used before being computed.

3. **Tri-State and Open Circuits (Z State)**
   - If your simulator supports buses or tri-state logic, Z (high impedance) is required.
   - Example: A bus with multiple drivers—only one can output 0 or 1, the rest should be Z.

4. **Error Detection for Invalid Combinations**
   - Some circuits enter invalid states (e.g., SR latch with S=1, R=1).
   - Using X instead of forcing a 0 or 1 makes debugging much easier.

## How to Implement It?
   - Use a third state (X) for uninitialized/unknown values.
   - Optionally, use a fourth state (Z) for high-impedance (tri-state buffers).
   - When a gate receives an X, propagate X instead of 0 or 1.
   - Add error messages when an X is used where it shouldn't be.

## Example Scenarios

## Uninitialized Register (X State)
`D-FlipFlop:`  
`Q starts as X`  
`D = 1, CLK rises → Q becomes 1`  
Without X, Q might incorrectly default to 0 instead of showing that it's undefined.

## Glitch Detection
`A = X, B = 1`  
`A AND B = X (not 0 or 1, because A is unknown)`  
Instead of blindly assigning 0 or 1, propagating X ensures correctness.

If your simulator is purely combinational, you might get away with only 0/1, but if you're handling state, feedback, or complex circuits, an indeterminate state is a must!

***

# Common Issues in Memory Simulation

1. Tick Ordering Issue (Propagation Delay)
   - If memory updates in the same tick instead of waiting for the next tick, it may behave incorrectly.
   - Test: Write a value and read it back one tick later.
   - Fix: Ensure that memory reads use the previous tick’s stored value, not the just-updated one.

2. Clock Edge Misinterpretation
   - Flip-flops should only update on a rising (or falling) edge, but if your simulator treats any clock change as an update, memory will behave unpredictably.
   - Test: Write data when the clock is 0, then again when it's 1, and check if updates happen only on the correct edge.
   - Fix: Store the previous clock state and detect rising/falling edges explicitly.

3. Uninitialized Memory (X State Missing)
   - If memory cells don’t start in an undefined (X) state, they might incorrectly default to 0 or 1.
   - Test: Read a fresh memory cell before writing—if it’s not X, there’s a problem.
   - Fix: Initialize memory as X and only change it when written.

4. Feedback Loop Timing Issues
   - If your simulator updates all components in one tick, a feedback loop (e.g., latch) can break because it reads and writes at the same time.
   - Test: Implement an SR latch and check if its state holds correctly over multiple ticks.
   - Fix: Ensure that values update in the next tick, not instantly.

5. Write-Enable or Addressing Errors
   - If write-enable (WE) or addresses aren’t handled correctly, memory may:
      - Overwrite unintended locations.
      - Ignore valid writes.
   - Test: Write to different addresses, then read back to verify only the correct locations changed.
   - Fix: Ensure WE and addresses are latched properly before writing.

## Test Cases

✅ Test 1: Basic Write & Read Delay  
`WRITE 0x01 → MEM[0]  (Tick 1)`  
`READ  → MEM[0] (Tick 2) → Expect: 0x01`  
Fails? → Your simulator updates memory too soon.

✅ Test 2: Flip-Flop Edge Behavior  
`D = 1, CLK = 0 → Q should remain unchanged`  
`CLK ↑ (rising edge) → Q should now be 1`  
Fails? → You’re not detecting clock edges correctly.  

✅ Test 3: Feedback Loop (SR Latch Hold)  
`SET = 1, RESET = 0 → Q should be 1`  
`SET = 0, RESET = 0 → Q should remain 1 (hold state)`  
Fails? → Your simulator updates latches instantly instead of across ticks.  

***

# Tick-Based Simulation: Glitch & Bug Detection Test Cases

## 1. Race Conditions

### **1.1 Asynchronous Signal Change**
**Setup:**  
- Input changes mid-tick (after some gates have processed, but others haven't)  
- Circuit: A → NOT → B, A → AND → B  
- Expected Output: B should not get inconsistent values  

### **1.2 Parallel Update Conflicts**
**Setup:**  
- Two logic gates modifying the same output simultaneously  
- Expected Output: Simulator should resolve conflicts deterministically  

## 2. Propagation Delays & Glitches

### **2.1 Spurious Output Glitch**
**Setup:**  
- Circuit: XOR(A, B) → LED  
- Apply: A=0, B=0 → A=1, B=0 in the same tick  
- Expected Output: Output should change **only once**  

### **2.2 Hazard Condition in Combinational Logic**
**Setup:**  
- Circuit: (A AND B) OR (A AND C)  
- Change C from 0 to 1 while A=1, B=0  
- Expected Output: Output should remain stable (avoid intermediate glitches)  

### **2.3 Clock Skew Effect**
**Setup:**  
- D Flip-Flop with multiple clock sources  
- Expected Output: No unexpected toggling when two clock edges are close  

## 3. Memory & Feedback Issues

### **3.1 Infinite Feedback Loop**
**Setup:**  
- Circuit: NOT → Input of another NOT → Back to first NOT  
- Expected Output: Simulator should detect infinite oscillation and prevent infinite loops  

### **3.2 Incorrect Latch Behavior**
**Setup:**  
- SR Latch with S=1, R=0 → Set state  
- S=0, R=1 → Reset state  
- S=0, R=0 → Should hold the last state  
- Expected Output: No random state changes  

## 4. Edge Cases & Unexpected Behavior

### **4.1 Floating Inputs Handling**
**Setup:**  
- Circuit with an AND gate, one input disconnected  
- Expected Output: Should resolve to a defined behavior (0, 1, or indeterminate)  

### **4.2 Handling of Undefined/Indeterminate States**
**Setup:**  
- Circuit receives an invalid state (e.g., both 1 and 0 at the same time)  
- Expected Output: Error handling should prevent unintended behavior  

### **4.3 Extremely Large Circuit Stress Test**
**Setup:**  
- 1000+ logic gates connected randomly  
- Expected Output: Simulation completes without excessive delay or crashes  

### **4.4 Simulation Order Dependency**
**Setup:**  
- Circuit with multiple interconnected elements  
- Simulate in different processing orders  
- Expected Output: Same final result regardless of order  