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
- Excess E density : 2075.000 $\text{erg cm}^{-3}$ 
- Background E density : 0.175 $\text{erg cm}^{-3}$ 
- Total E density : 2075.175 $\text{erg cm}^{-3}$ 
- Total excess energy : 1.304e+29 erg 
- Background energy : 1.098e+25 erg 
- Total heating input : 1.304e+29 erg

![Equal waiting equal pulse duration](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1a_equal_pulse_equal_waiting_evo.png) 

peak GOES class: C2.42 <br>
loops like this needed for an M1 flare: 4.13 <br>

![Equal Waiting Equal Pulse combine plot](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1a_equal_pulse_equal_waiting_combine_plot.png)

**Key Insights**<br>
1. Each Pulse has equal peak heating rate of approx 13.8 4\text{erg cm}^{-3}\text{s}^{-1} with equal waiting time and equal pulse duration.
2. The temperature got maximum 46 MK around 27 second in the first pulse, given the density is minimum compare to other pulse. We can see the temperature peak is highest in the first pulse; then it reduces during the waiting time; it started to rise again with the next pulse; in the next pulse it was in the range of 32MK to 28Mk; with each pulse the temperature is lower compared to the predecessor pulse, which can be due to the increase in density. 
3. The density is maximum at $1.107e+11 \text{cm}^{-3}$ at 1498.0 seconds, which is very much later after the end of heating(1300s). This means the plasma gets filled into the strands due to chromospheric evaporation. If we see, with each pulse, the density is increasing, given that each pulse helps the plasma to fill the strand and contribute to chromospheric evaporation, thus getting maxima of density and emission measure.
4. If we observe that the GOES Irradiance is maximum at 1292s, near the end of heating 1300s. If we see closely there is a rise and slight drop in the goes light curve , which give us the idea of the pulse history. Both XRS A & XRS B maxima around same time at 1292s. If we observe closely the rise and dip in GOES XRS A is more prominent  which shows us the pulse history more prominently which gives us that its more temperature sensitive.

**Key Result**<br>
**- TEMPERATURE** <br>
Maximum temperature : 46.037 MK <br>
Temperature peak time: 27.0 s (0.45 min) <br>
**- DENSITY**<br>
Initial density : 2.059e+08 $\text{cm}^{-3}$<br>
Maximum density : 1.107e+11 $\text{cm}^{-3 }$<br>
Density peak time : 1498.0 s (24.97 min) <br>
Final density : 1.207e+08 4\text{cm}^{-3}$ <br>

**- VOLUME EMISSION MEASURE** <br>
Peak volume EM : 6.385e+47 $\text{cm}^{-3}$<br>
Time of peak EM : 1498.0 s (24.97 min) <br>
**GOES X-RAY FLUX** <br> 
Peak XRS-A flux : 1.437e-06 W $\text{m}^{-2}$ at 1292.4 s (21.54 min)<br>
Peak XRS-B flux : 2.419e-06 W $\text{m}^{-2}$ at 1292.4 s (21.54 min)<br>
Peak GOES class : C2.42<br>
Peak XRS-A/XRS-B : 0.594<br>

**GOES Inversion**<br>
![GOES  Inversion](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1a_equal_pulse_equal_waiting_goes_inversion.png)

Largest difference in T: 1.5e-06 <br>
Largest difference in EM: 4.0e-06 <br>
Peak XRS-A: 1.43732789384405e-06 W / $\text{m}^2$ <br>
Peak XRS-B: 2.4192836826568556e-06 W / $\text{m}^2$<br>

The largest difference in temperature is 0.00015% <br>
The largest difference in Emission Measure is 0.0004% <br>

## Experiment 1. B: Equal Pulse with Unequal Waiting Time.

In this experiment, I take 6 equal pulses of 50 seconds, with unequal waiting time,  with identical parameters from the above experiment case.<br>

**_Parameters_**<br>
- Half-length: 40.0 Mm
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 $\text{cm}^2$ 
- Loop volume : 6.283e+25 $\text{cm}^3$ 
- Background heating : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$
- Pulse durations : [50, 50, 50, 50, 50, 50] s (sum = 300 s) 
- Waiting times : [20, 20, 600, 20, 340] s (sum = 1000 s) 
- Pulse start times : [0, 70, 140, 790, 860, 1250] s 
- Pulse end times : [50, 120, 190, 840, 910, 1300] s 
- Peak heating rate : 13.83333 $\text{erg cm}^{-3} \text{s}^{-1} 
- Heating partition : 1.0

