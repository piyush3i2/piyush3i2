<img src="assets/header.svg" alt="Piyush Singh - Analog/Mixed-Signal IC Design, RTL Hardware, Embedded Systems" width="100%"/>

I design and characterize analog building blocks at transistor level, and I am building an FPGA hardware accelerator in SystemVerilog. Every project is written up with full methodology: what was measured, how, and why the numbers look the way they do.

**Electronics and Communication Engineering, IIT (ISM) Dhanbad** · CGPA 8.97 / 10 · Expected 2028

[Portfolio](https://piyush3i2.github.io) · [LinkedIn](https://www.linkedin.com/in/piyush-singh-95bba1321) · [Email](mailto:singhpiyush875685@gmail.com)

---

## Analog IC design

### [Two-stage CMOS op-amp, GPDK180](https://github.com/piyush3i2/opamp-two-stage-gpdk180)

Folded-cascode input stage, push-pull output, Miller compensation, 1.8 V supply. Designed in Cadence Virtuoso and characterized in Spectre.

<img src="assets/opamp-specs.svg" alt="Op-amp measured specifications" width="100%"/>

<img src="assets/opamp-bode.svg" alt="Op-amp open-loop Bode plot model" width="100%"/>

The phase margin came out low (about 27 degrees). Ringing in the transient step response and peaking in the closed-loop AC response pointed to the same cause: the compensation capacitor had no series nulling resistor, so the right-half-plane zero was left uncancelled. Adding that resistor trades a little GBW for a phase margin near 60 degrees.

### [Bandgap voltage reference, GPDK090](https://github.com/piyush3i2/bandgap-reference-gpdk090)

BJT based PTAT plus CTAT core with self-biased current mirrors. Characterized from -50 °C to 150 °C, across supply variation, and through startup.

<img src="assets/bandgap-tc.svg" alt="Bandgap reference voltage versus temperature" width="100%"/>

---

## Digital hardware

### [FPGA CNN accelerator](https://github.com/piyush3i2/CNN-Accelerator) (in progress)

A custom RTL accelerator for a simplified LeNet model: 8 x 8 inputs, 3 x 3 convolution kernels, parallel MAC datapath, targeting 600 clock cycles per inference. A Python reference model generates the expected outputs that the SystemVerilog testbench checks against.

```mermaid
flowchart LR
    subgraph SW["Python reference model"]
        A["Quantized weights<br/>and test images"] --> B["Golden outputs"]
    end
    subgraph HW["SystemVerilog RTL"]
        C["Input / weight RAM<br/>ram_1r1w, ram_dc_1r1w"] --> D["Parallel MAC array<br/>mac_unit"]
        D --> E["Requantize<br/>requantize"]
        E --> F["Feature map RAM"]
        F -->|next layer| D
        G["Control FSM<br/>cnn_accel_core"] -.-> C
        G -.-> D
        G -.-> E
    end
    A --> C
    F --> H{"Testbench<br/>compare"}
    B --> H
```

---

## Embedded and PCB

| Project | What it is |
|---|---|
| [Custom dev board](https://github.com/piyush3i2/Custom-Dev-Board) | RP2040 and ESP32 on one PCB for IoT and embedded work |
| [microPad](https://github.com/piyush3i2/microPad) | RP2040 6-key macro pad with RGB LEDs and an OLED, KMK firmware |
| [Optical SpO2 and heart-rate sensor](https://github.com/piyush3i2/DIY-Optical-SpO-Heart-Rate-Sensor) | Red / IR PPG front end with analog conditioning and AC/DC ratio SpO2 estimation |
| Closed-loop DC motor controller | Analog PWM controller with op-amps, active filters and MOSFET drivers |

---

## Experience

<img src="assets/timeline.svg" alt="Education and experience timeline" width="100%"/>

- **Hardware Engineering Intern, Wadhwani Innovation Network CoE** (Feb to Jul 2026). C/C++ firmware for STM32 to read industrial sensors for a mining dump truck digital twin. Bench debugging of I2C, SPI and UART with an oscilloscope.
- **Research Intern, DRDO Scientific Analysis Group** (May to Jul 2026). Photonic integrated circuits for optical communication, and quantum key distribution protocols.

---

## Tools

| Area | Tools |
|---|---|
| Analog IC | Cadence Virtuoso, Spectre, SPICE, GPDK180, GPDK090 |
| Digital | SystemVerilog, Xilinx Vivado, FPGA prototyping |
| Embedded and PCB | STM32, RP2040, ESP32, Arduino, KiCad |
| Programming | C, C++, Python, MATLAB |
| Lab | Oscilloscope, function generator, DAQ, multimeter |

---

## Recognition

- Top 10 of 1,500 teams, Caterpillar Tech Challenge
- Top 1 percent, JEE
