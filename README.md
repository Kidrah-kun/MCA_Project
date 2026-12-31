# Instruction and data memory hierarchy

A Verilog model of a split L1 cache subsystem. Two CPU-facing caches share one memory interface, so simultaneous misses require arbitration. This team project examines the resulting stalls, replacement behavior and write propagation.

[Project report](docs/report/Report_MCA_Project.pdf) · [Report source](docs/report/IEEE_Report.md) · [Dashboard source](dashboard.html) · [Demo video](https://drive.google.com/drive/folders/13wDg54vxgfju63n7lJU5kTT4DHws4Adr?usp=sharing)

## Design

The [top-level module](src/memory_hierarchy_top.v) connects two direct-mapped caches to a [three-state controller](src/cache_controller.v) and [main memory](src/main_memory.v). The default eight-line design divides each 8-bit address into a 3-bit tag, 3-bit index and 2-bit offset.

| Request | Behavior |
| --- | --- |
| Instruction read | The [instruction cache](src/l1_icache.v) returns a hit in one cycle and stalls on a miss. |
| Data write | The [data cache](src/l1_dcache.v) uses a write-through policy. |
| Simultaneous misses | The controller serves the data cache first, then handles the pending instruction request. |

## Reproduce the simulation

Install Icarus Verilog so that `iverilog` and `vvp` are on your path. Run the following command from the repository root.

```sh
bash run_tests.sh
```

| Testbench | Observed result | Waveform |
| --- | --- | --- |
| [Baseline integration](testbench/memory_hierarchy_tb.v) | 7 passed, 0 failed | `sim/waveforms/dump.vcd` |
| [End-to-end verification](testbench/memory_hierarchy_e2e_tb.v) | 34 passed, 0 failed | `sim/waveforms/e2e_dump.vcd` |

Open the VCD files in GTKWave to compare request, stall and memory-ready signals. The [dashboard](dashboard.html) can also be opened locally in a browser.

## Team and responsibilities

| Name | GitHub | Role & Primary Module |
|------|--------|-----------------------|
| Hardik Hathwal | [@Kidrah-kun](https://github.com/Kidrah-kun) | Lead, L1 Instruction Cache (`l1_icache.v`), Interactive Dashboard (`dashboard.html`), IEEE Report |
| Kabir Sharma | [@Kabir-glitch](https://github.com/Kabir-glitch) | L1 Data Cache (`l1_dcache.v`) & Write-Through Policy |
| Abhinav Choudhary | [@AbhinavChoudhary](https://github.com/AbhinavChoudhary) | Cache Controller & Priority Arbiter FSM (`cache_controller.v`) |
| Akshith Kumar | [@AkshithKumar](https://github.com/AkshithKumar) | DRAM Controller (`main_memory.v`) & Top-Level (`memory_hierarchy_top.v`) |
| Ayush Tiwari | [@AyushTiwari](https://github.com/AyushTiwari) | Verification Testbench & Simulation (`memory_hierarchy_tb.v`) |
