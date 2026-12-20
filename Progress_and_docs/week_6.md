# Week 6
## Task Completed
1. Multiple Strands N=1(single strand) , 100 strands having same identical parameters.
2. Single and multiple strands (2 strands) having a high peak heating rate.
3. Two strands having half volumes (Performed for Simultaneous heating & Sequential heating).
4. Unequal Pulse Duration with 500s waiting time.
5. Unequal Pulse duration with Unequal Waiting time with simultaneous heating.
6. Unequal Pulse duration with Unequal Waiting time with sequential heating.

## Multiple Strands Experiment.
**Experiment Of Multiple Strands (N=1, 100 strands) with identical parameters.**  
**Single Strands Experiment**  
In this experiment, i first choose a single strand of half-length 40 mm, having a width of 1.0 Mm with background energy of 3.5*10^-5 cm^-3. \
The Parameters are: <br>
- Number of strands    : 1 <br>
- Heating mode         : Simultaneous<br>
- Half-length          : 40.0 Mm<br>
- Strand width         : 1.0 Mm<br>
- Single-strand area   : 7.854e+15 $\text{cm}^2$<br>
- Total area           : 7.854e+15 $\text{cm}^2$<br>
- Single-strand volume : 6.283e+25 $\text{cm}^3$<br>
- Total volume         : 6.283e+25 $\text{cm}^3$<br>
- Background heating: 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$<br>
- Pulse shape          : Triangular<br>
- First pulse start: 0.0 s<br>
- Pulse duration       : 500.0 s<br>
- Final heating end: 500.0 s<br>
- Peak heating rate: 0.04 $\text{erg cm}^{-3} \text{s}^{-1}$<br>
- Heating partition: 1.0<br>
- Simulation time: 5000 s<br>

<img width="1011" height="911" alt="single_strands_identical_parameter_low_heating" src="https://github.com/user-attachments/assets/885e710b-21b7-4081-8cfb-9bf8c80d80fd" />

**Heating energy**<br>
- Excess energy density: 10.000 $\text{erg cm}^{-3}$<br>
- Background energy density: 0.175 $\text{erg cm}^{-3}$<br>
- Total energy density: 10.175 erg $\text{cm}^{-3}$<br>
- Total excess energy       : 6.283e+26 erg<br>
- Background total energy: 1.100e+25 erg<br>
- Total heating input       : 6.393e+26 erg<br>

**Temperature, Emission Measure, density and GOES Irradiance results are:**
![Combine single strand](plots_figures/Week6/multiple_strands_experiment/single_strands_identical_parameter_low_heating.png)

- Maximum Temperature: 8.240 MK<br>
- Temperature peak time: 259.0 s (4.32 min)<br>
- Maximum mean density : 4.066e+09 $\text{cm}^{-3}$<br>
- Density peak time    : 1018.0 s (16.97 min)<br>
- Peak total volume EM : 8.622e+44 $\text{cm}^{-3}$<br>
- Time of peak EM      : 1018.0 s (16.97 min)<br>
- Peak XRS-A flux      : 2.832e-11 W $\text{m}^{-2}$<br>
- XRS-A peak time      : 336.0 s (5.60 min)<br>
- Peak XRS-B flux      : 5.550e-10 W $\text{m}^{-2}$<br>
- XRS-B peak time      : 408.0 s (6.80 min)<br>
**Multiple Strand Experiment**
Number of Strands = 100 with identical parameter. <br>
![100 strands ](plots_figures/Week6/multiple_strands_experiment/100_strands_identical_parameter_low_heating.png)
peak GOES class: A5.55 <br>
bundles like this (100 strands) needed for an M1 flare: 180.18.<br>

- Total are : 7.854e17  $\text{cm}^{2}$. <br>
- Total Volume : 6.283 e27 $\text{cm}^{3}$ <br>
![Combine 100 strands](plots_figures/Week6/multiple_strands_experiment/combine_100_strands_identical_parameter_low_heating.png)

