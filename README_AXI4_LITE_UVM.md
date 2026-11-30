# AXI4-Lite Slave Verification using UVM

A SystemVerilog/UVM-based verification environment for an **AXI4-Lite Slave**. This project verifies read and write transactions, address handling, byte strobes, response behavior, and protocol handshaking.

**Repository:** [AXI_4_LITE_SLAVE_UVM](https://github.com/vig377/AXI_4_LITE_SLAVE_UVM)

---

## 1. Project Overview

AXI4-Lite is a lightweight memory-mapped interface defined by Arm as part of the AMBA AXI protocol. It is commonly used to access control and status registers in peripheral devices.

This project focuses on verifying an AXI4-Lite slave using UVM. The testbench generates transactions, drives the slave interface, observes responses, and checks the results using a scoreboard.

### DUT configuration

| Parameter | Configuration |
|---|---:|
| Data width | 32 bits |
| Address width | 32 bits |
| Memory depth | 16 words |
| Verification methodology | SystemVerilog UVM |

Keep the configured memory depth unchanged unless the RTL and testbench are intentionally updated together.

---

## 2. AXI4-Lite Protocol Basics

AXI4-Lite has five independent channels:

| Channel | Purpose | Main signals |
|---|---|---|
| Write Address (AW) | Transfers the write address | `AWADDR`, `AWVALID`, `AWREADY` |
| Write Data (W) | Transfers write data and byte enables | `WDATA`, `WSTRB`, `WVALID`, `WREADY` |
| Write Response (B) | Returns the write result | `BRESP`, `BVALID`, `BREADY` |
| Read Address (AR) | Transfers the read address | `ARADDR`, `ARVALID`, `ARREADY` |
| Read Data (R) | Returns read data and read status | `RDATA`, `RRESP`, `RVALID`, `RREADY` |

### VALID/READY handshake

A transfer takes place on a rising clock edge when both `VALID` and `READY` are HIGH.

- The source asserts `VALID` when its address, data, or response information is available.
- The receiver asserts `READY` when it can accept the transfer.
- If `VALID` is HIGH and `READY` is LOW, the source must keep `VALID` and the associated information stable until the handshake occurs.

The write address and write data channels are independent. A slave must not assume that the address and data arrive in the same cycle.

### AXI4-Lite characteristics

As defined by Arm's AMBA AXI specification:

- Each transaction has a burst length of one.
- Data accesses use the full width of the data bus.
- Exclusive accesses are not supported.
- AXI4-Lite does not use the AXI burst-length, burst-size, and burst-type signals.
- `WSTRB` identifies which byte lanes of write data are valid.
- `BRESP` and `RRESP` report the status of write and read transactions. AXI4-Lite does not support the `EXOKAY` response.

---

## 3. UVM Testbench Architecture

The testbench is organized using UVM components.

The environment includes:

- **Input agent:** Generates and drives AXI4-Lite transactions to the DUT.
- **Output monitoring:** Observes DUT responses and transfers.
- **Scoreboard:** Checks the observed DUT behavior against expected transaction results.
- **Sequences:** Generate directed and constrained-random stimulus.
- **Tests:** Select and run the required verification scenarios.
- **Coverage:** Tracks the functional scenarios exercised by the testbench.

The input agent is configured as active, while the output-side agent/monitoring is passive.

---

## 4. Verification Scenarios

The testbench includes directed and constrained-random scenarios covering the following areas:

| Scenario | What is checked |
|---|---|
| Write transaction | Write address and write data transfer |
| Read transaction | Read address and returned read data |
| Write followed by read | Data written to an address can be read back |
| Byte-strobe test | Partial writes using `WSTRB` |
| Address/alignment test | Valid and invalid address conditions |
| Response/error test | Correct read and write response values |
| Handshake behavior | Transfers when `VALID` and `READY` are not asserted together |
| Memory boundary test | Accesses around the configured memory range |
| Constrained-random test | Different legal transaction combinations |

The exact test names and available scenarios are defined by the source files in this repository.

### Address and response checks

The project checks the configured address-decode behavior, including:

- Addresses outside the configured address range (above `0x3F`) are expected to return `DECERR`.
- Other invalid or unsupported accesses within the decode range are checked for the appropriate `SLVERR` response.

The scoreboard should compare both the response code and returned data where applicable.

---

## 5. Running the Testbench

The repository contains `src/` and `docs/` directories. Refer to the files in those directories for the current source list, simulator setup, and project-specific run commands.

Typical UVM simulation flow:

1. Compile the SystemVerilog interface, DUT, UVM package, and testbench top.
2. Select the required UVM test.
3. Run the simulation.
4. Check the UVM log for mismatches and errors.
5. Review the functional coverage report.

Use the simulator and command options configured for this repository. Commands from another project or simulator might not work unchanged.

---

## 6. Coverage

Functional coverage is used to measure whether the important transaction scenarios have been exercised.

Coverage areas include:

- Read and write operations
- Address and data combinations
- Write-strobe patterns
- Read and write response types
- Valid and invalid address conditions
- Transaction and handshake behavior

The project has reported **100% functional coverage** for its defined coverage model. This refers to the implemented functional coverage model; it does not by itself mean that every possible AXI4-Lite behavior or every RTL code-coverage point has been covered.

---

## 7. Repository Structure

The repository currently contains these main directories:

```text
AXI_4_LITE_SLAVE_UVM/
├── docs/       # Project documentation
└── src/        # RTL and/or UVM source files
```

Refer to the actual files under `src/` for the detailed UVM hierarchy and test names.

---

## 8. Learning Outcomes

This project provides practical experience with:

- AXI4-Lite read and write channel handshaking
- Independent write-address and write-data transfers
- UVM agents, drivers, monitors, sequences, and scoreboards
- Directed and constrained-random verification
- Byte-strobe and address-decode checking
- Functional coverage and simulation debugging

---

## 9. Reference

The protocol description in this README is based on the official Arm AMBA AXI specification:

- [Arm – AMBA AXI and ACE Protocol Specification (IHI 0022)](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H_amba_axi_protocol_spec.pdf)
- [Arm – AMBA 4 architecture overview](https://www.arm.com/architecture/system-architectures/amba/amba-4)

For AXI4-Lite-specific requirements, refer to **Appendix B, Section B1: AMBA AXI4-Lite** in the protocol specification.

---

## 10. Notes

This repository is an AXI4-Lite slave verification project. It is not a Tiny Tapeout project.

The README describes the protocol and project-level verification scope. For implementation-specific details, the RTL, UVM source, and documentation in this repository remain the source of truth.
