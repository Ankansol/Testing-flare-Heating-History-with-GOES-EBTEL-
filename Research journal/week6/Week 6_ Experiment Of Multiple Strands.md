---
title: 'Week 6: Experiment Of Multiple Strands'

---

# Week 6 : Experiment with Multiple Strands.
In this experiment i took multiple strand having mostly same identical parameters.
Experiments done:
1. Multiple Strands N=1(single strand) , 100 strands having same identical parameters.
2. Single and multiple strand(2 strands) having high peak heating rate.
3. Two strands having half volumes (Performed for Simultaneous heating & Sequential heating).

## Experiment  Of Multiple Strands (N=1, 100 strands) with identical parameters.
**Earlier we use single strand to get Emission measure, temperature, and density. but how will the temperature, em and density and irradiance look if same input parameters for the same pulse duration apply for a multiple strands?**

## Single Strands Experiment
In this experiment, i first choose a single strand of half length 40Mm , having width 1.0 Mm with background energy of 3.5*10^-5^ cm^-3^. 
The Parameters are:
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
- Peak heating rate    : 0.04 erg cm^-3^ s^-1^
- Heating partition    : 1.0
- Simulation time: 5000 s
<img width="1011" height="911" alt="single_strands_identical_parameter_low_heating" src="https://github.com/user-attachments/assets/3c7f54c4-fd60-4526-bdaa-42a37bd9c711" />

peak GOES class: A0.0555
bundles like this (1 strands) needed for an M1 flare: 18018.23.
Here the Single strand is giving A0.0555 class GOES Irradiance.

In this single strand, the maxima temperature, density , emission measure and GOES Irradiance are:

**Heating energy**
- Excess energy density     : 10.000 erg cm^-3
- Background energy density : 0.175 erg cm^-3
- Total energy density      : 10.175 erg cm^-3
- Total excess energy       : 6.283e+26 erg
- Background total energy   : 1.100e+25 erg
- Total heating input       : 6.393e+26 erg
- 
**Temperature , Emission Measure , density and GOES Irradiance results are:**
<img width="1111" height="1411" alt="combine_single_strands_identical_parameter_low_heating" src="https://github.com/user-attachments/assets/610b3c8c-b7ea-4296-a5ed-7b8b732762c7" />

- Maximum Temperature: 8.240 MK
- Temperature peak time: 259.0 s (4.32 min)
- Maximum mean density : 4.066e+09 cm^-3
- Density peak time    : 1018.0 s (16.97 min)
- Peak total volume EM : 8.622e+44 cm^-3
- Time of peak EM      : 1018.0 s (16.97 min)
- Peak XRS-A flux      : 2.832e-11 W m^-2
- XRS-A peak time      : 336.0 s (5.60 min)
- Peak XRS-B flux      : 5.550e-10 W m^-2
- XRS-B peak time      : 408.0 s (6.80 min)

## Multiple Strand Experiment
Here i would like to see the how will the result look for multiple strand having same simultaneous heating, same length and width and same identical parameters from above.
For this i begin with **N=100** strands , here its means we choose 100 strands of 40Mm half length with peak heating rate of 0.04 erg cm^-3^ s^-1^.
<img width="1011" height="911" alt="100_strands_identical_parameter_low_heating" src="https://github.com/user-attachments/assets/d3b3d9d9-c695-405d-9a08-4aaa656b3076" />

peak GOES class: A5.55
bundles like this (100 strands) needed for an M1 flare: 180.18.

- Total are : 7.854*10^17^  cm^2^.
- Total Volume : 6.283 * 10^27^ cm^3^

For 100 strands having the same parameters given to single strand, it gives A5.55 GOES class irradiance(compare to single strand which gives A0.055.basically for 100 strands its 100 times. )
<img width="1111" height="1411" alt="combine_100_strands_identical_parameter_low_heating" src="https://github.com/user-attachments/assets/d5577c85-06f1-4a89-b221-3c2108c57ae9" />


**The resulted Temperature, Emission measure, Density , GOES irradiance are:**
**Heating Energy**
- Excess energy density     : 10.000 erg cm^-3
- Background energy density : 0.175 erg cm^-3
- Total energy density      : 10.175 erg cm^-3
- Total excess energy       : 6.283e+28 erg
- Background total energy   : 1.100e+27 erg
- Total heating input       : 6.393e+28 erg

**Result of  Temperature, Density, Emission measure, GOES Irradiance calculated by EBTEL++ are:**

- Maximum Temperature: 8.240 MK
Temperature peak time: 259.0 s (4.32 min)