**HEATING ENERGY**<br>
- Per-pulse E density : [345.83, 345.83,345.83,345.83,345.83,345.83]$\text{erg cm}^{-3}$ 
- Excess E density : 2075.000 $\text{erg cm}^{-3} 
- Background E density : 0.175 $\text{erg cm}^{-3}$ 
- Total E density : 2075.175 $\text{erg cm}^{-3}$ 
- Total excess energy : 1.304e+29 erg 
- Background energy: 1.098e+25 erg 
- Total heating input: 1.304e+29 erg

![Unequal waiting equal pulse](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1b_equal_pulse_unequal_waiting_evo.png)

peak GOES class: C2.18 <br>
loops like this needed for an M1 flare: 4.59 <br>

![Combine plot unequal wait time and equal pulse](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1b_equal_pulse_unequal_waiting_combine_plot.png)

**Key Insights**<br>
1. In this experiment, I provided multiple equal pulses but unequal waiting times with equal peak heating of approx. 13.8 $\text{erg cm}^3 \text{s}^{-1}$. If we observe, the maximum temperature is peak at first pulse , with maxima temperature 46.037MK at 27second. The temperature got reduce during the waiting of 20s; it then rose again with the 50-second pulse. We can see that pulse 2 and pulse 3 are nearly the same temperature, at approximately 37MK after a 20-second waiting time. After 600s waiting , the strands cooled with temperature around approx 13-14 Mk, with pulse 4 peaks around approx 24MK whereas 20s later pulse 5 jumps higher to approx 30MK because it starts hotter. after a second largest waiting time of 340 second, it cools to approx 17MK and rise during pulse 6 with maxima temperature of approx 26Mk.
2. The density and emission measure reach maxima at 1466 seconds after the end of heating, which means chromospheric evaporation fills the strands even after the heating ends; if we see there is not much of a sharp dip in the shorter waiting time of 20 seconds, due to less waiting and the subsequent next pulse, it continues to fill the plasma. One key thing: during the 600-second waiting time, there is not a sharp decrease, but it continues to fills the strand with plasma, so the plasma continues to fill despite the waiting times, and gets a maximum around 1466s.
3. GOES Irradiance here: the XRS A peak first at 904 seconds and XRS B maximum at 1292 seconds. There is a lag of 388 second in between the two maxima of XRS A & B, given for equal waiting time, both the channels maxima around same time. The reason i believe is due to For XRS A maxima at pulse 5 around approx. 28–29 MK but lower emission measure approx 4.6e47-4.8e47 $\text{cm}^{-3}$. While XRS B peak at 1292 second during the pulse 6 with lower temperature compares to pulse 5 but higher emission measure around approx 5.5e47 $\text{cm}^{-3}$. Given XRS A is more sensitive to temperature and  XRS B more sensitive to emission measure , XRS A peak before XRS B.

**Key Result**<br>
- **TEMPERATURE** 
Maximum temperature : 46.037 MK <br>
Temperature peak time: 27.0 s (0.45 min)<br>
- **DENSITY** 
Initial density : 2.059e+08 $\text{cm}^{-3}$<br>
Maximum density : 1.059e+11 $\text{cm}^{-3}$ <br>
Density peak time : 1466.4 s (24.44 min) <br> 
Final density : 1.213e+08 $\text{cm}^{-3}$<br>
- **VOLUME EMISSION MEASURE** 
Peak volume EM : 5.854e+47 $\text{cm}^{-3}$ <br>
Time of peak EM : 1466.4 s (24.44 min) <br>
- **GOES X-RAY FLUX**
Peak XRS-A flux : 1.296e-06 W $\text{m}^{-2}$ at 904.0 s (15.07 min) <br>
Peak XRS-B flux : 2.181e-06 W $\text{m}^{-2}$ at 1291.8 s (21.53 min)<br>
Peak GOES class : C2.18 <br>

**GOES Inversion**<br>

![GOEs Inversion](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1b_equal_pulse_unequal_waiting_goes_inversion.png)

