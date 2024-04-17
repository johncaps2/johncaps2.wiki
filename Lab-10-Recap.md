# Goal
The goal of this lab is to perform a random walk and the diffusion of r^2, which we will end up proving that this is proportional to our varying timesteps. We want to test how we can study the effects of a 1-d and 2-d walker that can move in any direction (up and right (positive), or down and left (negative)). The possibility of each step is equally likely, and these are independent of each other. From setting up these functions, we can visually see the different effects here, which we will get into below. 
# Overview
The first part of this lab was learning how to incorporate random numbers. In python, we use np.random.random, which creates a set of random numbers that span between 0 and 1. I started this off by creating a function that would roll a die and return an integer number from 1-6 based on the return of the roll. I go on to call this **rolldie** function 10 times, 100 times, and 1000 times so that I can see how different the distributions are, and what rolls are more likely. When I increased the number of rolls in exponential order, the distribution becomes move evenly spread out, yet we see the probability of rolling a six becoming more likely as opposed to rolling a 1-5 (which shows near even numbers for the amounts of these rolls).

```python
# your function rolldie here
def rolldie():
  roll1 = np.random.randint(1,7,10)
  roll2 = np.random.randint(1,7,100)
  roll3 = np.random.randint(1,7,1000)

  return roll1, roll2, roll3
```

```python
# call your function and make your plot here
roll1, roll2, roll3 = rolldie()
plt.hist(roll1, bins = np.arange(1,7))
plt.hist(roll2, bins = np.arange(1,7))
plt.hist(roll3, bins = np.arange(1,7))
plt.xlabel("Roll Number")
plt.ylabel("Number of Rolls")
plt.title("RollDie Function")
```

Below is a picture of our RollDie function, which is a histogram of the amount of rolls produced over a span of 1000 rolls while additionally plotting our histogram for 10 and 100 rolls. As previously touched upon, 6 appears to have the highest roll distribution for the amount of rolls produced with approximately a third of the rolls, which the rolls 1-5 have near even numbers for the amount of times they were rolled. 
 
<img width="382" alt="Screen Shot 2024-04-15 at 8 12 20 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/2a356401-7493-42c7-be86-a58a46173fc2">


The next part of this lab was studying the motion of a walker that only moves in the x-dimension. While they are equally likely to move in each direction, I need to account for how I want to code this. This is done by setting a random number as responsible for the direction of the step: if the random number is less than 0.5, the walker moves to the left in a negative step. If the random number is greater than 0.5, then the walker moves positively to the right. With an even timestep of a length of 1, the walker moves consistently, yet it is unpredictable as to **which** direction the can actually move. These direction changes are performed by taking the difference of the previous x index value from its own stepsize (if the random number less than 0.5 to move left), or by adding the stepsize to the previous x value for the walker to move to the right (which is when the random number is greater than 0.5). In our function, we do this by firstly initializing an x array of a length Nsteps to hold the values at each x step and to account for the different x values that a walker could obtain in the range of the 100 steps they will take. We end up returning the x step, which will advance how our walker will move. Later on, we will compare the 1D motion of our walker to a line of best fit.

```python
# Your randomwalker function here
def randomwalker(Nsteps = 100, stepsize = 1):

  x = np.zeros(Nsteps)

  for i in range((Nsteps)):
    randnum = np.random.random()

    if randnum < 0.5:
      # subtract 1 from the previous position
      x[i] = x[i-1] - stepsize
    else:
      # add 1 from the previous position
      x[i] = x[i-1] + stepsize

  return x
```

Following this, the next step is to plot the randomwalker function by using two different walkers. These walkers will have the same amount of steps taken and the same length of their stepsize, but it is visible that they will have different trajectories (which is a result of the random steps each walker will take). For our x dimension, we take the np.arange of the amount of steps each walker takes, which prioritizes our step size and allows for the random step to occur. This will also give evenly spaced x-direction values that are prevalent to the graph, which is needed because each walker needs to share the same time step and move similarly, regardless of their trajectories. 

