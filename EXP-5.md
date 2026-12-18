# DESIGN OF DIGITAL BUTTERWORTH LOW PASS FILTER USING BILINEAR TRANSFORMATION
# Aim:

To design a digital Butterworth low pass filter using the bilinear transformation method in MATLAB satisfying the given constraints:

0.707≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.08;0.4π≤ω≤π

Assume sampling period T=1second.

# APPARATUS REQUIRED :
MATLAB software
Computer system

Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.4π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.707)=3" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.08)≈21.94" dB"

Sampling period:

T=1" second"

# THEORY :
The Butterworth filter is a maximally flat magnitude filter with no ripples in the passband and stopband.
The bilinear transformation converts an analog filter into a digital filter using the relation:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is done to compensate for frequency distortion introduced by bilinear transformation.
The steps involved are:

1)Prewarp digital frequencies to analog frequencies.  

2)Design analog Butterworth filter.
  
3)Convert analog filter into digital filter using bilinear transformation.
  
4)Plot magnitude and phase response.

# ALGORITHM :

1.	Specify passband and stopband edge frequencies.
2.	Convert digital frequencies to analog frequencies using pre-warping.
3.	Compute filter order and cutoff frequency using Butterworth approximation.
4.	Design analog Butterworth low pass filter.
5.	Convert analog filter into digital filter using bilinear transformation.
6.	Plot frequency response using freqz.
7.	Verify whether the filter satisfies the given constraints.

# MATLAB CODE :
<img width="1600" height="1293" alt="image" src="https://github.com/user-attachments/assets/20ea92e7-34ab-44f7-b938-7f8c4e3bc1c6" />
<img width="941" height="1600" alt="image" src="https://github.com/user-attachments/assets/fece12f1-df1d-4418-aa07-647bc5448c7b" />
<img width="1080" height="1373" alt="image" src="https://github.com/user-attachments/assets/61f37941-97c9-4986-bce8-df67c0703ebb" />

# OUTPUT GRAPH :
<img width="1080" height="1467" alt="image" src="https://github.com/user-attachments/assets/cbee23a2-85cc-4f58-a1de-3d3665c8c1cc" />
<img width="1588" height="1600" alt="image" src="https://github.com/user-attachments/assets/324470f4-fa9d-442f-b1fb-d29ac40c5c0a" />
<img width="1080" height="1482" alt="image" src="https://github.com/user-attachments/assets/5deb4ff2-ebb1-4b8a-8f88-aafbf267ad33" />

# RESULT:
A digital Butterworth low pass filter satisfying the given constraints was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.



