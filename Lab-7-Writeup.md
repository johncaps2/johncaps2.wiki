# Goal
While there are a number of ways that we can implement numerical integration to estimate the values of integrals in a region for an approximation, the goal of this lab is to create a set of code that uses the trapezoidal method of integration. We want to do this, because at the end of the lab we desire to create a plot that resembles the Monte Carlo integration. The Monte Carlo integration is a style of numerical integration used with random numbers in a definite integral, where in this case we aim to show the amount of dots that go below and above our curve, which we will observe later on. Later on, we will compare the function that we make from numerical integration with the built-in numerical integrators that python has set up so we can interpret the data to the best of our ability. 

# Overview
The first part of this lab was to implement the trapezoidal integration method. We use x and y arrays as our inputs (with the x values spanning from minimum to maximum), and then we use a for loop with a range from 1 to all of our x values, where we can then calculate our (increasing, implementing) Area. We want to be able to return an integral of f(x) here for the trapezoidal method that gives values that are between the xmin and xmax, which we can later use when calculating the area values we need. The initial value of the area we set is equal to zero, but when we pass in the length of our range (from 1 to the entire duration of our x values), we set the area value equal to 1/2 times the sum of our two y values (y[i], y[i-1]), and then multiply this by the difference of our two x values (x[i], x[i-1]). We return the area value from this trap function. 

```python
def trap(x,y):
  A = 0
  for i in range(1, len(x)):
    A += 1/2*(y[i] + y[i-1])*(x[i] - x[i-1])

  return A
```

The second part of this lab was to calculate the area of a semicircle. We previously came up with an assumption and equations for the area of a half circle from using the trapezoidal method, but we can observe the equations for a circle that we need here. 

The equation that denotes the radius of a circle is seen below, but we also modify this by trying to solve for y through substituting a value of 2 for the radius. 

<img width="79" alt="Screen Shot 2024-03-13 at 10 27 09 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/3b535b9e-31bb-49e8-8f40-5270d03c97cf">

Here is our function that we setup for the y-value of a semi circle. 

```python
def mycircle(x,r=2):
  y = np.sqrt(r**2 - x**2)
  return y
```

We also want to calculate the area of this semicircle; we can do so by setting an array from -2 to 2 with 100 values in between this range. From here, we call our y-values by using our mycircle function and substituting the x-array and a radius of 2 as our inputs. After this, we then use our trap function we previously made to calculate the area of our semicircle, which is -6.27644. 


```python
x_values = np.linspace(-2,2,100)
y_values = mycircle(x_values,r=2)
Area_circle = trap(x_values,y_values)
print(f"The value of our area of the trapezoid is {Area_circle:.5f}")
```

The value of the area we got was -6.27644. For this reason, it was important that we checked the accuracy of our integral by calculating the percent error. We end up with an actual area (0.5*πr^2) of 6.28318 with a radius of 2, which lets us generate a percent error of -0.1075.

```python
r = 2
actual = 1/2*np.pi*r**2
print(actual)
percent_error = abs(Area_circle + actual)/Area_circle * 100
print(percent_error)
```

To check and see how our accuracy would differ if we altered the time step, I ran the same plot that we had but used 1000 steps instead of 100. After running this code to determine the effects on the integral, the accuracy got a lot closer with more time steps because we have more time steps to account for; this results in a more accurate range for our integration. The value that we got from this test was -6.28297.

```python
x_values = np.linspace(-2,2,1000)
y_values = mycircle(x_values,r=2)
Area_circle = trap(x_values,y_values)
print(f"The value of our area of the trapezoid is {Area_circle:.5f}")
```
The next part of the lab was calculating an integral of the Gaussian distribution. The equation for a Gaussian (or normal) distribution is listed below, where 𝑥 is the average of a distribution and 𝜎 is the standard deviation of the distribution. 

<img width="139" alt="Screen Shot 2024-03-13 at 10 40 15 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/735701e3-1b4c-428d-816b-aaff16bc896d">

We use three inputs here; our x values, the mean and sigma values, and we want to return f(x). Our f(x) is set to be equivalent to the Gaussian distribution so we can later on progress to integrating it to look at our data values. 

```python
def mygauss(x,mean,sigma):
  f_x = 1/(np.sqrt(2*np.pi)*sigma)*np.exp((-1/2)*((x-mean)/sigma)**2)
  return f_x
```

After we set up this function, we want to be able to integrate this function. We use a sigma value of 1, a mean of zero, set up an x array from -𝜎 to 𝜎 with 100 values to be displayed, we call our f(x) result to pull our mygauss function with x, mean and sigma all as inputs. We then go on to use the actual value after one normal distribution (0.682) and we do this because we want to test how accurate our function is by calculating the percent error. 

```python
sigma = 1
mean = 0
x = np.linspace(-sigma,sigma,100)
f_x = mygauss(x,mean,sigma)

gauss1 = trap(x,f_x)
print(gauss1)

actual1 = 0.682
percent_error = abs(actual1 + gauss1)/actual1 * 100
print(f'The percent error is {percent_error:.4f}')
```

From our first data set, we deduced that the first gaussian value was equal to -0.682, and the first percent error we receive is 0.0987.


From here, we also set up the integral to repeat this last step, but we do so with sigma values of 2 and 3. We use the actual values of the normal distribution of 0.954 and 0.997 respectively, and we also computed values for our percent error as well. These values are accurate in the sense that when comparing to the empirical rule, the accepted approximations of sigma values based on how many standard deviations away they are are (in order: 1 SD; 68%, 2 SD; 95%, and 3 SD; 99.7%). 

