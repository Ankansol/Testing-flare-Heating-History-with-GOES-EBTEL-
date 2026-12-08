# Week 2 Progress
## Task Completed
1. Experimented with repeated heating, comparing one pulse to 3 pulses at the same total excess energy.
2. Plotted the GOES Full Day light curve; understood the GOES 18 Light curve.
3. Plotted the Flare light curve.
4. Updated week1 work with width 1.0 Mm and Full loop length 80Mm to find Emission measure.

## Task Repeated Heating Experiment
**Experiment1: Single Pulse Heating**\
![One Pulse Heating](plots_figures/week2/one_pulse_heating.png)\
Loop Half Length: 40Mm\
Pulse shape: Triangular\
Background Heating: 3.50e-05 cm^-3 s^-1\
Pulse duration: 500s\
Peak Heating Rate: 0.04 erg cm^-3 s^-1\
Heating Partition: 1.00\
**Model Output:**\
Temp. Maxima: 8.240Mk\
Temp. Maxima time: 258.3s\
Density Maxima: 4.066e+9 cm^-3\
Density Maxima Time: 1017s\
End of Heating: 500s\

**Emission Measure**\
Assumed Width: 1.0 Mm\
Cross sectional Area: 1e+16 cm^2\
Full loop volume : 8.00e+25 cm^3\
Maxima Volume EM: 1.323e+45 cm^-3\
Time of Maxima EM: 1017s\
Integrated Excess Heating: 9.9975 erg cm^-3\
**Investigating the values at 500,1000,1500,2000,2500, 3000,3500s**\
| Time (s) | Temperature (MK) | Density ($\text{cm}^{-3}$) |
| :--- | :--- | :--- |
| 500 | 6.035 | $3.619 \times 10^{9}$ |
| 1000 | 4.125 | $4.066 \times 10^{9}$ |
| 1500 | 3.249 | $3.878 \times 10^{9}$ |
| 2000 | 2.601 | $3.483 \times 10^{9}$ |
| 2500 | 2.015 | $2.997 \times 10^{9}$ |
| 3000 | 1.394 | $2.408 \times 10^{9}$ |
| 3500 | 0.871 | $1.627 \times 10^{9}$ |

**Experiment2: Short waiting time Repeated heating**\
*Waiting duration: 500second*\
![3 Pulse Short Gap](plots_figures/week2/3_pulse_short_gap.png)\
Loop Half Length: 40Mm\
Pulse shape: Triangular\
Background Heating: 3.50e-05 cm^-3 s^-1\
Pulse duration: 500s\
Peak Heating Rate: 0.01333 erg cm^-3 s^-1\
Heating Partition: 1.00\
Pulse start time: 500,1500,2500s\
Pulse waiting gap: 500s\

**Model Output**:\
Temp. Maxima: 6.081Mk\
Temp. Maxima time: 260.0s\
Density Maxima: 3.360e+9 cm^-3\
Density Maxima Time: 2820s\

**Emission Measure**\
Assumed Width : 1.0Mm \
Cross sectional Area: 1.0e+16 cm^2\
full loop volume : 8.00e+25 cm^3\
Maxima Volume EM: 9.013e+44 cm^-3\
Time of Maxima EM: 2820s\
Integrated Excess Heating:10 erg cm^-3\

**Investigating the values at 500s, 1000s, 1500s, 2000s,2500s**
| Time (s) | Temperature (MK) | Density ($\text{cm}^{-3}$) |
| :--- | :--- | :--- |
| 500 | 4.396 | $1.782 \times 10^{9}$ |
| 1000 | 3.118 | $2.063 \times 10^{9}$ |
| 1500 | 4619 | $2.684 \times 10^{9}$ |
| 2000 | 3.400 | $2.892 \times 10^{9}$ |
| 2500 | 4.544 | $3.248 \times 10^{9}$ |

**Maxima Values of the 3 pulses**\
i. **First Pulse Interval : 0-500s**\
Maxima Temperature: 6.081 MK\
Maxima Temperature Time: 260s\
Maxima Density : 1.782e+09 cm^-3\
Density Maxima Time: 500s\
Maxima Volume EM : 2.540e+44 cm^-3\
EM Maxima Time: 500s\

ii.**First Pulse Interval : 1000-1500s**\
Maxima Temperature: 5.176 MK\
Maxima Temperature Time: 1330s\
Maxima Density : 2.684e+09 cm^-3\
Density Maxima Time: 1500s\
Maxima Volume EM : 5.762e+44 cm^-3\
EM Maxima Time: 1500s\

