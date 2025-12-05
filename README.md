# AM_Using_PYTHON

# AM-using-Python

Aim

To implement and analyze amplitude modulation (AM) using Python's NumPy and Matplotlib libraries. 

Apparatus Required

1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer
  
Theory

Amplitude Modulation (AM) is a method of transmitting information using a carrier wave by varying its amplitude in proportion to the instantaneous amplitude of the input (message) signal, while the frequency and phase remain constant.


Algorithm


1.	Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
2.	Generate Time Axis: Create a time vector for the signal duration.
3.	Generate Message Signal: Define the message signal as a cosine wave.
4.	Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
5.	Generate AM Signal: Apply the AM modulation formula to obtain the modulated signal.
6.	Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.

Program
```
import numpy as np
import matplotlib.pyplot as plt

Am=2.8
Ac=5.6
fm=174
fc=1740
fs=17400
mu=0.8
t=np.arange(0,3/fm,1/fs)
m=Am*np.cos(2*np.pi*fm*t)
c=Ac*np.cos(2*np.pi*fc*t)
eAM=Ac*(1+mu*(m/Am))*np.cos(2*np.pi*fc*t)
plt.subplot(3,1,1)
plt.plot(t,m)
plt.grid()
plt.subplot(3,1,2)
plt.plot(t,c)
plt.grid()
plt.subplot(3,1,3)
plt.plot(t,eAM)
plt.grid()

plt.tight_layout()
plt.show()

```

Output Waveform

<img width="624" height="470" alt="image" src="https://github.com/user-attachments/assets/32ba0c36-8b4b-4f6e-be7c-91bb20f0e737" />



Tabular Column

![WhatsApp Image 2025-12-05 at 18 12 24_a619acab](https://github.com/user-attachments/assets/03d436ff-39c6-4160-ad14-730302e3fb2c)





Result

The message signal, carrier signal, and amplitude modulated (AM) signal will be displayed in separate plots. The modulated signal will show amplitude variations corresponding to the amplitude of the message signal.
