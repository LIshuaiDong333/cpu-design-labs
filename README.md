# CPU Design Labs

Vivado projects and Verilog sources for digital design experiments.

## From RTL to simulation

| Start here | What to look for |
| --- | --- |
| [Flowing-light circuit](./Vivado_exp/project_1/project_1.srcs/sources_1/new/flowing_water_lights.v) | Begin with the Verilog for the LED sequence. |
| [First testbench](./Vivado_exp/project_1/project_1.srcs/sim_1/new/testbench.v) | Read the stimulus alongside the circuit it exercises. |
| [Second testbench](./Vivado_exp/project_2/project_2.srcs/sim_1/new/ex1_tb.v) | Compare the stimulus used for the second design. |

## Repository layout

- `Vivado_exp/project_1`: flowing-water LED design and testbench.
- `Vivado_exp/project_2`: `ex1_block` design and testbench.

Open the `.xpr` files with a compatible Vivado installation. Source references use Vivado project variables. Simulation results, caches, logs, and compiled output are excluded and must be regenerated. No XDC constraint files were present in the supplied source directories.

## Publication scope

This is a reviewed export of local coursework. Word/PDF reports, archives, credentials, personal submission names, build output, and old Git history are excluded. Upstream attribution and license files are retained where supplied.

The root `.gitignore` uses an explicit file allowlist. Review new files for personal information before adding them. Some experiments depend on their original course framework or external development tools.
