# AnadoLogic CAN release notes

## 1.0.0 · 31 December 2026

First commercial release. It has a new protocol core, written from the Bosch CAN 2.0 specification, and replaces the engineering preview below.

- **Protocol core.** Bit timing, framing, error confinement and the native top level are new. The host hands a frame over once, and the core keeps its own copy until the frame is sent. The [native guide](docs/native.md#choices-within-the-protocol) lists behavior that a test bench can notice.
- **Native interface.** The package is `anl_can_pkg`. The reset is `rstn`, active low. `c_baud_rate_prescaler` replaces the old spelling of that generic.
- **AXI4-Lite.** The register map is unchanged. The ports are `s_axi_*`, `can_clk`, `can_rx_i`, `can_tx_o` and `irq_o`. The base address, high address and family generics are gone, and `C_S_AXI_ADDR_WIDTH` is 8 to 32.
- **Constraints.** The clock crossing constraints now cover the asynchronous reset input of the CAN clock domain and accept a design that never uses the priority buffer.
- **Verification.** New native tests compare the core with an independent model of the bus. All 56 tests pass in QuestaSim and Vivado XSim. See the [verification report](reports/verification.md).
- **Hardware.** Both cores exchanged frames with a PEAK PCAN-USB adapter at 500 kbit/s and 1 Mbit/s without an error. The [validation report](reports/validation.md) shows the results and the [wiring](reports/validation.md#hardware-setup).
- **Vivado IP Catalog.** The AXI4-Lite controller is supplied as a packaged IP with a configuration dialog. See the [package checks](reports/reproduction.md#ip-catalog-package).
- **Examples.** Two Nexys A7-100T designs run two CAN nodes in one FPGA, with or without external transceivers. See the example guide.
- **License.** Individuals and organizations can purchase the IP and use it with no limit on projects, products, units, sites or locations. Redistribution, resale and sharing are prohibited.

## Engineering preview · 28 December 2026

First preview, with a different protocol core. Its measurements do not apply to version 1.0.0.