- Maximum mean density : 4.066e+09 cm^-3
Density peak time    : 1018.0 s (16.97 min)

- Peak total volume EM : 8.622e+46 cm^-3
Time of peak EM      : 1018.0 s (16.97 min)

- Peak XRS-A flux      : 2.832e-09 W m^-2
XRS-A peak time      : 336.0 s (5.60 min)

- Peak XRS-B flux      : 5.550e-08 W m^-2
XRS-B peak time      : 408.0 s (6.80 min)

**GOES Inversion for the 100 strands**
<img width="811" height="611" alt="100_identical_parameter_GOES_Inversion" src="https://github.com/user-attachments/assets/66b04631-5ac8-4d65-9596-6ad3b093d09d" />

largest difference in T:  1.9e-06
largest difference in EM: 4.3e-06

The temperature and emission measure recovered by GOES are almost identical given the largest difference in T is 1.9*10^-6^ (which convert to percentage is 0.00019%) and largest difference in EM is 4.3*10^-6^ (which in percentage is 0.00043%). Both the difference are very small.

**The Key difference i noticed between single strands and 100 strands**


**For single Strands**
| Quantities          | Result   | Time |
| ------------------- | -------- | ---- |
| Total Area          |   7.854 * 10^15 cm^2^       |      |
| Volume              |  6.283*10^25^ cm^3^        |      |
| Total Excess Energy |        6.283e+26 erg   |      |
| Temperature         |    8.240 MK      |  259.0s    |
| Density             |    4.066*10^09^ cm^-3^      |   1018.0s   |
| Emission Measure    |      8.622*10^44^ cm^-3    |  1018.0s    |
| GOES XRS A Peak                    |      2.832e-11 W m^-2    | 336.0z     |
| GOES  XRS B Peak    | 5.550e-10 W m^-2 | 408.0s  |

**For 100 Strands**
| Quantities          | Result   | Time |
| ------------------- | -------- | ---- |
| Total Area          |   7.854 * 10^17 cm^2^       |      |
| Volume              |  6.283*10^28^ cm^3^        |      |
| Total Excess Energy |        6.283e+28 erg   |      |
| Temperature         |    8.240 MK      |  259.0s    |
| Density             |    4.066*10^09^ cm^-3^      |   1018.0s   |
| Emission Measure    |      8.622*10^46^ cm^-3    |  1018.0s    |
| GOES XRS A Peak                    |      2.832e-9 W m^-2    | 336.0z     |
| GOES  XRS B Peak    | 5.550e-8 W m^-2 | 408.0s  |

The key thing to notice is that when we take multiple strands say for here 100 strands with same parameter of single strands , the temperature remains same (8.240MK at 259.0s) but the Emission measure, GOES Irradiance  , Total excess energy , volume and area  increase by 100 times.
Temperature remains unchanged because each strand receives identical heating per unit volume and undergoes the same thermal evolution, whereas area, volume, emission measure, GOES irradiance and total excess energy increase 100-fold because 100 identical emitting and heated strands are combined.

## Experiment 3:Multiple strand for High Peak heating rate (8.3 erg cm^-3^ s^-1^) with identical length , width.
In this experiment, i first choose a single strand of half length 40Mm , having width 1.0 Mm with background energy of 3.5*10^-5^ cm^-3^. 
The Parameters are:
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
<img width="1011" height="911" alt="single_strand_high_peak_heating_rate_8 3" src="https://github.com/user-attachments/assets/b49f5d58-0944-4c9a-9e04-15f273c954f8" />

peak GOES class: C4.47
bundles like this (1 strands) needed for an M1 flare: 2.24

Here, for High Peak Heating rate of 8.3 erg cm^-3^ s^-1^ gives us a C4.47 class (whereas low 0.04 erg cm^-3 s^-1 gives us A0.055 class). So to make a M class flare we need bundle of 3 strands, before doing a 3 strand simulation, i want to first check the results of single strand for comparisions.

**HEATING ENERGY**
- Excess energy density     : 2075.000 erg cm^-3
- Background energy density : 0.175 erg cm^-3
- Total energy density      : 2075.175 erg cm^-3
- Total excess energy       : 1.304e+29 erg
- Background total energy   : 1.100e+25 erg
- Total heating input       : 1.304e+29 erg

**The temperature, Density, Emission Measurer , GOES Irradiance are:**
<img width="1111" height="1411" alt="combine_single_strands_identical_parameter_8 3_high_heating" src="https://github.com/user-attachments/assets/f3981ea3-e3f8-4b8d-9b87-6d54048e8a6c" />


