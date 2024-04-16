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


The next part of this lab was studying the motion of a walker that only moves in the x-dimension. While they are equally likely to move in each direction, I need to account for how I want to code this. This is done by setting a random number as responsible for the direction of the step: if the random number is less than 0.5, the walker moves to the left in a negative step. If the random number is greater than 0.5, then the walker moves positively to the right. With an even timestep of a length of 1, the walker moves consistently, yet it is unpredictable as to **which** direction the can actually move. These direction changes are performed by taking the difference of the previous x index value from its own stepsize (if the random number less than 0.5 to move left), or by adding the stepsize to the previous x value for the walker to move to the right (which is when the random number is greater than 0.5). In our function, we do this by firstly initializing an x array of a length Nsteps to hold the values at each x step and to account for the different x values that a walker could obtain in the range of the 100 steps they will take. We end up returning the x step, which will advance how our walker will move.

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


# Important Figures