# Memristor-Based LIF Neuron Model

A synthesizable Verilog implementation of a Leaky Integrate-and-Fire (LIF) neuron enhanced with a memristor-based synapse model. The design captures spike-based neural dynamics by integrating input current, applying leakage, and generating output spikes when a programmable threshold is reached. Memristors are used to represent non-volatile synaptic weights, enabling compact and energy-efficient neuromorphic computation.

The architecture is modular and parameterized, allowing configuration of threshold voltage, leakage factor, and synaptic resistance. This project is intended for neuromorphic hardware research, spiking neural network (SNN) acceleration, and integration with processor-based systems such as RISC-V for brain-inspired computing applications.

The design includes a dedicated memristor model to emulate resistance variation and its impact on synaptic behavior, along with an integrator, comparator, and reset logic forming the core neuron pipeline. A SystemVerilog testbench is provided to validate spike generation, membrane potential evolution, and parameter sensitivity under different input stimulus conditions.

The implementation is suitable for FPGA prototyping and ASIC-oriented flows, with a focus on low-power and scalable architectures. Its modular structure enables extension to multi-neuron networks and supports future enhancements such as Spike-Timing Dependent Plasticity (STDP), on-chip learning mechanisms, and memory-mapped accelerator integration.

This project serves as a foundational block for building larger neuromorphic systems and exploring hardware-efficient approaches to spiking neural networks.

Mathematical Model

The neuron dynamics are governed by:
tau * dV(t)/dt = -V(t) + R * I(t)

Discrete-Time Approximation:
V[n+1] = V[n] + (dt/tau) * ( -V[n] + R * I[n] )

Spike Condition:
if V[n] >= V_th:
    spike = 1
    V[n] = V_reset

Memristor Model:
R = R_on * w + R_off * (1 - w)

w[n+1] = w[n] + eta * I[n]