```python
# your code and graph here
walker1 = randomwalker(Nsteps = 100, stepsize = 1)
walker2 = randomwalker(Nsteps = 100, stepsize = 1)


Nsteps = 100

plt.figure(figsize = (8,8))
x = np.arange(Nsteps)
plt.plot(x, walker1, 'yo', label = "Walker1")
plt.plot(x, walker2, 'g4', label = "Walker2")
plt.xlabel("Number of Steps")
plt.ylabel("Direction of Steps")
plt.legend()
plt.title("Two Random Walkers")
```

Below is the graph I made with both random walkers, where it is clear that they both move different over the span of their steps. The first walker starts out by moving positively over the amount of steps it takes, but ends up with a directional value of close to -4 by the conclusion of its steps. The second walker also begins at zero, but has a negative (mostly linear) slope that gives it a final value of -15 at the end of its 100 steps.

<img width="464" alt="Screen Shot 2024-04-15 at 8 23 47 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/411e7257-cebf-4e7c-9eb6-be98d9241788">

The next portion of this part is to calculate the mean square distance for a large amount of walkers. This is done by creating a plot that contains the average square of the distance made (which is referenced to as a step number), and this is done for a sample of 500 walkers with a range of 100 steps. 

The first array I need to make is xsq_sum, which is done with a np.zeros range where I call on our Nsteps. From here, I go on to make a for loop that states if i is in the range of our walkers, then x is defined as the randomwalker for its step it takes. Then, xsq will be the square of the x values produced by the randomwalker, and xsq_sum will be the sum of the xsq values and the previous xsq_sum values that are produced in this function. Once we run outside of the loop, we take the mean average by dividing out by the amount of NWalkers that are running in this loop, which is 500 as defined. The importance of xsq_average is that it provides the mean square values we want to go onto plot. 

```python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(Nwalkers):
  x = randomwalker(Nsteps)

# after each call, square the x values that are returned and add them to xsum
  xsq = x**2
  xsq_sum = xsq_sum + xsq

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_average = xsq_sum/Nwalkers
```

Once this part is done, we have to plot the data of our xsq_average with the amount of steps taken. Next, there needs to be a polynomial line that shows the line of best fit made to compare how accurate the xsq_average graph is to this best-fit line. This is done by first taking an xvar and setting it equal to the length of the xsq_values. Next, we need to take the polyfit line for the xvar range and then xsq_average, which includes a stepsize of 1. The polyfit line is just an array with a slope and intercept that we can use to plot the data. Then, I need to evaluate this polynomial by performing a np.polyval command, allowing y to analyze the polynomial previously made, and return the y function values as results from the points assigned at different x values. This polyval combines the slope, intercept and xvar function I made to be able to make a line in the graph for the line of best fit. From here, I am able to display the xsq_average line and the line of best fit. 

```python
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_average, 'c-', label = "Xsq_Average vs. Nsteps")


# fit a polynomial to your data
xvar = np.arange(len(xsq_average))
C = np.polyfit(xvar, xsq_average, 1)
y = np.polyval(C, xvar)
# plot the best-fit polynomial with the data
plt.plot(xvar, y, 'k--', label = "Line of Best Fit")

# polyfit is an array with a slope and an intercept
# polyval combines the slope, intercept and the xvar function to make a line on our graph

plt.xlabel("Number of Steps")
plt.ylabel("Average of Square Distance")
plt.legend()
plt.title("Mean Square Distance for Ensemble of Walkers")
```

Below is the mean square distance graph for the large ensemble of walkers chosen. For our line of best fit, the best-fit function is: y = x +/- 0.82, which shows an evenly proportional linear trajectory, which is not exactly similar to the xsq_average for the amount of steps it takes. 


<img width="383" alt="Screen Shot 2024-04-15 at 8 39 18 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/69e426cc-f43d-4591-8171-350238c19e95">

