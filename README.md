# RISC-V MCU Design (VLSI, Hardware)

## Overview
This project involves the RTL design and simulation of a custom RISC-V microcontroller using SystemVerilog. The design includes basic core functionalities and is validated with widely used open-source EDA tools. The workflow follows academic methodologies, referencing published VLSI research and open-source RISC-V cores.

## Features
- Implementation of a full 32-bit single-cycle RISC-V CPU core (RV32I ISA)
- Developed using Verilog/SystemVerilog RTL design techniques
- Comes with testbench and simulation scripts for functionality verification
- Compatible with open-source simulation and synthesis tools such as Verilator, Icarus Verilog, and OpenLane
- Includes documentation of design metrics such as area, timing, and waveform analyses

## How to Run
To simulate the design and verify its operation, follow these steps:

1. Install necessary simulation tools (for Ubuntu users):  
sudo apt-get install iverilog gtkwave verilator
2. Clone or download the project files to your local workspace.
3. Run the simulation commands:
gtkwave waveform.vcd
5. (Optional) Use OpenLane or Yosys for physical design synthesis and layout generation.

## Project File Structure
- `riscv_core.sv` — SystemVerilog source implementing the RISC-V core  
- `testbench.sv` — Testbench code to simulate the core  
- `README.md` — This project documentation and instructions  
- `docs/` — Design reports, results, and simulation screenshots  
- `Makefile` — (optional) Automation scripts for build and simulation  
- `waveform.vcd` — Generated simulation waveform files  
- `openlane/` — (optional) Physical design flow files and results  

## Basic Module Structure
Here is the initial SystemVerilog module template that forms the foundation of the CPU core pipeline. It models key stages such as fetch, decode, execute, memory, and writeback, which are to be further developed and enhanced.

module riscv_core (
input wire clk,
input wire reset,
output wire [31:0] pc,
input wire [31:0] instruction,
output wire [31:0] alu_result
);
// Core pipeline logic (fetch, decode, execute, memory, writeback) to be implemented here
endmodule


## Simulation Testbench Structure

The following testbench provides clock and reset signals and connects to the CPU core to facilitate simulation and verification of its operations. This scaffold allows loading instructions and observing outputs for correctness.

module testbench;
reg clk = 0, reset = 1;
wire [31:0] pc, instruction, alu_result;

riscv_core uut (
    .clk(clk),
    .reset(reset),
    .pc(pc),
    .instruction(instruction),
    .alu_result(alu_result)
);

always #5 clk = ~clk;  // 100MHz clock

initial begin
    #10 reset = 0;
    // Instructions can be supplied here or via an external ROM file
    #100 $finish;
end

endmodule


## Future Enhancements
- Integrate peripherals such as UART, SPI, and timer modules
- Transition from single-cycle to multi-cycle or pipelined CPU architecture
- Complete ASIC layout and tapeout flow using OpenLane
- Build custom RISC-V software toolchain and runtime environment

## References
- Public repositories of open-source RISC-V cores on GitHub
- Official RISC-V ISA specifications (“Green Card”)
- Recent published papers on VLSI design and microcontroller implementation

## Contact
Please feel free to reach out with questions or collaborations: ashishprajit308@gmail.com