largest difference in T: 1.6e-06<br>
largest difference in EM: 4.1e-06 <br>
The largest difference in temperature is 0.00016% and largest difference in emission measure is 0.00041%.<br>


## Experiment 1C: Short Pulse followed by a long pulse with unequal waiting times.
In this experiment, I would like to see how temperature, density, emission measure and GOES Irradiance evolve if there is multiple short pulse duration to long pulse duration with unequal waiting times. I would like to see how successive short heating events followed by a longer final pulse influence temperature, density, emission measure and GOES flux.<br>
**_Parameter_**<br>
- **MODEL PARAMETERS** 
Half-length : 40.0 Mm <br>
Assumed width : 1.0 Mm <br>
Cross-sectional area : 7.854e+15 $\text{cm}^2$<br>
Loop volume : 6.283e+25 $\text{cm}^3$ <br>
Background heating : 3.50e-05 $\text{erg cm}^{-3} {s}^{-1}$<br>
Pulse durations : [10, 20, 10, 20, 40, 200] s (sum = 300 s) <br>
Waiting times : [20, 20, 600, 20, 340] s (sum = 1000 s) <br>
Pulse start times : [0, 30, 70, 680, 720, 1100] s <br>
Pulse end times : [10, 50, 80, 700, 760, 1300] s <br>
Peak heating rate : 13.83333 erg cm^-3 s^-1<br> 
Heating partition : 1.0<br>

- **HEATING ENERGY**<br>
Per-pulse E density : [69.17,138.33, 69.17,138.33,276.67,1383.33] $\text{erg cm}^{-3}$ <br>
Excess E density : 2075.000 $\text{erg cm}^{-3}$ <br>
Background E density : 0.175 $\text{erg cm}^{-3}$ <br>
Total E density : 2075.175 $\text{erg cm}^{-3}$<br>
Total excess energy : 1.304e+29 erg <br>
Background energy : 1.098e+25 erg <br>
Total heating input : 1.304e+29 erg<br>

![Short to long pulse ](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1c_unequal_pulse_unequal_waiting_evo.png)

peak GOES class: C3.58<br>
loops like this needed for an M1 flare: 2.79<br>

![Combine Plot](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1c_unequal_pulse_unequal_waiting_combine_plot.png)

**Key Insights**<br>
1. In this experiment, we provided multiple short pulses with a long pulse duration, having an equal peak heating rate in each pulse. In this experiment, the temperature peaked at the first pulse duration of 10 sec, reaching 46.5 MK at 5 seconds. As mentioned above, this may be due to the lower density. Here, the temperature peaks at the first pulse and then drops to nearly 20MK during the waiting time of 20 seconds; it again rises from the second pulse. For the subsequent pulses after pulse 1 , it can be noticed that the longer the pulse duration, the greater the temperature increase, given that pulse 2 increased to nearly 40 MK after the first waiting of 20 seconds, but the next pulse stays at 30MK which has lesser pulse duration(10s) than pulse 2. The pulse 4(20s) is less compared to pulse 2 and 3 because pulse 2 and 3 has less waiting time, such that it peak up from the already hot plasma, whereas due to large waiting time before pulse 4 , drop the temperature to approx 9MK which again heats up during pulse 4 and reach approx 22MK. 
2. Pulse 4 and Pulse 2 both are of the same pulse duration, but pulse 4 is much lower(~22 MK~) compared to pulse 2(~40 MK); this can be due to higher accumulated density due to ongoing chromospheric evaporation and a lower starting temperature (pulse 2 starts from ~20 MK~ & pulse 4 starts from ~9MK).
3. In the density and emission measure, rather than a sharp dip during the waiting time, there is stepwise progressive accumulation separated by nearly flat plateaus with a very minimal dip. The plasma continues to fill with each pulse given the waiting time is less, and the subsequent pulse, chromospheric evaporation fills the strand with more plasma on top of already filled plasma and the curve appears to be accelerating upward, with the final pulse contributing to major heating, pushing density and emission measure to maxima at 1580s. 
4. In GOES light Curve, there is a small jump right near the start , a second step up before the 1000s and a much bigger rise after 1000s. In XRS a there is a drop particularly near the timestamp when temperature is less, thus XRS A gives us the information regarding the heating history, while XRS B stays nearly flat with minimal dip,and continue to rise , this shows that plasma is stayed trapped and continue to fill with subsequent pulses instead of draining away. Both XRS A and XRS B gives us the information of both the heating of our strands (particularly with respect to temperature) and XRS B inform us the whole chromospheric evaporation and the filling of plamsa in the strand. The GOES also show the maxima of GOES XRS A and XRS B at the final pulse, which points to a longer heating episode , with further cooling starts dropping XRS A while plasma keep filling the loop and keeps XRS B rising for some almost 2 more minute before XRS B too start to decrease.