**The resulted Temperature, Emission measure, Density , GOES irradiance are:**<br>
**Heating Energy**
- Excess energy density     : 10.000 $\text{erg cm}^{-3}$<br>
- Background energy density : 0.175 $\text{erg cm}^{-3}$<br>
- Total energy density      : 10.175 $\text{erg cm}^{-3}$<br>
- Total excess energy       : 6.283e+28 erg <br>
- Background total energy   : 1.100e+27 erg<br>
- Total heating input       : 6.393e+28 erg<br>

**Result of  Temperature, Density, Emission measure, GOES Irradiance calculated by EBTEL++ are:**<br>

- Maximum Temperature: 8.240 MK<br>
Temperature peak time: 259.0 s (4.32 min)<br>

- Maximum mean density : 4.066e+09 $\text{cm}^{-3}$<br>
Density peak time    : 1018.0 s (16.97 min)<br>

- Peak total volume EM : 8.622e+46 $\text{cm}^{-3}$<br>
Time of peak EM      : 1018.0 s (16.97 min)<br>

- Peak XRS-A flux      : 2.832e-09 W $\text{m}^{-2}$<br>
XRS-A peak time      : 336.0 s (5.60 min)<br>

- Peak XRS-B flux      : 5.550e-08 W $\text{m}^{-2}$<br>
XRS-B peak time      : 408.0 s (6.80 min)<br>
**GOES Inversion for the 100 strands**
![Inversion](plots_figures/Week6/multiple_strands_experiment/100_identical_parameter_GOES_Inversion.png)

largest difference in T:  1.9e-06<br>
largest difference in EM: 4.3e-06<br>

**Experiment 3:Multiple strand for High Peak heating rate (8.3 erg cm^-3^ s^-1^) with identical length , width.**<br>
The Parameters are:<br>
- Number of strands    : 1
- Heating mode         : Simultaneous
- Half-length          : 40.0 Mm
- Strand width         : 1.0 Mm
- Single-strand area   : 7.854e+15 cm2
- Total area           : 7.854e+15 cm2
- Single-strand volume : 6.283e+25 cm3
- Total volume         : 6.283e+25 cm3
- Background heating   : 3.50e-05 erg cm^-3 s^-1
- Pulse shape          : Triangular
- First pulse start    : 0.0 s
- Pulse duration       : 500.0 s
- Final heating end    : 500.0 s
- Peak heating rate    : 8.3 erg cm^-3^ s^-1^
- Heating partition    : 1.0
- Simulation time: 5000 s

![high heating](plots_figures/Week6/multiple_strands_experiment/single_strands_identical_parameter_low_heating.png)
peak GOES class: C4.47 <br>
bundles like this (1 strands) needed for an M1 flare: 2.24<br>
**HEATING ENERGY**<br>
- Excess energy density     : 2075.000 erg cm^-3
- Background energy density : 0.175 erg cm^-3
- Total energy density      : 2075.175 erg cm^-3
- Total excess energy       : 1.304e+29 erg
- Background total energy   : 1.100e+25 erg
- Total heating input       : 1.304e+29 erg

**The temperature, Density, Emission Measurer , GOES Irradiance are:**
![Combine plots](plots_figures/Week6/multiple_strands_experiment/combine_single_strands_identical_parameter_low_heating.png)
- Maximum Temperature: 37.745 MK
Temperature peak time: 270.0 s (4.50 min)<br>

- Maximum mean density : 1.471e+11 $\text{cm}^{-3}$<br>
Density peak time    : 700.0 s (11.67 min)

- Peak total volume EM : 1.128e+48 $\text{cm}^{-3}$<br>
Time of peak EM      : 700.0 s (11.67 min)

- Peak XRS-A flux      : 2.881e-06 W $\text{m}^{-2}$<br>
XRS-A peak time      : 470.0 s (7.83 min)<br>

- Peak XRS-B flux      : 4.468e-06 W $]text{m}^{-2}$<br>
XRS-B peak time      : 515.0 s (8.58 min)<br>

