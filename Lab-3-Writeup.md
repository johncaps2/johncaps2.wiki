# Goal
The goal of this lab was to incorporate Euler's method into a set of functions and graphs to display a set of data for a list of numerical values. 
# Background
1. Ordinary differential equations are those that have only 1 independent variable along with its derivatives for said 1 variable. 
2. Taylor expansions are easy ways to create an infinite sum of terms that can be expressed in derivative form with a denominator that consists of a factorial indicative to how many terms are passed through. In other words, this is how we can approximate a function as a polynomial with a certain number of terms. 
3. Euler's method is a way to test a differential equation to find a linear approximation for an initial value. By observing how the Euler system can (in time) use very small intervals of time, we can learn how it adapts if we can characterize how it changes over time. 
# This Lab
## Function Review
For this lab, we started off with a function review to calculate the mean and standard deviation of an array of numbers. 
```
# your function here
def calculate_mean_and_std(myvalues):
  mean = np.mean(myvalues)
  std = np.std(myvalues)
  return mean, std
# List of values we wanted to incorporate into our code
myvalues = np.random.normal(size=100,loc=100,scale=20)

# Feed the following array into your function
x,y = calculate_mean_and_std(myvalues)

# print out the mean and standard deviation
print(f'The mean of our range of numbers is {x:.2f}')
print(f'The STD of our range of numbers is {y:.2f}')
# use a formatted print statement to print two decimal places
```
## Now, we are going to get to the main topic of the lab: Euler's Method.
1. We start off by integrating the differential equation that was presented to us, which is: 𝑑𝑁/𝑑𝑡=−𝑁/𝜏. From separating variables, integrating with respect to each variable on its side and taking each side to an exponential, we obtain that N(t) = 𝑁0*e^(-t/𝜏). 
2. From here, we get into the Taylor expansion for N(t), and want to find ways to write it after we substitute a value for 𝑑𝑁/𝑑𝑡=−𝑁/𝜏. We incorporated a bunch of different inputs for our first function (initialize), and these were: N0 (the initial number of nuclei), 𝜏 (the decay half-life of nuclei), tmax (the amount of time it takes to calculate N and time itself), and then dt (the time step method we use for advancing our system). DT is very important, as we will see how when altered it can change our solution. 
```
# This is our initialize function
def initialize(N0, tau, tmax, dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
```
We also need a calculate function to be able to calculate the increasing terms in this expansion. The inputs that will be applied here are the time array t, an array that lists the amount of surviving nuclei at each time step (n_nuclei), dt, and 𝜏.
```
def calculate(t, n_nuclei, dt, tau):
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
```
3. As mentioned above, DT is very important because it is responsible for accounting the amount of errors and the inaccuracy within our results. Typically, the larger our step size may be, the farther away those results stem from the original benchmark. However, if our dt value is smaller, then we will be closer to the original values.
Below is our graph that shows the 3 different time step values incorporated at dt = 0.05s, 0.2s, and 0.5s. 
```
# code to get number of nuclei and time for dt = 0.05 s
dt1 = 0.05
dt2 = 0.2
dt3 = 0.5
t_out3, n_nuclei_out3 = initialize(N0, tau, tmax, dt1)
t_out4, n_nuclei_out4 = calculate(t_out3, n_nuclei_out3, dt1, tau)
plt.plot(t_out4 ,n_nuclei_out4, 'gD', label='DT1')
plt.xlabel("Number of Nuclei")
plt.ylabel("Time")

# code to get number of nuclei and time for dt = 0.2 s
t_out5, n_nuclei_out5 = initialize(N0, tau, tmax, dt2)
t_out6, n_nuclei_out6 = calculate(t_out5, n_nuclei_out5, dt2, tau)
plt.plot(t_out6, n_nuclei_out6, 'mH', label='DT2')

# code to get number of nuclei and time for dt = 0.5 s
t_out7, n_nuclei_out7 = initialize(N0, tau, tmax, dt3)
t_out8, n_nuclei_out8 = calculate(t_out7, n_nuclei_out7, dt3, tau)
plt.plot(t_out8, n_nuclei_out8, 'r4', label='DT3')



# code for analytic solution
plt.plot(tline,yline, 'y>', label='Analytic Solution')
plt.legend()
```
<img width="462" alt="Screen Shot 2024-02-07 at 4 05 27 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/dc8af75e-8130-436e-959a-60d4191322bb">

