# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/77d8862d-4316-4bd0-b191-ceffedc0cd1f" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/ed1e962f-3db9-4cc2-8c6e-dab57decc2b9" />


# OUTPUT GRAPH:
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/f3deef9c-8ddd-4c26-bdc6-e73b9e70bfad" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/2f2d5dd2-fb76-4d4f-b42e-389829607e3c" />

# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



