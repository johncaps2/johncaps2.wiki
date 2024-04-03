# Goal
The goal of this lab was to observe the behavior at work for Simple Harmonics, to import a set of data (following our procedure to collect it) to be able to calculate the position of a mass that oscillates on a spring. Simple Harmonic Motion is when an object is subjected to a restoring force that is equal to the magnitude of the initial motion in one direction. There is an equation for special cases where a force may be subjected to a spring force, which we will use later on. We also want to generate a function of time to study our analytical solution that gets presented as well so that we can learn how our setup can be interpreted for its position, amplitude, and other important variables over time. 
# Overview
This week, we started with an introduction to a Simple Harmonic Oscillator. This is an object that uses Hooke's law to describe the spring behavior, which states that Fs = -kx. We divided the lab portion into two parts, with the first part being covered below:

## Lab 5: Part 1

With the table below, we can observe each individual factor for the equation of the mass on a harmonic spring, its significance and how they relate to this equation. This is important because it gives us clarity for how to approach our SHM solution and a way to generate the values we want to interpret due to this motion. 


<img width="358" alt="Screen Shot 2024-02-21 at 12 59 37 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/c9db5c11-0e9d-444d-8573-51009d6f46b0"> 


In the first portion of this lab, our group set up a ring stand that had a mass oscillating vertically to capture its motion and how its position changed over the trials. We assembled our ring stand to be set on our table with a motion detector below it to observe the motion of the mass falling vertically on the spring. Pictured below is our ring stand, as well as a procedure that outlines our steps taken to ensure we followed the experiment to the best of our ability. 

<img width="402" alt="Screen Shot 2024-02-19 at 4 02 29 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/29d8951e-392f-471f-83cd-e86b3c827df5">


**Procedure**
1. Set up our ring stand with a 100g weight, a Vernier direct motion sensor vertically underneath the path of oscillation, a 2 kg to hold the stand onto the table and a spring for our oscillation pth.
2. Download the software file on one of our group's laptops (we used Collin's), and begin to run the experiment.
3. Hold the weight down to feel tension in the spring, and release it. Upon its release, collect the data to our sensor.
4. Ensure the data and graph look correct, then share it with the group and evaluate.

In the second segment of this lab, we just upload all of the data that we have collected at this point into the colab, where we can break it down and start to analyze it. This is important because it lists our data file in a way that we can see the time, position and acceleration in the cell below it for 100 values. This is the code used to bring our data into the experiment below as well as the table that displays a portion of the dat set from the csv-export file. 

```python
from google.colab import files

uploaded = files.upload()

for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))

from astropy.table import Table
data = Table.read("csv-export.csv")
print(data)
```
<img width="457" alt="Screen Shot 2024-04-03 at 6 18 28 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/88d52841-b9b1-4045-b54d-ee26f906dd3c">



```python
time = data['Data Set 1:Time(s)']
position = data['Data Set 1:Position(m)']

# subtract the mean of the position from the position
import numpy as np
position_value = np.mean(position) - position
```
# Important Figures
The third part of the first portion was to physically plot the first set of data that we have, which contains our graph and its changes in position and time through its oscillatory behavior in the graph.

```python
plt.figure(figsize = (6,6))
plt.plot(time,position_value,'k*')
plt.xlabel('Time')
plt.ylabel('Position')
plt.title('SHM Graph')
plt.show()
```
<img width="418" alt="Screen Shot 2024-02-21 at 1 11 19 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/c4453cc1-6e53-4cb2-bfed-598e378a723e">

Now that we have our original position/time plot, we can now estimate the amplitude and period of our motion below. We selected our values based on the graph's behavior and how large the amplitude spanned (as well as the duration of the period from trough to trough). We estimated that the amplitude that should be selected is 0.1, as this is the length of the wave from its peak to the centerline. Our period is also 1.25 seconds as this is the amount of time our wave fully completed one wavelength in across our graph. We also needed to calculate our angular frequency (omega) from the value of our period, and all are shown below.

```python
A = 0.1 # amplitude in m
T = 1.25 # period in sec
omega = (2*np.pi)/T
phi= 0.35
```

Following this, we have to establish a new function that can plot our analytic solution (which runs through old code as well) by calling on new parameters for the amplitude and trough. The new function that we make is important as it brings the SHO equation into our code by setting it equal to the position of our mass that we have been plotting. From here, we can set up two different plots: one plot with time against our analytic solution (which calls the SHO function with set values), and a plot with time going against position_value, which we previously set equal to the mean position values minus the position values from our data set. 

python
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

This graph, as previously stated, is important because it displays the analytic solution that we have called from our code with its given values to fill in the SHO equation, as well as highlighting data points that match and sit on the analytic solution line. Through overplotting our data, we can see that our solution is indicative of that of good SHM motion, as this wave exhibits good motion. 

After we create our new plots, we now can calculate our spring constant and initial conditions. 

