---

# Amplitude Modulation using Python

## Aim

To implement and analyze amplitude modulation (AM) using Python's **NumPy** and **Matplotlib** libraries.

---

## Apparatus Required

**Software:** Python with NumPy and Matplotlib libraries

**Hardware:** Personal Computer

---

## Theory

Amplitude Modulation (AM) is a technique used in electronic communication, primarily for transmitting information via a radio carrier wave.
In AM, the amplitude of the carrier wave is varied in proportion to that of the message signal.

The general form of an AM signal is:

<p align="center"> <img width="368" height="266" alt="image" src="https://github.com/user-attachments/assets/54914a43-033c-4d65-80ff-bb6c4a9db42c" /> </p>

---

## Algorithm

1. **Initialize Parameters:** Set the values for carrier frequency, message frequency, and sampling frequency.
2. **Generate Time Axis:** Create a time vector for the signal duration.
3. **Generate Message Signal:** Define the message signal as a cosine wave.
4. **Generate Carrier Signal:** Define the carrier signal as a cosine wave.
5. **Modulate Signal:** Apply the AM formula to obtain the modulated signal.
6. **Plot the Signals:** Use Matplotlib to plot the message signal, carrier signal, and modulated signal.

---

## Python Code

```python
import numpy as np
import matplotlib.pyplot as plt

Am=2.2
Ac=4.4
fc=2040
fm=204
fs=20400
t=np.arange(0,2/fm,1/fs)

m=Am*np.cos(2*np.pi*fm*t)
c=Ac*np.cos(2*np.pi*fc*t)
eam=(Ac+Am*np.cos(2*np.pi*fm*t))*np.cos(2*np.pi*fc*t)

plt.subplot(3,1,1)
plt.plot(t,m)
plt.show()

plt.subplot(3,1,2)
plt.plot(t,c)
plt.show()

plt.subplot(3,1,3)
plt.plot(t,eam)
plt.show()
```

## Output

<img width="554" height="152" alt="image" src="https://github.com/user-attachments/assets/54a1e409-9a30-4489-9a98-8052e1261b52" />

<img width="567" height="152" alt="image" src="https://github.com/user-attachments/assets/b7c481f1-61b1-4b7b-8959-e78a1ccdb995" />

<img width="554" height="152" alt="image" src="https://github.com/user-attachments/assets/464705c0-d8dc-4641-93b6-4bcc857cf7c8" />

---

## Manual Calculation

![WhatsApp Image 2025-10-27 at 17 03 57_d81d08ca](https://github.com/user-attachments/assets/eff70bfe-6483-437c-94a3-e69ecef11db1)

![WhatsApp Image 2025-10-27 at 17 03 55_9506190d](https://github.com/user-attachments/assets/0e61cc51-512e-42dc-9992-e9483feb5b42)

## Result

The message signal, carrier signal, and amplitude modulated (AM) signal are displayed in separate plots.
Thus, amplitude modulation is successfully implemented using **NumPy** and **Matplotlib**.

