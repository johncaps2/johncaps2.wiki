# Goal
The goal of this lab was to develop a stronger understanding of the Fourier transformations and to observe how they can be displayed over a set of different graphs. Fourier transforms are a method to combine the sum of a number of sine and cosine waves so that way we can read the frequencies of these waves. If we have a signal function based on the sum of our waves, we can make an integral that is over a frequency, which takes our function and sets it into two different types of transformations: inverse and forward Fourier transforms. For Fourier transformations, we can list these as the summation of various cosine and sine graphs. We are going to work through the goal of this lab by making a sumwave that combines all three cosine waves and then we want to do a Fourier transform of this sumwave. Following this, we look to count and determine the amount of sunspots over a period of time with a Fourier transform, and then we look at two instruments: a piano and a trumpet to find their individual frequencies/harmonics and compare them to each other. 

# Overview

From the slides, we learned that Fourier transforms can have two forms they can be expressed in: 

A) A **trigonometric form:**

<img width="335" alt="Screen Shot 2024-04-04 at 11 33 00 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/44217c3c-bd37-4c59-ac5a-d08e903c3a62">

B) An **exponential form:**

<img width="173" alt="Screen Shot 2024-04-04 at 11 33 46 AM" src="https://github.com/johncaps2/johncaps2/assets/156860695/778668d1-3e10-4e0b-8247-fb69606ed800">


We start this off by summing up various cosine functions. The general form of a cosine function can be listed as:

<img width="128" alt="Screen Shot 2024-03-18 at 9 44 53 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/392eed4c-b843-4821-af28-ea9927cb3128">

For the first part, we aim to set up a graph that has three different cosine functions in the range of 0 < t < 4; we do this with a time array t for a range of 100 steps, we use three angular frequencies of pi, 2*pi, and 4*pi, we set three amplitudes of A = 0.5, 1, 0.75, and we also need to use three phase shifts of pi/2, pi, and 3*pi/2.

From here, we can graph each individual cosine curve and set up a for loop to sum all of these and then plot the summation cosine wave which includes the wavelength and amplitude sum of all three waves. The loop is how we multiply all of the different amplitudes that we receive from each of the three cosine waves, allowing us to make our sumwave. 

```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
omega = [np.pi, 2*np.pi, 4*np.pi]
amplitudes = [0.5, 1, 0.75]
phi = [np.pi/2, np.pi, 3*np.pi/2]
sumwave = np.zeros(len(t))

i = 0

for i, A in enumerate(amplitudes):
  sumwave += amplitudes[i]*np.cos(omega[i] * t + phi[i])

i += 1

# set up the three cosine curves
cos_1 = amplitudes[0]*np.cos(omega[0]*t + phi[0])
cos_2 = amplitudes[1]*np.cos(omega[1]*t + phi[1])
cos_3 = amplitudes[2]*np.cos(omega[2]*t + phi[2])
```

```python
# create your graph here
plt.plot(t, cos_1, 'r', label = "cos_1 wave")
plt.plot(t, cos_2, 'c', label = "cos_2 wave")
plt.plot(t, cos_3, 'y', label = "cos_3 wave")
plt.plot(t, sumwave, 'k', label = "sum of cosine waves")
plt.xlabel("Wavelength")
plt.ylabel("Amplitude")
plt.legend()
plt.title("3 Cosine Waves and their Sum")
```

<img width="386" alt="Screen Shot 2024-03-18 at 9 47 27 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/6c3530bf-5e8c-4c5f-a18c-a0d53b8cdd58">

Here, we see all of the three individual three cosine waves, with each one using different omega, amplitude and phi values form their sets. This causes each cosine wave to act individually in the plot, but our summed wave exhibits the highest amplitude out of all of them, which makes sense due to it consisting of the sum of all three previous waves. 


For the second part of this lab, we use a numpy function **fft** to compute our Fourier transformation of the summed wave. This is important, because we can now see what our Fourier transform looks like as a combination of all three waves. After we import fft, we save its output with the variable Y, and with using code that was set up for us in a cell, we create a figure of that shoes the power against the frequency of our transformation summed wave. 

```python
from numpy.fft import fft

# get the FFT of the summed wave
# save the output into the variable Y
Y = fft(sumwave)

#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df


# create a figure showing power versus frequency
plt.plot(frequency[0:-1], power, 'ro')
# label the axes
plt.xlabel("Power")
plt.ylabel("Frequency values")
# add a grid using plt.grid()
plt.grid()
plt.title("Fourier Transform - Summed Wave")
```

