# CAN reproducibility

All results in these reports were measured on the version 1.0.0 design on 31 December 2026, with QuestaSim 10.7c, Vivado 2023.2 and Python 3.11 on a Windows workstation. None of them comes from the engineering preview.

## Inputs

For each group, sort the relative file paths in ascending order with forward slashes. Feed the UTF-8 path, one zero byte and the file contents with CRLF normalized to LF into a single SHA-256 digest.

| Input set | Files | SHA-256 |
| --- | ---: | --- |
| RTL only | 10 | `cab2c3c09c1d216864224f9ad5817a44b44b78521aa9f3ccf752ffc25f9a129b` |
| RTL, simulation and benches | 18 | `96edb6774fe879e5026f9c5effe0daac940e51939cce6354ecdb78a5d5a92e98` |
| Build, constraints, examples, RTL, simulation, software and benches | 39 | `b0f26f3c869a03ad8393a09801870daee45446b8ea8e377ac984e5cd5b378c82` |
| Vivado IP package | 12 | `f5a33219a458070e6717c1c0b94b0d3acb2dc513eb5a9b3fa4f32af81e05a8bc` |

These rows use whole-file SHA-256 with LF line endings.

| Evidence | SHA-256 |
| --- | --- |
| [Results of the 56 tests](regression_20261231.csv) | `3ae9f7d8aced645624adea51eb4a27a56ac51d4086f603f45d13773b9afe9f28` |
| [Results of the injected faults](faults_20261231.csv) | `8013b69312da3025ae87a504726464e88512e39c2c53089d8f66d3fdbf29eeee` |
| [Results of the hardware runs](nexys_a7_20261231.csv) | `b2df8ee1072c41c6f6411e343aafd0b5c172473ea3bc75edcfc83b5cc04391bc` |

## Package checks

| Check | Result |
| --- | --- |
| File integrity | All 71 listed files matched the manifest. |
| Quick and full Questa regressions | Passed with zero errors and warnings. All 56 tests ran in full mode. |
| Full Vivado XSim regression | Passed, with the same tests and check counts as Questa. |
| Fault detection | The benches rejected all 42 RTL copies with one injected fault each. See the [verification report](verification.md#injected-rtl-faults). |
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

The IP was also placed in a Vivado block design behind an AMD SmartConnect with a JTAG master. The design validated, with separate bus and CAN clocks and a level interrupt. Vivado assigned a range of 4 KB. With the default address width of 8 the registers repeat inside this range. Set the width to 12 to receive DECERR above the first 256 bytes. This block design was not simulated or implemented.

These runs contain the controller alone. They cover paths between registers and exclude paths through the ports, so slack in a complete design will differ. They make no claim about hardware behavior.

## Board images

| Design | Bitstream SHA-256 |
| --- | --- |
| Native | `5baaef31f7b3563e06432a098b95bee8b81c6a84a3bb1bdf27445ba9ba0de189` |
| AXI4-Lite | `df2b96af3adf6f50bf544b33fee5cc015859e516cc9759444da1806940c6ca2e` |

The .bit header contains the build time, so a new build has a different digest. These two images have not been loaded into a board. The [validation report](validation.md#images) lists the images of the hardware test.

## Procedure

Run these commands in the root of the extracted customer package. Use Vivado 2023.2, Python 3 and QuestaSim 10.7c with vcover. Either simulator can run the regression. Run the strict package check before creating files.

```powershell
python -I -B verify_package.py --strict
vivado -mode batch -source sim/xsim.tcl
vsim -c -do "do sim/run.do full"
vivado -mode batch -source build/ooc.tcl
vivado -mode batch -source build/nexys.tcl -tclargs native
vivado -mode batch -source build/nexys.tcl -tclargs axi
python examples/validate.py --self-test
```

`vivado -mode batch -source build/ooc.tcl -tclargs fmax 120` repeats one step of the [maximum clock search](timing.md#native-maximum-clock) with the clock in MHz. A passing build does not program hardware.