**Multiple Strand , N=3, I  am choosing 3 strand to make a M class flare as the result provided above.**<br>
The Parameters are:<br>
- Number of strands    : 3
- Heating mode         : Simultaneous
- Half-length          : 40.0 Mm
- Strand width         : 1.0 Mm
- Single-strand area   : 7.854e+15 cm2
- Total area           : 2.356e+16 cm2
- Single-strand volume : 6.283e+25 cm3
- Total volume         : 1.885e+26 cm3
- Background heating   : 3.50e-05 erg cm^-3 s^-1
- Pulse shape          : Triangular
- First pulse start    : 0.0 s
- Pulse duration       : 500.0 s
- Final heating end    : 500.0 s
- Peak heating rate    : 8.3 erg cm^-3^ s^-1^
- Heating partition    : 1.0
- Simulation time: 5000 s
![multiple high peak heating rate](plots_figures/Week6/multiple_strands_experiment/high_heating_simultaneous_500s/Multiple_high_peak_heating_rate_8.3.png)
peak GOES class: **M1.34**
![](plots_figures/Week6/multiple_strands_experiment/high_heating_simultaneous_500s/combine_multiple_strands_identical_parameter_8.3_high_heating.png)
Maximum Temperature: 37.745 MK<br>
Temperature peak time: 270.0 s (4.50 min)<br>

**MEAN STRAND DENSITY**
Maximum mean density : 1.471e+11 $\text{cm}^{-3}$<br>
Density peak time    : 700.0 s (11.67 min)<br>

**TOTAL VOLUME EMISSION MEASURE**
Peak total volume EM : 3.384e+48 $\text{cm}^{-3}$<br>
Time of peak EM      : 700.0 s (11.67 min)<br>

**GOES XRS-A (TOTAL)**
Peak XRS-A flux      : 8.644e-06 W \text{m}^{-2}$<br>
XRS-A peak time      : 470.0 s (7.83 min)<br>

**GOES XRS-B (TOTAL)**
Peak XRS-B flux      : 1.340e-05 W $\text{m}^{-2}$<br>
XRS-B peak time      : 515.0 s (8.58 min)<br>

**GOES Inversion**<br>
![](plots_figures/Week6/multiple_strands_experiment/high_heating_simultaneous_500s/high_goews_inversion_Multiple_strand_high_peak_heating_rate_8.3.png)<br>

largest difference in T:  1.9e-06<br>
largest difference in EM: 5.6e-06<br>

The largest difference in Temperature is 0.0009% & the largest difference inn Emission measure is 0.000565.

**Experiment 4: Two strands having Half volume heated simultaneously.**<br>

The experiment are two:<br>
1. experiment 4a: both strand having half volume but simultaneous heating.
2. Experiment 4b: Both strand having half volume but different heating time.

**Experiment 4a: Both Strand having half volume with simultaneous heating**<br>
 The parameters are same ,<br>
- Number of strands    : 2
- Heating mode         : Simultaneous
- Half-length          : 40.0 Mm
- Original loop width  : 1.000 Mm
- **Each strand width    : 0.7071 Mm**
- Background heating   : 3.50e-05 erg cm^-3 s^-1 
- Pulse shape          : Triangular
- Strand start times   : [0. 0.] s
- Pulse duration       : 500.0 s
- Final heating end    : 500.0 s
- Peak heating rate    : 8.30e+00 erg cm^-3 s^-1
- Heating partition    : 1.0

**Each Strand area: 3.927e15 $\text{cm}^{2}$** <br>
**Each Strand Volume: 3.142e25  $\text{cm}^{3}$**<br>
**Total area: 7.854e15 $\text{cm}^{2}$**<br>
**Total Volume: 6.283e25 $\text{cm}^{3}$**<br>
**total excess heating energy = 1.304e+29 erg**<br>

![half volume simultaneous heating](plots_figures/Week6/multiple_strands_experiment/2_stand_half_volume/Strand_half_volume_simulataneous_heating.png)

--- HEATING ENERGY ---
Excess energy density     : 2075.000 $\text{erg cm}^{-3}$<br>
Background energy density : 0.175 $\text{erg cm}^{-3}$<br>
Total energy density      : 2075.175 $\text{erg cm}^{-3}$<br>
**Total excess energy       : 1.304e+29 erg**<br>
Background total energy   : 1.100e+25 erg<br>
Total heating input       : 1.304e+29 erg<br>

