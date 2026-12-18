# Task Done
1. Executed the Synthetic GOES light Curve through the given Example of 60seconds\
2. Run the synthetic Goes for 500second duration of our own peak heating rate.\

Problem: Didnt quite understand the synthetic GOES Light Curve. Discussed with professor during the weekly meeting.\
I refer the short guide provided by prof. Hayes: https://hackmd.io/@14zc1GGuQkukmpqbIieiiw/ryCRJF_pMe \

**1. Pulse duration of 60 second with peak heating rate 8.3 erg cm^-3^ s^-1^.**\
<img width="811" height="911" alt="temp_em_lc_60sec" src="https://github.com/user-attachments/assets/bdd0bdf5-d859-4719-bdd5-92578ed9a901" />
- Loop Half Length: 30 Mm\
- Pulse Duration: 60 Seconds\
- Partition: 1\
- Peak Heating rate: 8.3 erg cm^-3 s^-1\
- Simulation Duration: 3000s\
- Width: 1Mm\
- Area = 7.85e+15 cm2,\ 
- Volume = 4.71e+25 cm3\
- total heating energy = 1.2e+28 erg,\
- peak EM = 6.63e+46 1 / cm3\
- peak GOES class: B1.88 \
- loops like this needed for an M1 flare: 53\
<img width="1111" height="1411" alt="Temp_em_density_light_curve_60second" src="https://github.com/user-attachments/assets/b29d1ee8-2e8e-49b6-8279-3384011fb718" />

**--- TEMPERATURE ---**\
 Maximum temperature: 33.529 MK\
 Temperature peak time: 32.5 s (0.54 min)\
 
**--- DENSITY ---**\
 Initial density: 2.025e+08 cm-3\ 
Maximum density: 4.117e+10 cm-3 \
Density peak time: 217.9 s (3.63 min)\ 
Final density: 9.286e+07 cm-3 \

**--- VOLUME EMISSION MEASURE ---**\ 
Peak volume EM : 6.629e+46 cm-3 \
Time of peak EM: 217.9 s (3.63 min)\ 

**--- GOES XRS-A --**\
Peak XRS-A flux: 1.035e-07 W m-2\ 
XRS-A peak time: 54.9 s (0.91 min)\ 
**--- GOES XRS-B ---** \
Peak XRS-B flux: 1.877e-07 W m-2\ 
XRS-B peak time: 60.0 s (1.00 min)\
<img width="811" height="611" alt="GOES_inverse_60second" src="https://github.com/user-attachments/assets/bc6dfcbf-43ff-4520-a635-83afb3f2c1b5" />
**2. Pulse duration of 500 second with peak heating rate 8.3 erg cm^-3^ s^-1^.**\
<img width="911" height="1011" alt="lc_3btel_calculated_500s" src="https://github.com/user-attachments/assets/6f5023ea-afd7-4b70-9638-9840acda62de" />

**For 500s duration** \
- area = 7.85e+15 cm2, \
- strand_volume = 6.28e+25 cm3\
- total heating energy = 6.3e+26 erg,\ 
-n  peak EM = 8.62e+44 1 / cm3\

- Peak temperature : 8.24 MK at 258.3 s\
- Peak density     : 4.066e+09 cm^-3 at 1017.5 s\
- Peak EM          : 8.622e+44 cm^-3 at 1017.5 s\
- Total excess energy: 6.283e+26 erg \
- Excess energy density: 10.00 erg / cm3\
- Total excess energy: 6.283e+26 erg\

<img width="1011" height="1111" alt="em_temp_desnity_500s" src="https://github.com/user-attachments/assets/db74db95-72c1-4753-84dd-b0d824dc9cb8" />

<img width="811" height="611" alt="error in comparison" src="https://github.com/user-attachments/assets/d1ffef5e-8ea2-4d69-bec0-06a186ee89cc" />







