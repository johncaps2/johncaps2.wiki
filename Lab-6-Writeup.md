# Goals
For this lab, we discussed planetary motion and the orbital periods of it in relations to a star. Because it is the easiest case to study, we chose to model the motion of the Earth around the Sun; we use AU for the position values in both x and y directions, with time being modeled in years. As we progress through the lab, we expand our code so that it can model other two-body systems. To make this simple, we set the Sun fixed at the origin so that the Earth can revolve around it, allowing us to pick up on data points for position and velocity values. 


# Overview
After we import numpy and matplotlib, the first function we make is an initialize one that takes in the following inputs: x0, y0, v0x, v0y, tmax, and dt. This will create the number of time steps we need in empty arrays, and we can set the first values of each position and velocity array to given values. We do this for the initial conditions of the position and velocity for Earth and Jupiter (later on in the lab we use Jupiter as the additional planet in our system to model. Following this, we then return (in order), our time array, the x&y position arrays, and then the x&y velocity arrays.

```python
# write your initialize function here
def initialize(x0, y0, v0x, v0y, tmax, dt):

  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  x_position = np.zeros(nsteps)
  y_position = np.zeros(nsteps)
  x_velocity = np.zeros(nsteps)
  y_velocity = np.zeros(nsteps)

  x_position[0] = x0
  y_position[0] = y0
  x_velocity[0] = v0x
  y_velocity[0] = v0y

  return time, x_position, y_position, x_velocity, y_velocity
```

The next function we make is a distance function. This is in charge of calculating the distance from the Earth to the Sun based on the Earth's position. It is important to note that this distance is being defined as a radius due to Earth's orbital path, and that the units to express the distance in the x, y plane for this problem are defined as AU (astronomical units). We set our sun at the coordinates (x = 0, y = 0), which is based on the assumption that the Sun will not move, which is true because the Earth is the one that orbitally revolves around it. 

```python
def distance(x0, y0):

  r = np.sqrt(x0**2 + y0**2)

  return r
```

The third function that we make here is our calculate function. Our inputs here are our time array, our x&y position arrays, our velocity in the x and y directions, our time step (dt), and the optional argument Cromer that has a default value of True. 

Our function is responsible for three things: 

a) calculating Vx, Vy, and time

b) using the Euler-Cromer method if we set our cromer value equal to True. If so, we then use this method for calculating the x and y values.

c) using the Euler method if we set our cromer value equal to False. If so, we then use this method for calculating the x and y values.

We in return will get (in order) the time array, the x position array, the y position array, the Vx array, and the Vy array. It is also important to note that we recall the masses of the two planetary bodies we are studying and the mass of the Sun. We set the radii of all three distances we are modeling in our calculate function, and make four velocity functions: two for the x position of Jupiter and the Earth in their orbits, and the other two for the y position of these orbits. 

```python
# write your calculate function
def calculate(time, x_position, y_position, x_velocity, y_velocity, dt, cromer = True):

  for i in range(1,len(time)):

    r = distance(x_position[i-1],y_position[i-1])
    y_velocity[i] = y_velocity[i-1] - (4*np.pi**2)/(r**3) * y_position[i-1] * dt
    x_velocity[i] = x_velocity[i-1] - (4*np.pi**2)/(r**3) * x_position[i-1] * dt

    if cromer == True:

      y_position[i] = y_position[i-1] + y_velocity[i] * dt
      x_position[i] = x_position[i-1] + x_velocity[i] * dt
      time[i] = time[i-1] + dt

    else:

      y_position[i] = y_position[i-1] - y_velocity[i-1] * dt
      x_position[i] = x_position[i-1] - x_velocity[i-1] * dt
      time[i] = time[i-1] + dt

  return time, x_position, y_position, x_velocity, y_velocity
```

Our last function that we have to make before the main part of our program is a make_plots function. The goal of this is to take in our time array, x&y position arrays, and x&y velocity arrays so that we can make three separate subplots; the first plot will contain our x&y position values to depict a circular orbital path. The second plot shows our time against the x and y position values as individual plot lines, and there is a plot to show how our radius value changes over time. The third plot we have is one for our velocity values and how they go against time (one for time vs. Vx, one for time vs. Vy), and a third plot for the magnitude of our velocity against time itself (the magnitude of velocity is equal to the square root of the sums of each directional velocity squared by itself). We do not get a return value for this function, as we are using it to make our plot for us.