The last part of the first section of this lab is trying to study the relationship between what the step size and slope of the line of best fit can be. For this, we repeat the x^2 calculation that we have set up for the xsq_sum values, but after we use different step sizes for each time we call our xsq_sum. 


Below is our code that displays the steps taken to show how we adjusted each stepsize by increasing it to study the relationship between these values. We maintain the same amount of Nwalkers and Nsteps for each time we run the program, but we also set a new linspace from 0 to 100 with 100 values to allow our walkers to move in even increments of 1. For our second stepsize, we call on the code previously made for our xsq values along with the xsq_ave, but we simply increase the stepsize by an increment of 1. From here, we adjust the polynomial to our graph by using the new Nsteps1 that we made with our linspace along with a new line of best fit that takes the correct slope based on adjustments made to incorporate the new stepsize and Nsteps linspace range. These steps are easily repeatable for stepsizes of 3 and 4, where we can see that 
while the code is very similar (with only adjustments made to the various polynomials and calling the slope to make a line of best fit with our new polyval), they all share a similar relationship: The slope is almost equal to the square of our stepsize used each time. We see this below in our table where we pull all of the slopes from printing them out, but we also can look at total positions for each steps in our subplots to see how these are proportional.


```python
# Your code here
Nwalkers = 500
Nsteps = 100
Nsteps1 = np.linspace(0,100,100)
# array for x^2 values
xsq_sum = np.zeros(Nsteps)
# loop to call function 500 times
for i in range(Nwalkers):
  walk = randomwalker(Nsteps=100,stepsize=2)
  xsq=walk**2 #squares the walk command

  xsq_sum = xsq+xsq_sum
xsq_ave = xsq_sum/Nwalkers

plt.figure()
plt.plot(Nsteps1,xsq_ave,'b^',label='Walkers Steps')
plt.xlabel('Steps Taken')
plt.ylabel('Position after each step')

# polynomial to the data graph
C1 = np.polyfit(Nsteps1,xsq_ave,1)
yfit = np.polyval(C1,Nsteps1)
# plot the best fit polynomial with the data
plt.plot(yfit,'m-', label=f'y={C1[0]:.2f}x+{C1[1]:.2f}',markersize=12)
plt.title('Step size of 2')
plt.legend()



# Repeat for stepsize of 3
Nwalkers = 500
Nsteps = 100
# array for x^2 values
xsq_sum = np.zeros(Nsteps)
# loop to call function 500 times
for i in range(Nwalkers):
  walk = randomwalker(Nsteps=100,stepsize=3)
  xsq=walk**2 #squares the walk command

  xsq_sum = xsq+xsq_sum
xsq_ave = xsq_sum/Nwalkers

plt.figure()
plt.plot(Nsteps1,xsq_ave,'b^',label='Walkers Steps')
plt.xlabel('Steps Taken')
plt.ylabel('Position after each step')

# polynomial to the data graph
C2 = np.polyfit(Nsteps1,xsq_ave,1)
yfit = np.polyval(C2,Nsteps1)
# plot the best fit polynomial with the data
plt.plot(yfit,'m-', label=f'y={C2[0]:.2f}x+{C2[1]:.2f}',markersize=12)
plt.title('Step size of 3')
plt.legend()


# Repeat for stepsize of 4
Nwalkers = 500
Nsteps = 100
# array for x^2 values
xsq_sum = np.zeros(Nsteps)
# loop to call function 500 times
for i in range(Nwalkers):
  walk = randomwalker(Nsteps=100,stepsize=4)
  xsq=walk**2 #squares the walk command

  xsq_sum = xsq+xsq_sum
xsq_ave = xsq_sum/Nwalkers

plt.figure()
plt.plot(Nsteps1,xsq_ave,'b^',label='Walkers Steps')
plt.xlabel('Steps Taken')
plt.ylabel('Position after each step')

# polynomial to the data graph
C3 = np.polyfit(Nsteps1,xsq_ave,1)
yfit = np.polyval(C3,Nsteps1)
# plot the best fit polynomial with the data
plt.plot(yfit,'m-', label=f'y={C3[0]:.2f}x+{C3[1]:.2f}',markersize=12)
plt.title('Step size of 4')
plt.legend()
print(C[0])
print(C1[0])
print(C2[0])
print(C3[0])
```