**Key Result**<br>
- **TEMPERATURE**
Maximum temperature : 46.496 MK <br>
Temperature peak time: 5.4 s (0.09 min) <br>
- **DENSITY**
 Initial density : 2.059e+08 $\text{cm}^{-3}$<br>
Maximum density : 1.337e+11 $\text{cm}^{-3}$<br>
Density peak time : 1579.6 s (26.33 min)<br>
Final density : 1.200e+08 $\text{cm}^{-3}$<br>
- **VOLUME EMISSION MEASURE**
Peak volume EM : 9.324e+47 $\text{cm}^{-3}$<br>
Time of peak EM : 1579.6 s (26.33 min) <br>
- **GOES X-RAY FLUX**
Peak XRS-A flux : 2.302e-06 $\text{W} \text{m}^{-2}$ at 1289.2 s (21.49 min) <br>
Peak XRS-B flux : 3.582e-06 W $\text{m}^{-2}$ at 1399.6 s (23.33 min)<br>
Peak GOES class : C3.58 Peak XRS-A/XRS-B : 0.643<br>

**GOES Inversion**<br>
![GOES Inversion](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1c_unequal_pulse_unequal_waiting_goes_inversion.png)

largest difference in T: 1.8e-06 <br>
largest difference in EM: 4.1e-06<br>
The largest difference in Temperature is 0.00018% and Largest difference in Emission Measure is 0.00041%.

## Experiment 1D: Longer Pulse to Shorter Pulse with unequal waiting time.

In this experiment, i am reversing the pulse order, with a longer pulse in the beginning to a shorter pulse in the end with unequal waiting time.<br>

**_Parameters_**
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 $\text{cm}^2$
- Loop volume : 6.283e+25 $\text{cm}^3$
- Background heating : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$
- Pulse durations : [200, 40, 20, 10, 20, 10] s 
- Waiting times : [20, 20, 600, 20, 340] s (sum = 1000 s) 
- Pulse start times : [0, 220, 280, 900, 930, 1290] s 
- Pulse end times : [200, 260, 300, 910, 950, 1300] s 
- Peak heating rate : 13.83333 $\text{erg cm}^{-3} \text{s}^{-1}$
- Heating partition : 1.0

- **HEATING ENERGY**<br>
Per-pulse E density : [1383.33), 276.67,138.33, 69.17),138.33,69.17] $\text{erg cm}^{-3}$<br>
Excess E density : 2075.000 $\text{erg cm}^{-3}$ <br>
Background E density : 0.175 $\text{erg cm}^{-3}$ <br>
Total E density : 2075.175 $\text{erg cm}^{-3}$<br>
Total excess energy : 1.304e+29 erg <br>
Background energy : 1.098e+25 erg <br>
Total heating input : 1.304e+29 erg<br>

![Long to short](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1d_unequal_pulse_unequal_waiting_long_short_evo.png)


peak GOES class: C3.63<br>
loops like this needed for an M1 flare: 2.75<br>

![](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1d_unequal_pulse_unequal_waiting_long_short_combine.png)