```python
# write your make_plots function here
def make_plots(time, x_position, y_position, x_velocity, y_velocity):

  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x_position, y_position, c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.xlabel("Position (AU)")
  plt.ylabel("Distance (AU)")

  plt.subplot(1,3,2)
  r = np.sqrt(x_position**2 + y_position**2)
  plt.plot(time, x_position, 'm-', label = "X Position vs. Time")
  plt.plot(time, y_position, 'y-', label = "Y Position vs. Time")
  plt.plot(time, r, 'r-', label = "Radius vs. Time")
  plt.xlabel("Position (AU)")
  plt.ylabel("Time (AU/yr)")
  plt.legend()

  plt.subplot(1,3,3)
  v = np.sqrt(x_velocity**2 + y_velocity**2)
  plt.plot(time, x_velocity, 'b-', label = "X Velocity vs. Time")
  plt.plot(time, y_velocity, 'c-', label = "Y Velocity vs. Time")
  plt.plot(time, v, 'g-', label = "Velocity Magnitude vs. Time")
  plt.xlabel("Velocity (AU/year)")
  plt.ylabel("Time (yr)")
  plt.legend()
```

Below, we have our main function: this is the function that calls on all the inputs we have for our calculate function, but it does something different. After we load in the inputs we need, we call on the initialize, calculate and make_plots functions, where we return our time array, the x&y position array, and our x&y velocity array as well. This is the bulk of the colab as we recall on the important functions that we have defined, and then we progress to graph the position and velocity values that we want to study. 

```python

def main(x0, y0, v0x, v0y, tmax, dt, cromer = True):

  time1, x_position1, y_position1, x_velocity1, y_velocity1 = initialize(x0, y0, v0x, v0y, tmax, dt)
  time2, x_position2, y_position2, x_velocity2, y_velocity2 = calculate(time1, x_position1, y_position1, x_velocity1, y_velocity1, dt, cromer = True)
  make_plots(time2, x_position2, y_position2, x_velocity2, y_velocity2)

  return time2, x_position2, y_position2, x_velocity2, y_velocity2
```

Now, we can actually run our program, and we define our initial position and velocity coordinates for the Earth, as well as our tmax and dt to generate our first set of graphs for our main function.

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main

time2, x_position2, y_position2, x_velocity2, y_velocity2 = main(x0, y0, v0x, v0y, tmax, dt, cromer = True)
```
<img width="765" alt="Screen Shot 2024-02-27 at 2 34 36 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/fa8c5ff7-79e9-400a-9134-dac52c2bec5d">


Question 1

Describe the Earth's orbit.  How does the radius change with time?  How does the magnitude of the velocity or speed change with time?


Earth's orbit is a circular motion around the Sun, with a force of gravitational attraction that is directed towards the center of the Sun based on Earth's position. The radius slightly varies over time due to how Earth's position in its orbit can change throughout the year, but there is small variations to its length, since this is only because of its orbit. The same can be said for the velocity magnitude, where it only slightly increases or decreases depending on how the Earth's location, and it can vary over time.

As we want to modify the initial velocity of Earth to study its change and to infer how tmax could also vary, in the second graph we increase our initial velocity by one (as well as our tmax value to make a full orbit), and then we plot our values again.

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi + 1 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years


# call main
time2, x_position2, y_position2, x_velocity2, y_velocity2 = main(x0, y0, v0x, v0y, tmax, dt, cromer = True)

```

<img width="766" alt="Screen Shot 2024-02-27 at 2 36 26 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/76087a94-7126-4c5f-90a8-8d169235544e">
When we initially increase the time step, the wavelength increases, and we see only one period for the x and y direction as a measure of the position in AU. This means that we have less peaks and troughs for our data set. 


We also repeat this step, but instead we decrease the initial velocity by 1 as opposed to increasing it. As expected, this sets the wavelength back, but instead we see an increase in the amount of peaks and troughs that are displayed in the graph. 

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.01 # time step in years


# call main

