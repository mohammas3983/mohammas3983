<div align="center">
  <img src="assets/hero-banner.svg" alt="MohammadSadegh Ghasemi — Full-Stack, FPGA, Embedded &amp; DSP Engineer" width="100%" />
  <br/><br/>
  <a href="https://www.linkedin.com/in/mohammadsadegh-ghasemi-ab442a346/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0369a1?style=flat-square&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="https://github.com/mohammas3983?tab=repositories"><img alt="All Repositories" src="https://img.shields.io/badge/21%20Curated%20Repos-047857?style=flat-square&amp;logo=github&amp;logoColor=white" /></a>
  <img alt="University" src="https://img.shields.io/badge/IUT-Electrical%20%26%20Systems%20Engineering-0e7490?style=flat-square" />
  <img alt="Location" src="https://img.shields.io/badge/Isfahan,%20Iran-243044?style=flat-square" />
</div>

---

### About Me

I am **MohammadSadegh Ghasemi**, a **Full-Stack Software Engineer, Backend Developer, and FPGA / Embedded Hardware Engineer** at **Isfahan University of Technology (IUT)**.

I build complete, verified systems from **production web &amp; mobile platforms** down to **Zynq-7020 RTL pipelines, STM32 firmware, power/motor-driver PCBs, C++17 computer vision inference, and real-time RTL-SDR signal processing**.

- **Web &amp; Backend:** Next.js 16, React 19, TypeScript, Django 5.2 LTS / DRF, Node.js 22 / Express, PostgreSQL, Docker, Nginx
- **Hardware &amp; FPGA:** Xilinx Vivado, Zynq-7020, Verilog / SystemVerilog / VHDL, STM32 (CubeMX / HAL), Altium Designer PCB
- **Vision, DSP &amp; Desktop:** C++17, Qt 6, OpenCV, ONNX Runtime (YOLOv8n-seg, Depth Anything V2), MATLAB App Designer, RTL-SDR
- **How I Ship:** Evidence-first engineering — real tests, static timing closure, DRC checks, security hardening, and clean bilingual documentation

---

<div align="center">
  <img src="assets/metrics-strip.svg" alt="Verified Engineering Metrics" width="100%" />
</div>

---

## Featured Flagship Showcases

<div align="center">
  <a href="https://github.com/mohammas3983/DELIVA-Showcase"><img src="assets/featured-deliva.svg" alt="DELIVA Showcase" width="49%" /></a>
  <a href="https://github.com/mohammas3983/Checkno-Showcase"><img src="assets/featured-checkno.svg" alt="Checkno Showcase" width="49%" /></a>
  <br/>
  <a href="https://github.com/mohammas3983/RF-Spectrum-Studio-Showcase"><img src="assets/featured-rf.svg" alt="RF Spectrum Studio Showcase" width="49%" /></a>
  <a href="https://github.com/mohammas3983/Project-C-Depth-Detection-Showcase"><img src="assets/featured-project-c.svg" alt="Project C Showcase" width="49%" /></a>
</div>

---

## Complete Curated Engineering Portfolio (21 Repositories)

### 1. Full-Stack Platforms &amp; Infrastructure *(Public Visual Showcases — Private Source)*

