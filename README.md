All-Optical 2×1 Multiplexer using Photonic Crystal (PC) Structure

This project implements a compact all-optical 2×1 multiplexer using a 12×12 photonic crystal (PhC) lattice designed for operation at the telecom wavelength 1550 nm. Line and point defects are engineered to guide, confine, and switch light between two inputs based on a select/control signal. The device leverages photonic bandgap properties to achieve efficient optical routing without any electronic components.

🚀 Key Features

Photonic Crystal Design: Square lattice (12×12) with air-hole defects for controlled light flow.

Telecom Wavelength Operation: Optimized for λ = 1550 nm.

Bandgap Analysis: TM-mode bandgap identified in 1462–2514 nm range via Plane Wave Expansion (PWE).

All 8 Cases Validated: Simulated for all combinations of input + select-line logic.

Field Profile Verification: Electric-field snapshots confirm correct multiplexing behavior.

Performance Metrics:

Area: 47.88 µm²

Contrast Ratio: 4.83 dB

High confinement & low-loss transmission

🛠 Tools & Technologies

Lumerical FDTD Solutions – FDTD simulations, field profiles

Lumerical MODE / BandSOLVE – Bandgap analysis (PWE method)

MATLAB – Data extraction and plotting

Photonic Crystal fundamentals – Defect engineering & waveguide formation

📁 Repository Structure
├── EC400_Report_Himani.pdf      # Full project report
├── Presentation_endsem_Himani.pptx
├── details.txt                  # Project summary / meta info
├── Images/                      # Structure diagrams, field profiles, etc.
├── README.md


(If you want, I can help you reorganize this into a more professional structure.)

📡 Working Principle

The multiplexer operates by manipulating the photonic bandgap of the crystal.

Introducing line defects creates waveguides for light propagation.

Select-line defect geometry allows switching between input waveguides.

Only one path meets constructive conditions for output → creating 2×1 MUX behavior.

📊 Simulation Outputs

Bandgap diagram (TM polarization)

Optical field profiles for each input–select combination

Transmission/intensity plots at the output port

Comparison of expected vs. simulated truth table behavior

📌 Applications

All-optical signal processing

Optical communication circuits

PICs (Photonic Integrated Circuits)

Photonic accelerators / future optical computing elements

🧩 Future Enhancements

Add Y-branch coupler for 4×1 multiplexer design

Improve contrast ratio using modified defect design

Integrate with SOI-based PIC platforms

Optimize for wavelength-division multiplexing (WDM)
