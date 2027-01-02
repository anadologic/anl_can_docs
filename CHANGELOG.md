# AnadoLogic CAN release notes

## 1.0.1 · 2 January 2027

**The RTL, the constraints and the register map are the same as in version 1.0.0.** An existing design does not have to change. After you replace the IP Catalog folder, Vivado offers an upgrade because the revision of the package is now 2.

- **Driver.** The C helpers became a driver with a register header. New functions configure, start and stop the controller, receive frames, change filters and acknowledge interrupts. The functions of version 1.0.0 keep their names and behavior.
- **MicroBlaze example.** A third Nexys A7-100T design controls two CAN nodes from C firmware with interrupts.
- **Board results.** The supplied examples ran on a Nexys A7-100T at 500 kbit/s and 1 Mbit/s. See the [validation report](reports/validation.md#supplied-examples).
- **Device support.** The IP package marks Artix-7 as Production. The other families are still marked Beta, because they have not run on a board.
- **Datasheet.** It has eight pages with the generics, the interrupts, the startup sequence, timing, resources and the board tests.
- **Reports.** The fault list shows the RTL without a fault as `PASS`.

## 1.0.0 · 31 December 2026

First commercial release.

- **Protocol core.** The CAN 2.0A/B protocol core was written from the Bosch CAN 2.0 specification. The host hands a frame over once, and the core keeps its own copy until the frame is sent. The [native guide](docs/native.md#choices-within-the-protocol) lists behavior that a test bench can notice.
- **Native interface.** `anl_can` connects to FPGA logic in one clock domain. The package `anl_can_pkg` defines the frame record.
- **AXI4-Lite.** `anl_can_axil` adds FIFOs, acceptance filters and one interrupt behind a 256-byte [register map](docs/axil.md#register-map) that follows AMD DS791.
- **Constraints.** The clock crossing constraints cover every crossing between the bus clock and the CAN clock. They also accept a design that never uses the priority buffer.
- **Verification.** The native tests compare the core with an independent model of the bus. All 56 tests pass in QuestaSim and Vivado XSim. See the [verification report](reports/verification.md).
- **Hardware.** Both cores exchanged frames with a PEAK PCAN-USB adapter at 500 kbit/s and 1 Mbit/s without an error. The [validation report](reports/validation.md) shows the results and the [wiring](reports/validation.md#hardware-setup).
- **Vivado IP Catalog.** The AXI4-Lite controller is supplied as a packaged IP with a configuration dialog. See the [package checks](reports/reproduction.md#ip-catalog-package).
- **Examples.** Two Nexys A7-100T designs run two CAN nodes in one FPGA, with or without external transceivers. See the example guide.
- **License.** Individuals and organizations can purchase the IP and use it with no limit on projects, products, units, sites or locations. Redistribution, resale and sharing are prohibited.
