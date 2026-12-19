# Week 4 & 5 
## Task Done
- Run and study the example and guide provided regarding the synthetic GOES Light curve\
- Experiment with a single pulse of 500 seconds for two different peak heating rates (0.04 erg cm^-3^ s^-1^ & 8.3 erg cm^-3^ s^-1^) and make a synthetic GOES Light curve.\
- Experimented with a single pulse of different pulse durations of 250 seconds & 1500 seconds for both peak heating rates & made a synthetic GOES light curve.\
- Experimented with 3 repeated pulses ( single pulse, three repeated pulses with a short waiting time & three pulses with a long waiting time) for peak heating rates of 0.04 erg cm^-3 s^-1 & 8.3 erg cm^-3 s^-1 and made a synthetic GOES light curve.\
## Results of Experiment
**Experiment 1: Single Pulse Duration of 500 second (peak heating rate 0.04 erg cm^-3^ s^-1^ & 8.3 erg cm^-3^ s^-1^)**
_Parameters_
- Half-length : 40.0 Mm 
- Assumed width : 1.0 Mm 
- Cross-sectional area : 7.854e+15 cm^2^ 
- Loop volume : 6.283e+25 cm^3 
- Background heating : 3.50e-05 erg cm^-3 s^-1
**1.a. Low Peak heating rate of 0.04 erg cm^-3^ s^-1^**
- Pulse Duration:500 seconds
- Simulation Duration: 5000 second
- Heating partition : 1.0
<img width="1011" height="911" alt="500sec_0 04_peakheating_flare_evo" src="https://github.com/user-attachments/assets/e208fbad-fc8a-4ca5-8b50-da3e45746ad7" />
- total heating energy = 6.3e+26 erg\ 
- peak EM = 8.62e+44 1 / cm3\
- peak GOES class: A0.0555 \
- loops like this needed for an M1 flare: 18018\
- Peak XRS-A flux : 2.832e-11 W m^-2 XRS-A \
- Peak XRS-B flux : 5.550e-10 W m^-2 \
<img width="1111" height="1411" alt="500sec_0 04_combine_em_temp_lc" src="https://github.com/user-attachments/assets/1ecf3609-00f7-413a-a661-bb39c9b2250c" />
**Key results** \
- Maximum temperature : 8.240 MK Temperature \
peak time: 258.3 s (4.31 min) \
- Density \
Initial density : 2.059e+08 cm^-3 \
Maximum density : 4.066e+09 cm^-3 \
Density peak time : 1017.5 s (16.96 min) \
Final density : 2.427e+08 cm^-3 \

- VOLUME EMISSION MEASURE \
Peak volume EM : 8.622e+44 cm^-3  \
Time of peak EM : 1017.5 s (16.96 min) \

- GOES XRS-A \
Peak XRS-A flux : 2.832e-11 W m^-2 \
XRS-A peak time : 338.3 s (5.64 min) \
- GOES XRS-B \
Peak XRS-B flux : 5.550e-10 W m^-2 \
XRS-B peak time : 408.3 s (6.81 min) \
**GOES Inversion** \
  <img width="811" height="611" alt="500sec_0 04_inverse_GOES" src="https://github.com/user-attachments/assets/5db0f8c9-510c-47c4-ba47-8f3bb8fc953b" />
- Peak XRS-A: 2.832089848338756e-11 W / m2 \
- Peak XRS-B: 5.550138214666862e-10 W / m2 \
- Limit XRS A = 1e-10 W / m^2 \
- limit_XRS b = 3e-8  W / u.m^2 \
Peak XRS A & B below limit \

**1.b. High Peak heating rate of 8.3 erg cm^-3^ s^-1^** \
<img width="1011" height="911" alt="500sec_8 3_peakheating_flare_evo" src="https://github.com/user-attachments/assets/becd3b7c-0ce8-4b6a-99f8-7c06ef270059" />
- total heating energy = 1.3e+29 erg \
- peak EM = 1.13e+48 1 / cm3 \
- peak GOES class: C4.47 \
- loops like this needed for an M1 flare: 2 \
- GOES XRS-A \
Peak XRS-A flux : 2.881e-06 W m^-2 XRS-A \
Peak XRS-B flux : 4.486e-06 W m^-2 \
<img width="1111" height="1411" alt="500sec_8 3_combine_em_temp_lc" src="https://github.com/user-attachments/assets/349dfb01-76d4-4b3a-91a1-219b12d377dd" />
**Key Result** \
- Maximum temperature : 37.745 MK \
- Temperature peak time: 270.0 s (4.50 min) \
- DENSITY \
Initial density : 2.059e+08 cm^-3 \
Maximum density : 1.471e+11 cm^-3 \
Density peak time : 700.0 s (11.67 min) \
Final density : 1.501e+08 cm^-3 \
- VOLUME EMISSION MEASURE \
Peak volume EM : 1.128e+48 cm^-3 \
Time of peak EM : 700.0 s (11.67 min) \
- GOES XRS-A \ 
Peak XRS-A flux : 2.881e-06 W m^-2 
XRS-A peak time : 470.0 s (7.83 min) 
- GOES XRS-B \
Peak XRS-B flux : 4.468e-06 W m^-2 
XRS-B peak time : 520.0 s (8.67 min)

**GOES Inversion**\
<img width="811" height="611" alt="500sec_8 3_inverse_GOES" src="https://github.com/user-attachments/assets/f57e2dc7-235a-40e1-8ce0-04ae706e65b0" />

- Peak XRS-A: 2.8814021129723994e-06 W / m2 Peak XRS-B: 4.467683105381921e-06 W / m2 \
- Limit XRS A = 1e-10 W / m^2 \
- limit_XRS b = 3e-8  W / u.m^2 \
- largest difference in T: 1.7e-06 \
- largest difference in EM: 4.1e-06 \
