# Using Decoherence Noise to Improve Quantum Transport

This repository contains a literature review exploring the counterintuitive role of noise in quantum systems, with a primary focus on Environment-Assisted Quantum Transport (ENAQT). While noise is traditionally viewed as detrimental to quantum information (causing decoherence and dissipation), this review highlights how controlled decoherence can actually be harnessed as a resource to enhance communication networks.

## Core Concepts

*   **Environment-Assisted Quantum Transport (ENAQT):** The core idea is inspired by the natural phenomenon of photosynthesis in plants, where energy (excitons) is transferred to reaction centers with exceptionally high efficiency.
*   **The Problem: Destructive Interference:** In an isolated, multi-nodal quantum network, a quantum state travels through multiple paths simultaneously. This superposition can lead to destructive interference, causing "Anderson Localization". When this happens, the information-carrying excitation becomes trapped in a portion of the network and fails to reach the receiver.
*   **The Solution: Dephasing Noise:** To combat this, a controlled amount of dephasing noise is introduced into the network. Dephasing noise is a pure decoherence noise that affects the relative phase between quantum states without causing energy loss. By offsetting these phases, the noise effectively breaks the destructive interference, allowing the quantum state to diffuse successfully across the network. 

## Key Findings

*   **Classical Capacity:** The introduction of dephasing noise significantly improves classical channel capacity because it breaks the Anderson Localization that would otherwise trap the signal.
*   **Quantum Capacity:** In the studied models, the quantum capacity is zero without dephasing noise. Adding a controlled amount of noise enables a positive quantum capacity, though too much noise will cause irreversible decoherence.
*   **Mathematical Modeling:** The review explores these transport dynamics using Hamiltonian operators to model the flow of the quantum state and Lindblad operators to account for the dephasing noise acting on the system.

## Ideal Models vs. Realistic Constraints
The review also examines the gap between theoretical models and physical reality:
*   **Pure vs. Mixed Noises:** While theoretical models often assume pure dephasing noise, real systems experience mixed noises (like amplitude damping and depolarizing noise) which can reduce actual capacity.
*   **Markovian vs. Non-Markovian Environments:** Ideal models assume a Markovian environment where lost energy is fully absorbed. In non-Markovian reality, energy can rebound and affect the system unpredictably.
*   **Independent vs. Correlated Noise:** ENAQT relies on noise acting independently at each node to offset phase differences. If the noise is correlated across the nodes, the phase difference is maintained, and the beneficial transport effects are lost.
