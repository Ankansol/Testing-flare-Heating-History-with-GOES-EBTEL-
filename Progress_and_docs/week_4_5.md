# Week 4 & 5 
## Task Done
- Run and study the example and guide provided regarding the synthetic GOES Light curve\
- Experiment with a single pulse of 500 seconds for two different peak heating rates ($0.04 \text{erg cm}^-3 \text{s}^-1$ & $8.3 \text{erg cm}^-3 \text{s}^-1$) and make a synthetic GOES Light curve.\
- Experimented with a single pulse of different pulse durations of 250 seconds & 1500 seconds for both peak heating rates & made a synthetic GOES light curve.\
- Experimented with 3 repeated pulses ( single pulse, three repeated pulses with a short waiting time & three pulses with a long waiting time) for peak heating rates of $0.04 \text{erg cm}^-3 \text{s}^-1$ & $8.3 \text{erg cm}^-3 \text{s}^-1 and made a synthetic GOES light curve.\
## Results of Experiment
**Experiment 1: Single Pulse Duration of 500 second (peak heating rate $0.04\text{ erg cm}^{-3}\text{ s}^{-1}$ & $8.3\text{ erg cm}^{-3}\text{ s}^{-1}$**

_Parameters_
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 $\text{cm}^2$ 
- Loop volume : 6.283e+25 $\text{cm}^3 $
- Background heating : 3.50e-05 $\text{erg cm}^-3 \text{s}^-1$
**1.a. Low Peak heating rate of $0.04 \text{erg cm}^-3^ \text{s}^-1^$** <br>
- Pulse Duration:500 seconds
- Simulation Duration: 5000 second
- Heating partition : 1.0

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

**Experiment 3: Single Pulse Duration of 1500 second (peak heating rate rate $0.01333 \text{erg cm}^-3 \text{s}^-1$ & $2.767 \text{erg cm}^-3 \text{s}^-1 )**<br>
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.85e+15 cm2
- Loop volume : 6.283e+25 cm3
- Background heating : 3.50e-05 erg cm^-3 s^-1

- Pulse Duration:1500 seconds
= Simulation Duration: 1500 second
- Heating partition : 1.0
![](Testing-flare-Heating-History-with-GOES-EBTEL-/Progress_and_docs/plots_figures/Week_4_5/1500sec_0.01333_peakheating_flare_evo.png)