**Key Insights**<br>
1. In this case, I provide a long pulse at the beginning with a short pulse next. We can notice that in the long pulse duration, the first longer pulse attains maxima temperature of 43MK at 107 seconds, With density and emission measure started to rise due to chromospheric evaporation, which fills the strand with hot plasma. 
2. If we see, the temperature during the first pulse after maxima started to cool and then rise again with the next pulse, the next pulse 2 temperature is around approx 33 MK, the next subsequent pulse is less compare to first pulse, that can be due to the accumulation of plasma with increase in density due to chromospheric evaporation, and another reason is the cooling , which the next pulse cant surpass the first, for example, pulse 4 is very much less compare to pulse 3 due to increase in density , and the temperature is very much less due to the long waiting time and cooling, thus the starting point is low so it attain less maxima compare to pulse 3 which starts from ~31MK.
3. The density and emission measure fill the strands with hot plasma due to chromospheric evaporation; here the maximum is 564 seconds, during the ongoing 600s waiting time. Here there is not much dip, given that the waiting time is less in the initial pulses, so the loss is less and plasma is filled on top of the existing plasma. The first longer pulse and the next subsequent pulses 2 and 3 fill the plasma and attain its maximum density during the waiting time, and later start to lose; the next subsequent pulse also contributes to a slight increase in density, but as the pulse duration is very short, there is not much increase in density and emission measure. 
4. GOES XRS A and XRS B light curve shows us the increase in irradiance from the start with maxima of GOES XRS A at 300s and XRS B at 374 Second , XRS A and XRS B are very close together (XRS B still slightly higher) in the initial starting, which shows both that the Plasma is hot and its filling the loop with plasma. There is a 74 second of lag between XRS A and XRS B, this lag can point us the ongoing plasma accumulation continuing after temperature turns to decrease.
5. After the maxima, the two curves pulls farther apart as XRS A falls more steeply than XRS B which can be saying that loop is cooling while emitting plasma still linger before both drop off after around ~2100 seconds.
6. Also, we can see a small increase spike at XRS A slight before 1000s (nearly around ~900 seconds) and around ~1300s , which hints at the next reheating due to a smaller pulse happening on top of an already dense strands, which here also tells that XRS A can catches small temperatures better than XRS B , XRS B can tell us better about dense emitting plasma.
7. Also, the first 3 pulse are almost merge into a smooth rise and peak while the pulse 4 and 5 are just a tiny spike before . Here, if we dont know about pulse history, i can mistkae it as a one larger flare followed by two or thre minor pulses.

**Key Result**<br>
- **TEMPERATURE**<br>
Maximum temperature : 43.275 MK<br>
Temperature peak time: 107.4 s (1.79 min)<br>
- **DENSITY** <br>
Initial density : 2.059e+08 $\text{cm}^{-3}$ <br>
Maximum density : 1.345e+11 $\text{cm}^{-3}$<br> 
Density peak time : 564.0 s (9.40 min) <br>
Final density : 1.402e+08 $\text{cm}^{-3}$ <br>

- **VOLUME EMISSION MEASURE**<br>
Peak volume EM : 9.434e+47 $\text{cm}^{-3}$ <br>
Time of peak EM : 564.0 s (9.40 min)<br>
- **GOES X-RAY FLUX**<br>
Peak XRS-A flux : 2.439e-06 W $\text{m}^{-2}$ at 300.0 s (5.00 min)<br>
Peak XRS-B flux : 3.631e-06 W $\text{m}^{-2}$ at 374.0 s (6.23 min) <br>
Peak GOES class : C3.63<br>


**Key Difference noticed in Case 1C and Case 1D**<br>
With same waiting time and parameters, the Case 1 D (longer to shorter pulse) reaches almost the same flare class(C3.63) as Case 1C (Shorter to longer pulse) having C3.58. There is larger lag in Case 1 C of 111s compare to Case 1 d of 74s. 

| Case | Pulse Order | Peak $T$ | Peak $n$ / EM Time | XRS-A Peak | XRS-B Peak | GOES Class | Lag ($t_B - t_A$) | Loops for M1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Case 1C** | Short → Long | 46.496 MK (5.4 s) | 1579.6 s | 1289.2 s (0.643 ratio) | 1399.6 s | C3.58 | 110.4 s | 2.79 |
| **Case 1D** | Long → Short | 43.275 MK (107.4 s) | 564.0 s | 300.0 s (0.672 ratio) | 374.0 s | C3.63 | 74.0 s | 2.75 |

**GOES Inversion**<br>
![GOES Inversion](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1d_unequal_pulse_unequal_waiting_long_short_goes_inversion.png)

largest difference in T: 1.6e-06 <br>
largest difference in EM: 4.2e-06<br>


## Experiment 1. E: Irregular Pulse Sequence with unequal waiting time.

In this experiment i am providing irregular pulses [200, 10, 40, 20, 10, 20] seconds with unequal waiting time [340, 20, 20, 600, 20]. <br>

