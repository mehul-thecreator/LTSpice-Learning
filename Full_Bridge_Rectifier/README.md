# Full Bridge Rectifier Simulation using LTspice

## Overview
This project demonstrates the simulation of a Full Bridge Rectifier using LTspice. Two circuits are simulated to observe the output with and without a capacitor filter.

## Components Used
- AC Voltage Source (10V, 50Hz)
- Transformer (coupled inductors)
- 4 × 1N4148 Diodes
- 5 kΩ Resistor
- 5 µF Capacitor (for filtered circuit)

## 1. Full Bridge Rectifier with Resistive Load

![Resistive Load Simulation](images/Resistive_Load.png)

The first circuit uses four diodes connected in a bridge configuration with a 5 kΩ resistive load.

The simulation shows the input AC waveform and the rectified output waveforms. The diodes conduct in alternate pairs during positive and negative half-cycles, allowing full-wave rectification.

## 2. Full Bridge Rectifier with Capacitor Filter

![Rectifier with Capacitor](images/Rectifier_with_capacitor.png)

In the second circuit, a 5 µF capacitor is connected in parallel with the resistive load.

The capacitor charges near the peaks of the rectified waveform and discharges through the load between peaks. This reduces output voltage fluctuations (ripple) and produces a smoother DC output.

