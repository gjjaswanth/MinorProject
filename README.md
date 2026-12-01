# MinorProject 
# Real-Time Digital FM Receiver on FPGA

A real-time, software-defined FM broadcast receiver implemented using an
**RTL-SDR front end** and a **PYNQ-Z2 (Zynq-7000) FPGA SoC**. The
receiver acquires complex I/Q samples, performs the main FM demodulation
and filtering pipeline in FPGA programmable logic, and streams the
recovered audio to a browser for playback.

> **Final implementation:** V9, operating at 1 MS/s complex I/Q input
> and 20 kS/s mono audio output.\
> **Important scope note:** The mid-term report also describes an
> FFT-based QPSK carrier-frequency synchronisation objective. That was
> an earlier project direction. The completed implementation documented
> here is the real-time FM receiver; the QPSK FFT synchroniser is not
> presented as a completed hardware feature.

## Table of contents

-   [Overview](#overview)
-   [System architecture](#system-architecture)
-   [Signal-processing pipeline](#signal-processing-pipeline)
-   [Hardware and software](#hardware-and-software)
-   [Implementation highlights](#implementation-highlights)
-   [Results](#results)
-   [Limitations](#limitations)
-   [Repository contents](#repository-contents)
-   [Reproducing the project](#reproducing-the-project)
-   [Acknowledgements](#acknowledgements)

## Overview

The project demonstrates an end-to-end digital FM receiver. An RTL-SDR
dongle tunes to an FM station and downconverts the received RF signal
into complex in-phase and quadrature (**I/Q**) samples. Python running
on the PYNQ-Z2 Processing System acquires and packs these samples, then
AXI DMA transfers them to the FPGA Programmable Logic. A hardware DSP
core (`FM_Core`), designed in MATLAB/Simulink and generated using AMD
Vitis Model Composer, performs channel filtering, FM phase demodulation
and audio filtering. The resulting audio is transferred back to memory
and played in a browser using the Web Audio API.

## System architecture

``` text
FM antenna
    |
    v
RTL-SDR receiver
(RF tuning and I/Q downconversion)
    |
    | USB: 8-bit offset-binary I/Q
    v
PYNQ-Z2 Processing System
Python acquisition and I/Q packing
    |
    | DDR memory
    v
AXI DMA (MM2S)
    |
    v
I/Q AXI-Stream FIFO
    |
    v
FM Axis Bridge
    |
    v
FM_Core in FPGA Programmable Logic
    |  Channel FIR + decimation by 10
    |  Delay-and-conjugate-multiply FM discriminator
    |  CORDIC phase extraction
    |  Audio FIR + decimation by 5
    v
Audio AXI-Stream FIFO
    |
    v
AXI DMA (S2MM)
    |
    v
PYNQ-Z2 Processing System
Python audio conditioning and buffering
    |
    v
Jupyter Comm + browser Web Audio API
    |
    v
Live audio playback
```

The Zynq Processing System manages USB acquisition, DMA configuration,
buffering and the browser interface. The FPGA Programmable Logic
performs the continuous high-rate DSP operations.

## Signal-processing pipeline

  ------------------------------------------------------------------------
  Stage                 Operation                              Sample rate
  --------------------- --------------------- ----------------------------
  RTL-SDR input         Complex I/Q                                 1 MS/s
                        acquisition           

  Channel filtering     I and Q FIR                               100 kS/s
                        filtering, decimation 
                        by 10                 

  FM demodulation       Delay, conjugate                          100 kS/s
                        multiplication and    
                        CORDIC phase          
                        extraction            

  Audio filtering       Low-pass FIR                               20 kS/s
                        filtering, decimation 
                        by 5                  

  Browser audio         Mono, signed 16-bit                        20 kS/s
                        PCM playback          
  ------------------------------------------------------------------------

The total decimation factor is **50:1**.

### FM discriminator

For complex baseband samples

\[ x\[n\] = I\[n\] + jQ\[n\], \]

the receiver forms a product between the current sample and the
conjugate of the previous sample:

\[ u\[n\] = x\[n\]x\^\*\[n-1\]. \]

The phase difference is then obtained using a four-quadrant arctangent:

\[ `\Delta`{=tex}`\psi[n] `{=tex}=
`\operatorname{atan2}`{=tex}(`\operatorname{Im}`{=tex}{u\[n\]},
`\operatorname{Re}`{=tex}{u\[n\]}). \]

This phase increment is proportional to the instantaneous frequency
deviation and therefore contains the demodulated FM message. Using the
conjugate product avoids the large artificial jumps that can occur when
subtracting two separately calculated phase angles across the
(+`\pi`{=tex}/-`\pi`{=tex}) boundary.

## Hardware and software

### Hardware

-   **PYNQ-Z2** development board based on the Xilinx Zynq-7000 XC7Z020
    SoC
-   **RTL-SDR USB receiver** and antenna
-   **NI USRP-2932** used for controlled laboratory FM transmission
    tests
-   Host/browser environment for project setup and audio playback

### Development tools and software

-   MATLAB / Simulink
-   AMD Vitis Model Composer
-   AMD Vivado Design Suite 2025.2
-   PYNQ Python environment
-   Python RTL-SDR acquisition, DMA control and audio-streaming software
-   Jupyter Notebook and browser Web Audio API

## Implementation highlights

### FPGA DSP core --- `FM_Core`

The hardware-targeted Model Composer design contains:

1.  I/Q bit slicing and signed reinterpretation of the packed input
    word.
2.  Separate I and Q FIR filters with decimation by 10.
3.  Delayed I/Q samples and a four-multiplier complex-conjugate product.
4.  CORDIC 6.0 in vectoring mode to calculate the phase increment.
5.  An audio FIR filter with decimation by 5.

Valid-signal alignment is maintained through the pipelined arithmetic
path. The design uses a delayed valid signal to account for the
multiplier and adder pipeline latency.

### Vivado SoC integration

The Vivado block design (`fm_system`) integrates:

-   Zynq7 Processing System
-   AXI DMA for memory-to-stream and stream-to-memory transfers
-   I/Q and audio AXI4-Stream FIFOs
-   Custom `fm_axis_bridge` RTL block
-   `FM_Core` Model Composer IP
-   AXI interconnect / SmartConnect
-   AXI GPIO status interface and reset/clock logic

The FIFOs absorb short-term differences between burst-based DMA
transfers and the streaming DSP datapath. The custom bridge handles
stream interfacing, audio word alignment, packet framing and status
reporting.

### Python real-time pipeline

The PYNQ software uses four concurrent workers to separate the main
activities:

-   RTL-SDR sample capture
-   I/Q packing and DMA transmission
-   FPGA audio DMA reception
-   PCM conditioning, recording and browser buffering

A precomputed 65,536-entry lookup table converts raw 8-bit offset-binary
I/Q pairs into packed signed I/Q words. Preallocated DMA buffers are
reused, and bounded queues limit memory growth. The audio path performs
DC-offset removal, automatic gain control and signed 16-bit PCM
conversion before browser playback.

The browser interface uses Jupyter Comm callbacks and the Web Audio API.
The implementation also includes stale-audio handling and a controlled
stop procedure that flushes the final receive packet to avoid leaving an
S2MM DMA transfer incomplete.

## Results

The final V9 implementation and the supplied Vivado 2025.2 post-route
report document the following:

  Metric                                      Reported result
  -------------------------- --------------------------------
  Complex I/Q input rate                               1 MS/s
  First decimated rate                               100 kS/s
  Mono audio output rate                              20 kS/s
  Total decimation                                       50:1
  Time to first live audio               Approximately 1.77 s
  LUT utilisation                               3,130 (5.88%)
  Flip-flop utilisation                         4,137 (3.89%)
  BRAM utilisation             30 BRAM36 equivalents (21.43%)
  DSP48 utilisation                                 3 (1.36%)

The report records continuous 20 kS/s audio streaming at the tested 1
MS/s input rate, with zero reported audio-overflow events during the
cited live test. The resource figures are for the complete reported
design on the XC7Z020 device.

## Limitations

-   At a 20 kS/s audio output rate, the Nyquist frequency is **10 kHz**.
    The current output therefore does not represent the complete 0--15
    kHz mono FM broadcast audio band.
-   The tested 1 MS/s input configuration was selected because the
    complete acquisition-to-FPGA pipeline could not sustain 2.4 MS/s in
    the reported setup. The report records an end-to-end sustainable
    rate of approximately 1.18 MS/s during the 2.4 MS/s attempt.
-   Full broadcast-bandwidth operation, including the full 75 kHz peak
    deviation and 0--15 kHz mono audio response, has not been
    established by the V9 results.
-   FM stereo, RDS decoding and hardware de-emphasis are future
    extensions, not claimed features of the current implementation.

## Repository contents

Organise the repository so that another developer can identify the
hardware design, software, generated FPGA files and documentation. A
suggested structure is:

``` text
.
├── README.md
│   ├── V9 notebook and Python source
│   ├── final project report
│   └── presentation

```

This is a suggested organisation, not a claim that every directory or
file is already included. Update the tree to match the files actually
committed to the repository. Do not commit large generated build folders
unless they are needed to reproduce the design.

## Reproducing the project

The exact commands and filenames depend on the project files included in
the repository. The following is the high-level rebuild and deployment
sequence:

1.  **Open the MATLAB/Simulink design.** Use a compatible MATLAB release
    with the required AMD Vitis Model Composer and HDL libraries. Open
    the supplied `FM_Core` model and verify its I/Q input, valid/ready
    and audio output interfaces.
2.  **Generate the FPGA IP.** Run the Model Composer hardware-generation
    flow for the supported target and verify that the packaged `FM_Core`
    IP is available to Vivado.
3.  **Open the Vivado design.** Use Vivado 2025.2 or a compatible
    version, add the required IP repositories, and open or recreate the
    `fm_system` block design.
4.  **Build the overlay.** Validate the block design, generate the HDL
    wrapper, synthesise, implement and generate the bitstream. Export
    the hardware handoff file (`.hwh`) corresponding to that bitstream.
5.  **Prepare the PYNQ-Z2.** Copy the matching bitstream and `.hwh`
    files, together with the Python/Jupyter runtime files, to the board.
    Confirm that the overlay and required Python packages are available.
6.  **Run the receiver.** Connect the RTL-SDR to the PYNQ-Z2 USB port
    and attach a suitable antenna. Launch the V9 notebook, configure the
    station frequency and gain, and start the receiver.
7.  **Verify operation.** Confirm I/Q acquisition, DMA transfers, FPGA
    status flags, audio packet reception and browser playback. Use the
    notebook's stop procedure rather than interrupting an active DMA
    transfer.

**Important:** The `.bit` and `.hwh` files must come from the same
Vivado build. The Model Composer model, Vivado project/IP sources,
generated overlay and Python runtime must be kept consistent. The final
report and presentation describe the architecture and measured results,
but they do not replace the actual source files or board-specific setup
instructions.

## Acknowledgements

This project was completed as an ECE Minor Project at **Shiv Nadar
Institution of Eminence, School of Engineering, Department of Electrical
Engineering**, under the supervision of **Dr. Kamal Singh** and
**Dr. Rakesh Palisetty**.

**Team** - Gunja Jaswanth - Ravuri Leela Venkata Sai Krishna