<img width="378" alt="Screen Shot 2024-03-18 at 9 50 22 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/f62ed56a-def0-4e97-80fb-20d658bc2c70">

Only three of our frequencies have a significant amplitude that is greater than 0.10: these frequency amplitudes are (in order), approximately 0.5 (with a power of approximately 0.2), around 0.75 (with a power close to 2), and one amplitude value that is just under 1 with a power value that is also near 1 as well. For our frequencies, we can assume that these are accurate in comparison to the summed wave because our period increases for a moment as our power approaches 1, and then it subsides due to the increasing sum of all three waves, which produces a great power sum. These amplitudes are somewhat accurate in comparison to our summed wave due to the fact that we get more that 1 value (in our first graph) that is greater than 1 itself, whereas in our Fourier transformation wave we only have 1 value that is just under 1.

The third part of this lab was to call in a data file sunspots.txt that is adapted from exercise 7.2 from the textbook. We had to call our file in, make a plot of the number of sunspots against each month, and then estimate the period of our sunspot cycle in our graph; the estimated value I deduced in lab was 3-6 years in respect to the increasing power to produce the largest amplitude value. 

```python
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
```

```python
# code to read in file
# save the month as month and the number of sunspots as nspots
data = np.loadtxt("sunspots.txt")
x = data[:,0]
y = data[:,1]
```

Below, we set up the plot of our months against the amount of sunspots produced. Here, we see that the most amount of sunspots occur around 41.66 years, 87.5 years, 200 years, 216.66 years, and 237 years over time, as these are the highest peaks that we receive. 

```python
# make your graph here
plt.plot(x,y)
plt.xlabel("Month")
plt.ylabel("Number of Sunspots")
plt.title("Month vs. # of Sunspots")
```

<img width="381" alt="Screen Shot 2024-03-18 at 10 01 12 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/c464e4e1-039e-4b9e-8eb2-88f93eb7d13a">



Following this, we need to analyze our sunspot file by using a Fourier transformation. We recall our fft function and substitute the previously set input of _sumwave_ with the _y_ value, which was set as the second inclusion of the data set, as defined by {y = data[:,1]}. From here, we can generate a plot that we are able to analyze and interpret. 

```python
# run fft on nspots
Y = fft(y)
# copy code from part 2 to convert the output of fft
t = x
#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df

# convert the frequency to period: period = 1/frequency
period = 1/frequency

# plot the power versus period, rather than versus frequency
plt.plot(period[0:-1]/12, power,  'go')
# label the axes
plt.xlabel("Period (years)")
plt.ylabel("Power")
plt.xlim(0,20)
# add a grid using plt.grid()
plt.grid()
plt.title("Period (yrs) vs. Power")
```

<img width="385" alt="Screen Shot 2024-03-18 at 10 04 41 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/27d910d8-1255-462c-b521-9f3881e03e29">

As stated in the colab, one period has a vastly high amplitude that has a power value that is close to 28, which is set at a value in between 11.5-12 years. In comparison to the graph of the number of sunspots with respect to time, we have a much smaller period; the first graph shows one of 300 months (which is close to 250 years), and we only look at a range of 0-20 years. However, there is a high point in the graph in between 450-500 months (which supports our first high peak in the graph at around 41 years in the graph just produced). This is because the peak of the period vs. power graph is set in the range of 11.5-12 years, which is true with respect to our graph. With the period we have compared to the known value we produced, I feel as if these two are similar, however it is important to point out that my initial guess of 3-6 years was far off, as in the period vs. power graph these values were not even close to producing high points in the graph. 


The penultimate part of this lab was to build a square wave that was based off of sine functions. We need to decrease the frequencies and amplitudes of the successive waves in order to make a physically square wave. We called set values for our initial angular frequency, our period and our a0 value as well (which we do not want to have it possessing a DC offset). In the cell, I started off by listing the sum as the empty set of the length of our linspace in our graph so that we can later on call it in our loop. We do this because we set i to a range from 1 to 100 so that we can add 100 sine functions and then later on sum them all up. The sine function we created allows the amplitudes to decrease by the element i in our range. 