Below is the first part of the subplot graph with a stepsize of 2. This shows a near proportional slope that is close to 2 squared, and the maximum vertical position attainable is close to that of 20 squared (400 steps), showing another proportional relationship to keep in mine. It also displays the amount of steps that the walkers take along with a line of best fit that is y = 4x + 4.43.

<img width="286" alt="Screen Shot 2024-04-16 at 10 19 16 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/af8811b2-b536-4b97-9369-26dbfc646801">


Below is the second part of the subplot graph with a stepsize of 3. This shows a near proportional slope that is close to 3 squared, and the maximum vertical position attainable is close to that of 30 squared (close to 900 steps), showing another proportional relationship to keep in mine. It also displays the amount of steps that the walkers take along with a line of best fit that is y = 9.08x +/- 1.96.


<img width="286" alt="Screen Shot 2024-04-16 at 10 25 50 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/a6262769-e277-4260-8c07-cb7b688d52a7">


Below is the last part of the subplot graph with a stepsize of 4. This shows a near proportional slope that is close to 4 squared, and the maximum vertical position attainable is close to that of 40 squared (close to 1600 steps), showing another proportional relationship to keep in mine. It also displays the amount of steps that the walkers take along with a line of best fit that is y = 17.07x +/- 17.48.

<img width="290" alt="Screen Shot 2024-04-16 at 10 26 54 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/0961603b-c091-4aae-9b9b-b87d4d1a82b0">



Responses to 1d Questions: 

1) What is the general relation between the slope and the step size?

As the step size begins to increase, we see that our slope values are nearly identical to the squares of our stepsizes (or at least showing somewhat similar values). For the first stepsize we have a slope of 1.0562, which is close to the square of 1. For the second stepsize of 2, we have a slope of 4.0012, which is close to the square of 2. For the third stepsize, we have a slope of 9.0781, which is slightly greater than the square of 3. For the fourth stepsize, we have a slope of 17.0685, which is slightly greater than the square of 4.

2) How does the root-mean-square distance √⟨𝑥2⟩ scale with time?


For the root-mean-square distance, we see that it holds a linear slope that nearly is identical to our line of best fit that we created. The mean square distance plotline was created by taking the quotient of the sum of our squared x values by the amount of Walkers that we had. I made the line of best fit by np.arange of the length of our first line, then set two polyvals (C,y) to call our previous values that were important to our xsq_average, which were xvar and xsq_average. When looking at the line of best fit generated, it holds a straight, increasing linear line that has a slope of 1. As our stepsize increases, the xsq_average line varies with the amount of steps that it takes, which is why there are alterations to the graph that stray off a directly linear plot. This is not the case for our line of best fit, as we see an evenly proportional graph line that displays a ratio of 1 for the number of steps to the average square distance.


The second part of this lab was recreating the randomwalk that we made, but instead we now incorporate two dimensions, so the walker can move in any x and y direction with an even unit length. As previously touched upon, the walker can freely move up or right (which would be positive values), and down or left (which would be negative moves). I were able to show that with an initial stepsize to 1 and using a initial length of 10, this graph would be contained in a region from 0-10 for x/y values and the graph would operate by passing out a random path. For the ranges of our x and y values, I started these off by passing in np.zeros with our set amount of steps, and setting the initial x and y values to be half the maximum length to constrict our graph. To ensure that our 2d walk had our radius squared proportional to our timestep, I step up a test function for our x and y values that we pulled from our randomwalker with a stepsize of 20. I then took the arrays of these test values and then took the displacement of them, which was the sum of the x_values squared and the y_values squared. This provided a relation that was proportional for the x and y values I received. For making the direction random for 2D, this was done by setting theta equal to a random number that would be multiplied by 2pi. Then, the new x and y directions would be determined by multiplying the stepsize by either a sin value (for motion in the y direction) or a cos value (for motion in the x direction), and then adding the previous y or x term to this so that the motion of the walk would build off of the previous step. 

