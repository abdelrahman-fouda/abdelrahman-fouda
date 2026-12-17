# Abdelrahman Fouda

**M.Sc. Electronic Engineering candidate at the University of Bologna** working across neuromorphic AI, robotics, embedded systems, and digital hardware.

I enjoy turning research ideas into measurable engineering systems: spiking neural-network controllers in GPU-parallel simulation, TinyML models on microcontrollers, RISC-V accelerators, and transistor-level CMOS designs.

## Selected work

### [Spiking Neural Networks for Reinforcement Learning in Isaac Lab](https://github.com/abdelrahman-fouda/SNN-RL-IsaacLab)

Three-person course project training spiking policies (snnTorch) with SKRL PPO to fly a quadcopter in NVIDIA Isaac Lab.

- **My part:** reward design for smooth flight, training sweeps, and results analysis. Reward shaping cut control jerk by **70%** and orbiting around the target by **60%**, measured on the conventional (MLP) policy.
- **Team results:** the spiking policy came within **2.3%** of the MLP in the like-for-like comparison. After a 56-configuration search, the best one reached **14% higher** peak reward than the MLP baseline. A sparsity penalty used **about 88% fewer spikes** for about 1% less reward.

`Python` · `PyTorch` · `snnTorch` · `SKRL` · `Isaac Lab` · `Reinforcement Learning`

### [TinyML Obstacle-Avoidance Robot](https://github.com/abdelrahman-fouda/TinyMLObstacleAvoidanceWheeledRobot)

Built an obstacle-avoidance workflow around a Raspberry Pi Pico, range sensing, Q-learning-assisted data collection, and quantized TensorFlow Lite inference. The deployed model achieved **83.9% on-device accuracy**.

`Python` · `TensorFlow Lite` · `TinyML` · `Raspberry Pi Pico` · `Embedded AI`

### [32 × 12-bit 6T SRAM in 65 nm CMOS](https://github.com/abdelrahman-fouda/32x12-bit-6T-SRAM-65nm)

Designed a 384-cell SRAM macro in Cadence Virtuoso, including the bit cell, row/column decoders, write driver, and latch-type sense amplifier. Verified read/write behavior, static noise margin, delay, power, and physical layout.

`Cadence Virtuoso` · `CMOS` · `Memory Design` · `Circuit Simulation` · `Layout`

### [Two-Stage CMOS Operational Amplifier](https://github.com/abdelrahman-fouda/Two-Stage-CMOS-operational-amplifier)

Designed and simulated a two-stage operational amplifier in 65 nm CMOS using the gm/Id methodology, transistor-level biasing, and compensation. Pre-layout simulation showed about **60 dB gain**.

`Analog IC Design` · `Cadence Virtuoso` · `gm/Id` · `65 nm CMOS`

## Current focus

- Neuromorphic computing and energy-efficient AI
- Reinforcement learning for cyber-physical systems
- Embedded ML and edge deployment
- RISC-V microarchitecture and hardware acceleration
- Digital/analog IC design and verification

## Education

- **M.Sc. Electronic Engineering (LM-29)** — University of Bologna, 2025–present
- **B.Sc. Nanotechnology and Nanoelectronics Engineering, VLSI concentration** — Zewail City, 2020–2025

## Core tools

- **Programming:** Python, C, C++, MATLAB, Assembly
- **Hardware:** Verilog, SystemVerilog, RISC-V, FPGA/ASIC flows
- **AI/Robotics:** PyTorch, TensorFlow Lite, reinforcement learning, Isaac Lab
- **EDA & simulation:** Cadence Virtuoso, ModelSim, Silvaco TCAD, COMSOL, Lumerical, Ansys, Proteus

## Contact

- [LinkedIn](https://www.linkedin.com/in/abdelrahman-m-fouda)
- [Email](mailto:abdofouda9955@gmail.com)
