# Experiment 1: Single Strand with Multiple Pulse Sequences Experiment.
In this Experiment, I would like to see how the temperature, emission measure, density, and GOES Irradiance will look if multiple small pulses are provided to a single strand .<br>
In this experiment, I chose the following Cases: <br>
1. Equal Pulse with Equal Waiting time.
2. Equal Pulse with Unequal Waiting time.
3. Short Pulse to Long Pulse with Unequal Waiting time.
4. Long to Short Pulse with unequal waiting time.
5. Irregular Pulse with Irregular Waiting time.

## Experiment 1. A: Equal Pulse with Equal Waiting time.
In this experiment, I am providing 6 equal 50-second pulse durations with an equal waiting time of 200 seconds. Here, I keep the loop half length and width the same as in the previous week. The total volume is also the same: $6.283*\text{10}^{25}*\text{cm}^3$. I provided a total of 6 pulses of 50 seconds in duration(300s) with equal 200s waiting time. Heating end at 1300s.<br>
Here we kept the Peak heating rate fixed across all the pulse. All 6 pulses get 13.833 $\text{erg cm}^-3    \text{s}^-1$. It calculated from dividing the total excess energy with total pulse duration.(2*2075/300).<br>
**_Parameters_**<br>
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 $\text{cm}^2$
- Loop volume : 6.283e+25 $\text{cm}^3$ 
- Background heating : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$ 
- Pulse durations : [50, 50, 50, 50, 50, 50] s (sum = 300 s) 
- Waiting times : [200, 200, 200, 200, 200] s 
- (sum = 1000 s) 
- Pulse start times : [0, 250, 500, 750, 1000, 1250] s 
- Pulse end times : [50, 300, 550, 800, 1050, 1300] s 
- Peak heating rate : 13.83333 $\text{erg cm}^{-3} \text{s}^{-1}$
- Heating partition : 1.0

**HEATING ENERGY**<br>
- Per-pulse E density : [345.83, 345.83,345.83,345.83,345.83,345.83]$\text{erg cm}^{-3}$ 
- Excess E density : 2075.000 $\text{erg cm}^{-3} 
- Background E density : 0.175 $\text{erg cm}^{-3}$ 
- Total E density : 2075.175 $\text{erg cm}^{-3}$ 
- Total excess energy : 1.304e+29 erg 
- Background energy : 1.098e+25 erg 
- Total heating input : 1.304e+29 erg

![Equal waiting equal pulse duration](plots_figures/Week7/SingleStrand_Multiple_Pulse/1a_equal_pulse_equal_waiting_evo.png) 

peak GOES class: C2.42 <br>
loops like this needed for an M1 flare: 4.13 <br>

![Equal Waiting Equal Pulse combine plot](Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1a_equal_pulse_equal_waiting_combine_plot.png)

**Key Insights**<br>
1. Each Pulse has equal peak heating rate of approx 13.8 4\text{erg cm}^{-3}\text{s}^{-1} with equal waiting time and equal pulse duration.
2. The temperature got maximum 46 MK around 27 second in the first pulse, given the density is minimum compare to other pulse. We can see the temperature peak is highest in the first pulse; then it reduces during the waiting time; it started to rise again with the next pulse; in the next pulse it was in the range of 32MK to 28Mk; with each pulse the temperature is lower compared to the predecessor pulse, which can be due to the increase in density.
3. The density is maximum at $1.107e+11 \text{cm}^{-3}$ at 1498.0 seconds, which is very much later after the end of heating(1300s). This means the plasma gets filled into the strands due to chromospheric evaporation. If we see, with each pulse, the density is increasing, given that each pulse helps the plasma to fill the strand and contribute to chromospheric evaporation, thus getting maxima of density and emission measure.
4. If we observe that the GOES Irradiance is maximum at 1292s, near the end of heating 1300s. If we see closely there is a rise and slight drop in the goes light curve , which give us the idea of the pulse history.

**Key Result**
**- TEMPERATURE** <br>
Maximum temperature : 46.037 MK <br>
Temperature peak time: 27.0 s (0.45 min) <br>
**- DENSITY**
Initial density : 2.059e+08 $\text{cm}^{-3}$<br>
Maximum density : 1.107e+11 $\text{cm}^{-3 }$<br>
Density peak time : 1498.0 s (24.97 min) <br>
Final density : 1.207e+08 4\text{cm}^{-3}$ <br>
**- VOLUME EMISSION MEASURE** 
Peak volume EM : 6.385e+47 $\text{cm}^{-3}$
Time of peak EM : 1498.0 s (24.97 min) 
**GOES X-RAY FLUX** <br> 
Peak XRS-A flux : 1.437e-06 W $\text{m}^{-2}$ at 1292.4 s (21.54 min)<br>
Peak XRS-B flux : 2.419e-06 W $\text{m}^{-2}$ at 1292.4 s (21.54 min)<br>
Peak GOES class : C2.42<br>
Peak XRS-A/XRS-B : 0.594<br>

**GOES Inversion**<br>
![GOES   Inversion](Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1a_equal_pulse_equal_waiting_goes_inversion.png)

Largest difference in T: 1.5e-06 <br>
Largest difference in EM: 4.0e-06 <br>
Peak XRS-A: 1.43732789384405e-06 W / $\text{m}^2$ <br>
Peak XRS-B: 2.4192836826568556e-06 W / $\text{m}^2$<br>

The largest difference in temperature is 0.00015% <br>
The largest difference in Emission Measure is 0.0004% <br>

**Case 1B: Equal Pulse with Unequal Waiting Time**<br>