- Maximum Temperature: 37.745 MK
Temperature peak time: 270.0 s (4.50 min)

- Maximum mean density : 1.471e+11 cm^-3
Density peak time    : 700.0 s (11.67 min)

- Peak total volume EM : 1.128e+48 cm^-3
Time of peak EM      : 700.0 s (11.67 min)

- Peak XRS-A flux      : 2.881e-06 W m^-2
XRS-A peak time      : 470.0 s (7.83 min)

- Peak XRS-B flux      : 4.468e-06 W m^-2
XRS-B peak time      : 515.0 s (8.58 min)

**Multiple Strand , N=3, I  am choosing 3 strand to make a M class flare as the result provided above.**

The parametersd are almost identical from the above code and just change the high peak heating rate and number of strands.
The Parameters are:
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
  
<img width="1011" height="911" alt="Multiple_high_peak_heating_rate_8 3" src="https://github.com/user-attachments/assets/0bdbd2b8-2049-4d00-92fa-dfa517ec8a48" />




peak GOES class: **M1.34**
<img width="1111" height="1411" alt="combine_multiple_strands_identical_parameter_8 3_high_heating" src="https://github.com/user-attachments/assets/c1773cd2-9cbe-44dd-a937-cc0f705a5252" />


Maximum Temperature: 37.745 MK
Temperature peak time: 270.0 s (4.50 min)

**MEAN STRAND DENSITY**
Maximum mean density : 1.471e+11 cm^-3
Density peak time    : 700.0 s (11.67 min)

**TOTAL VOLUME EMISSION MEASURE**
Peak total volume EM : 3.384e+48 cm^-3
Time of peak EM      : 700.0 s (11.67 min)

**GOES XRS-A (TOTAL)**
Peak XRS-A flux      : 8.644e-06 W m^-2
XRS-A peak time      : 470.0 s (7.83 min)

**GOES XRS-B (TOTAL)**
Peak XRS-B flux      : 1.340e-05 W m^-2
XRS-B peak time      : 515.0 s (8.58 min)

**GOES Inversion**
<img width="811" height="611" alt="high_goews_inversion_Multiple_strand_high_peak_heating_rate_8 3" src="https://github.com/user-attachments/assets/31a66054-c3e4-477a-bd85-2b5da6f469b5" />



largest difference in T:  1.9e-06
largest difference in EM: 5.6e-06

The largest difference in Temperature is 0.0009% & the largest difference inn Emission measure is 0.000565.

**The Key difference i noticed between single strands and 3 strands for high heating rate**

|<img width="1111" height="1411" alt="combine_single_strands_identical_parameter_8 3_high_heating" src="https://github.com/user-attachments/assets/6dd4fb5e-0115-4039-84c2-4e65ab481cb1" />
 | !<img width="1111" height="1411" alt="combine_multiple_strands_identical_parameter_8 3_high_heating" src="https://github.com/user-attachments/assets/2c4f2160-12fc-446d-abeb-1f46423e3b3e" />
 |
| :-: | :-: |
| Single Strand with peak heating rate of 8.3 erg cm^-3^ s^-1^ | Multiple Strand (N=3) with peak heating rate of 8.3 erg cm^-3^ s^-1^|



**For single Strands**
| Quantities          | Result   | Time |
| ------------------- | -------- | ---- |
| Total Area          |   7.854 * 10^15 cm^2^       |      |
| Volume              |  6.283*10^25^ cm^3^        |      |
| Total Excess Energy |        1.304 * 10^29^ erg   |      |
| Temperature         |    37.745 MK      |  270.0s    |
| Density             |    1.471*10^11^ cm^-3^      |   700s   |
| Emission Measure    |      1.128*10^48^ cm^-3    |  700.0s    |
| GOES XRS A Peak                    |      2.881e-06 W m^-2    | 470.0z     |
| GOES  XRS B Peak    | 4.468e-06 W m^-2 | 515.0s  |

**For 3 Strands**
| Quantities          | Result   | Time |
| ------------------- | -------- | ---- |
| Total Area          |  2.356 * 10^16 cm^2^       |      |
| Volume              |  1.885*10^26^ cm^3^        |      |
| Total Excess Energy |        3.911e+29 erg   |      |
| Temperature         |    37.745 MK      |  270.0s    |
| Density             |    1.471*10^11^ cm^-3^      |  700s   |
| Emission Measure    |    3.384*10^48^ cm^-3    |  700.0s    |
| GOES XRS A Peak                    |      8.644e-06 W m^-2    | 470s     |
| GOES  XRS B Peak    | 1.340e-05 W m^-2 | 515.0s  |

