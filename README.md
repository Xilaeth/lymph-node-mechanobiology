# Agent-Based Mechanobiology of Human Lymph Node Actin Networks

A computational pipeline for reconstructing three-dimensional actin structures from confocal microscopy images, translating them into agent-based representations, and investigating their mechanical properties through GPU-accelerated simulations.

Developed as a BSc Physics thesis at Goethe University Frankfurt in collaboration with the Matthäus Group at the Frankfurt Institute for Advanced Studies (FIAS), using microscopy data from the Martin-Leo Hansmann group (University Hospital Frankfurt and FIAS).

> **Project status:** Completed academic research project. The repository is maintained as a reference to the modelling framework and computational methods developed during the thesis.

## Overview

The mechanical properties of biological tissues emerge from the organisation and interactions of their underlying structural components. This project investigates these properties in human lymph node tissue by combining experimental microscopy data with computational modelling.

Starting from three-dimensional confocal laser scanning microscopy images of actin networks, the pipeline reconstructs tissue structures as discrete agent-based systems. These representations are then used in GPU-accelerated mechanical simulations to investigate tissue deformation and mechanical response.

The project combines image processing, geometric reconstruction, agent-based modelling, stochastic dynamics and high-performance scientific computing.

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

## Repository Structure

The repository is organised into three main components:

- **`src/`** — the compact pipeline containing the main stages of the project.
- **`yalla/`** — the ya||a simulation framework, including project-specific modifications.
- **`archive/`** — earlier, experimental or superseded implementations retained for reference.

The source pipeline is divided into five stages, following the progression from initial model development to simulations based on three-dimensional experimental data.

| Stage | Directory                | Description                                                                                          |
| ----- | ------------------------ | ---------------------------------------------------------------------------------------------------- |
| 1     | `first_tissue/`          | Initial model development and stability testing using a two-dimensional hexagonal lattice of agents. |
| 2     | `masking-stability/`     | Investigation of masking procedures and their influence on simulation stability.                     |
| 3     | `forces-mechanics-test/` | Testing of mechanical interactions and force calculations.                                           |
| 4     | `real-data/`             | Application of the modelling framework to experimentally derived tissue structures.                  |
| 5     | `3d-data/`               | Extension of the computational workflow to three-dimensional tissue representations.                 |

The initial two-dimensional model provides a controlled setting for investigating parameter dependence and numerical stability before applying the framework to more complex geometries and experimental data.

## Computational Methods

### Image Processing and Agent Initialisation

Three-dimensional confocal microscopy data, provided as TIFF image stacks, are processed to reconstruct the underlying actin structures.

Image preprocessing involves Python scripts and Fiji/ImageJ macros. The resulting geometries are converted into representations suitable for agent initialisation and subsequent simulation.

### GPU-Accelerated Agent-Based Simulation

The reconstructed structures are represented as interacting agents and simulated using a CUDA/C++ framework based on **ya||a**.

The original framework was adapted and extended for the requirements of this project. In particular, project-specific modifications include:

- `solvers-modified.cuh` — modifications to the graph-based neighbourhood updating procedure.
- `solvers-no-update.cuh` — an alternative solver implementation that advances the dynamics without performing the usual neighbourhood update.

These modifications support the simulation of larger agent-based systems and the investigation of their mechanical behaviour.

The simulations employ stochastic overdamped Langevin dynamics and graph-based neighbourhood algorithms to describe local interactions between agents.

### Analysis and Visualisation

Simulation outputs are processed and analysed using Python. The analysis includes the visualisation of agent configurations, simulation evolution and mechanical responses, with three-dimensional representations used to inspect the reconstructed structures and simulation results.

## Getting Started

The following example reproduces the initial two-dimensional hexagonal lattice simulation. It is the recommended starting point for exploring the code before moving on to the more involved microscopy-based workflows.

### Requirements

**Python environment**

- Python 3.8 or newer
- Packages listed in `requirements.txt`

**CUDA/C++**

- NVIDIA GPU with CUDA support
- NVIDIA CUDA Toolkit, including `nvcc`
- A compatible C++ compiler

**Image processing**

- [Fiji (ImageJ)](https://fiji.sc/) — required for the image-processing workflows that use ImageJ macro files (`.ijm`).

Fiji is not required for the initial two-dimensional simulation example.

### 1. Set Up the Python Environment

Clone the repository and navigate into its directory:

```bash
git clone https://github.com/Xilaeth/lymph-node-mechanobiology.git
cd lymph-node-mechanobiology
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

### 2. Generate the Initial Hexagonal Lattice

Run the initialisation script:

```bash
python src/first_tissue/2d_hex.py
```

This creates a simple two-dimensional hexagonal lattice of agents, which serves as the initial configuration for the stability tests.

### 3. Compile the CUDA Simulation

Navigate to the simulation directory:

```bash
cd src/first_tissue/sim
```

Compile the CUDA source file using `nvcc`:

```bash
nvcc -O3 track.cu -o track
```

Depending on the local CUDA configuration and the source dependencies, additional compiler flags or include paths may be required.

### 4. Run the Parameter Simulations

From the same simulation directory, execute:

```bash
python run-param-track.py
```

This runs simulations for different parameter configurations using the initial hexagonal lattice. The resulting trajectories can be used to investigate the stability and parameter dependence of the agent-based dynamics.

## Third-Party Software and Acknowledgements

### ya||a

The GPU-accelerated simulation framework is based on [ya||a](https://github.com/germannp/yalla), developed by Philipp Germann, Miquel Marin-Riera and James Sharpe.

For the original framework and its scientific background, see:

Germann, P., Marin-Riera, M. and Sharpe, J. (2019). *ya||a: GPU-Powered Spheroid Models for Mesenchyme and Epithelium*. Cell Systems, 8(3), 261–266.e3.

[https://doi.org/10.1016/j.cels.2019.02.007](https://doi.org/10.1016/j.cels.2019.02.007)

The version included in this repository contains project-specific modifications and extensions. The original framework and its authors are credited for the underlying implementation; the modifications were developed as part of this thesis.

Please refer to the upstream repository for its original licence and copyright notices.

### Research Collaboration

I gratefully acknowledge the Matthäus Group at the Frankfurt Institute for Advanced Studies for scientific supervision and support, and the Martin-Leo Hansmann group at University Hospital Frankfurt and FIAS for providing the confocal microscopy data used in this project.
