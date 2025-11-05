# EEL6437 Project Guide

## Resources Needed

### Hardware*
* Rogers Laminates
* LPKF Fabrication Machinery
* PA or LNA
* PNA/Spectrum Analyzer/DC Power Source for experimental validation
* SMA Connectors
* Soldering Station

### Software
* 2D circuit level CAD Tool: ADS/AWR
* 3D EM CAD Tool: ADS (EMCosim/RFPro)/HFSS/FEKO/CST/ etc.

*Will be provided by faculty
## Build Your Amplifier

<img width="1864" height="441" alt="image" src="https://github.com/user-attachments/assets/db0a7650-866a-4efb-af8f-d797933b9400" />

## Design Procedure
### Step-1a: Schematic Design
* To start your design, you need realistic S-parameters of your transistor. Use the s2p provided for your design.
* Using Rogers laminates’ electrical properties, and employing linecalc, identify IMN/OMN trace widths and lengths. Use
proper tapered lines to connect the MN with the pads of transistor (can be obtained from data sheet).
* Do a first cut design using ideal TL.
* Optimize this design using ADS/AWR employing realistic values. Use cross, tees, tapers, etc to bridge any discontinuities.
* Design DC biasing points based on the goal, and required RF-bias Tee networks to decouple RF and DC

### Step-1b: Performance Evaluation
* Using your optimized schematic, generate the stability circles (to verify whether or not the amplifier is stable for the 50 Ω load/source). Note: Avoid using resistive loading as it reduces the gain.
* Identify the most optimized gain circles and plot them using CAD tool.
* Choose your ΓS and ΓL accordingly.
* Plot VSWR circles based on these ΓS and ΓL, and make sure it lies within acceptable limits.
* Plot necessary performance as stated in your problem statement (Gain, P1dB, NF or BW)

*Note: Avoid design rules that complicates fabrication process. For ex, using short stubs, vias, lumped components, etc.

### Step-2: Layout Design
* Export the schematic to layout. Manually include additional traces if needed (for ex, pads).
* Verify that the layout is acceptable (not too long) and that all discontinuities are properly modeled. (bend your traces to shorten it, if needed).
* Make sure to include bias lines/pads in your layout before subjecting them to EM simulation.
* SMA footprint will be provided by the instructor*
* Note: Provide additional ¼” TL at the input and output of the amplifier to permit installation of the SMA connectors without interfering with your circuit. The connector footprint should not affect your amplifier design.

### Step-3: EM Modeling
* Subject your layout to EM simulation using any EM tool of your choice. Remember to specify the tool used.
* Import the simulated EM data/model back to your schematic to analyze the performance of the circuit.
* Redo step-1b with the inclusion of EM model in your schematic (ADS tutorial-2).
* Adjust your circuit for any variations observed due to EM effects.

## Deliverables

### Deliverables: (Report and Presentation)
1. Smith chart design
2. Amplifier circuit layout including all dimensions
3. ADS/AWR circuit file and plots of S11, S22 and S21 (dB)*
4. Plots of measured S11, S22, S21, S12 (dB)* versus freq
5. Additional plots (P1dB, NF or BW)
6. Compare measured and simulated data
7. Compare your achieved gain vs MAG. Is it within acceptable limits?
8. Discuss the design and fabrication problems encountered
9. Fabricated prototype

### Report
* Due on 12/06/2025

### Presentation
* Each team will present for 15 min followed by 5 min Q&A
* Presentation dates: 12/01/2025 & 12/03/2025

## Project Selection
CGH40035F, 2.5 - 3.0 GHz, Max BW