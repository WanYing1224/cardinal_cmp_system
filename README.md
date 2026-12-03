# Cardinal 16-Node 4×4 Mesh Chip Multiprocessor (CMP) SoC

A complete, synthesizable RTL implementation and verification suite for a **16-node 64-bit Chip Multiprocessor (CMP)** built in Verilog. The system integrates sixteen 64-bit 4-stage pipelined SIMD vector processor cores (`cardinal_cpu`), sixteen memory-mapped Network Interface Components (`cardinal_nic`), and a 16-router 4×4 2D mesh Network-on-Chip (`gold_mesh_4x4`).

## System Architecture

### 1. Top-Level Chip Multiprocessor (`cardinal_cmp`)

- **Topology**: 4×4 2D mesh network with 16 processing nodes (N∈[0,15]), where node N maps to coordinate (x=Nmod4,y=⌊N/4⌋) with (0,0) at the upper-left corner.
- **Per-Node Subsystem**: Each node pairs a private `cardinal_cpu` core (connected to external 256×32-bit instruction memory and 256×64-bit data memory) with a local `cardinal_nic` bridged directly to router PE port `nodeN_*`.
- **Clocking & Reset**: Synchronous active-high reset at 250 MHz (`CYCLE_TIME = 4 ns`), cleanly clearing all CPU pipeline registers, NIC status/buffer registers, and router virtual-channel states across back-to-back execution runs.

### 2. 64-Bit SIMD Vector Processor (`cardinal_cpu`)

- **Pipeline**: 4-stage in-order pipeline (`IF`, `ID`, `EX/MEM`, `WB`) with big-endian bit indexing (`[0:31]` instructions, `[0:63]` data words).
- **SIMD Execution & SFU**:
   - Dynamic subword parallelism (`ww`) across 8×8-bit, 4×16-bit, 2×32-bit, and 1×64-bit lanes.
   - Selective byte-masked register write-enables (`ppp`: all, upper, lower, even, odd).
   - Dedicated Special Function Unit (`sfu`) supporting unsigned integer division (`VDIV`), modulo (`VMOD`), and integer square root (`VSQRT`).
- **Hazard & Branch Control (`hazard_unit`)**: Early branch resolution (`VBEZ`, `VBNEZ`) in the `ID` stage with single-cycle speculative fetch flushing (`flush_if_id`), prioritized behind multi-stage RAW data hazard interlocks (`stall_pc`, `stall_if_id`, `bubble_id_ex`) to support tight zero-`VNOP` NIC status polling loops.
- **Memory-Mapped NIC Interface**: Decodes immediate addresses with `addr_out[16:17] == 2'b11` to route loads/stores to the NIC (`nicEn`, `nicWrEn`, `addr_nic = addr_out[30:31]`) while gating local data memory (`memEn = 0`), multiplexing `dout_nic` and `d_in` in the `WB` stage.

### 3. Cardinal Network Interface Component (`cardinal_nic`)

- **Single-Flit Buffering**: Independent 64-bit `input_buf[0:63]` and `output_buf[0:63]` registers tracked by 1-bit `input_status` and `output_status` flags.
- **Virtual Channel Polarity Handshake**: Injects packets onto the mesh (`net_so = 1`) only when `output_status == 1`, `net_ro == 1`, and `net_polarity == ~output_buf[0]` (`VC0` on odd polarity `1`, `VC1` on even polarity `0`).
- **Register Map (`addr[0:1]`)**:

| `addr[0:1]` | Example Address | Register Name | Access | Behavior |
| --- | --- | --- | --- | --- |
| `2'b00` | `0xC000` | Input Data Buffer | Read-Only | Returns `input_buf[0:63]` on `d_out` and clears `input_status` to `0`. |
| `2'b01` | `0xC001` | Input Channel Status | Read-Only | Returns `{63'd0, input_status}` (`1` = full, `0` = empty). |
| `2'b10` | `0xC002` | Output Data Buffer | Write-Only | Latches `d_in[0:63]` and sets `output_status = 1` when buffer is free (`0`). |
| `2'b11` | `0xC003` | Output Channel Status | Read-Only | Returns `{63'd0, output_status}` (`1` = full, `0` = empty). |

### 4. 4×4 2D Mesh NoC (`gold_mesh_4x4`)

- **Routing & Flow Control**: Deterministic dimension-order (`X-Y`) shortest-path routing across 16 `router_node` instances with dual virtual channels (`VC0`/`VC1`), rotating-priority arbitration (`router_output_ctrl`), and link-level `si`/`ri` backpressure (`router_input_ctrl`).

## Repository Structure

```
cardinal_cmp_system/
├── design/                     # Synthesizable Verilog RTL
│   ├── cardinal_cmp.v          # Top-level 16-node CMP integration
│   ├── cardinal_cpu.v          # 64-bit 4-stage pipelined SIMD core + NIC decode
│   ├── alu.v                   # Subword-parallel Vector ALU
│   ├── sfu.v                   # Special Function Unit (VDIV, VMOD, VSQRT)
│   ├── control_decoder.v       # Instruction decoder & PPP byte-enable generator
│   ├── hazard_unit.v           # RAW hazard stall & branch flush controller
│   ├── register_file.v         # 32x64-bit register file with byte write-enables
│   ├── cardinal_nic.v          # Memory-mapped Network Interface Component
│   ├── gold_mesh_4x4.v         # 4x4 2D mesh top-level interconnect
│   ├── router_node.v           # 5-port mesh router (PE, N, S, E, W)
│   ├── router_input_ctrl.v     # Virtual-channel input buffer & flow control
│   └── router_output_ctrl.v    # X-Y routing & rotating-priority output arbiter
├── tb/                         # Self-checking SystemVerilog/Verilog testbenches
│   ├── tb_cardinal_nic.v       # Standalone NIC protocol & corner-case testbench
│   └── tb_cmp.v                # 16-node CMP loader, cycle timer & dump checker
├── include/                    # Behavioral memory models (imem.v, dmem.v) & cell lib
├── scripts/                    # Python test/assembler generator & NCLaunch Tcl scripts
│   └── gen_tests.py            # Generates .imem/.dmem/.expected suites (R2e–R2i)
├── tests/                      # Extended multi-core verification suites (A2–A6)
├── dumps/                      # Generated simulation memory dumps
├── cmp_test.asm                # Baseline 16-node permutation traffic assembly program
├── cmp_test.{imem,dmem}.*.fill # Baseline instruction and data memory images
├── expected_dmem.*.dump        # Golden reference memory dumps for cmp_test
├── makefile                    # Cadence NC-Sim / SimVision automation targets
└── report.pdf                  # Complete verification report with waveform analysis
```

