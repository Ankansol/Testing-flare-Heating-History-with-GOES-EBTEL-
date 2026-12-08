# Week 2 Progress
## Task Completed
1. Experimented with repeated heating, comparing one pulse to 3 pulses at the same total excess energy.
2. Plotted the GOES Full Day light curve; understood the GOES 18 Light curve.
3. Plotted the Flare light curve.
4. Updated week1 work with width 1.0 Mm and Full loop length 80Mm to find Emission measure.

## Task Repeated Heating Experiment
**Single Pulse Heating**\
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

**Short waiting time Repeated heating**\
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