time2, x_position2, y_position2, x_velocity2, y_velocity2 = main(x0, y0, v0x, v0y, tmax, dt, cromer = True)
```

<img width="764" alt="Screen Shot 2024-02-27 at 2 37 27 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/9a0e3887-737f-4ab6-84f7-3fbb1fe21440">

Question 2

* Describe what happens to the Earth's orbit when you increase the initial velocity.  Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?

As we increase the initial velocity, we can see that the amplitudes and wavelengt increase in our velocity graph. For the distance between the Earth and the sun, this has a greater variation in its amplitude with respect to time from the increase to the initial velocity. For the velocity of Earth with respect to time, we also see an increase in the wavelength and the amplitude, which point to the idea that the closer the planet is in orbit to the Sun's pull, the faster it travels; the farther away it is, the slower it is.

* Describe what happens to the Earth's orbit when you decrease the initial velocity. Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?

When we decreased our initial velocity, our amplitude decreased and our wavelength compressed and shrunk as well. For the distance between the Earth and how the Sun changes over time, this distance slightly varies as the position is farther away. For the Earth's velocity as it changes over time, it can decrease when it is not close to the Sun, and it is inverse with its slope to that of its distance; if it is farther away in its position, it will not travel rapidly.

* Kepler's 1st Law states that the planets orbit the Sun in elliptical orbits, with the Sun at one of the foci.  Are your modeling results consistent with Kepler's 1st Law?  What determines if a planet or other solar system body orbits in a circular or elliptical orbit?

It appears that I get a circular orbit for the first case, but when I vary my initial velocity, I can generate an elliptical-like orbit for my graphs. If there is a constant velocity in an orbital path, then a planet's orbit will be circular. When the velocity can vary, this is when the orbit turns more elliptical.

* Kepler's 2nd Law states that planets sweep out equal area in equal time.  This means that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun.  Are your modeling results consistent with Kepler's 2nd Law?

I would agree that my data is indicative of Kepler's second law, because my graphs have data that supports this claim; as shown in the second and third graphs, when I had models that had high velocities, they were closer to the Sun, and when the Earth was farther away from the Sun, it appeared to be traveling at a slower velocity.

After this portion, we want to test how stable our model is. For this reason, we focus on increasing the total time in our orbit to 2, 3 and 4 years.

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years
```


This is our stability graph at tmax = 2 years
<img width="767" alt="Screen Shot 2024-02-27 at 2 40 56 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/a91c2ff3-5b75-4f0f-aba3-f2fe8ba4150f">

This is our stability graph at tmax = 3 years
<img width="766" alt="Screen Shot 2024-02-27 at 2 41 51 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/9a6d98d3-54b2-42f6-aec5-5bdaa8d3300d">

This is our stability orbital graph at tmax = 4 years
<img width="765" alt="Screen Shot 2024-02-27 at 2 42 22 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/71dd18e4-abd5-44c7-be64-56c7ce98c1dd">

Question 3

Does the orbit stay stable?  If the orbit stays stable, then the points from multiple orbits will fall on top of each other.


The orbits do stable once you go past tmax = 2, because this is when the points start to fall onto each other and overlap.


Below, we want to incorporate the Euler method (as opposed to the Euler-Cromer method, which we have been previously using up to this point). We rerun our model, set tmax = 4 years, and study the differences in our graphs.

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01 # time step in years


# call main
time2, x_position2, y_position2, x_velocity2, y_velocity2 = main(x0, y0, v0x, v0y, tmax, dt, cromer = False)
```

<img width="766" alt="Screen Shot 2024-02-27 at 2 46 04 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/08c6ec8d-68b9-4df4-ae5a-1390101df59b">


Question 4

Does orbit stay stable when using the Euler method?  

The Orbit does stay stable when using the Euler method, but only when it has an appropriate tmax value to form a full orbit.

Describe what happens to the radius and speed over time.  What does this imply about the total energy of our Earth-Sun model?

For the radius and speed over time, they are relatively close and do not vary much in this method. This implies that the total energy for this model is constant, since there are minute variations.

Are your results consistent with what we observed when using the Euler method to model the simple harmonic motion of a mass on a spring?


My results are not consistent with those that use the Euler method for SHM, because those results have an increasingly sporadic graph that produces higher amplitudes as the wavelengths progress, yet the distance between trouth to trouth is constant.

Is the Euler method appropriate to use when modeling planetary motion?


While it can be used, it is not the most appropriate method to apply here because of how it relies on a linear approximation, so its values would typically increase and not be stable.

# Important Figures

Our last important figure is calling the function we have been using, but we want to modify it so that we can display the motion of another planet with respect to Earth. We took the orbital radius of Mars (in AU), determined its orbital period in days and ran our program to accommodate for our new location.

<img width="130" alt="Screen Shot 2024-02-27 at 2 49 16 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/739ba832-a8e2-4ace-9448-59254aa31e79">

```python
r = 1.52 # mars to earth distance
T = 1.88219 # orbital period for Mars in days

x0 = 1.52 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = (2*np.pi*r)/1.88 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years

time2, x_position2, y_position2, x_velocity2, y_velocity2 = main(x0, y0, v0x, v0y, tmax, dt, cromer = True)
```
<img width="765" alt="Screen Shot 2024-02-27 at 2 49 37 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/bfa80cd3-813b-49e1-9f34-d4fb076b7cb0">

From this image, we can see that the x position and y position values are representative to that of cosine and sine waves, as exhibited by their behavior. The radius vs. time graph is shown as a nearly straight line, with a minute amplitude that carries it over one wavelength in the graph. As for the x and y velocity graphs, the x one is representative to that of a negative sine curve, while our y velocity graph displays the motion of a cosine curve. The same relation for the velocity magnitude over time is representative to that of the radius vs. time graph, except this one appears to be an inverse of the previous line. 