iii. **First Pulse Interval : 2000-2500s**\
Maxima Temperature: 4.897 MK\
Maxima Temperature Time: 2360s\
Maxima Density : 3.248e+09 cm^-3\
Density Maxima Time: 2500s\
Maxima Volume EM : 8.442e+44 cm^-3\
EM Maxima Time: 2500s\

3. **Experiment 3: 3 pulse with Long waiting time**\
*waiting time: 2500s*\
![3 Pulse Long Gap](plots_figures/week2/3_pulse_long_gap.png)\
Loop Half Length: 40Mm\
Pulse shape: Triangular\
Background Heating: 3.50e-05 cm^-3 s^-1\
Pulse duration: 500s\
Peak Heating Rate: 0.0133 erg cm^-3 s^-1\
Heating Partition: 1.00\
Pulse starting time: 0s, 3000s. 6000s\
Waiting gap: 2500s\

**Model Output**:\
Temp. Maxima: 6.081Mk\
Temp. Maxima time: 260s\
Density Maxima: 2.243e+9 cm^-3\
Density Maxima Time: 7040s\
End of Heating: 10000s\
**Emission Measure**\
Assumed Width: 1.0 Mm \
Cross-sectional Area: 1e+16 cm^2\
Half loop volume : 8.00e+25 cm^3\
Maxima Volume EM: 4.023e+44 cm^-3\
Time of Maxima EM:7040.0s\
Integrated Excess Heating: 10 erg cm^-3\

**Investigating the values at 500s, 2500s, 3000s , 3500s, 6000, 6500s**\
| Time (s) | Temperature (MK) | Density ($\text{cm}^{-3}$) |
| :--- | :--- | :--- |
| 500 | 4.396 | $1.782 \times 10^{9}$ |
| 2500 | 1.575 | $1.608 \times 10^{9}$ |
| 30000 | 1.178 | $1.333 \times 10^{9}$ |
| 3500 | 4.392 | $1.978 \times 10^{9}$ |
| 6000 | 1.710 | $1.402 \times 10^{9}$ |
| 6500 | 4.374 | $1.993 \times 10^{9}$ |

**Maxima Values of the 3 pulses**\
i. **First Pulse Interval : 0-500s**\
Maxima Temperature: 6.081 MK\
Maxima Temperature Time: 260s\
Maxima Density : 1.782e+09 cm^-3\
Density Maxima Time: 500s\
Maxima Volume EM : 2.540e+44 cm^-3\
EM Maxima Time: 500s\

ii. **First Pulse Interval : 3000-3500s**\
Maxima Temperature: 5.297 MK\
Maxima Temperature Time: 3320s\
Maxima Density : 1.978e+09 cm^-3\
Density Maxima Time: 3500s\
Maxima Volume EM : 3.128e+44 cm^-3\
EM Maxima Time: 3500s\

iii. **First Pulse Interval : 6000-6500s**\
Maxima Temperature: 5.215 MK\
Maxima Temperature Time: 6330s\
Maxima Density : 1.993e+09 cm^-3\
Density Maxima Time: 6500s\
Maxima Volume EM : 3.177e+44 cm^-3\
EM Maxima Time: 6500s\

**Combine Plots<img**
![Combine Repeated Heating](plots_figures/week2/Combine_repeated_heating.png)\
**Single Pulse**\
Maxima Temperature: 8.240 MK at 258.3s\
Maxima Density: 4.066e+09 cm^-3\
Maxima Density Time: 1017.5s\
Maxima Volume EM: 1.323e+45 cm^-3 \
Maxmima EM time: 1017.5s\

**Three Pulses with short gap (500s)**\
Maxima Temperature: 6.081 MK at 260s\
Maxima Density: 3.360e+09 cm^-3\
Maxima Density Time: 2820s\
Maxima Volume EM: 9.031e+44 cm^-3 \
Maxmima EM time: 2820s\

**Three Pulses with Long Gap(2500s)**\
Maxima Temperature: 6.081 MK at 260\
Maxima Density: 2.243e+09 cm^-3\
Maxima Density Time: 7040s\
Maxima Volume EM: 4.023e+44 cm^-3 \
Maxmima EM time: 7040s\

