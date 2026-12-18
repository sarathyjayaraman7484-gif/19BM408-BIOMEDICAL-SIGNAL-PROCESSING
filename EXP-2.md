# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/14f00077-c41d-4689-b3ec-2e53b84c9016" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/2e26b2f8-0ff5-4eed-a017-94ac912a5d48" />

# OUTPUT GRAPH :
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/8136609d-b39e-4db4-81a7-040a5fb53346" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/4f86636c-5007-459a-b186-24eba2ae00c6" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



