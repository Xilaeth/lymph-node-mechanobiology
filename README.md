# Agent-Based Mechanobiology of Human Lymph Node Actin Networks

A computational pipeline for reconstructing three-dimensional actin structures from confocal microscopy images, translating them into agent-based representations, and investigating their mechanical properties through GPU-accelerated simulations.

Developed as a BSc Physics thesis at Goethe University Frankfurt in collaboration with the Matthäus Group at the Frankfurt Institute for Advanced Studies (FIAS), using microscopy data from the Martin-Leo Hansmann group (University Hospital Frankfurt) and FIAS.

> **Project status:** Archived academic project, cleaned up for reference.

## Overview

The mechanical properties of biological tissues emerge from the organisation and interactions of their underlying structural components. This project investigates these properties in human lymph node tissue by combining experimental microscopy data with computational modelling.

Starting from three-dimensional confocal laser scanning microscopy images of actin networks, the pipeline reconstructs tissue structures as discrete agent-based systems. These representations are then used in GPU-accelerated mechanical simulations to investigate tissue deformation and elastic response.

The project brings together image processing, geometric reconstruction, agent-based modelling, stochastic dynamics and high-performance scientific computing.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="assets/preview-2.jpg"
           alt="Maximum-intensity projection of confocal microscopy stacks of human lymph node actin networks"
           width="90%" />
    </td>
    <td align="center" width="50%">
      <img src="assets/preview-1.png"
           alt="Cross-section of the agent-based simulation during mechanical probing"
           width="90%" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Confocal microscopy data of human lymph node actin structures</em>
    </td>
    <td align="center">
      <em>Discretised agent-based representation undergoing mechanical probing</em>
    </td>
  </tr>
</table>

## Computational Pipeline

The project consists of three main stages:

### 1. Image Processing and Agent Initialisation

Three-dimensional confocal microscopy data, provided as TIFF image stacks, are processed to reconstruct the underlying actin structures.

The resulting geometries are converted into VTK representations and used to initialise the agent-based model. This provides a bridge between experimentally observed tissue architecture and its computational representation.

### 2. GPU-Accelerated Mechanical Simulation

The reconstructed structures are represented as interacting agents and simulated using a CUDA/C++ framework.

The model incorporates stochastic overdamped Langevin dynamics to describe the evolution of the system under mechanical interactions. Graph-based neighbourhood algorithms are used to identify local interactions between agents.

Mechanical probing simulations are used to investigate how the reconstructed structures respond to deformation and to characterise their effective elastic properties.

The GPU implementation enables simulations involving large agent systems, with approximately \(10^4\)–\(10^5\) agents.

### 3. Statistical Analysis and Visualisation

Simulation outputs are processed and analysed using Python. The analysis includes the evaluation of mechanical responses and the visualisation of simulated structures and their evolution.

Three-dimensional visualisation and animation tools are used to inspect the reconstructed geometries and simulation results.

## Methods and Technologies

- **Mathematical modelling:** Agent-based modelling, stochastic dynamics, overdamped Langevin equations, mechanical response and elasticity.
- **Algorithms:** Graph-based neighbourhood construction and local interaction algorithms.
- **High-performance computing:** GPU-accelerated simulation using CUDA and C++.
- **Image processing:** Reconstruction and preprocessing of 3D confocal microscopy data.
- **Scientific visualisation:** VTK, Python and 3D rendering.

## Repository Structure

- `assets/` — Project figures and visual material.
- `code/` — Image-processing, simulation and analysis code.
- `slides.pdf` — Thesis presentation, including theoretical background, methodology and main results.
- `vtk.md` — Notes on VTK-related components.
- `yapa.md` — Additional project documentation.

## Requirements

- Python 3.8+
- Python packages: `numpy`, `matplotlib`, `vedo` and `tifffile`
- NVIDIA CUDA Toolkit (`nvcc`)
- CUDA-capable NVIDIA GPU
- FFmpeg (for rendering animations)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Xilaeth/lymph-node-mechanobiology.git
cd lymph-node-mechanobiology
```

The image-processing and analysis components require the Python dependencies listed above. The simulation modules require a compatible NVIDIA GPU and CUDA Toolkit.

For further details on the theoretical background, methodology and main results, see [`slides.pdf`](slides.pdf).
