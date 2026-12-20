# Week 4 & 5 
## Task Done
- Run and study the example and guide provided regarding the synthetic GOES Light curve
- Experiment with a single pulse of 500 seconds for two different peak heating rates ($0.04 \text{erg cm}^{-3} \text{s}^{-1}$ & $8.3 \text{erg cm}^{-3} \text{s}^{-1}$) and make a synthetic GOES Light curve.
- Experimented with a single pulse of different pulse durations of 250 seconds & 1500 seconds for both peak heating rates & made a synthetic GOES light curve.
- Experimented with 3 repeated pulses ( single pulse, three repeated pulses with a short waiting time & three pulses with a long waiting time) for peak heating rates of $0.04 $\text{erg cm}^{-3}$ $\text{s}^{-1}$ & $8.3 \text{erg cm}^{-3} \text{s}^{-1}$ and made a synthetic GOES light curve.
## Results of Experiment
**Experiment 1: Single Pulse Duration of 500 second (peak heating rate $0.04\text{ erg cm}^{-3}\text{ s}^{-1}$ & $8.3\text{ erg cm}^{-3}\text{ s}^{-1}$**

_Parameters_
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 $\text{cm}^2$
- Loop volume : 6.283e+25 $\text{cm}^{-3}$
- Background heating : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$

**1.a. Low Peak heating rate of $0.04 \text{erg cm}^{-3} \text{s}^{-1}$** <br>
- Pulse Duration:500 seconds
- Simulation Duration: 5000 second
- Heating seconds

<img width="1011" height="911" alt="500sec_0 04_peakheating_flare_evo" src="https://github.com/user-attachments/assets/e208fbad-fc8a-4ca5-8b50-da3e45746ad7" />

- total heating energy = 6.3e+26 erg
- peak EM = 8.62e+44 1 / cm3
- peak GOES class: A0.0555 
- loops like this needed for an M1 flare: 18018
- Peak XRS-A flux : 2.832e-11 W m^-2 XRS-A 
- Peak XRS-B flux : 5.550e-10 W m^-2 

<img width="1111" height="1411" alt="500sec_0 04_combine_em_temp_lc" src="https://github.com/user-attachments/assets/1ecf3609-00f7-413a-a661-bb39c9b2250c" />

**Key results** <br>

- Maximum temperature : 8.240 MK Temperature 
peak time: 258.3 s (4.31 min) 
- Density 
Initial density : 2.059e+08 cm^-3 <br>
Maximum density : 4.066e+09 cm^-3 <br>
Density peak time : 1017.5 s (16.96 min) <br>
Final density : 2.427e+08 cm^-3 <br>

- VOLUME EMISSION MEASURE 
Peak volume EM : 8.622e+44 cm^-3  <br>
Time of peak EM : 1017.5 s (16.96 min) <br>

- GOES XRS-A 
Peak XRS-A flux : 2.832e-11 W m^-2 <br>
XRS-A peak time : 338.3 s (5.64 min) <br>
- GOES XRS-B 
Peak XRS-B flux : 5.550e-10 W m^-2 <br>
XRS-B peak time : 408.3 s (6.81 min) <br>
**GOES Inversion**
  
  <img width="811" height="611" alt="500sec_0 04_inverse_GOES" src="https://github.com/user-attachments/assets/5db0f8c9-510c-47c4-ba47-8f3bb8fc953b" />
- Peak XRS-A: 2.832089848338756e-11 W / m2 <br>
- Peak XRS-B: 5.550138214666862e-10 W / m2 <br>
- Limit XRS A = 1e-10 W / m^2 
- limit_XRS b = 3e-8  W / u.m^2 
Peak XRS A & B below limit <br>

**1.b. High Peak heating rate of 8.3 erg cm^-3^ s^-1^** <br>

<img width="1011" height="911" alt="500sec_8 3_peakheating_flare_evo" src="https://github.com/user-attachments/assets/becd3b7c-0ce8-4b6a-99f8-7c06ef270059" />
- total heating energy = 1.3e+29 erg 
- peak EM = 1.13e+48 1 / cm3 
- peak GOES class: C4.47 
- loops like this needed for an M1 flare: 2 
- GOES XRS-A 
Peak XRS-A flux : 2.881e-06 W m^-2 XRS-A <br>
Peak XRS-B flux : 4.486e-06 W m^-2 <br>

<img width="1111" height="1411" alt="500sec_8 3_combine_em_temp_lc" src="https://github.com/user-attachments/assets/349dfb01-76d4-4b3a-91a1-219b12d377dd" />

**Key Result** <br>
- Maximum temperature : 37.745 MK 
- Temperature peak time: 270.0 s (4.50 min) 
- DENSITY 
Initial density : 2.059e+08 cm^-3 <br>
Maximum density : 1.471e+11 cm^-3 <br>
Density peak time : 700.0 s (11.67 min) <br>
Final density : 1.501e+08 cm^-3 <br>
- VOLUME EMISSION MEASURE 
Peak volume EM : 1.128e+48 cm^-3 <br>
Time of peak EM : 700.0 s (11.67 min) <br>
- GOES XRS-A 
Peak XRS-A flux : 2.881e-06 W m^-2 <br>
XRS-A peak time : 470.0 s (7.83 min) <br>
- GOES XRS-B 
Peak XRS-B flux : 4.468e-06 W m^-2 <br>
XRS-B peak time : 520.0 s (8.67 min)<br>

**GOES Inversion**<br>

<img width="811" height="611" alt="500sec_8 3_inverse_GOES" src="https://github.com/user-attachments/assets/f57e2dc7-235a-40e1-8ce0-04ae706e65b0" />

- Peak XRS-A: 2.8814021129723994e-06 W / m2 Peak XRS-B: 4.467683105381921e-06 W / m2 
- Limit XRS A = 1e-10 W / m^2 
- limit_XRS b = 3e-8  W / u.m^2 
- largest difference in T: 1.7e-06 
- largest difference in EM: 4.1e-06 

**Experiment 2: Single Pulse Duration of 250 second (peak heating rate 0.04 erg cm^-3^ s^-1^ & 8.3 erg cm^-3^ s^-1^)**<br>

_Parameters_ <br>
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 cm2
- Loop volume : 6.283e+25 cm3
- Background heating : 3.50e-05 erg cm^-3 s^-1
- Pulse Duration:250 seconds
- Simulation Duration: 250 second
- Heating partition : 1.0

**1.a. low Peak heating rate of 0.08 erg cm^-3^ s^-1^**  <br>

<img width="1011" height="911" alt="250sec_0 04_peakheating_flare_evo" src="https://github.com/user-attachments/assets/62177d24-9781-4e65-b6a7-e6b10fb4a396" />

- total heating energy = 6.3e+26 erg
- peak EM = 8.62e+44 1 / cm3
- peak GOES class: A0.085 
- loops like this needed for an M1 flare: 11758
- Peak XRS-A: 6.900568787483278e-11 W / m2 
- Peak XRS-B: 8.504877715735226e-10 W / m2

<img width="1111" height="1411" alt="250sec_0 08_combine_em_temp_lc" src="https://github.com/user-attachments/assets/785fa7df-b01b-43ef-a259-dead35cb8ee0" />

- TEMPERATURE
Maximum temperature : 10.314 MK <br>
Temperature peak time: 135.0 s (2.25 min) <br>
- DENSITY
 Initial density : 2.059e+08 cm^-3 <br>
 Maximum density : 4.216e+09 cm^-3 <br>
 Density peak time : 770.0 s (12.83 min) <br>
Final density : 2.104e+08 cm^-3 <br>
- VOLUME EMISSION MEASURE 
Peak volume EM : 9.270e+44 cm^-3 <br>
Time of peak EM : 770.0 s (12.83 min) <br>
- GOES XRS-A 
Peak XRS-A flux : 6.901e-11 W m^-2 <br>
XRS-A peak time : 175.0 s (2.92 min) <br>
- GOES XRS-B 
Peak XRS-B flux : 8.505e-10 W m^-2 <br>
XRS-B peak time : 205.0 s (3.42 min) <br>

**GOES Inversion** <br>

<img width="811" height="611" alt="250sec_0 08_inverse_GOES" src="https://github.com/user-attachments/assets/63e8809e-554f-4f86-aaff-55919962468d" />

- Peak XRS-A: 6.900568787483278e-11 W / m2 
- Peak XRS-B: 8.504877715735226e-10 W / m2
- Limit XRS A = 1e-10 W / m^2 
- limit_XRS b = 3e-8  W / u.m^2 
- Peak XRS A & B below limit

**1.b. high Peak heating rate of 16.6 erg cm^-3^ s^-1^** <br>

<img width="1011" height="911" alt="250sec_8 3_peakheating_flare_evo" src="https://github.com/user-attachments/assets/ddf478b3-9447-4010-ab30-013492bb012d" />


- total heating energy = 1.3e+29 erg
- peak EM = 1.20e+48 1 / cm3
- peak GOES class: C48
- loops like this needed for an M1 flare: 2 
- Peak XRS-A: 3.1716644144619e-06 W / m2 
- Peak XRS-B: 4.798093475264644e-06 W / m2

<img width="1111" height="1411" alt="250sec_16 6_combine_em_temp_lc" src="https://github.com/user-attachments/assets/b72c9716-78fc-4595-b5d3-7d0e32615c6b" />

- TEMPERATURE 
Maximum temperature : 45.133 MK <br>
Temperature peak time: 136.0 s (2.27 min) <br>
- DENSITY 
 Initial density : 2.059e+08 cm^-3 <br>
 Maximum density : 1.517e+11 cm^-3 <br>
 Density peak time : 514.8 s (8.58 min) <br>
 Final density : 1.554e+08 cm^-3 <br>
- VOLUME EMISSION MEASURE 
Peak volume EM : 1.200e+48 cm^-3 <br>
Time of peak EM : 514.8 s (8.58 min) <br>
- GOES XRS-A 
Peak XRS-A flux : 3.172e-06 W m^-2 <br>
XRS-A peak time : 244.6 s (4.08 min) <br>
- GOES XRS-B -  
Peak XRS-B flux : 4.798e-06 W m^-2 <br>
XRS-B peak time : 334.8 s (5.58 min) <br>

**GOES Inversion** <br>

<img width="811" height="611" alt="250sec_16 6_inverse_GOES" src="https://github.com/user-attachments/assets/7de0a10d-7324-4550-9788-79f7700222be" />

Peak XRS-A: 3.1716644144619e-06 W / m2 <br>
Peak XRS-B: 4.798093475264644e-06 W / m2 <br>
Limit XRS A = 1e-10 W / m^2
limit_XRS b = 3e-8  W / u.m^2 
largest difference in T: 1.6e-06 
largest difference in EM: 4.2e-06

**Experiment 3: Single Pulse Duration of 1500 second (peak heating rate rate $0.01333 \text{erg cm}^{-3} \text{s}^{-1}$ & $2.767 \text{erg cm}^{-3} \text{s}^{-1}$ )**<br>

**3.a. Low Peak Heating rate of $0.01333 \text{erg cm}^{-1} \text{s}^{-1}$

- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.85e+15 $\text{cm}^2$
- Loop volume : 6.283e+25 $\text{cm}^3$
- Background heating : 3.50e-05 $\text{erg cm}^{-3} \text{s}^{-1}$

- Pulse Duration:1500 seconds
- Simulation Duration: 1500 second
- Heating partition : 1.0
![](plots_figures/Week_4_5/1500sec_0.01333_peakheating_flare_evo.png)
- total heating energy = 6.3e+26 erg
- peak EM = 8.62e+44 1 / cm3
- Peak GOES class: A0.0333
loops like this needed for an M1 flare: 30043
Peak XRS-A: 8.666422971978346e-12 W / m2
Peak XRS-B: 3.328562915599291e-10 W / m2

![1500second combine plot](Progress_and_docs/plots_figures/Week_4_5/1500sec_0.01333_combine_em_temp_lc.png)

**Key Results**
- TEMPERATURE 
Maximum temperature : 6.088 MK 
Temperature peak time: 800.0 s (13.33 min)
- DENSITY 
Initial density : 2.059e+08 cm^-3
Maximum density : 3.853e+09 cm^-3
Density peak time : 1750.0 s (29.17 min)
Final density : 5.552e+08 cm^-3
- VOLUME EMISSION MEASURE 
Peak volume EM : 7.744e+44 cm^-3
Time of peak EM : 1750.0 s (29.17 min)
 - GOES XRS-A 
Peak XRS-A flux : 8.666e-12 W m^-2
XRS-A peak time : 1070.0 s (17.83 min)
 - GOES XRS-B 
 Peak XRS-B flux: 3.329e-10 W m^-2
XRS-B peak time: 1200.0 s (20.00 min)

**GOES Inversion**
![GOES inversion of low peak heating](Progress_and_docs/plots_figures/Week_4_5/150sec_0.01333_inverse_GOES.png)

- Peak XRS-A: 8.666422971978346e-12 W / m2 
- Peak XRS-B: 3.328562915599291e-10 W / m2
Limit XRS A = 1e-10 W / m^2
limit_XRS b = 3e-8  W / u.m^2
Peak XRS A & B below limit

**3.b. high Peak Heating rate of $2.767 \text{erg cm}^{-1} \text{s}^{-1}$
![Temp, em , GOEs evolution](Progress_and_docs/plots_figures/Week_4_5/1500sec_02.767_peakheating_flare_evo.png)

- total heating energy = 1.3e+29 erg
- peak EM = 1.20e+48 1 / cm3
- peak GOES class: C2.89
- loops like this needed for an M1 flare: 3
- Peak XRS-A: 3.1716644144619e-06 W / m2
- Peak XRS-B: 4.798093475264644e-06 W / m2

![Combine plot](Progress_and_docs/plots_figures/Week_4_5/1500sec_2.767_combine_em_temp_lc.png)

- TEMPERATURE 
Maximum temperature : 28.353 MK 
Temperature peak time: 800.0 s (13.33 min)
 - DENSITY 
Initial density : 2.059e+08 cm^-3
Maximum density : 1.238e+11 cm^-3
Density peak time : 1430.0 s (23.83 min)
Final density : 1.247e+08 cm^-3
- VOLUME EMISSION MEASURE 
Peak volume EM : 7.996e+47 cm^-3
Time of peak EM : 1430.0 s (23.83 min)
- GOES XRS-A 
Peak XRS-A flux : 1.563e-06 W m^-2
XRS-A peak time : 1120.0 s (18.67 min)
- GOES XRS-B 
Peak XRS-B flux : 2.894e-06 W m^-2 
XRS-B peak time : 1230.0 s (20.50 min)

**GOES Inversion**
![GOes inversion](Progress_and_docs/plots_figures/Week_4_5/1500sec_2.767_inverse_GOES.png)
- Peak XRS-A: 3.1716644144619e-06 W / m2 
- Peak XRS-B: 4.798093475264644e-06 W / m2
- Limit XRS A = 1e-10 W / m^2
- limit_XRS b = 3e-8  W / u.m^2
largest difference in T:  1.6e-06
largest difference in EM: 4.2e-06

**Experiment 4: Repeated Heating: Single Pulse Duration of 500 seconds (peak heating rate $0.04 \text{erg cm}^{-3} \text{s}^{-1}$ & $8.3 \text{cm}^{-3} \text{s}^{-1}$)
_Parameters_
- Half-length : 40.0 Mm
- Assumed width : 1.0 Mm
- Cross-sectional area : 7.854e+15 cm^2
- Loop volume : 6.283e+25 cm^3
- Background heating : 3.50e-05 erg cm^-3 s^-1
- Pulse Duration:500 seconds
- Simulation Duration: 5000 second
- Heating partition : 1.0
- 
**Single Pulse: A 500 second duration of Single pulse provided for Low peak heating and higher peak heating.**

**4.a. Low Peak heating rate of $0.04 \text{erg cm}^{-3} \text{s}^{-1}$** <br>
- Pulse Duration:500 seconds
- Simulation Duration: 5000 second
- Heating seconds

<img width="1011" height="911" alt="500sec_0 04_peakheating_flare_evo" src="https://github.com/user-attachments/assets/e208fbad-fc8a-4ca5-8b50-da3e45746ad7" />

- total heating energy = 6.3e+26 erg
- peak EM = 8.62e+44 1 / cm3
- peak GOES class: A0.0555 
- loops like this needed for an M1 flare: 18018
- Peak XRS-A flux : 2.832e-11 W m^-2 XRS-A 
- Peak XRS-B flux : 5.550e-10 W m^-2 

<img width="1111" height="1411" alt="500sec_0 04_combine_em_temp_lc" src="https://github.com/user-attachments/assets/1ecf3609-00f7-413a-a661-bb39c9b2250c" />

**Key results** <br>

- Maximum temperature : 8.240 MK Temperature 
peak time: 258.3 s (4.31 min) 
- Density 
Initial density : 2.059e+08 cm^-3 <br>
Maximum density : 4.066e+09 cm^-3 <br>
Density peak time : 1017.5 s (16.96 min) <br>
Final density : 2.427e+08 cm^-3 <br>

- VOLUME EMISSION MEASURE 
Peak volume EM : 8.622e+44 cm^-3  <br>
Time of peak EM : 1017.5 s (16.96 min) <br>

- GOES XRS-A 
Peak XRS-A flux : 2.832e-11 W m^-2 <br>
XRS-A peak time : 338.3 s (5.64 min) <br>
- GOES XRS-B 
Peak XRS-B flux : 5.550e-10 W m^-2 <br>
XRS-B peak time : 408.3 s (6.81 min) <br>
**GOES Inversion**
  
  <img width="811" height="611" alt="500sec_0 04_inverse_GOES" src="https://github.com/user-attachments/assets/5db0f8c9-510c-47c4-ba47-8f3bb8fc953b" />
- Peak XRS-A: 2.832089848338756e-11 W / m2 <br>
- Peak XRS-B: 5.550138214666862e-10 W / m2 <br>
- Limit XRS A = 1e-10 W / m^2 
- limit_XRS b = 3e-8  W / u.m^2 
Peak XRS A & B below limit <br>

**4.b. High Peak heating rate of 8.3 erg cm^-3^ s^-1^** <br>

<img width="1011" height="911" alt="500sec_8 3_peakheating_flare_evo" src="https://github.com/user-attachments/assets/becd3b7c-0ce8-4b6a-99f8-7c06ef270059" />
- total heating energy = 1.3e+29 erg 
- peak EM = 1.13e+48 1 / cm3 
- peak GOES class: C4.47 
- loops like this needed for an M1 flare: 2 
- GOES XRS-A 
Peak XRS-A flux : 2.881e-06 W m^-2 XRS-A <br>
Peak XRS-B flux : 4.486e-06 W m^-2 <br>

<img width="1111" height="1411" alt="500sec_8 3_combine_em_temp_lc" src="https://github.com/user-attachments/assets/349dfb01-76d4-4b3a-91a1-219b12d377dd" />

**Key Result** <br>
- Maximum temperature : 37.745 MK 
- Temperature peak time: 270.0 s (4.50 min) 
- DENSITY 
Initial density : 2.059e+08 cm^-3 
Maximum density : 1.471e+11 cm^-3
Density peak time : 700.0 s (11.67 min) 
Final density : 1.501e+08 cm^-3

- VOLUME EMISSION MEASURE 
Peak volume EM : 1.128e+48 cm^-3 
Time of peak EM : 700.0 s (11.67 min)

- GOES XRS-A 
Peak XRS-A flux : 2.881e-06 W m^-2 
XRS-A peak time : 470.0 s (7.83 min) 

- GOES XRS-B 
Peak XRS-B flux : 4.468e-06 W m^-2 
XRS-B peak time : 520.0 s (8.67 min)

**GOES Inversion**<br>

<img width="811" height="611" alt="500sec_8 3_inverse_GOES" src="https://github.com/user-attachments/assets/f57e2dc7-235a-40e1-8ce0-04ae706e65b0" />

- Peak XRS-A: 2.8814021129723994e-06 W / m2 Peak XRS-B: 4.467683105381921e-06 W / m2 
- Limit XRS A = 1e-10 W / m^2 
- limit_XRS b = 3e-8  W / u.m^2 
- largest difference in T: 1.7e-06 
- largest difference in EM: 4.1e-06 

**Experiment 4B: Repeated Heating: Repeated heating with a short waiting of 500 second(peak heating rate $0.04 \text{erg cm}^{-3} \text{s}^{-1}$ )**

_Parameters_
- Half-length : 40.0 Mm
- Assumed width : 1.0 Mm
- Cross-sectional area : 7.854e+15 cm^2
- Loop volume : 6.283e+25 cm^3
- Background heating : 3.50e-05 erg cm^-3 s^-1
- Pulse Duration:500 seconds
- Waiting time :500s
- Simulation Duration: 15000 second
- Heating partition : 1.0

![short gap repeated pulse](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/short_gap_500sec_duration_0.04.png)

- total heating energy = 6.3e+26 erg
- peak EM = 5.89e+44 1 / cm3
- peak GOES class: A0.02 loops like this needed for an M1 flare: 50054
- Peak XRS-A: 3.521259227728959e-12 W / m2
- Peak XRS-B: 1.9978532663369848e-10 W / m2

![Combine plot short gap](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/short_gap_500sec_duration_0.04_combine.png)

**Key results**
_Peak heating rate : $(0.04/3) \text{erg cm}^{-3} \text{s}^{-1}$_
- OVERALL TEMPERATURE ---
Maximum temperature : 6.081 MK 
Temperature peak time: 260.0 s (4.33 min)
- OVERALL DENSITY 
 Initial density : 2.059e+08 cm^-3
Maximum density : 3.360e+09 cm^-3
Density peak time : 2820.0 s (47.00 min)
Final density : 2.037e+08 cm^-3
- OVERALL VOLUME EMISSION MEASURE 
Peak volume EM : 5.887e+44 cm^-3
Time of peak EM : 2820.0 s (47.00 min)
- OVERALL GOES XRS-A
Peak XRS-A flux : 3.521e-12 W $\text{m}^{-2}$
XRS-A peak time : 2370.0 s (39.50 min)
- OVERALL GOES XRS-B 
Peak XRS-B flux : 1.998e-10 W$\text{m}^{-2}$
XRS-B peak time : 2390.0 s (39.83 min)

**GOES Inversion**
![Goes inversion short gap](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/short_gap_500sec_duration_0.04_inverse.png)

- Peak XRS-A: 3.521259227728959e-12 W / $\text{m}^2$
- Peak XRS-B: 1.9978532663369848e-10 W / $\text{m}^2$
- Limit XRS A = 1e-10 W / $\text{m}^2$
- limit_XRS b = 3e-8  W / $\text{m}^2$
- Peak XRS A & B below limit.

**Experiment 4.C: Repeated Heating: Repeated heating with a short waiting of 500 second( $8.3 \text{erg cm}^{-3} \text{s}^{-1}$)**
![Short gap high heat](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/short_gap_500sec_duration_8.3.png)
- total heating energy = 1.3e+29 erg
- peak EM = 3.90e+47 1 / cm3
- Peak GOES class: C1.31
- loops like this needed for an M1 flare: 8
- Peak XRS-A: 6.277009282375203e-07 W / m2 
- Peak XRS-B: 1.3067526341989626e-06 W / m2
![Short gap Combine high heating](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/short_gap_500sec_duration_8.3_combine.png)

_Peak heating rate : $(8.3/3) \text{erg cm}^{-3} \text{s}^-{1}$_

- OVERALL TEMPERATURE
Maximum temperature : 27.357 MK 
Temperature peak time: 270.0 s (4.50 min)
- OVERALL DENSITY 
Initial density : 2.059e+08 $\text{cm}^{-3}$
Maximum density : 8.642e+10 $\text{cm}^{-3}$
Density peak time : 2650.0 s (44.17 min)
Final density : 2.053e+08 $\text{cm}^{-3}$

- OVERALL VOLUME EMISSION MEASURE 
Peak volume EM : 3.895e+47 $\text{cm}^{-3}$
Time of peak EM : 2650.0 s (44.17 min)

- OVERALL GOES XRS-A 
Peak XRS-A flux : 6.277e-07 W $\text{m}^{-2}$
XRS-A peak time : 2410.0 s (40.17 min)
- OVERALL GOES XRS-B 
Peak XRS-B flux : 1.307e-06 W $\text{m}^{-2}$
XRS-B peak time : 2460.0 s (41.00 min)

**GOES Inversion**
![Goes inversion short gap high heating](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/short_gap_500sec_duration_8.3_inverse.png)
- Peak XRS-A: 6.277009282375203e-07 W / $\text{m}^2$
- Peak XRS-B: 1.3067526341989626e-06 W / $\text{m}^2$
- Limit XRS A = 1e-10 W / $\text{m}^2$
- limit_XRS b = 3e-8  W / $\text{m}^2$
- largest difference in T: 1.5e-06
- largest difference in EM: 3.9e-06

**Experiment 5: Repeated heating with long waiting of 2500second (peak heating rate $0.04 \text{erg cm}^{-3} \text{s}^{-1}$ & $8.3 \text{cm}^{-3} \text{s}^{-1}$)
_parameter_
- Half-length : 40.0 Mm
- Assumed width : 1.0 Mm
- Cross-sectional area : 7.854e+15 cm^2
- Loop volume : 6.283e+25 cm^3
- Background heating : 3.50e-05 erg cm^-3 s^-1
- Pulse Duration:500 seconds
- Waiting time :2500s
- Simulation Duration: 15000 second
- Heating partition : 1.0
- 
**Experiment 5.a: Repeated heating with long gap but lower heating**
![Repeated heatingn long gap](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/long_gap_500sec_duration_0.04.png)

- total heating energy = 6.3e+26 erg
- peak EM = 2.24e+45 1 / $\text{cm}^3$
- peak GOES class: A0.13
- loops like this needed for an M1 flare: 7707
- Peak XRS-A: 3.677067707640558e-11 W / $\text{m}^2$ 
- Peak XRS-B: 1.2975412816965182e-09 W / $\text{m}^2$

![long gap repeated heating low heating combine plot](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/long_gap_500sec_duration_0.04_combine.png)

**Key Result**
- Peak heating rate : (0.04/3) $\text{erg cm}^{-3} \text{s}^{-1}
- Pulse :[0-500, 3000-3500, 6000-6500s]
- OVERALL TEMPERATURE
Maximum temperature : 6.116 MK 
Temperature peak time: 4850.0 s (80.83 min)
- OVERALL DENSITY
Initial density : 2.059e+08 cm^-3
Maximum density : 6.559e+09 cm^-3
Density peak time : 10860.0 s (181.00 min)
Final density : 4.854e+08 cm^-3
- OVERALL VOLUME EMISSION MEASURE 
Peak volume EM : 2.243e+45 cm^-3
Time of peak EM : 10860.0 s (181.00 min)
- OVERALL GOES XRS-A 
Peak XRS-A flux : 3.677e-11 W m^-2
XRS-A peak time : 9660.0 s (161.00 min)
- OVERALL GOES XRS-B
Peak XRS-B flux : 1.298e-09 W m^-2
XRS-B peak time : 9850.0 s (164.17 min)

**GOES Inversion**
![Goes inversion long gap low heating](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/long_gap_500sec_duration_0.04_inverse.png)
Peak XRS-A: 3.677067707640558e-11 W / $\text{m}^2$
Peak XRS-B: 1.2975412816965182e-09 W / $\text{m}^2$
Limit XRS A = 1e-10 W / $\text{m}^{-2}$
limit_XRS b = 3e-8  W / $\text{m}^{-2}$
Peak XRS A & B below limit
**Experiment 5.b: Repeated heating with long gap but higher heating**
![Repeated heating long gap high heat](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/long_gap_500sec_duration_8.3.png)

- total heating energy = 1.3e+29 erg
- peak EM = 3.90e+47 1 / $\text{cm}^3$
- peak GOES class: C6.05
- loops like this needed for an M1 flare: 2
- Peak XRS-A: 3.415040561428649e-06 W / m2
- Peak XRS-B: 6.045081730702768e-06 W / m2

![Repeated heating combine plot with long gap high heat](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/long_gap_500sec_duration_8.3_combine.png)
**Key Results**
- OVERALL TEMPERATURE
Maximum temperature : 27.782 MK 
Temperature peak time: 4820.0 s (80.33 min)
- OVERALL DENSITY 
Initial density : 2.059e+08 $\text{cm}^{-3}$
Maximum density : 1.736e+11 $\text{cm}^{-3}$
Density peak time : 10350.0 s (172.50 min) 
Final density : 1.084e+08 $\text{cm}^{-3}$
- OVERALL VOLUME EMISSION MEASURE 
Peak volume EM : 1.571e+48 $\text{cm}^{-3}$
Time of peak EM : 10350.0 s (172.50 min)
- OVERALL GOES XRS-A 
Peak XRS-A flux : 3.415e-06 W $\text{m}^{-2}$
XRS-A peak time : 9760.0 s (162.67 min)
- OVERALL GOES XRS-B 
Peak XRS-B flux : 6.045e-06 W $\text{m}^{-2}$
XRS-B peak time : 9950.0 s (165.83 min)

**GOES Inversion**
![GOES Inversion High Heat](Progress_and_docs/plots_figures/Week_4_5/repeated_heating/long_gap_500sec_duration_8.3_inverse.png)

- Peak XRS-A: 3.415040561428649e-06 W / $\text{m}^{2}$
- Peak XRS-B: 6.045081730702768e-06 W / $\text{m}^{2}$
Limit XRS A = 1e-10 W / $\text{m}^{2}$
limit_XRS b = 3e-8  W / $\text{m}^{2}$
largest difference in T: 1.8e-06 largest difference in EM: 4.2e-06