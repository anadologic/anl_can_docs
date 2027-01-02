# CAN reproducibility

The results were measured with QuestaSim 10.7c, Vivado 2023.2, Vitis 2023.2 and Python 3.11 on a Windows workstation. The RTL and the constraints of version 1.0.1 are the same as in version 1.0.0.

| Measured on 31 December 2026 with version 1.0.0 | Measured on 1 and 2 January 2027 with version 1.0.1 |
| --- | --- |
| The four runs with the PEAK adapter, both cores routed alone and the maximum clock search | Both regressions, the injected faults, the driver test, the IP Catalog checks on nine families, the three board designs and their runs on the board |

## Inputs

For each group, sort the relative file paths in ascending order with forward slashes. Feed the UTF-8 path, one zero byte and the file contents with CRLF normalized to LF into a single SHA-256 digest.

| Input set | Files | SHA-256 |
| --- | ---: | --- |
| RTL only | 10 | `cab2c3c09c1d216864224f9ad5817a44b44b78521aa9f3ccf752ffc25f9a129b` |
| RTL, simulation and benches | 19 | `2872e2e30425db3d3b2ad99379734b856c8be6f8d51ed29d96deab2fe71b6c05` |
| Build, constraints, examples, RTL, simulation, software and benches | 49 | `51856ea5dda6f3ac904de636b070243134671cdecb03c38ce524939383427509` |
| Vivado IP package | 12 | `4f3f00d52a7400ad87d725bc2a17c271b9ffdad7702d56a7c028022f94f58318` |

These rows use whole-file SHA-256 with LF line endings.

| Evidence | SHA-256 |
| --- | --- |
| [Results of the 56 tests](regression_20270101.csv) | `3ae9f7d8aced645624adea51eb4a27a56ac51d4086f603f45d13773b9afe9f28` |
| [Results of the injected faults](faults_20270101.csv) | `266ed6b950baf380f28ac9ac126b15fd701f4de074dbfe8065e7b1c947ba2c13` |
| [Results of the adapter runs](nexys_a7_20261231.csv) | `b2df8ee1072c41c6f6411e343aafd0b5c172473ea3bc75edcfc83b5cc04391bc` |
| [Results of the example runs](examples_20270102.csv) | `3a9ae677025ba499938a5b60db8d2322f2ed2198bc6b291eb3a52f8d109a0f5e` |

## Package checks

| Check | Result |
| --- | --- |
| File integrity | All 82 listed files matched the manifest. |
| Quick and full Questa regressions | Passed with zero errors and warnings. All 56 tests ran in full mode. |
| Full Vivado XSim regression | Passed, with the same tests and check counts as Questa. |
| Fault detection | The benches rejected all 42 RTL copies with one injected fault each. See the [verification report](verification.md#injected-rtl-faults). |
| C driver | The host test passed with 669 checks in C99 and C11 without a compiler warning. |
| MicroBlaze firmware | The compiled firmware passed in Vivado XSim at 1 Mbit/s, with the bus inside the FPGA and with two modeled transceivers. |
| Host script self-test | Passed. |

## IP Catalog package

The IP carries byte copies of the VHDL in `rtl/` and of the constraint file. The catalog entry was instantiated, synthesized, placed and routed out of context for one part in each listed family. The clocks were 100 MHz for the bus and 24 MHz for CAN, with four-frame FIFOs and four acceptance filters. The constraints were read after the clocks and in implementation only. Each run ended without a critical warning and passed the [clock crossing audit](timing.md#clock-crossings).

| Family | Part | LUTs | Registers | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 2,693 | 3,070 | +1.246 | +0.073 |
| Zynq-7000 | `xc7z020clg484-1` | 2,690 | 3,070 | +1.517 | +0.072 |
| Spartan-7 | `xc7s50csga324-1` | 2,688 | 3,070 | +1.023 | +0.076 |
| Kintex-7 | `xc7k70tfbv676-1` | 2,691 | 3,070 | +3.151 | +0.051 |
| Virtex-7 | `xc7vx485tffg1157-1` | 2,691 | 3,070 | +3.764 | +0.040 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 2,661 | 3,069 | +3.697 | +0.053 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 2,660 | 3,069 | +5.473 | +0.037 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 2,659 | 3,069 | +5.275 | +0.012 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 2,662 | 3,069 | +5.075 | +0.033 |

The default configuration, with two-frame FIFOs and no filters, was checked on `xc7a100tcsg324-1`. It used 1,928 LUTs and 1,740 registers, with +0.687 ns setup and +0.028 ns hold slack. It has 14 crossing groups in place of 15, because synthesis removes the filter update.

The configuration dialog accepted five valid parameter sets. It rejected eleven invalid values for the number of filters, the FIFO depths, the address width and the data width.

The IP was also placed in a Vivado block design behind an AMD SmartConnect with a JTAG master. The design validated, with separate bus and CAN clocks and a level interrupt. Vivado assigned a range of 4 KB. With the default address width of 8 the registers repeat inside this range. Set the width to 12 to receive DECERR above the first 256 bytes. This block design was not simulated or implemented. The MicroBlaze example uses two instances of the IP in a block design that was simulated, implemented and run on a board.

These runs contain the controller alone. They cover paths between registers and exclude paths through the ports, so slack in a complete design will differ. They make no claim about hardware behavior.

## Board images

| Design | Bitstream SHA-256 |
| --- | --- |
| Native | `7b8f290f70f7fdeeb43e3b4f70fdcbba3b869a41baf06d48c166f84ce7c6551a` |
| AXI4-Lite | `012311e445660fa5fcf44d03ce56bee000e691c7aa6270858009c3147cbef568` |
| MicroBlaze with firmware | `3dfc02a8b83de4203feb39d4f85ff9d7fb8b16e9a7467170f26d3e26518356f7` |

The .bit header contains the build time, so a new build has a different digest. These images ran on the board in the [test of the supplied examples](validation.md#supplied-examples). The images of the adapter test have their own [list](validation.md#images).

## Procedure

Run these commands in the root of the extracted customer package. Use Vivado 2023.2, Vitis 2023.2, Python 3 and QuestaSim 10.7c with vcover. Either simulator can run the regression. Run the strict package check before creating files.

```powershell
python -I -B verify_package.py --strict
vivado -mode batch -source sim/xsim.tcl
vsim -c -do "do sim/run.do full"
vivado -mode batch -source build/ooc.tcl
vivado -mode batch -source build/nexys.tcl -tclargs native
vivado -mode batch -source build/nexys.tcl -tclargs axi
python build/microblaze.py --simulate
python examples/validate.py --self-test
```

`vivado -mode batch -source build/ooc.tcl -tclargs fmax 120` repeats one step of the [maximum clock search](timing.md#native-maximum-clock) with the clock in MHz. A passing build does not program hardware.