Maximum Temperature: 37.745 MK<br>
Temperature peak time: 270.0 s (4.50 min)<br>

**MEAN STRAND DENSITY**<br>
Maximum mean density : 1.471e+11 $\text{cm}^{-3}$<br>
Density peak time    : 700.0 s (11.67 min)<br>

**TOTAL VOLUME EMISSION MEASURE**<br>
Peak total volume EM : 1.128e+48 $\text{cm}^{-3}$<br>
Time of peak EM      : 700.0 s (11.67 min)<br>

**GOES XRS-A (TOTAL)**<br>
Peak XRS-A flux      : 2.881e-06 W $\text{m}^{-2}$<br>
XRS-A peak time      : 470.0 s (7.83 min)<br>

**GOES XRS-B (TOTAL)**<br>
Peak XRS-B flux      : 4.468e-06 W $\text{m}^{-2}$<br>
XRS-B peak time      : 515.0 s (8.58 min)<br>

**Experiment 4B: 2 strand have half Volume and sequential heating.**<br>
Parameters:<br>
 strand 1 heating : 0s-500s<br>
 Strand 2 heating : 500s-1000s<br>
- Number of strands    : 2
- Heating mode         : Sequentially Heated
- Half-length          : 40.0 Mm
- Original loop width  : 1.000 Mm
- Each strand width    : 0.7071 Mm
- Single-strand area   : 3.927e+15 $\text{cm}^2$
- Total area           : 7.854e+15 $\text{cm}^2$
- Single-strand volume : 3.142e+25 $\text{cm}^3$
- Total volume         : 6.283e+25 $\text{cm}^3$
- Background heating   : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$
- Pulse shape          : Triangular
- Strand start times   : [  0. 500.] s
- Stagger window       : 500.0 s
- Pulse duration       : 500.0 s (per strand)
- Final heating end    : 1000.0 s
- Peak heating rate    : 8.30e+00 $\text{erg cm}^{-3} \text{s}^{-1}$ (per strand)
- Heating partition    : 1.0
Here the width is 0.7071Mm and pulsing heating time are 0s and 500s , the rest parameters are same.

![](plots_figures/Week6/multiple_strands_experiment/2_stand_half_volume/Strand_half_volume_distributed_heating_t_em_flux.png)

peak GOES class: C3.67<br>
loops like this needed for an M1 flare: 2.73<br>
Here in the sequential heating, the GOES class is less (C3.67) <br>


- **HEATING ENERGY**
Excess energy density (per strand) : 2075.000 erg cm^-3
Background energy density (5000 s analysis interval)   : 0.175 erg cm^-3
Total energy density (5000 s analysis interval) : 2075.175 erg cm^-3
Total excess energy (both strands): 1.304e+29 erg
Background energy (5000 s analysis interval): 1.100e+25 erg
Total heating input (5000 s analysis interval): 1.304e+29 erg
![](plots_figures/Week6/multiple_strands_experiment/2_stand_half_volume/Strand_half_volume_distributed_heating.png)
- **Temperature**
Maximum EM-weighted T: 37.745 MK<br>
Temperature peak time: 270.0 s (4.50 min)<br>

- **MEAN STRAND DENSITY**
Maximum mean density : 1.393e+11$\text{cm}^{-3}$<br>
Density peak time    : 1040.0 s (17.33 min)<br>

- **TOTAL VOLUME EMISSION MEASURE**<br>
Peak total volume EM : 1.013e+48 $\text{cm}^{-3}$<br>
Time of peak EM      : 1050.0 s (17.50 min)<br>

- **GOES XRS-A (TOTAL)**
Peak XRS-A flux      : 1.902e-06 $\text{W m}^{-2}$<br>
XRS-A peak time      : 936.0 s (15.60 min)<br>

- **GOES XRS-B (TOTAL)**
Peak XRS-B flux      : 3.665e-06 W $\text{m}^{-2}$<br>
XRS-B peak time      : 969.0 s (16.15 min)<br>