```python
sigma = 2
mean = 0
x = np.linspace(-sigma,sigma,100)
f_x2 = mygauss(x,mean,sigma)

gauss2 = trap(x,f_x2)
print(gauss2)

actual2 = .954
percent_error = abs(actual2 + gauss2)/actual2 * 100
print(f'The percent error is {percent_error:.4f}')
```

Here, we see that the second gauss value was -0.682 while the percent error was 28.4410. Upon reflecting on the code, this does not appear to be fully correct, since this value should be lower for the error. 

```python
sigma = 3
mean = 0
x = np.linspace(-sigma,sigma,100)
f_x3 = mygauss(x,mean,sigma)

gauss3 = trap(x,f_x3)
print(gauss3)

actual3 = .997
percent_error = abs(actual3 + gauss3)/actual3 * 100
print(f'The percent error is {percent_error:.4f}')
```

The third integral for three 𝜎 values showed a gauss value of -0.682 with a percent error of 31.5273. This value should be lower as well, similarly to the second integral.


The fourth part of the lab is to use Python built in functions to complete the integration that we have been working on. We use the scipy.integrate.trapezoid function and call upon our mycircle and mygauss functions to generate values that we need. For the x values for these integration methods, we use a linspace value that takes a range of 100 numbers from -2 to 2 for both mycircle and mygauss functions; for the y values in the trapnum integration we call our mycircle function (set x_values, r=2), and then for our gaussnum integration we call our mygauss function (with inputs of x, mean, sigma) - sigma is defined as 1, and the mean is 0 - from here, we are able to call our code to get integration values. The value of our integration that we calculated from the scipy function was 6.276, and the value of the mygauss was 0.683. 

```python
# import scipy.integrate.trapezoid
import scipy as sp
# set up x and y arrays for the half circle
x_values = np.linspace(-2,2,100)
y_values = mycircle(x_values,r=2)
# call scipy.integrate.trapezoid to perform the integration
trapnum = sp.integrate.trapezoid(y_values,x_values)
# print your result and the expected answer in a formatted print statement
print(f'The value of our integration is {trapnum:.3f}')
```
Here, the value that we produce from our integration is 6.276, which is close to the initial area of the trapezoid that we calculated in part 1. 



```python
# import scipy.integrate.trapezoid
import scipy as sp
# set up x and y arrays for the gaussian
sigma = 1
mean = 0
x = np.linspace(-sigma,sigma,100)
f_x = mygauss(x,mean,sigma)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
gaussnum = sp.integrate.trapezoid(f_x,x)
# print your result and the expected answer in a formatted print statement
print(f'The value of our integration is {gaussnum:.3f}')
```
The second value that we get for our integration for the gaussian is 0.683. Again, this is close to the gauss value that we have been finding from the previous integration methods, which were 0.682. 

# Important Figures

The last part of this graph was calculating the Area by using the Monte Carlo method. We first set up pseudo code on our whiteboard as a group which we used to model our mcintegrate function. Following this, I made a function in my colab called mcintegrate that has a radius of 1, the number input equal to 1000, and a visualize command set to False. By doing this, when we make an if statement in our function, we do so to plot a semicircle (figure) that has a blackline of the semicircle itself, we assign points to two regions: the ones that are below the function are in blue circles, and the ones that are above the function are in red circles. When we set the visualize command equal to True, we get a function being integrated over a black line, and we see all the points falling below our function as well as points taht rise above the function. This shows the importance of the Monte Carlo method, because we can see the probability of all our data points and the amount of each set of data points for where they reside on the graph. 

```python
def mcintegrate(radius = 1, num = 1000, visualize = False):

  xpt = np.random.uniform(-radius, radius, num)
  ypt = np.random.uniform(0, radius, num)

  ptBelow = ypt <= mycircle(xpt,radius)
  ptAbove = ypt > mycircle(xpt,radius)

  areaCircle = np.sum(ptBelow) / num * (2 * radius ** 2)
```

```python
  if visualize == True:
    plt.figure(figsize=(8, 8))

    # Plot the half circle
    x = np.linspace(-radius, radius, 100)
    plt.plot(x, mycircle(x), 'k-', label='Half Circle')

    # Plot points below and above the half circle
    plt.scatter(xpt[ptBelow], ypt[ptBelow], color='blue', label='Points Below')
    plt.scatter(xpt[ptAbove], ypt[ptAbove], color='red', label='Points Above')
  
  return areaCircle

xVal = np.linspace(-2,2,1000)

yVal = mycircle(xVal)

areaVal = trap(xVal,yVal)

areaValMonte = mcintegrate(2, visualize = True)

print(f"This is my calculated area value using my trap function, {areaVal}")

print(f"This is my calculated area value using my mcintegrate function, {areaValMonte}")
```

This is my Monte Carlo integration function. The calculated area from my trap function was -6.2829746, and the area from the mcintegrate function was 6.032. Here, we can observe how important this graph is to observe because we have a set amount of values that are printed above the graph and values that are below our curve. With our mcintegrate area being slightly below that of the trap function, this could point as to why a majority fo the data points are inside the function, since they are slightly less to the area of that of the trap function.

<img width="454" alt="Screen Shot 2024-03-13 at 11 13 34 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/48635fab-27e8-4530-8007-21ce22a0a200">
