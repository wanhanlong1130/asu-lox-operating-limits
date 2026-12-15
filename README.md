# Liquid oxygen coproduction in cryogenic air separation

[中文说明](README.zh-CN.md) · [Download all data](https://github.com/wanhanlong1130/asu-lox-operating-limits/archive/refs/heads/main.zip)

Data for *Argon retention and the operating limits of liquid oxygen coproduction in cryogenic air separation*.

| Folder | Contents |
|---|---|
| [raw](raw/) | Selected observations transcribed from published sources, in the units listed below |
| [simulation](simulation/) | Original numerical outputs for 612 design cases and four finer withdrawal grids |
| [figures](figures/) | Numerical series for Figs. 2–9. Fig. 1 is a process schematic. |
| [tables](tables/) | Tables 1–8 at the precision displayed in the manuscript |

All files are UTF-8 CSVs. Empty fields indicate unavailable or inapplicable values. Table entries retain the displayed rounding, so differences calculated from displayed values may vary from those calculated before rounding.

## Source records

| File | Source and units |
|---|---|
| [Industrial streams](raw/industrial_streams.csv) | [Wang and Zhang](https://doi.org/10.17632/7n8wg2tpzv.1). Ten streams from one operating point. Nitrogen and oxygen are mole fractions. Table 1 calculates argon by difference. |
| [Phase equilibrium](raw/phase_equilibrium.csv) | [Ternary equilibrium measurements, Table 2](https://doi.org/10.1002/aic.690030114). Liquid (x) and vapour (y) mole fractions for oxygen (O), argon (A) and nitrogen (N). Texp is in K. |
| [Helium exchanger](raw/helium_exchanger.csv) | [Goyal et al., Tables 2–4](https://doi.org/10.1016/j.cryogenics.2016.12.005). Mass flows in g/s and temperatures in K. The two return streams in Table 4 are listed separately. |
| [Steelworks](raw/steelworks.csv) | [Zhongnan (SG), Table 7-1](https://www.sgss.com.cn/sgww/public/getImage/20230522/20230522111935013422.pdf) and [China Steel (CSC), Table 2](https://skoge.folk.ntnu.no/prost/proceedings/adconip-2014/pdf/SUBS41TO60/0051/0051_FI.pdf). Oxygen flows in equivalent Nm³/h. The CSC bounds describe one reported range. |
| [Oxygen vapour pressure](raw/oxygen_vapour_pressure.csv) | [Hoge](https://doi.org/10.6028/jres.044.029) and [Weber](https://doi.org/10.6028/jres.074A.011). Each row retains the reported pressure and its original unit. |

## Reading the simulations and plots

The [process example](https://doi.org/10.17632/458hp5vtcn.1) supplies the feed and nominal gas delivery specifications. The simulated double column has no argon recovery. Feed is 3,600 kmol/h of dry air. Oxygen-rich and nitrogen-rich gas deliveries are fixed at 575 and 2,725 kmol/h. The industrial outlet comparison and the simulated operating range refer to different systems.

In [coupled.csv](simulation/coupled.csv), each row is identified by LP stage count (n), HP and LP absolute pressures (ph and pl in bar), and net liquid oxygen withdrawal (draw in kmol/h). The four fine grids at 5.48 and 1.52 bar span 0–130 kmol/h in steps of 1 kmol/h and overlap the coarse grid.

| Field | Quantity |
|---|---|
| BO, BA, OHN | Bottom oxygen, bottom argon and overhead nitrogen mole fractions |
| DTcr, aux | Condenser–reboiler approach (K) and auxiliary cooling duty (kW) |
| endK, minK, tapK | Terminal minimum and full-profile minima for cold-end and shifted cooling (K) |
| ref, tap | Nominal feasibility flags for the two cooling arrangements. An entry of “ok” indicates a pass. |

Figs. 2–4 compare upper-column predictions and source data. L37 and V37 denote liquid and vapour feed assumptions at position 37. The difference unit pp means percentage points. Fig. 3 uses the reported outlet compositions as reference markers. The bottom argon reference in Fig. 4 is 2,350 ppm.

Figs. 5–8 use a minimum exchanger approach of 4.80 K. Shifted cooling supplies 5% of the auxiliary duty at 10% of recovered duty. In Fig. 8, the margin is the minimum approach minus 4.80 K, expressed in mK. Multiply the liquid-to-gaseous oxygen ratio by 575 kmol/h to obtain the model withdrawal. For SG, sum the medium- and low-pressure gaseous oxygen flows first. This scaling transfers a product ratio only.

In Fig. 9, pressure is normalised by 152 kPa. Temperature error is calculated minus reported saturation temperature.
