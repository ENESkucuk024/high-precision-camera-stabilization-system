# High-Precision Camera Stabilization System (PID vs. LQR Simulation)

This repository contains a MATLAB simulation and control analysis tool designed to evaluate and compare classical **PID** and modern **LQR (Linear Quadratic Regulator)** controllers for a two-axis (Pan-Tilt) camera gimbal stabilization mechanism.

## Overview & Methodology

1. **System Modeling:** Converts the mathematical transfer functions of the Pan and Tilt axis motors into state-space representations.
2. **Controller Design:**
   - **PID Controller:** Classical closed-loop feedback control tuned for axis positioning and disturbance rejection.
   - **LQR Controller:** Computes the optimal state-feedback gain matrix ($K$) based on the state-space model to achieve balanced transient response and control effort.
3. **Step Response Simulation:** Evaluates closed-loop time responses under step reference inputs of **15° on the Pan axis** and **30° on the Tilt axis**.
4. **Automated Performance Metrics:** Extracts key dynamic response criteria—including **maximum overshoot (%)** and **settling time**—and generates annotated comparative plots suitable for technical and academic evaluation.


## Repository Contents
- `main.m` : Motor mathematical models, state-space conversion, PID & LQR controller design, step response simulation, metric extraction, and comparative plotting script.

## Requirements & How to Run
- **Software:** MATLAB (with *Control System Toolbox*)
- **Execution:**
  1. Clone or download this repository.
  2. Open the `.m` script in MATLAB.
  3. Run the script to compute controller gains, display transient performance metrics in the Command Window, and generate the comparative Pan/Tilt step response figures.