```python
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

I was able to print these solutions out by setting the mass value to 100 grams, and then plugging it into the relation for a spring constant to determine the value of K, which is 2.53. The initial position value was calculated by calling the first value of our position_value function, which is 0.1. This value makes sense as it is the starting point for the SHM graph we saw previously. The initial velocity value was taken from firstly subtracting the initial position value from the second one, and then dividing this difference by the difference of the second and first time values from our list. Our initial velocity was -0.074 m/s. 



## Lab 5: Part 2
For the second part of the fifth lab, we wanted to touch up on SHM again, but we now want to incorporate the Euler Method to interpret how it can affect our data. The Euler Method is significant because it allows us to approximate the values from our different functions and advance these terms in increasing sequences so we can create approximations based off of the data we receive, collect and display. 

The first part of this lab was to code in a function that would calculate our acceleration values. We input our spring constant (k), our mass and the displacement value that we obtain from equilibrium. We create this function based off of Hooke's law, which states that the acceleration is equal to (-k/m)*dx.

```python
def acceleration(k, m, dx):
  """
  description: This function is able to calculate the acceleration of our spring with our mass and displacement along with the spring constant.

  parameters: Spring constant (k), mass (m), and the displacement from equilibrium (dx)

  return: acceleration


  """
  # your code here
  a = (-k/m)*dx

  return a