**comparision of one pulse and 3 pulse**:\
| Waiting gap | Pulse | Heating Duration | Peak Temp (MK) | Peak Temp. Time (s) | Peak Density(cm^-3) | Peak Density(cm^-3) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| No gap | Single Pulse | 0-500 | 8.240 | 258.3 | 3.619e+09 | 1.048e+45 |
| 500s | 1 | 0-500 | 6.081 | 260 | 1.782e+09 | 2.540e+44 |
| 500s | 2 | 1000-1500 | 5.176 | 1330 | 2.684e+09 | 5.762e+44 |
| 500s | 3 | 2000-2500 | 4.897 | 2360 | 3.248e+09 | 8.442e+44 |
| 2500s | 1 | 0-500 | 6.081 | 260 | 1.782e+09 | 2.540e+44 |
| 2500s | 2 | 3000-3500 | 5.297 | 3320 | 1.978e+09 | 3.128e+44 |
| 2500s | 3 | 6000-6500 | 5.215 | 6330 | 1.993e+09 | 3.177e+44 |

## GOES Light Curve
*GOES FULL DAY LIGHT CURVE*
![GOES Light Curve Full Day](plots_figures/week2/GOES_Light_curve_full_day.png) \
***GOES 18 XRS*** \
**Cadence** = 1second\
**Date**: 22 Feb 2024 \
**Channels**:\
XRS A (0.5-4 ANGSTROM)\
XRS B (1-8 Angstrom)\

*GOES M class flare time plotted*\
![GOES M Class Flare](plots_figures/week2/GOES_M_Class_flare.png)\
*8Flare Class** : M4.8\
**Time** = 19:00pm to 22:03Pm\
**Date**: 22 Feb 2024 \
**Start time**: 20:29pm\
**Peak Time**: 20:46pm\
**Decay**: 21:03pm\
**Maximum Flux**: 4.799053 W/m^2 at 20:46Pm\

**Updated Width Result of Week 1**\
Updated the Width with 1.000e+18 cm^2 from 10.000e+18cm^2.\
***Heating Duration 500s***\

**Strand Width (10Mm )**:\
Full-length: 80.0 Mm\
**Assumed width: 10.0 Mm
Cross-sectional area: 1.000e+18 cm^2\
Full-loop volume  : 8.000e+27 cm^3\
PEAK EMISSION MEASURE\
Peak volume EM    : 1.188e+47 cm^-3\
Time of peak EM   : 1750.00 s\

**Strand Width (1 Mm )**:\
Full-length: 80.0 Mm\
Assumed width: 1.0 Mm\
Cross-sectional area: 1.000e+16 cm^2\
Full-loop volume  : 8.000e+25 cm^3\
PEAK EMISSION MEASURE\
Peak volume EM    : 1.188e+45 cm^-3\
Time of peak EM   : 1750.00 s\

***Heating Duration 250s***\

**Strand Width (10Mm )**:
Full-length: 80.0 Mm\
Assumed width: 10.0 Mm\
Cross-sectional area: 1.000e+18 cm^2\
Full-loop volume  : 8.000e+27 cm^3\
PEAK EMISSION MEASURE\
Peak volume EM    : 1.422e+47 cm^-3\
Time of peak EM   : 770.00 s\

Strand Width (1 Mm ):\
Full-length: 80.0 Mm\
Assumed width: 1.0 Mm\
Cross-sectional area: 1.000e+16 cm^2\
Full-loop volume  : 8.000e+25 cm^3\
PEAK EMISSION MEASURE\
Peak volume EM    : 1.422e+45 cm^-3\
Time of peak EM   : 770.00 s\

***Heating Duration 1500s***\

**Strand Width (10Mm )**:\
Full-length: 80.0 Mm\
Assumed width: 10.0 Mm\
Cross-sectional area: 1.000e+18 cm^2\
Full-loop volume  : 8.000e+27 cm^3\
PEAK EMISSION MEASURE\
Peak volume EM    : 1.188e+47 cm^-3\
Time of peak EM   : 1750.00 s\

**Strand Width (1 Mm )**:\
Full-length: 80.0 Mm\
Assumed width: 1.0 Mm\
Cross-sectional area: 1.000e+16 cm^2\
Full-loop volume  : 8.000e+25 cm^3\
PEAK EMISSION MEASURE\
Peak volume EM    : 1.188e+45 cm^-3\
Time of peak EM   : 1750.00 s\

















