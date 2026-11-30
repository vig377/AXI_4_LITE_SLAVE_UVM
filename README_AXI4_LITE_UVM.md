

# AXI4-Lite Slave Verification using UVM

A SystemVerilog/UVM-based verification project for an AXI4-Lite Slave, based on the custom AXI4-Lite Master–Slave Communication System specification.

**GitHub Repository:** [AXI_4_LITE_SLAVE_UVM](https://github.com/vig377/AXI_4_LITE_SLAVE_UVM)

## 1. Project Overview

This project focuses on the functional verification of an AXI4-Lite Slave using SystemVerilog and UVM.

The overall system consists of:
- AXI4-Lite Master
- AXI4-Lite Slave
- Register-based memory
- Read and write communication channels
- Byte-enable write support using `WSTRB`
- VALID/READY handshaking
- AXI response and error handling

The verification environment checks the slave's read and write operations, address handling, response generation, and protocol behavior.

## 2. DUT Configuration

| Parameter | Configuration |
|---|---|
| Data width | 32 bits |
| Address width | 32 bits |
| Memory depth | 16 registers |
| Clock | `ACLK` |
| Reset | `ARESETn` (active-low) |
| Addressing | Byte-addressed interface |

Each memory location stores 32-bit data.

The internal word address is selected using:

```systemverilog
Word_Address = AWADDR[5:2]; // Write
Word_Address = ARADDR[5:2]; // Read
```

The valid byte-address range is `0x00` to `0x3F`.

## 3. AXI4-Lite Protocol

AXI4-Lite uses five independent communication channels.

| Channel | Main Signals |
|---|---|
| Write Address | `AWADDR`, `AWPROT`, `AWVALID`, `AWREADY` |
| Write Data | `WDATA`, `WSTRB`, `WVALID`, `WREADY` |
| Write Response | `BRESP`, `BVALID`, `BREADY` |
| Read Address | `ARADDR`, `ARPROT`, `ARVALID`, `ARREADY` |
| Read Data | `RDATA`, `RRESP`, `RVALID`, `RREADY` |

### VALID/READY Handshake

A transfer occurs on a rising edge of `ACLK` when both `VALID` and `READY` are HIGH.

- The source asserts `VALID` when information is available.
- The receiver asserts `READY` when it can accept the transfer.
- The source maintains `VALID` and its associated information until the handshake completes.

The write address and write data channels are independent. They may complete their handshakes in either order.

## 4. Slave Register Map

The slave implements a register file with the following address regions.

| Byte Address Range | Word Index | Access Type |
|---|---:|---|
| `0x00–0x24` | 0–9 | Read/Write |
| `0x28–0x30` | 10–12 | Read-Only |
| `0x34–0x38` | 13–14 | Write-Only |
| `0x3C` | 15 | Read/Write |
| Other addresses | — | Invalid |

## 5. Write Strobe Support

The design supports partial writes using the four-bit `WSTRB` signal.

| WSTRB Bit | Data Byte |
|---|---|
| `WSTRB[0]` | `WDATA[7:0]` |
| `WSTRB[1]` | `WDATA[15:8]` |
| `WSTRB[2]` | `WDATA[23:16]` |
| `WSTRB[3]` | `WDATA[31:24]` |

Only the selected byte lanes are updated during a write transaction.

## 6. Error Handling

The slave generates AXI response codes based on the access condition.

| Response | Encoding | Description |
|---|---|---|
| `OKAY` | `2'b00` | Successful transaction |
| `EXOKAY` | `2'b01` | Exclusive access success |
| `SLVERR` | `2'b10` | Slave error |
| `DECERR` | `2'b11` | Decode error |

### Specified Error Conditions

| Condition | Expected Response |
|---|---|
| Unaligned address | `SLVERR` |
| Address out of range | `DECERR` |
| Write to read-only region | `SLVERR` |
| Read from write-only region | `SLVERR` |
| Valid write | `OKAY` |

## 7. Reset Behavior

When `ARESETn` is asserted LOW:

- All interface VALID signals are cleared.
- READY signals return to their default state.
- Internal control logic returns to its idle state.
- Internal registers and memory elements are reset to zero.

## 8. UVM Verification Environment

The verification environment is developed using SystemVerilog and UVM.

The testbench includes:

- **Sequence:** Generates read and write transactions.
- **Driver:** Drives AXI4-Lite interface signals.
- **Monitor:** Observes interface activity and collects transactions.
- **Agent:** Organizes the driver, sequencer, and monitor.
- **Scoreboard:** Compares expected and actual transaction results.
- **Coverage:** Tracks the functional scenarios exercised during simulation.

The input agent is configured as active, while output-side monitoring is passive.

## 9. Verification Scenarios

The verification covers the following functional areas:

| Test Scenario | Verification Objective |
|---|---|
| Write transaction | Verify write address and data transfers |
| Read transaction | Verify read address and returned data |
| Write followed by read | Verify register data consistency |
| Byte strobe | Verify partial writes using `WSTRB` |
| Address alignment | Verify aligned and unaligned accesses |
| Invalid address | Verify decode error response |
| Read-only access | Verify write protection |
| Write-only access | Verify read protection |
| Response checking | Verify AXI response codes |
| Back-to-back transactions | Verify consecutive transactions |
| Reset verification | Verify reset behavior |
| Constrained-random testing | Exercise different transaction combinations |

## 10. Coverage

Functional coverage is used to evaluate the exercised verification scenarios.

Coverage areas include:

- Read and write operations
- Address conditions
- Data values
- Write-strobe combinations
- Read and write response codes
- Valid and invalid accesses
- Transaction handshakes

The reported functional coverage for the implemented coverage model is 100%.

This represents the defined functional coverage model and does not imply that every possible AXI4-Lite behavior or RTL code-coverage point has been covered.

## 11. Tools and Technologies

- SystemVerilog
- Universal Verification Methodology (UVM)
- Synopsys VCS
- Synopsys URG for coverage reporting
- Git and GitHub

## 12. Reference

**Project Specification:** AXI4-Lite Master–Slave Communication System.

**Official Protocol Reference:**

[Arm AMBA AXI and ACE Protocol Specification – IHI 0022](https://developer.arm.com/documentation/ihi0022/latest/)

The project specification is the reference for the custom register map, access restrictions, reset behavior, and error conditions. The Arm specification is the reference for AXI protocol rules and channel handshaking.

---