```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
t = np.linspace(0,4,200)
sum = np.zeros(len(t))
# try adding 50 sine functions together

for i in range(1,100,2):
  # compute a new sine function
  sine = (a0/i)*np.sin(i*w0*t)
  # plot the sine versus time
  plt.plot(t, sine)
  # add the new function to the sum
  sum += sine
# plot the sumwave vs time
  plt.plot(t, sum, label = "Block Sine wave")
  plt.xlabel("Time (s)")
  plt.ylabel("Amplitude")
  plt.title("Block Sine wave")
```

Here, we can see the sine wave that we produced as the sum of 100 individual waves. There is a block form that alternates in its amplitude for each half second, which is due to the behavior of the summed sinewave with its period. There are a set of sine waves that do not consist of this block form, and instead have various wavelengths that are smaller than the largest ones that we see, which exhibit values of 1.  


<img width="391" alt="Screen Shot 2024-03-18 at 10 12 41 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/f8787ed8-da0e-4333-8a37-0ad9bafc6122">

# Important Figures


The fifth and final part of this lab was to analyze the sounds that musical instruments make. Based off exercise 7.3 from our textbook, we imported two sound files that play the same note for a piano and a trumpet. From here, we plot both of our waveforms in a subplot that contains 1 column and 2 rows, where we compare the intensity of each note over a set amount of samples. 

```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
data1 = np.loadtxt("piano.txt")
data2 = np.loadtxt("trumpet.txt")
```

```python
# plot the waveforms
plt.subplot(2,1,1)
plt.plot(data1,color = 'olive', label = "Piano")
plt.ylabel("Intensity")
plt.subplot(2,1,2)
plt.plot(data2, color = 'orange', label = "Trumpet")
plt.xlabel("Number of samples")
plt.ylabel("Intensity")
```

<img width="402" alt="Screen Shot 2024-03-18 at 10 15 09 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/a3e9e24b-404b-4095-9200-eb5962136ef5">

Here, we see that at the beginning of the subplot, the piano has a high intensity amplitude of 20000, but the note does not hold that intensity over time, allowing it to gradually decrease and fade out to near zero as it approaches its maximum sample limit. This is not the case for the trumpet, where we see it show an initial intensity value of approximately 8500, then it decreases for a bit to 5000 at around 8000 samples, and it rises throughout to maintain an amplitude of at least 10000 for the entire duration of its samples.



Now that we have a dual plot with the intensity and number of samples for the piano and the trumpet, we need to analyze our frequency spectrum. This is done by pulling the piano and trumpet files into the fft function; both waveforms were recorded at the standard rate of 44,100 samples per second, allowing us to make a tmax calculation. Once we do so, we can call separate y values to load in our data, compute a Fourier transformation with the piano data file, and then we are able to convert this output into a plot. The plot that we make is a sound plot with frequency vs. the amplitude for both instruments, and we can observe the separate peaks for each plot to learn how the sounds work with respect to each instrument. 

```python
y1 = fft(data1)
y2 = fft(data2)

# compute the Fourier transform
piano = data1
n=len(piano)
power = abs(piano)
TMAX = (len(piano))/44100 # max time in sec
df = 1/TMAX
freq=np.arange(int(n/2))*df

# convert the output from fft to a frequency spectrum
# plot power vs frequency
plt.figure(figsize = (6,8))
plt.subplots_adjust(hspace = 0.4)
# Piano Plot
plt.subplot(2,1,1)
plt.plot(freq,np.abs(y1[0:n//2]),label='Power vs. Frequency', color = 'teal')
plt.grid()
plt.xlim(0,5000)
plt.title('Piano')
plt.xlabel("Frequency (Hz)")
plt.ylabel("Amplitude")

# Trumpet plot
plt.subplot(2,1,2)
plt.plot(freq,np.abs(y2[0:n//2]),label='Power vs. Frequency', color = 'violet')
plt.grid()
plt.xlim(0,5000)
plt.title('Trumpet')

plt.xlabel("Frequency (Hz)")
plt.ylabel("Amplitude")
```

Based off the frequency spectra, one can infer firstly that a trumpet is louder and produces more notes that have higher intensities than a piano due to the larger amplitude values. While a piano only has one large peak around 500 Hz (with a peak of 0.9 x e7), the trumpet has 2 large values with amplitudes greater than 1 x e8. If they are playing the same note, based on my Fourier transform results I would have to say that they are playing note C4. The note has an audible range, although it is fairly hard to hear.



<img width="367" alt="Screen Shot 2024-03-18 at 10 21 26 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/fb2a1378-d2ce-4cde-9ea6-37b089734fa1">