**_Parameters_**<br>
- Half-length : 40.0 Mm
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 $\text{cm}^2$
- Loop volume : 6.283e+25 $\text{cm}^3$
- Background heating : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$
- Pulse durations : [200, 10, 40, 20, 10, 20] s (sum = 300 s) 
- Waiting times : [340, 20, 20, 600, 20] s (sum = 1000 s) 
- Pulse start times : [0, 540, 570, 630, 1250, 1280] s 
- Pulse end times : [200, 550, 610, 650, 1260, 1300] s 
- Peak heating rate : 13.83333 $\text{erg cm}^{-3} \text{s}^{-1}$
- Heating partition : 1.0 -

 **---HEATING ENERGY ---**
  - Per-pulse E density : [1383.33,69.17,276.67,138.33,69.17), 138.33] $\text{erg cm}^{-3}$
  - Excess E density : 2075.000 $\text{erg cm}^{-3}$ 
  - Background E density : 0.175 $\text{erg cm}^{-3}$ 
  - Total E density : 2075.175 $\text{erg cm}^{-3}$ 
  - Total excess energy : 1.304e+29 erg 
  - Background energy : 1.097e+25 erg 
  - Total heating input : 1.304e+29 erg

![Irregular Pulse temp em goes](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1de_irregular_pulse_unequal_waiting_long_short_evo.png)

peak GOES class: C2.92<br>
loops like this needed for an M1 flare: 3.43<br>

![Combine Plot](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1e_irregular_pulse_unequal_waiting_long_short_combine.png)

**Key Insights**<br>
1. The temperature maxima 43.275MK at 107 second in the first long pulse,  and started to cool and reduce in  temperarture with the 340 second waiting time, the subsequent heating again rises the temperature.
2. The Density and emission measure gradually increases in the first pulse and fills the strand with emitting plasma due to chromospheric evaporation. If we observed , the emission measure and density is maxima at 816 second , during the 600 second waiting time , the upcoming pulse just after first longer pulse fills the already filled strand with more additional emitting plasma such that the density and emission measure is maximum, after that it started to decrease in EM and density during the ongoing 600 second waiting. By the end of the heating there is a very small increase in density and em due to the last two pulse, but as the duration is very small , there is very minimal increase in density.
3. At the start, during the first long pulse, the XRS A & XRS B rise sharply & are very closed to each other in log scale, with XRS B slightly higher, this shows that hot plasma rapidly filling the loop. During the first waiting , XRS A dips slightly but XRS B stays nearly flat, which may shows the plasma stays trapped rather than draining away. Both XRs A & XRS B reach maxima at same time 648 second, right after the end of fourth pulse. The XRs A drops faster than XRS B during ccooling with one little rise around near the end of heating which is clearer in XRS A.

**Key Result**<br>
- **TEMPERATURE**<br>
- Maximum temperature : 43.275 MK <br>
- Temperature peak time: 107.4 s (1.79 min)<br>
- **DENSITY**
Initial density : 2.059e+08 $\text{cm}^{-3}$ <br> 
Maximum density : 1.207e+11 $\text{cm}^{-3}$ <br>
Density peak time : 816.4 s (13.61 min) 
Final density : 1.318e+08 $\text{cm}^{-3}$<br>
- **VOLUME EMISSION MEASURE**<br>
Peak volume EM : 7.596e+47 $\text{cm}^{-3}$<br>
Time of peak EM : 816.4 s (13.61 min) 
-  **GOES X-RAY FLUX** <br>
Peak XRS-A flux : 1.687e-06 W $\text{m}^{-2}$ at 648.3 s (10.81 min)   <br>
Peak XRS-B flux : 2.919e-06 W $\text{m}^{-2}$ at 648.3 s (10.81 min)<br> 
Peak GOES class : C2.92<br>

**GOES Inversion**<br>
![Goes Inversion](../../Progress_and_docs/plots_figures/Week7/SingleStrand_Multiple_Pulse/1e_irregular_pulse_unequal_waiting_long_short_goes_inversion.png)

largest difference in T: 1.8e-06 <br>
largest difference in EM: 4.2e-06<br>
Largest difference in temperature is 0.00018% & largest difference in emissiion measure is 0.00042%.

**Github**:  https://github.com/Ankansol/Testing-flare-Heating-History-with-GOES-EBTEL-/blob/main/notebooks/Week7/single_strand_multiple_shortpulses.ipynb