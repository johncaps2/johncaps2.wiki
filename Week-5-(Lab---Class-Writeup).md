# Goal
The goal of this lab was to observe the behavior at work for Simple Harmonics, to import a set of data (following our procedure to collect it) for calculating the position of a mass that oscillates on a spring as well as making a function of time to study our analytical solution that gets presented as well. 
# Overview
This week, we started with an introduction to a Simple Harmonic Oscillator. This is an object that uses Hooke's law to describe the spring behavior, which states that Fs = -kx. We divided the lab portion into two parts, with the first part being covered below:

## Lab 5: Part 1

With the table below, we can observe each individual factor for the equation of the mass on a harmonic spring, its significance and how they relate to this equation. 


<img width="358" alt="Screen Shot 2024-02-21 at 12 59 37 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/c9db5c11-0e9d-444d-8573-51009d6f46b0"> 


In the first portion of this lab, our group set up a ring stand that had a mass oscillating vertically to capture its motion and how its position changed over the trials. Pictured below is our ring stand, as well as a procedure that outlines our steps taken to ensure we followed the experiment to the best of our ability. 

<img width="402" alt="Screen Shot 2024-02-19 at 4 02 29 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/29d8951e-392f-471f-83cd-e86b3c827df5">


**Procedure**
1. Set up our ring stand with a 100g weight, a Vernier direct motion sensor vertically underneath the path of oscillation, a 2 kg to hold the stand onto the table and a spring for our oscillation pth.
2. Download the software file on one of our group's laptops (we used Collin's), and begin to run the experiment.
3. Hold the weight down to feel tension in the spring, and release it. Upon its release, collect the data to our sensor.
4. Ensure the data and graph look correct, then share it with the group and evaluate.

In the second segment of this lab, we just upload all of the data that we have collected at this point into the colab, where we can break it down and start to analyze it. This is the code used to bring our data into the experiment below.

```
from google.colab import files

uploaded = files.upload()

for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))

from astropy.table import Table
data = Table.read("csv-export.csv")
print(data)

time = data['Data Set 1:Time(s)']
position = data['Data Set 1:Position(m)']

# subtract the mean of the position from the position
import numpy as np
position_value = np.mean(position) - position
```
# Important Figures
The third part of the first portion was to physically plot the first set of data that we have, which contains our graph and its changes in position and time through its oscillatory behavior in the graph.

```
plt.figure(figsize = (6,6))
plt.plot(time,position_value,'k*')
plt.xlabel('Time')
plt.ylabel('Position')
plt.title('SHM Graph')
plt.show()
```
<img width="418" alt="Screen Shot 2024-02-21 at 1 11 19 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/c4453cc1-6e53-4cb2-bfed-598e378a723e">

Now that we have our original position/time plot, we can now estimate the amplitude and period of our motion below. We selected our values based on the graph's behavior and how large the amplitude spanned (as well as the duration of the period from trough to trough). We also needed to calculate our angular frequency (omega) from the value of our period, and all are shown below.

```
A = 0.1 # amplitude in m
T = 1.25 # period in sec
omega = (2*np.pi)/T
phi= 0.35
```

Following this, we have to establish a new function that can plot our analytic solution (which runs through old code as well) by calling on new parameters for the amplitude and trough. From here, we also go on to plot this graph below with our analytic solution. 

```
def SHO(A, omega, phi, t):
  position = A * np.cos((omega*t)-phi)
  return position
analytic_soln = SHO(A, omega, phi, time)
# this analytic_soln line recalls our function to allow us to create a value for our SHO.
plt.plot(time,analytic_soln,'b-', label = "Analytic Soln")
plt.plot(time,position_value,'ko', label = "SHM line")
plt.xlabel("Time(s)")
plt.ylabel("Mean Position (m)")
plt.legend()
plt.title("Mean Position v. Time with Analytic Solution")
```

<img width="439" alt="Screen Shot 2024-02-21 at 1 20 10 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/b06e18a9-36a2-4a40-a3f6-8766d99cf2b3">

After we create our new plots, we now can calculate our spring constant and initial conditions. 

```
# calculate spring constant
m = .100 #this value is in kg
K = (omega**2)*m
print(f"The value of our spring constant is {K:.2f}")
# calculate initial position
initial_pos = position[0]
print(f" Our initial position value is {initial_pos:.3f}")
# calculate initial velocity
initial_velocity = (position[1] - position[0]) / (time[1] - time[0])
print(f" Our initial velocity is {initial_velocity:.3f}")
```