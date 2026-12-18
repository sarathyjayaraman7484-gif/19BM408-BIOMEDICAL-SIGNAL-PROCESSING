# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1479" height="1600" alt="image" src="https://github.com/user-attachments/assets/c3dbb444-fa07-426e-a462-aac4b7e56fa4" />
<img width="1080" height="1323" alt="image" src="https://github.com/user-attachments/assets/9f4f6206-aaf5-4ff0-a3b7-aa5aa3ef70ea" />

# OUTPUT GRAPH :
<img width="1080" height="1394" alt="image" src="https://github.com/user-attachments/assets/65a09b34-352a-4582-9415-e9f27b78ea0a" />

# RESULT :
The FIR filter was designed using Hanning window.
