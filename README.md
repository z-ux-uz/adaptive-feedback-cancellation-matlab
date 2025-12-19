# Adaptive Feedback Cancellation (MATLAB)

This project implements an adaptive audio feedback cancellation system using
an LMS-based filter in MATLAB. It reduces microphone-loudspeaker feedback in
simulated sound reinforcement systems.

Acoustic feedback is a common issue in live audio systems where microphones
and speakers operate in close proximity. Adaptive filtering can suppress
feedback dynamically without degrading the desired signal.

My Approach:
- Model the feedback path as an unknown FIR system.
- Implement an LMS adaptive filter to estimate the feedback path.
- Subtract the estimated feedback from the microphone input.
- Analyze filter convergence and stability.

My Toolbox: 
- MATLAB
- Signal Processing Toolbox
- Audio sample data for simulation

Results: 
The adaptive filter successfully converges to the feedback path, reducing
feedback energy and stabilizing the output.

What I learned: 
- Tradeoffs between LMS step size and convergence speed.
- Stability considerations in adaptive feedback systems.
- Practical challenges of modeling acoustic feedback paths.
- How to structure MATLAB code for reusable DSP modules.