```

We then go on to make separate position and velocity arrays, which we need to initialize and then calculate them. The purpose of these is to set up empty arrays that we can pass our values through once we are able to determine our given values, which will be given directly to the inputs we have. We generate these empty arrays by setting each value we call back equal to np.zeros(nsteps). For our initialize function, we pass through the initial position and velocity, maximum time and a time stop dt. We in return will get separate arrays for time, position and velocity. It is important to note that for our position and velocity arrays, we have two initial conditions; position[0] = x0, and velocity[0] = v0.

```python
def initialize(x0, v0, tmax, dt):
  """
  description: initialize parameters into empty arrays for time, position, velocity

  parameters: x0, v0, tmax, dt

  return: time, position, velocity


  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)

  position[0] = x0
  velocity[0] = v0
  return time, position, velocity
```

Next, we make a function to perform an Euler calculation for our arrays. We pass all of the previously created arrays from the initialize function as inputs, and we also call on the amplitude, spring constant k, mass of the spring m, and a time stop dt for our inputs. We also bring back an old function that calculated the Single Harmonic Oscillator's position from the first part of the lab, using the equation for Harmonic motion. This equation that we recall is simply the formula that is used for SHM. 

```python
def calculate(time, position, velocity, A, k, m, dt):
  """
  description: Here, we want to calculate values for the time position and velocity arrays

  parameters: time, position, velocity, k, m, dt

  return: time, position, velocity
  """

  # your code here
  omega = np.sqrt(k/m)
  phi = 0.35

  for i in range(1, len(time)):
    position[i] = position[i-1] + velocity[i-1]*dt
    velocity[i] = velocity[i-1] + acceleration(k, m, position[i-1])*dt
    time[i] = time[i-1] + dt

  return time, position, velocity

def SHO_position(A, omega, phi, t):
  position = A * np.cos((omega*t)-phi)
  return position
```

Following these two functions, we can now pull together our functions and call them to display the effects of Harmonic motion. This is where we make the main part of our program where we want to display our position values and analytic solution that models the SHM motion that is performed from a mass on a spring. We have two lines of plot for this graph; the first one is a position vs. time graph, and the second one that we have shows our analytic solution against time. The purpose of having these two separate graph lines is to see the differences of the SHO analytic position as opposed to the calculated position. Note that we recall x0 and vx0 from calculated values for the initial position and velocity for the last three cells at the end of the first lab. 

```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.100
vx0 = -0.074

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.1
m = 0.1 # this mass is in kg
k = 2.53
# Enter the period you determined from Part 1
T = 1.25

# recall omega and phi
omega = (np.pi*2)/T
phi = 0.35

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
time, position, velocity = initialize(x0, vx0, tmax, dt)

print(position[0],A)
# call calculate
time, position, velocity = calculate(time, position, velocity, A, k, m, dt)

# call the function above for our analytic solution
analytic_solution = SHO_position(A, omega, phi, time)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize = (8,6))
plt.plot(time,position,'b-', label = "Position")
plt.plot(time,analytic_solution,'m-', label = "Analytic Solution")
plt.xlabel("Time(s)")
plt.ylabel("Position (m)")
plt.legend()
plt.title("Position v. Time Graph")

```

<img width="526" alt="Screen Shot 2024-02-22 at 12 03 55 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/661ac47a-9eba-41be-b08f-85876cee9ca0">

From this plot, we can see that they initially seem to have somewhat similar wavelengths up to approximately 2 seconds, and then we see that the position values increase with its wavelength, which is due to it consisting of the Euler Method, which makes it difficult to conserve its amplitude due to how it advances the position values to increase over time. In our analytic solution, we see that energy is maintained and we have consistent, even motion throughout its wavelengths. 

Next, we move on to the conservation of energy, where we focus on our total mechanical energy of the mass that we obtain. This is given as the sum of the kinetic and potential energy that is given, and for a 1-D oscillator, the equation is as such: E = 0.5mv(x)^2 + 0.5kx^2. After we made an equation that defined the total energy, we plotted for our energy vs. time graph based on the Euler solution.

1. When looking at our Euler solution, it did not conserve energy at all. Rather, the energy began to increase exponentially in Joules as time passed on. This is what caused our graph to have an increasing amplitude, resulting in it becoming at least twice the size of the amplitude from our analytic solution. 

2. I do not think that the Euler approach is directly a good way to model oscillatory motion. This is because the amplitude that we observed before would consistently increase over time, which would not allow our Euler function to run properly if energy should be conserved.

```python
energy = 0.5*m*(velocity**2) + 0.5*k*(position**2)

plt.figure(figsize = (8,6))
plt.plot(time,energy,color = 'orange', label = 'Energy vs. Time')
plt.xlabel('Time (s)')
plt.ylabel('Energy (J)')
plt.title("Energy vs. Time Graph")
plt.legend()
```
<img width="526" alt="Screen Shot 2024-02-22 at 12 15 05 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/c6e631c1-8ad7-49d0-8783-3a05d3936824">

From our figure, we get a concave up parabola that shows an increase in the energy over time for our energy equation, which is consistent to that of the energy equation we established. 


The next segment of our lab is that we use the same calculate function that we had before, but instead we modify our approach by using the Euler-Cromer method. The difference here is that instead of subtracting the previous value of velocity[i] in our position array, we keep it as [i]. This small change allows for us to have a constant amplitude and to conserve energy as well.

1. As mentioned above, the difference between the Euler and the Euler-Cromer method is that the Euler-Cromer method does not subtract the previous velocity value in its position array; it just passes through the same value. 

2. The Euler-Cromer solution does in fact conserve energy. Unlike the Euler method, because that system has increasing numerical oscillations, that system increases in its total energy value; for our new Euler-Cromer solution, this is not the case, as passing through the current velocity value controls the energy of the system. 

Below, we recall our calculate function by replicating it to our Euler-Cromer method, and we use the same function cell as well, but we modify this program to implement the Euler-Cromer method. 

```python
# your euler_cromer_calculate

def euler_cromer_calculate(time, position, velocity, A, k, m, dt):
  """
  description: the Euler-Cromer method will use the velocity values
  at the beginning of our time interval to advance to a future solution without subtracting any previous values

  parameters: time, position, velocity, A, k, m, dt

  return: time, position, velocity arrays
  """

  for i in range(1, len(time)):
    velocity[i] = velocity[i-1] + acceleration(k, m, position[i-1])*dt
    position[i] = position[i-1] + velocity[i]*dt
    time[i] = time[i-1] + dt

  return time, position, velocity

# copy your main function cell from above
# call euler_cromer_calculate instead of calculate

# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.100
vx0 = -0.074

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.1
m = 0.1 # this mass is in kg
k = 2.53
# Enter the period you determined from Part 1
T = 1.25

# recall omega and phi
omega = (np.pi*2)/T
phi = 0.35

# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T


# call initialize
time, position, velocity = initialize(x0, vx0, tmax, dt)

print(position[0],A)
# call calculate
time1, position1, velocity1 = euler_cromer_calculate(time, position, velocity, A, k, m, dt)

# call the function above for our analytic solution
analytic_solution = SHO_position(A, omega, phi, time)


```

# Important Figures
Now, we call in the final plot for our colab. We use a new energy vs. time for our Euler-Cromer solution, and we create a position vs. time graph for our position vs. time graph, and then a second line again for our analytic solution going against time. This graph is important because we are able to interpret the differences that occur between both plots for how the amplitude and modes vary between the two graphs.

```python
energy = 0.5*m*(velocity**2) + 0.5*k*(position**2)


plt.figure(figsize = (8,6))
plt.subplot(1,2,1)
plt.plot(time1,energy,color = 'black', label = 'Energy vs. Time')
plt.xlabel('Time (s)')
plt.ylabel('Energy (J)')
plt.title("Energy vs. Time (Euler-Cromer) Graph")
plt.legend()
plt.ylim(-.1,.1)

plt.subplot(1,2,2)
plt.plot(time1,position1,color = 'green', label = 'New Position vs. Time')
plt.plot(time,analytic_solution,'m-', label = "Analytic Solution")
plt.xlabel('Time (s)')
plt.ylabel('Position (m)')
plt.title("Position vs. Time (Euler-Cromer) Graph")
plt.legend()
plt.ylim(-.1,.1)

```
<img width="490" alt="Screen Shot 2024-02-22 at 12 26 53 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/5e4c0f77-4d8e-455a-a155-338682ab6453">

These graphs are very important as they display how the new function we have created affected our data. For the energy vs. time graph, instead of having a parabolic motion that is set by its equation, it now has a wavelength with a minute amplitude of approximately 0.01. As for the position vs. time graph that was modified by the Euler-Cromer method, we see that the updated position vs. time graph as well as the analytic solution are near identical. While they are slightly off, the Euler Cromer method contains the energy of both of these solutions, which leads to the amplitudes staying conserved, allowing our solutions to contain SH motion. 