**Key Insight**
Here also, The temperature & Density Doesnt change, although Total Area cross section, Volume , emission measure & GOES Irradiance for both XRS A & B channel are 3 times the value of single strand. As the strand having same length, same width , same heating rate per unit volume.

## Experiment 4: Two strands having Half volume heated simultaneously.
In this experiment i am thinking of having 2 strands (of same half loop length as of earlier 40Mm)  . the Volume for single strand was 6.283*10^25^ cm^3^ . This volume is now divided into 2 strand. Strand 1 has half the volume & strand 2 has half rest volume. Combining both will give our full volume . Earlier each strand having full volume gives no. of times of strand we choose, (say 3times earlier). What will it show if 2 strand having loop length , but the volume is divided into this 2 strand, the width is 0.7071 Mm. 
The experiment are two:
1. experiment 4a: both strand having half volume but simultaneous heating.
2. Experiment 4b: Both strand having half volume but different heating time.

### Experiment 4a: Both Strand having half volume with simultaneous heating**
 The parameters are same ,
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

**Each Strand area: 3.927*10^15^ cm^2^**
**Each Strand Volume: 3.142 * 10^25^  cm^3^**
**Total area: 7.854*10^15^ cm^2^**
**Total Volume: 6.283 * 10^25^ cm^3^**
**total excess heating energy = 1.304e+29 erg**
<img width="1111" height="1411" alt="Strand_half_volume_simulataneous heating" src="https://github.com/user-attachments/assets/c2519326-da10-49f2-b2cf-8cabeff9c2ae" />


--- HEATING ENERGY ---
Excess energy density     : 2075.000 erg cm^-3
Background energy density : 0.175 erg cm^-3
Total energy density      : 2075.175 erg cm^-3
**Total excess energy       : 1.304e+29 erg**
Background total energy   : 1.100e+25 erg
Total heating input       : 1.304e+29 erg

Maximum Temperature: 37.745 MK
Temperature peak time: 270.0 s (4.50 min)

**MEAN STRAND DENSITY**
Maximum mean density : 1.471e+11 cm^-3
Density peak time    : 700.0 s (11.67 min)

**TOTAL VOLUME EMISSION MEASURE**
Peak total volume EM : 1.128e+48 cm^-3
Time of peak EM      : 700.0 s (11.67 min)

**GOES XRS-A (TOTAL)**
Peak XRS-A flux      : 2.881e-06 W m^-2
XRS-A peak time      : 470.0 s (7.83 min)

**GOES XRS-B (TOTAL)**
Peak XRS-B flux      : 4.468e-06 W m^-2
XRS-B peak time      : 515.0 s (8.58 min)

If i look, here overall result are same as the result from before, The temperature , emission measure , density , GOES Irradiance values are largely same.

 _case 1: Single Pulse 500second duration for Peak heatiing rate 8.3 erg cm^-3^ s^-1^_
 Temperature:37.745 MK at 270.0s
 Emission Measure:1.128*10^48^ cm^-3^ at 700s
 Density: 1.471*10^11^ cm^-3 at 700s
 GOES XRS A maxima: 2.881*10^-06^ Wm^-2^ at 470.0 seconds
 GOES XRS B Maxima: 4.468*10^-06^ Wm^-2^ at 520.0second
 Total Excess Energy: 1.3*10^29^ erg
 
 _case 2: 2 Pulse 500second duration for Peak heatiing rate 8.3 erg cm^-3^ s^-1^ simultaneous heating_
 Temperature:37.745 MK at 270.0s
 Emission Measure:1.128*10^48^ cm^-3^ at 700s
 Density: 1.471*10^11^ cm^-3 at 700s
 GOES XRS A maxima: 2.881*10^-06^ Wm^-2^ at 470.0 seconds
 GOES XRS B Maxima: 4.468*10^-06^ Wm^-2^ at 515.0second
 Total Excess Energy: 1.3*10^29^ erg
 
 **Key insight: We can see 2 strand having half volume gives exactly same result as of a single pulse heating for 500s with peak heating rate 8.3 erg cm^-3^ s^-1^. This means each strand contributing half of  emission measure , irradiance. The strand number alone doesnt mean the flare intensity.**
 
 ### Experiment 4B: 2 strand have half Volume and sequential heating.
 Earlier i made , 2 strand have half volume but the pulse started  exactly at same time (0s) , there both strand contributed half the emission, irradiance of the single 500s duration pulse having full volume. Now i would like to see how the different timing of energy deposition gives us result, here the one strand pulse started around 0s to 500s and the strand 2 is still in background heating. when strand 1 heating ends and its evolving, strand 2 heating begins.
 I would like to see whether changing the timing of energy deposition changes the combined GOES emission at fixed total volume and energy.
 
 Parameters:
 strand 1 heating : 0s-500s
 Strand 2 heating : 500s-1000s
