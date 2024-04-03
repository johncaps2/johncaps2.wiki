# Goals
The goal of this lab is to use the Euler method to model our system that we are making so that it can change with respect to time. If we are able to describe how our system can vary with time, then we can determine how the system changes by progressing it forward in time using tiny increments of time. 

# Overview
The first step of this lab was to incorporate a bit of Function practice. We made a function that calculates our course grade, which was based off a list of grades and the weights they held with respect to the overall average.

<img width="176" alt="Screen Shot 2024-02-27 at 1 23 17 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/4ae76ca9-a282-4fa8-afbf-6c6032c1f074">

```python
def calcgrade(grades,weights):
  """calculate weighted grade for course"""
  # convert input to arrays
  grades = np.array(grades)
  weights = np.array(weights)

  # multiply each grade by its weight, and then sum
  total = np.sum(grades*weights)
  # return the total weighted grade
  return total

# create a list of grades
mygrades = [80,90,70,85,82]
# create the list of weights
myweights = [.35,.15,.20,.10,.20]
# Feed the following array into your function

mygrade = calcgrade(mygrades,myweights)
# print out your course grade 
# use a formatted print statement to print two decimal places
print(f"my grade = {mygrade:.2f}")
```

From here, we started to introduce the main point of this lab: modeling 2D projectile motion with Euler's method for air resistance. We start off by listing the given values of our cannon ball, known values and the initial velocity in the x and y directions.
```python
# enter the mass, radius of cannon ball
m = 10 # what is a good value for the mass of a cannon ball
r = .2 #radius of cannon ball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 0.1
x0 = 0
v0=100

# determine the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = .1
```
We also need to define our coefficient for air resistance, which is done below:
```python
# calculate B2 here
A = np.pi*r**2
rho = 1.225 # density of air
C = 0.5 # constant
myB2 = A*rho*C
print(f"The value of the air resistance is {B2:.6f} N")
```
We now need to make two separate functions: one to calculate the x acceleration, and one to calculate teh y acceleration.

```python
# write your function to calculate the horizontal acceleration
def accel_x(vx, B2, m):
  if vx < 0:
    ax = (B2/m)*(vx**2)
  else:
    ax = - (B2/m)*(vx**2)
  return ax

# write your function to calculate the vertical acceleration
def accel_y(vy, B2, m):
  g = 9.8
  if vy < 0:
    ay = -g + (B2/m)*(vy**2)
  else:
    ay = -g - (B2/m)*(vy**2)
  return ay
```
We stop funning this calculation when we reach the final positional value of 0 in the y direction (y=0). This is because the ball will not physically travel at this point in time. 

Below, we implement the code to call on our previous values to use Euler's method to get the proper position and velocity values. 

```python
def calculate(x0,y0,v0x,v0y,dt,myB2,m):
  vx = [v0x]
  vy = [v0y]
  x = [x0]
  y = [y0]
  t = [0]
  i = 1
  while y[i-1] >= 0:
    t.append(t[i-1] + dt)
    y.append(y[i-1] + vy[i-1]*dt)
    vy.append(vy[i-1] + accel_y(vy[i-1], myB2, m)*dt)
    x.append(x[i-1] + vx[i-1]*dt)
    vx.append(vx[i-1] + accel_x(vx[i-1], myB2, m)*dt)
    i = i+1
  return vx,vy,x,y,t
```

Below, we call and run the code for our 2D motion plot, and we go far enough to make four separate plots. The first plot is x position vs. time, the second plot is y position vs. time, the third plot is the velocity in the x direction vs. time, and the fourth plot is the velocity in the y direction vs. time.

```python
v_x,v_y,x,y,t = calculate(x0,y0,v0x,v0y,dt,myB2,m)
print(x0,y0,v0x,v0y,dt,myB2,m)

plt.figure(figsize = (8,8))
# Subplot 1
plt.subplot(2,2,1)
plt.plot(t,x,'k^')
plt.xlabel('time')
plt.ylabel('x position')

# Subplot 2
plt.subplot(2,2,2)
plt.plot(t,y,'r4')
plt.xlabel('time')
plt.ylabel('y position')

# Subplot 3
plt.subplot(2,2,3)
plt.plot(t,v_x,color='olive',linestyle = '--')
plt.xlabel('time')
plt.ylabel('velocity: x direction')

# Subplot 4
plt.subplot(2,2,4)
plt.plot(t,v_y,'b*')
plt.xlabel('time')
plt.ylabel('velocity: y direction')
```

<img width="524" alt="Screen Shot 2024-02-27 at 1 36 11 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/97886e20-42b2-41a8-8064-0a0303ec812c">

# Important Figures
The last figure we generate for this graph is the most important one, because this is where we see how the different starting angles can impact our x and y position. 

```python
theta0_deg = np.arange(15,90,15)
theta1 = np.radians(theta0_deg)
plt.figure()
for theta in theta0_deg:
  theta1 = np.radians(theta)
  v0x = v0*np.cos(theta1)
  v0y = v0*np.sin(theta1)
  v_x,v_y,x,y,t = calculate(x0,y0,v0x,v0y,dt,myB2,m)

  plt.plot(x,y, label = f"$ \ theta_0= {theta:.1f}$".format(theta))
  plt.xlabel('X position')
  plt.ylabel('Y position')
  plt.legend()
```
<img width="429" alt="Screen Shot 2024-02-27 at 1 37 52 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/68c4369b-c602-402d-b255-b5304f321372">

Summary Questions

1. How does the range vary with the initial angle of the projectile?

2. Compare the range values for with and without air resistance.

The range values change with our theta angle due to how the final projectile reaches its x position. As our theta value approaches a median of roughly 52.5 degrees (45,60 share a position point of well over 500 in the x direction), we can infer that the closer the angle is to this number, the greater our result will be. As we can see, the 2 theta angles of 30 and 75 degrees share a position that is just close by, and the 15 degrees marker is just behind that one. For the values without air resistance, the positional graphs against time have lower values in the y position, but the x position graph presents greater values. The velocities in both the x and y direction graphs against time both show negative slopes, suggesting that their values slowly decrease over time.