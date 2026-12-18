# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1600" height="1155" alt="image" src="https://github.com/user-attachments/assets/349ff1d6-a9a6-4e5a-9254-d07277ba2d4c" />
<img width="985" height="1534" alt="image" src="https://github.com/user-attachments/assets/77361310-47e3-4244-b6cc-ae5d95bc896e" />

# OUTPUT GRAPH :
<img width="1080" height="1585" alt="image" src="https://github.com/user-attachments/assets/519c7b66-e4f5-4bdb-8307-901ef69820e3" />

# RESULT :
The FIR filter was designed using Hamming window .

