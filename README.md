# MIPS Processor Designs in Logisim-evolution

This repository brings together two educational MIPS processor designs: a single-cycle processor and a pipelined processor. Both are provided as editable Logisim-evolution circuits so their datapaths and control logic can be explored in the simulator.

## Projects at a glance

| Design | Circuit file | Logisim-evolution |
| --- | --- | --- |
| Single-cycle MIPS | `single_cycle_mips_evolution_working.circ` | 5.0.0 |
| Pipelined MIPS | `MIPS_Pipeline_Simple_Evolution.circ` | 3.8.0 |

## 1. Single-cycle MIPS processor

The single-cycle design organizes the datapath so an instruction moves through its work in one processor cycle. The main circuit connects the instruction and data paths to the control logic.

Its supporting circuits include:

- **Program counter:** holds the address used to select the current instruction and advances the instruction sequence.
- **Instruction memory:** supplies the instruction at the program-counter address.
- **Control unit:** decodes instruction fields and selects datapath actions and data sources.
- **Register file:** stores processor registers, supplies operand values, and accepts write-back data.
- **ALU:** performs arithmetic and logical operations and supports address or comparison calculations.
- **Sign extension and shift-left circuits:** prepare immediate values and branch-related offsets for datapath use.
- **Data memory:** provides the memory path used by data-transfer instructions.

Because this is a single-cycle organization, the instruction fetch, decode, execution, memory access, and write-back functions are connected as one instruction path rather than separated by pipeline registers.

## 2. Pipelined MIPS processor

The pipelined design divides instruction processing across stages so different instructions can be in different parts of the datapath at the same time. Its circuit includes pipeline registers and hazard/forwarding logic.

The pipeline register circuits are named for the stage boundaries:

- **`if_id`:** carries fetched instruction information toward decode.
- **`id_ex`:** carries decoded operands and control information toward execution.
- **`ex_mem`:** carries execution results and memory-stage controls toward data memory.
- **`mem_wb`:** carries results toward register write-back.

The **hazard** and **forwarding** circuits address dependencies between in-flight instructions. Forwarding routes a recent result to a later operation when possible; hazard logic identifies cases that need special handling. The control unit supplies signals that coordinate the datapath stages.

## Open and explore

1. Install Logisim-evolution. Use version **5.0.0** for the single-cycle circuit and **3.8.0** for the pipelined circuit.
2. Open either `.circ` file from this repository.
3. Choose the main circuit in the circuit list to view the complete processor datapath.
4. Open the named supporting circuits to inspect individual components and how they connect.

## Repository contents

- `single_cycle_mips_evolution_working.circ` — single-cycle processor and supporting circuits.
- `MIPS_Pipeline_Simple_Evolution.circ` — pipelined processor, stage registers, control, hazard, and forwarding circuits.

These projects are suitable for studying computer organization, datapath construction, control signals, and the differences between single-cycle and pipelined processor designs.
