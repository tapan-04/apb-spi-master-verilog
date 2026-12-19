# AMBA APB-to-SPI Master Core (Verilog HDL)

A synthesizable AMBA APB-to-SPI Master peripheral core designed and verified in Verilog HDL. The core bridges an AMBA APB slave interface to a standard 4-wire SPI Master interface, supporting configurable clock polarity/phase, programmable baud rate generation, and slave selection.

## Architecture Overview

The design is partitioned into modular, synthesizable RTL blocks integrated under a top-level wrapper (`spi_core`):

| Module | Description |
| :--- | :--- |
| `spi_core.v` | Top-level module integrating all sub-blocks and routing internal control/data paths. |
| `spi_apb_interface.v` | AMBA APB slave interface handling register read/write transactions, control/status registers, and interrupt generation. |
| `spi_serial_clock_gen.v` | Programmable baud rate generator that derives `sclk` from `PCLK` based on divider settings, supporting CPOL/CPHA modes. |
| `spi_shifter.v` | Full-duplex serial shift register managing `MOSI` transmission and `MISO` reception (MSB/LSB first). |
| `spi_slave_select.v` | Slave select (`ss_n`) control logic managing active-low chip select timing during transfers. |

![Block Diagram](docs/block_diagram.png)

## Key Features

* **AMBA APB Slave Interface:** Standard `PSEL`, `PENABLE`, `PWRITE`, `PADDR`, `PWDATA`, `PRDATA`, and `PREADY` handshaking.
* **Configurable SPI Modes:** Supports all 4 SPI modes via `CPOL` and `CPHA` configuration.
* **Programmable Clock Divider:** Flexible `sclk` frequency scaling via prescaler/divider register fields.
* **Full-Duplex Data Transfer:** Simultaneous transmit (`MOSI`) and receive (`MISO`) shifting.
* **Status & Interrupt Support:** Transfer completion and status flags accessible over APB.

## Register Map

*(Update addresses and bit fields to match your RTL)*

| Offset | Register Name | Access | Description |
| :--- | :--- | :--- | :--- |
| `0x00` | `SPI_CR1` | R/W | Control Register 1 (SPI enable, Master mode, CPOL, CPHA, LSBFE) |
| `0x04` | `SPI_CR2` | R/W | Control Register 2 (Slave select control, interrupt enable) |
| `0x08` | `SPI_BR` | R/W | Baud Rate Register (Clock prescaler and divisor settings) |
| `0x0C` | `SPI_SR` | R | Status Register (Transfer complete, TX empty, RX ready flags) |
| `0x10` | `SPI_DR` | R/W | Data Register (Write to transmit buffer, read from receive buffer) |

## Repository Structure

```text
.
├── rtl/
│   ├── spi_core.v
│   ├── spi_apb_interface.v
│   ├── spi_serial_clock_gen.v
│   ├── spi_shifter.v
│   └── spi_slave_select.v
├── tb/
│   └── tb_spi_core.v
├── docs/
│   ├── block_diagram.png
│   └── waveforms/
└── README.md