**Github link:** [notebooks/week6/multiple_strand_identical_parameter.ipynb](https://github.com/Ankansol/Testing-flare-Heating-History-with-GOES-EBTEL-/blob/main/notebooks/week6/multiple_strand_identical_parameter.ipynb)

## Different Pulse Experiment
**Experiment 5: Unequal Pulse Duration with 500s waiting time**<br>
The waiting time is same for the three pulse 500s , but each pulse are of different duration , which is 300s, 700s, 500s . the combine pulse duration is still 1500s. <br>
- Pulse duration: 300s, 700s, 500s.
- Pulse start time: 0s, 800s , 2000s.
- Half-length          : 40.0 Mm
- Assumed width        : 1.0 Mm
- Cross-sectional area : 7.854e+15 $\text{cm}^2$
- Loop volume          : 6.283e+25 $\text{cm}^3$
- Background heating   : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$
- Pulse shape          : Triangular
- Pulse start times    : [0, 800, 2000] s
- Pulse durations      : [300, 700, 500] s
- Pulse end times      : [300, 1500, 2500] s
- Peak heating rate    : 2.76667e+00 $\text{erg cm}^{-3} \text{s}^{-1}$
- Heating partition    : 1.0
- simulation time: 15000s
![](plots_figures/Week6/different_Pulse_durations/Different_pulse_same_waiting_Temp_em_xrs.png)
peak GOES class: C1.51<br>
loops like this needed for an M1 flare: 7<br>

![](plots_figures/Week6/different_Pulse_durations/Different_pulse_same_waiting_combine_plot.png)

**KEY RESULT**<br>
Excess energy density      : 2075.000 erg cm^-3<br>
Background energy density  : 0.525 erg cm^-3<br>
Total energy density       : 2075.525 erg cm^-3<br>
Total excess energy        : 1.304e+29 erg<br>
Background total energy    : 3.297e+25 erg<br>
Total heating input        : 1.304e+29 erg<br>
<br>
**---OVERALL TEMPERATURE ---**<br>
Maximum temperature  : 27.211 MK<br>
Temperature peak time: 160.0 s (2.67 min)<br>

**--- OVERALL DENSITY ---**<br>
Initial density      : 2.059e+08 cm^-3<br>
Maximum density      : 9.191e+10 cm^-3<br>
Density peak time    : 1650.0 s (27.50 min)<br>
Final density        : 2.053e+08 cm^-3<br>

**--- OVERALL VOLUME EMISSION MEASURE ---**<br>
Peak volume EM       : 4.406e+47 cm^-3<br>
Time of peak EM      : 1650.0 s (27.50 min)<br>

**--- OVERALL GOES XRS-A ---**<br>
Peak XRS-A flux      : 7.697e-07 W m^-2<br>
XRS-A peak time      : 1393.5 s (23.22 min)<br>

**--- OVERALL GOES XRS-B ---**<br>
Peak XRS-B flux      : 1.506e-06 W m^-2<br>
XRS-B peak time      : 1463.5 s (24.39 min)<br>

**INDIVIDUAL PULSE RESPONSE PEAKS**<br>
**--- Pulse 1 (0–300 s; window 0–800 s) ---**<br>
**TEMPERATURE**<br>
  Peak temperature     : 27.211 MK<br>
  Temperature peak time: 160.0 s (2.67 min)<br>
**DENSITY**<br>
  Peak density         : 4.958e+10 cm^-3<br>
  Density peak time    : 560.0 s (9.33 min)<br>
**VOLUME EMISSION MEASURE**<br>
  Peak volume EM       : 1.282e+47 cm^-3<br>
  EM peak time         : 560.0 s (9.33 min)<br>
**GOES XRS-A**<br>
  Peak XRS-A flux      : 1.594e-07 W m^-2<br>
  XRS-A peak time      : 260.0 s (4.33 min)<br>
**GOES XRS-B**<br>
  Peak XRS-B flux      : 3.705e-07 W m^-2<br>
  XRS-B peak time      : 400.0 s (6.67 min)<br>

**--- Pulse 2 (800–1500 s; window 800–2000 s) ---**<br>
**TEMPERATURE**<br>
  Peak temperature     : 26.660 MK<br>
  Temperature peak time: 1223.5 s (20.39 min)<br>
**DENSITY**<br>
  Peak density         : 9.191e+10 cm^-3<br>
  Density peak time    : 1650.0 s (27.50 min)<br>
**VOLUME EMISSION MEASURE**<br>
  Peak volume EM       : 4.406e+47 cm^-3<br>
  EM peak time         : 1650.0 s (27.50 min)<br>
**GOES XRS-A**<br>
  Peak XRS-A flux      : 7.697e-07 W m^-2<br>
  XRS-A peak time      : 1393.5 s (23.22 min)<br>
**GOES XRS-B**<br>
  Peak XRS-B flux      : 1.506e-06 W m^-2<br>
  XRS-B peak time      : 1463.5 s (24.39 min)<br>

**--- Pulse 3 (2000–2500 s; window 2000–end) ---**<br>
**TEMPERATURE**<br>
  Peak temperature     : 22.659 MK<br>
  Temperature peak time: 2370.0 s (39.50 min)<br>
**DENSITY**<br>
  Peak density         : 8.868e+10 cm^-3<br>
  Density peak time    : 2630.0 s (43.83 min)<br>
**VOLUME EMISSION MEASURE**<br>
  Peak volume EM       : 4.101e+47 cm^-3<br>
  EM peak time         : 2630.0 s (43.83 min)<br>
**GOES XRS-A**<br>
  Peak XRS-A flux      : 6.533e-07 W m^-2<br>
  XRS-A peak time      : 2410.0 s (40.17 min)<br>
**GOES XRS-B**<br>
  Peak XRS-B flux      : 1.380e-06 W m^-2<br>
  XRS-B peak time      : 2450.0 s (40.83 min)<br>

**GOES Inversion**
![](plots_figures/Week6/different_Pulse_durations/Different_pulse_same_waiting_GOES_Inversion.png)
largest difference in T:  1.7e-06
largest difference in EM: 3.9e-06

**Experiment 2: Unequal Pulse duration with Unequal Waiting time.**

here , in this experiment we take one short waiting time (200s) and one long waiting time (1500s). The pulse duration is 300s, 700s, 500s.<br>
**Parameters**
- Half-length          : 40.0 Mm
- Assumed width        : 1.0 Mm
- Cross-sectional area : 7.854e+15 cm2
- Loop volume          : 6.283e+25 cm3
- Background heating   : 3.50e-05 erg cm^-3 s^-1
- Pulse shape          : Triangular
- **Pulse durations      : [300, 700, 500] s**
- **Waiting times        : [200, 1500] s**
- **Pulse start times    : [0, 500, 2700] s**
- **Pulse end times      : [300, 1200, 3200] s**
- Peak heating rate    : 8.30000e+00 erg cm^-3 s^-1
- Heating partition    : 1.0
- Simulation end time  : 14991.6 s
- Simulation duration  : 14991.6 s
- End of final heating : 3200.0 s

![unequal_Pulse_unequal_waiting_short_long_temp_xrs_em](plots_figures/Week6/different_Pulse_durations/unequal_Pulse_unequal_waiting_short_long_temp_xrs_em.png)


**Heating**
Pulse energy densities = [1245.0, 2905.0000000000005, 2075.0] $\text{erg cm}^{-3}$<br>
Total energy density   = 6225.0 erg $\text{cm}^{-3}$ <br>
Area = 7.854e+15 $\text{cm}^{2}$, <br>
Volume = 6.283e+25 $\text{cm}^{3}$<br>
Total excess heating energy = 3.911e+29 erg<br>

peak GOES class: C1.65<br>
loops like this needed for an M1 flare: 6.07<br>
The GOES class is slightly higher compare to unequal pulse and equal waiting time(C1.51).<br>

![unequal_Pulse_unequal_waiting_short_long_combine](plots_figures/Week6/different_Pulse_durations/unequal_Pulse_unequal_waiting_short_long_combine.png)

