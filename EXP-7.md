# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1080" height="1552" alt="image" src="https://github.com/user-attachments/assets/fdaa3d4d-72fa-4496-b465-c6efc4d5dbf3" />
<img width="1080" height="1376" alt="image" src="https://github.com/user-attachments/assets/d3130513-a23e-47b7-ae91-06b651e61bc7" />

# OUTPUT GRAPH :
<img width="1080" height="1468" alt="image" src="https://github.com/user-attachments/assets/ce57e98b-59b5-4c3a-8f82-ef888bf15767" />

# RESULT :
The FIR filter was designed using Rectangular window.