## Packet Format (64-Bit Big-Endian `[0:63]`)

| Bits `[0:63]` | Width | Field | Description |
| --- | --- | --- | --- |
| `0` | 1 | `vc` | Virtual channel (`0` = even VC0, `1` = odd VC1) |
| `1` | 1 | `res1` | Reserved bit (preserved end-to-end) |
| `2:3` | 2 | `dst_x` | Target X column (`0..3`) |
| `4:5` | 2 | `dst_y` | Target Y row (`0..3`), destination node D=4y+x |
| `6:7` | 2 | `res2` | Reserved bits (preserved end-to-end) |
| `8:15` | 8 | `hop` | Unary Manhattan distance (1≪H)−1, shifted per hop |
| `16:31` | 16 | `src` | Source node ID (`0..15`) |
| `32:63` | 32 | `payload` | 32-bit user payload (delivered unchanged) |

## Build & Simulation Commands

All simulations run using **Cadence NC-Sim (`ncvlog`, `ncelab`, `ncsim`)** and **SimVision** via the root `makefile`:

### 1. Standalone NIC Verification (`tb_cardinal_nic.v`)

```
# Run self-checking NIC testbench (verifies reset, blocking, buffer full/empty, simultaneous Tx/Rx, VC0/VC1)
make nic

# Record waveforms and open in SimVision
make nicwave
simvision waves/nic.shm
```

### 2. 16-Node CMP Sample Program (`cmp_test.asm`)

```
# Run baseline 16-node CMP test and compare all 2,048 memory words against expected dumps
make test

# Record full-system CMP waveforms and open in SimVision
make cmpwave
simvision waves/cmp.shm
```

### 3. Extended Multi-Core Verification Suite (`tests/`)

```
# Regenerate custom assembly/binary test programs and golden expected dumps
python3 scripts/gen_tests.py

# R2(e) / A2: 16-core ALU, SFU, PPP subfield masking, and RAW data hazards
make test PREFIX=tests/test_r2e_cpu EXPECTED=tests/test_r2e_cpu.expected UNORDERED=

# R2(f) / A3: Full all-to-all interleaved mesh communication (1–6 hops, reversed VCs, reserved bits)
make test PREFIX=tests/test_r2f_comm EXPECTED=tests/test_r2f_comm.expected UNORDERED=4:18

# R2(g) / A4: NIC address decoding (addr[16:17]), DMEM isolation, and read-only register protection
make test PREFIX=tests/test_r2g_addrmap EXPECTED=tests/test_r2g_addrmap.expected UNORDERED=

# R2(h) / A5: 10-packet burst contention, receiver delay backpressure, and sender polling stall
make test PREFIX=tests/test_r2h_blocking EXPECTED=tests/test_r2h_blocking.expected UNORDERED=

# R2(i) / A6: Zero-VNOP tight VLD + VBEZ/VBNEZ polling loops with irregular Tx/Rx ordering
make test PREFIX=tests/test_r2i_tight EXPECTED=tests/test_r2i_tight.expected UNORDERED=
```

### 4. Cleanup

```
# Remove compiled work libraries, logs, and waveform databases while preserving dumps/
make clean
```

## Verification Summary

| Suite | Test Target | Active Node Cycles | Status |
| --- | --- | --- | --- |
| **`tb_cardinal_nic`** | Standalone NIC protocol (`R1(a)`–`R1(i)`) | — | **PASSED** (0 errors) |
| **`cmp_test` (`R2(d)`)** | 16-node permutation traffic + back-to-back reset reload | `72` (all 16 nodes) | **PASSED** (2048/2048 × 2 runs) |
| **`test_r2e_cpu` (`A2`)** | Multi-core ALU, SFU, `ppp` masks, RAW hazards | `25` (all 16 nodes) | **PASSED** (512/512 × 2 runs) |
| **`test_r2f_comm` (`A3`)** | All-to-all 1–6 hop mesh, reversed VCs, reserved bits | `218`–`720` (16 nodes) | **PASSED** (512/512 × 2 runs) |
| **`test_r2g_addrmap` (`A4`)** | Post-reset status `0`, `addr[16:17]` decode, RO protection | `20` (all 16 nodes) | **PASSED** (512/512 × 2 runs) |
| **`test_r2h_blocking` (`A5`)** | 10-packet burst backpressure & Tx polling stall | `145` (N0), `161` (N1) | **PASSED** (512/512 × 2 runs) |
| **`test_r2i_tight` (`A6`)** | Zero-`VNOP` tight status polling loops | `61` (N0), `50` (N2) | **PASSED** (512/512 × 2 runs) |