Before we get into the code, here is a quick snapshot that shows the relationship between the step size and each best-fit slope. It is clear that the slope is a near perfect square of the step size for each value taken. 


<img width="79" alt="Screen Shot 2024-04-16 at 10 46 09 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/5e931d3d-976e-4bf4-a002-ecf988de45a0">


Below is the code for our randomwalker2d function, where we confine the box made to half the total length in each coordinate direction and account for the x and y values for their new direction steps based on the direction taken. 

```python
# write a function randomwalker2d here
def randomwalker2d(Nsteps=100,stepsize=1, L = 10):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)
  x[0] = L // 2
  y[0] = L // 2

  for i in range(1,Nsteps):
    direction = np.random.random()*2*np.pi
    xnew = x[i-1] + stepsize*np.cos(direction)
    ynew = y[i-1] + stepsize*np.sin(direction)

    x[i] = xnew
    y[i] = ynew

  return x,y
```

```python
# create a test for your randomwalker2d function and plot the resulting (x,y) positions
x, y = randomwalker2d()
plt.plot(x,y)
plt.xlabel('x direction steps')
plt.ylabel('y direction steps')
plt.title('RandomWalk 2D')
```

Here is the test plot created to simulate the random steps taken in 2 directions. The walker here as seen starts out by taking random steps from the initial point of (5,5) on the graph, and moves in random directions, ending up at a value close to that of (11,11). 


<img width="376" alt="Screen Shot 2024-04-16 at 10 37 51 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/a097bebd-1c61-4ec5-9473-7273c4659d3f">


Lastly in this section, I have to assess how the randomwalker in 2d (r^2) scales with the amount of steps taken, similarly to how I did so in part 1. This is done by setting a linspace from 1 to 20 with 20 increments to account for even unit length movements, setting xTest and yTest values equivalent to that of an input step of 20, and then creating individual arrays for each of the x_values and y_values. Form here, I took the displacement squared by summing up the x_values that were squared along with the y_values that were squared, and then printed this value to show that for each step, a displacement value was taken that was proportional to the steps taken with values similar to r^2. 


```python
# determine how <r^2> scales with the number of steps, as we did in Part 1
stepNum = np.linspace(1,20,20)
xTest,yTest = randomwalker2d(20)
x_values = np.array(xTest)
y_values = np.array(yTest)
displacement_squared = x_values**2 + y_values**2
print(displacement_squared)
```


<img width="409" alt="Screen Shot 2024-04-16 at 10 44 46 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/1bc773e7-aa73-4f36-9a4e-9680013e4ba9">


The third part of this lab was simulating the motion of a particle in a gas as it bounces around and collides with multiple random gas molecules, producing a series of random collisions. I adapted the program from Part two but set the box to have limits with a total length of 10, and confined the box max dimensions to half of the total length in each direction. The gas particle here will move in random directions and bounce all around the region; for this reason, I had to incorporate a random direction if the particle would appear to bounce off of the graph and stay hidden. This instead would result in the particle bouncing back in to the plot and choosing a random direction to say visible. This was done by setting a while loop that stated if the particle exceeded the length of either the x or y maximum limit, it would choose a new direction to move in proportional to the stepsize for a random number in either the x or y direction that would get multiplied by a random number for a cos (x value change) number or a sin (y value change) number. 

