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

![high heating](Progress_and_docs/plots_figures/Week6/multiple_strands_experiment/single_strands_identical_parameter_low_heating.png)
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
![](plots_figures/Week6/multiple_strands_experiment/high_heating_simultaneous_500s/high_goews_inversion_Multiple_strand_high_peak_heating_rate_8.3.png)
largest difference in T:  1.9e-06<br>
largest difference in EM: 5.6e-06<br>

The largest difference in Temperature is 0.0009% & the largest difference inn Emission measure is 0.000565.

**Experiment 4: Two strands having Half volume heated simultaneously.**<br>