- Number of strands    : 2
- Heating mode         : Sequentially Heated
- Half-length          : 40.0 Mm
- Original loop width  : 1.000 Mm
- Each strand width    : 0.7071 Mm
- Single-strand area   : 3.927e+15 cm2
- Total area           : 7.854e+15 cm2
- Single-strand volume : 3.142e+25 cm3
- Total volume         : 6.283e+25 cm3
- Background heating   : 3.50e-05 erg cm^-3 s^-1
- Pulse shape          : Triangular
- Strand start times   : [  0. 500.] s
- Stagger window       : 500.0 s
- Pulse duration       : 500.0 s (per strand)
- Final heating end    : 1000.0 s
- Peak heating rate    : 8.30e+00 erg cm^-3 s^-1 (per strand)
- Heating partition    : 1.0
Here the width is 0.7071Mm and pulsing heating time are 0s and 500s , the rest parameters are same.
<img width="1011" height="911" alt="Strand_half_volume_distributed_heating_t_em_flux" src="https://github.com/user-attachments/assets/e5ae027c-5f6f-4ab1-a1f9-a40b1696b7f3" />



peak GOES class: C3.67
loops like this needed for an M1 flare: 2.73
Here in the sequential heating, the GOES class is less (C3.67) compare to simultaneous heating. This could be due to in simultaneous experiment both the strand heating start together and both contribute strongly at the same time, but in sequential heating, the heating history of both strand are different, one strand is already heated and evolving whereas the other strand is just started to heated.
<img width="1111" height="1411" alt="Strand_half_volume_distributed_heating" src="https://github.com/user-attachments/assets/f1d5c99d-0e9f-45f5-badb-21ee0a8506b0" />



- **HEATING ENERGY**
Excess energy density (per strand) : 2075.000 erg cm^-3
Background energy density (5000 s analysis interval)   : 0.175 erg cm^-3
Total energy density (5000 s analysis interval) : 2075.175 erg cm^-3
Total excess energy (both strands): 1.304e+29 erg
Background energy (5000 s analysis interval): 1.100e+25 erg
Total heating input (5000 s analysis interval): 1.304e+29 erg

- **Temperature**
Maximum EM-weighted T: 37.745 MK
Temperature peak time: 270.0 s (4.50 min)

- **MEAN STRAND DENSITY**
Maximum mean density : 1.393e+11 cm^-3
Density peak time    : 1040.0 s (17.33 min)

- **TOTAL VOLUME EMISSION MEASURE**
Peak total volume EM : 1.013e+48 cm^-3
Time of peak EM      : 1050.0 s (17.50 min)

- **GOES XRS-A (TOTAL)**
Peak XRS-A flux      : 1.902e-06 W m^-2
XRS-A peak time      : 936.0 s (15.60 min)

- **GOES XRS-B (TOTAL)**
Peak XRS-B flux      : 3.665e-06 W m^-2
XRS-B peak time      : 969.0 s (16.15 min)

**Insights**
- Both strand recieving peak heating rate of 8.3 erg cm^-3^ s^-1^ , the mean heating rate reach 4.15 erg cm^-3^ s^-1^ , because both the strand  are heating simultaneously, givven when strand 1 heated the strand 2 was at background heating and when strand 2 heating started then strand heating already ended.here the sequential heating distributes energy over a longer interval.
- Both the strand reaching maximum temperature around 37.5 MK , strand 1 around 270 s and strand 2 around 770s. the em weighted temperature peak at 270s wiith temperature 37.5MK , which goes to around 25MK at strand 2 peak temperature.
- Around 670s strand 1 density peak (around 1.48*10^11^ cm^-3^) and strand 2 density maxima is around 1170s (around 1.48*10^11^ cm^-3^). Strand 1 fills fast thats  why its density increases early, strand 1 reach maxima then started to decrease, strand 2 begins filling later and started to increase its density. Strand 2 continues increasing even after the combined mean has reached its maximum. At 1040 s, the mean reaches its maximum.