| Project | Summary | Core Stack | Link |
| --- | --- | --- | :---: |
| **DELIVA** | Multi-role university meal pickup, dispatch &amp; add-on delivery platform | Next.js 16, React 19, Django 5.2, PostgreSQL, Expo, Stalwart Mail | [Showcase](https://github.com/mohammas3983/DELIVA-Showcase) |
| **Checkno (`CheckSayadi`)** | Iranian Sayadi cheque inquiry, batch Excel/PDF, QR/OCR &amp; mobile ops | Node.js 22, Express 4.22, Expo (`v1.4.4`), ExcelJS, Sharp, Docker | [Showcase](https://github.com/mohammas3983/Checkno-Showcase) |
| **MyCloud** | Self-hosted LMS &amp; educational media platform (6 Docker services) | Django, React/TS, PostgreSQL 16, Nginx, Docker Compose | [Showcase](https://github.com/mohammas3983/MyCloud-Showcase) |
| **Obsidian Panel &amp; Deployer** | Web deployment dashboard with Gemini GenAI tooling | React 19, Express 4, Cloudflare / Node.js | [Showcase](https://github.com/mohammas3983/Obsidian-Panel-Showcase) |

### 2. FPGA, Zynq-7020 &amp; Digital Design *(Open-Source RTL)*

| Repository | Highlights | Key Tech |
| --- | --- | --- |
| [**FPGA-HDMI-Display-KeyControl**](https://github.com/mohammas3983/FPGA-HDMI-Display-KeyControl) | 640×480 @ 60 Hz HDMI, BRAM XOR edge detector, 4-key debounce, `1×/2×/4×` zoom/pan | `WNS +35.907 ns`, `0` DRC errors, 14-test SV matrix |
| [**FPGA-BFSK-Transceiver-FIR**](https://github.com/mohammas3983/FPGA-BFSK-Transceiver-FIR) | Digital BFSK TX/RX, LFSR noise (`0xACE1`), dual FIR (`2/12 MHz`), auto-cal detector | ALINX AC7020, DDS, Dual FIR, ILA |
| [**Verilog-FPGA-Coursework**](https://github.com/mohammas3983/Verilog-FPGA-Coursework) | 14 complete RTL designs (ALU, BRAM Stack, FSMs, FIFO Moving Avg, Elevator) | 18+ testbenches + 3 PDF reports |
| [**FPGA-PWM-Pipelined-Adder**](https://github.com/mohammas3983/FPGA-PWM-Pipelined-Adder) | Glitch-free `1 MHz` PWM + `part_a / b / c` arithmetic pipeline optimization | MMCM `20→100 MHz`, Testbench |
| [**Zynq-PS-PL-AXI-GPIO**](https://github.com/mohammas3983/Zynq-PS-PL-AXI-GPIO) | ARM Cortex-A9 PS7 → AXI Interconnect → PL LEDs | `system_top.bd`, `ps7_init.tcl` |
| [**FPGA-FIR-Pipelined-Adder**](https://github.com/mohammas3983/FPGA-FIR-Pipelined-Adder) | FIR Compiler + latency-aligned `valid_5 &amp; valid_25` datapath | `adder_valid_delay.v`, ILA |
| [**FPGA-DDS-Clock-ILA-Lab**](https://github.com/mohammas3983/FPGA-DDS-Clock-ILA-Lab) | On-chip waveform generation &amp; integrated logic analysis | DDS, MMCM, System ILA |
| [**FPGA-DCM-FIFO-Lab**](https://github.com/mohammas3983/FPGA-DCM-FIFO-Lab) | Clocking Wizard (`my_DCM`) &amp; synchronous top-level lab | Vivado, XDC |
| [**FPGA-Display-Sync-Lab**](https://github.com/mohammas3983/FPGA-Display-Sync-Lab) | Standalone `640×480 @ 60 Hz` active-low VGA timing generator | Verilog, `disp_sync.v` |
| [**FPGA-ImageProcessing-MATLAB-Phase1**](https://github.com/mohammas3983/FPGA-ImageProcessing-MATLAB-Phase1) | Pre-RTL MATLAB image processing prototypes &amp; noise test sample | MATLAB |

### 3. Embedded, STM32 &amp; Altium PCB Hardware *(Open-Source)*

| Repository | Highlights | Key Tech |
| --- | --- | --- |
| [**STM32-ARM-Embedded-Lab**](https://github.com/mohammas3983/STM32-ARM-Embedded-Lab) | STM32F103C8Tx CubeMX HAL &amp; Keil uVision bare-metal + Proteus 8 VSM sims | ARM Cortex-M3, C, Keil, Proteus |
| [**DualCh-DCMotor-Driver-PCB**](https://github.com/mohammas3983/DualCh-DCMotor-Driver-PCB) | Dual-channel brushed DC motor driver (`DRV8701`, `TPH11006NL`, `MP1584`) | Altium Designer, Power PCB |
| [**LT8619-Buck-PCB-HW1**](https://github.com/mohammas3983/LT8619-Buck-PCB-HW1) | Synchronous buck converter PCB with `0` clearance/short DRC errors &amp; PDN | Altium Designer, Keysight PDN |
| [**MP1584-Buck-Converter-PCB**](https://github.com/mohammas3983/MP1584-Buck-Converter-PCB) | Compact step-down DC-DC buck converter schematic &amp; PCB layout | Altium Designer |

### 4. Computer Vision, DSP &amp; Desktop Applications

| Repository | Highlights | Key Tech |
| --- | --- | --- |
| [**Qt-Image-Processing-Studio**](https://github.com/mohammas3983/Qt-Image-Processing-Studio) | Desktop image processor (`1024×1024` RGBA matrix, grayscale, mirror, zoom) | C++17, Qt 6 Widgets |
| [**RF-Spectrum-Studio-Showcase**](https://github.com/mohammas3983/RF-Spectrum-Studio-Showcase) | Real-time RTL-SDR (`R820T`) spectrum analyzer, waterfall &amp; 16 LaTeX formulas | MATLAB R2023b, WinUSB |
| [**Project-C-Depth-Detection-Showcase**](https://github.com/mohammas3983/Project-C-Depth-Detection-Showcase) | YOLOv8n-seg + Depth Anything V2 relative depth ordering (`10/10` C++ tests) | C++17, OpenCV, ONNX Runtime |

---

## Verified Technology Stack

<div align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0e7490?style=flat-square" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0e7490?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/Python-0e7490?style=flat-square" />
  <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B17-0e7490?style=flat-square" />
  <img alt="C" src="https://img.shields.io/badge/C-0e7490?style=flat-square" />
  <img alt="Verilog" src="https://img.shields.io/badge/Verilog-0e7490?style=flat-square" />
  <img alt="SystemVerilog" src="https://img.shields.io/badge/SystemVerilog-0e7490?style=flat-square" />
  <img alt="VHDL" src="https://img.shields.io/badge/VHDL-0e7490?style=flat-square" />
  <img alt="MATLAB" src="https://img.shields.io/badge/MATLAB-0e7490?style=flat-square" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-0e7490?style=flat-square" />
  <br/>
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-047857?style=flat-square" />
  <img alt="React" src="https://img.shields.io/badge/React-047857?style=flat-square" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-047857?style=flat-square" />
  <img alt="Expo" src="https://img.shields.io/badge/Expo-047857?style=flat-square" />
  <img alt="React Native" src="https://img.shields.io/badge/React%20Native-047857?style=flat-square" />
  <img alt="Qt 6" src="https://img.shields.io/badge/Qt%206-047857?style=flat-square" />
  <img alt="Django" src="https://img.shields.io/badge/Django-0e7490?style=flat-square" />
  <img alt="DRF" src="https://img.shields.io/badge/DRF-0e7490?style=flat-square" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-0e7490?style=flat-square" />
  <img alt="Express" src="https://img.shields.io/badge/Express-0e7490?style=flat-square" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-0e7490?style=flat-square" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-0e7490?style=flat-square" />
  <br/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-047857?style=flat-square" />
  <img alt="Nginx" src="https://img.shields.io/badge/Nginx-047857?style=flat-square" />
  <img alt="Caddy" src="https://img.shields.io/badge/Caddy-047857?style=flat-square" />
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare%20Workers-047857?style=flat-square" />
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-047857?style=flat-square" />
  <img alt="Ruff" src="https://img.shields.io/badge/Ruff-047857?style=flat-square" />
  <img alt="Bandit" src="https://img.shields.io/badge/Bandit-047857?style=flat-square" />
  <img alt="pip-audit" src="https://img.shields.io/badge/pip--audit-047857?style=flat-square" />
  <br/>
  <img alt="Vivado" src="https://img.shields.io/badge/Vivado-0e7490?style=flat-square" />
  <img alt="Zynq-7020" src="https://img.shields.io/badge/Zynq--7020-0e7490?style=flat-square" />
  <img alt="STM32" src="https://img.shields.io/badge/STM32-0e7490?style=flat-square" />
  <img alt="Altium Designer" src="https://img.shields.io/badge/Altium%20Designer-0e7490?style=flat-square" />
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-0e7490?style=flat-square" />
  <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-0e7490?style=flat-square" />
  <img alt="YOLOv8" src="https://img.shields.io/badge/YOLOv8-0e7490?style=flat-square" />
  <img alt="RTL-SDR" src="https://img.shields.io/badge/RTL--SDR-0e7490?style=flat-square" />
</div>

---

## Portfolio Overview

<div align="center">
  <img src="assets/github-stats.svg" alt="GitHub Portfolio Summary" width="49%" />
  <img src="assets/top-languages.svg" alt="Top Technologies and Languages" width="49%" />
</div>

---

<div align="center">
  <sub>MohammadSadegh Ghasemi • Isfahan University of Technology (IUT) • Engineered, tested, and verified.</sub>
</div>