```python
# Your code here
def randomBrownian(Nsteps=100,stepsize=1, Length=10):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)
  x[0] = Length//2
  y[0] = Length//2
  for i in range(1,Nsteps):
    direction = np.random.random()*2*np.pi
    xnew = x[i-1] + stepsize*np.cos(direction)
    ynew = y[i-1] + stepsize*np.sin(direction)

    # check if particle will hit the edge of the box to pick new direction
    # divide by 2 to make sure it doesn't go off graph
    while abs(xnew) >= Length / 2 or abs(ynew) >= Length / 2:
      direction = np.random.random()*2*np.pi
      xnew = x[i-1] + stepsize*np.cos(direction)
      ynew = y[i-1] + stepsize*np.sin(direction)


    x[i] = xnew
    y[i] = ynew

  return x,y
```

```python
# plot the (x,y) position of the particle using 100 steps
xBrownian, yBrownian = randomBrownian(Nsteps=100,stepsize=1, Length=10)
plt.figure()
plt.plot(xBrownian, yBrownian, 'r-', label = "Motion of a particle (100 steps)")
plt.title("Particle motion under Random collisions (100 steps)")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.legend()
```

Below is the plot of our particle that moves under random collisions with 100 steps. This particle starts off at the origin and ends up at a value close to (5,4). 


<img width="377" alt="Screen Shot 2024-04-16 at 10 56 37 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/55c51b57-bae3-4826-a719-34949081e1f5">

Below is the plot of our particle that moves under random collisions with 1000 steps. The code for this plot is nearly identical to that of the previous step, but we increase the step size by a factor of 10 here. This produces a much more complicated graph for the motion as it has much more particles to move around and collide with. Here is the code that supplements this as well as a graph displaying this Brownian motion. 

```python
# plot the (x,y) position of the particle using 1000 steps
xBrownian, yBrownian = randomBrownian(Nsteps=1000,stepsize=1, Length=10)
plt.figure()
plt.plot(xBrownian, yBrownian, 'b-', label = "Motion of a particle (1000 steps)")
plt.title("Particle motion under Random collisions")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.legend(loc = 'upper left')
```

<img width="378" alt="Screen Shot 2024-04-16 at 11 00 50 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/ab87f1f7-9cec-4dd2-96f4-63cf648d98e7">


# Important Figures

The final section of this lab is animating the motion of this particle in the gas! This was done firstly by importing two animation functions that allow us to apply our function to be visually studied so we can see the particle's physical motion. After this, I had to call on the randomBrownian function made to assign 100 nsteps and a length of 10 that we can use to have the particle move for a longer period of time. From here, I created an empty point and a line that would show how the gas particle moved, but also the directions it took and to illuminate the pathway it took. When finished running this cell, I can see where the particle starts off but also how it moves randomly in this defined region. 


```python
from matplotlib.animation import FuncAnimation
from matplotlib import rc
```

```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions

# pass in the length of the box L and the number of steps nsteps
xrand, yrand = randomBrownian(Nsteps = nsteps, Length = L)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)
line, = ax.plot([], [], 'b-', lw = 3)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    line.set_data([], [])
    return point, line,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = xrand[i]
    ypos = yrand[i]
    point.set_data(xpos, ypos)
    line.set_data(xrand[0:i],yrand[0:i])
    return point, line,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()
```

```python
# Run the animation here
rc('animation', html='jshtml')
anim_walker
```

Here are two snapshots of the Brownian particle: one where it starts off in the center of the frame, and another that shows its final motion at the end of the animation, where it is clear how the particle moved throughout the plane. Notice that instead of traveling off screen, the particle simply bounces around and finds a way to move in a random direction to stay in the animation region. 


<img width="428" alt="Screen Shot 2024-04-16 at 11 08 37 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/ceec4d10-3e47-4db5-a4bb-c7726dde1b62">


<img width="431" alt="Screen Shot 2024-04-16 at 11 08 56 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/1af8236e-9ff6-48c1-b897-eeae530aa672">

