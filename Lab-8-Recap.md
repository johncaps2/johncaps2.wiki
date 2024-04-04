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


In the second day of this lab, we were tasked with making our own individual discrete fourier transform based off the slides that we had. While start off by importing numpy and matplotlib, we also import fft and ifft to take these two transforms. Our DFT is made by setting a length of the array of the amplitudes for our transform at an even interval, and then we loop in two ranges: one where our N value (which is the length of the amplitude array) is divided by 2 then added to one, and then one where we just have N. In this double loop, we compute a new array term, allowing us to add to our coefficients and return a Fourier coefficient for our next plots. 

```python
# import pyplot and numpy
import numpy as np
from matplotlib import pyplot as plt
# import fft and ifft from numpy.fft
from numpy.fft import fft
from numpy.fft import ifft
```

```python
# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  from numpy import zeros
  from cmath import exp,pi # complex math

  # y is the input array of amplitude at discrete time intervals
  N = len(y)

  # array to store coefficients
  c = np.zeros(N//2+1, complex)

  # loop over frequencies ranging from 0, N/2 + 1

  for n in range(N//2+1):
    # loop in y array
    # which effectively loops over time

    for m in range(N):
      # cmopute new term and add to coefficient
      c[n] += y[m]*exp(-2j*pi*m*n/N)

  return c
```

After setting this function up, we reuse the cosine function sumwave that we used in the first part of this lab and use the amplitudes for our DFT function. Pictured below is the three new cosine waves that we made and our sumwave.

```python
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {o}") # substitute o for j
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```

<img width="374" alt="Screen Shot 2024-04-04 at 12 14 30 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/04359ae7-cbd2-49e3-a3d9-0f00dce5445b">

After making this plot, we want to pass our y array that we had from the function above into our DFT function. Following this, we use our new funtion and make a new ff function, which takes the output with np.fft.rfft. This is so that it accept all complex and real inputs, allowing us to plot the best graph that we can. 

```python
# pass your y array into your dft function
func = dft(y)
```

```python
# compare the output from your function with the output from np.fft.fft
# plot the frequency spectrum for both
ff = np.fft.rfft(y)

plt.figure()
plt.plot(func, 'k', lw=4, label = "Function output")
plt.plot(ff, 'y', label = "FFT output")
plt.xlabel("Frequency")
plt.ylabel("Amplitude")
plt.legend()
plt.title("Fourier Transform and Function Outputs")
```

<img width="375" alt="Screen Shot 2024-04-04 at 12 20 20 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/e2bb2244-9881-4c57-86b7-cf97a0b103d5">

Here, we can see that the two function and fft outputs are identical, with them matching the same high amplitude of over 35 at just below a frequency of 10, and then coinciding the same behavior at an amplitude of near zero as they reach the final frequency value of 50. 

Next, we want to take the fft and ifft of our summed cosine wave. These two transforms are referred to as the forward and inverse Fourier transforms. While it does not matter which one is forward or inverse, if the forward transform is followed by a backwards transform, then we return to the original function. FFTs are excellent improvements in calculation efficiency that makes harder, more impractical tasks easier to handle, which we will use here to make our graph easier to plot and to produce a more accurate result. We take the output of our new inversed sumwave and go on to compare it to the original sumwave. 

```python
# your code here
Y = np.fft.rfft(sumwave)
ynew = np.fft.irfft(Y)

# your plot here
plt.plot(ynew)
plt.plot(ynew, 'ko', lw = 3)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Inverse Fourier Transform of Output with Original Sumwave")
```

<img width="385" alt="Screen Shot 2024-04-04 at 12 28 01 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/4abb99f2-9f0d-4834-b53f-5fb6c4891e14">

Here, we see that the data sets match with each other, as the inverse plots are set as points on the original sumwave. We get high amplitude points of 2 at 0 seconds, 50 seconds and 100 seconds, with cresdending amplitudes that rest at an amplitude value of 1.25 at 25 and 75 seconds. 

Part three of this lab was filtering out noise from an audio signal. This was done by making a cosine function that used a frequency of 1 Hz, and then we call on two more cosine functions that use frequency values that are 10 and 15 times that of the original frequency. However, these two cosine values would have amplitude values that are 10 and 15 times lower than that of the original amplitude. We use a linspace of 0 to 4 to plot 100 terms, and then we see our plot.

```python
# Your code here to construct input signal
time = np.linspace(0,4,100)
input = 1*np.cos(time*2*np.pi) + 1/10*np.cos(time*2*10*np.pi) + 1/15*np.cos(time*2*15*np.pi)


# plot the input signal
plt.figure()
plt.plot(time, input)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Cos Function with variable frequencies (1,10,15)")
```

<img width="384" alt="Screen Shot 2024-04-04 at 12 35 49 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/ea34ae3a-8905-4855-b769-7d223a19b829">

After this, we make a filter_noise function that is responsible for taking the input wave and cleaning it to remove the audio signal from it. This is done by taking the fft of our y array, then we filter it to have a frequency that is equal to or greater than our maximum ff frequency. After this we filter the unnecessary noise out by taking the np.fft.irfft of our yfiltered wave, and then we plot our ff and ff_filtered waves against our frequency while returning the filtered noise. 

Once this filter_noise function is finalized, we can plot a new figure below that has the filter (Original Solution) against time, and another plot that shows our input (Cleaned Solution) also against time. 

```python
def filter_noise(y,t,fmax=10):
  # take the fft
  ff = np.fft.rfft(y)
  ff_filtered = ff.copy()
  n=len(t)
  TMAX = (t[1]-t[0])*(n-1)
  df = 1/TMAX # this is the lowest frequency we can sample

  frequency=np.arange(int(n/2)+1)*df
  # filter noise - any frequencies above fmax
  #for i in range(len(frequency)):
  #  if frequency[i] >= fmax:
  #    ff_filtered[i] = 0
  ff_filtered[frequency >= fmax] = 0
  # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(ff_filtered)
  # return results
  plt.figure()
  plt.plot(frequency,ff,'bo')
  plt.plot(frequency,ff_filtered,'ks',markersize=14,mfc='None')
  return yfiltered
```

```python
filter = filter_noise(input, time)
plt.figure()
plt.plot(time,filter, label = "Original Solution")
plt.plot(time,input, label = "Cleaned Solution")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.legend(loc = "upper center")
```

This plot that we see here is responsible for taking the Fourier components of our original and cleaned signal.

<img width="364" alt="Screen Shot 2024-04-04 at 12 40 29 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/a5f09df9-1535-4538-a6f9-25ac7cb9e9f5">

This plot here shows our input and cleaned signals that are displayed against time and amplitude. Here we see that these solutions are near identical, yet the cleaned solution is able to touch all points of the amplitudes over time, and the original solution buffers and can go off the solution. 

<img width="385" alt="Screen Shot 2024-04-04 at 12 43 39 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/e70e787f-a203-4915-8be5-ffc5e1ddfc71">


The last part of this lab was reading in a wave file and analyzing it. We wanted to listen to the C4 note (which is 262 Hz) and download a couple of files for four different instruments: a trumpet, a violin, a flute and a piano. I did not fully complete this part of the lab as I was unable to add the noise into the wave file, but I did most of it to the best of my ability. First, we start off by importing Audio,display and importing the 5 musical files. 

Here is where we import the Audio,Display and play our audio note file.
```python
from IPython.display import Audio,display
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav'
url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav'

Audio(url=url)
```

Next, we want to download our wav files so that we can study them. 

```python
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav -O pianoC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav -O trumpetC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav -O violinC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav -O fluteC4.wav
```

We use scipy.io.wavefile to read in our different files, then we go on to make a samplerate and signal for each instrument. The point of this is that we want to be able to study each instrument, so we do this so we can plot these notes with their amplitudes over time for each instrument with its input signal and then its fft spectrum. 

```python
from scipy.io import wavfile
```

```python
samplerate, signal = wavfile.read('violinC4.wav')

Audio(data=signal, rate=samplerate)
```

```python
# here is an example of how to plot the violin data
N = len(signal)
T = 1/samplerate
t = N/samplerate # length of recording
t_array = np.arange(0,t,T)
plt.plot(t_array,signal)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
```

```python
# compare all 4 audio files in one figure with 4 rows and 1 column
plt.figure(figsize = (12,12))
plt.subplot(4,1,1)
plt.plot(t_array, signal)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Violin Graph")

plt.subplot(4,1,2)
samplerate_t,signal_t = wavfile.read('trumpetC4.wav')
print(samplerate_t,len(signal_t))
N1 = len(signal_t)
T1 = 1/samplerate_t
t1 = N1/samplerate_t # this is the length of our recording
t_array_1 = np.arange(0,t1,T1)
plt.plot(t_array_1,signal_t)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Trumpet Graph")

plt.subplot(4,1,3)
samplerate_p,signal_p = wavfile.read('pianoC4.wav')
N2 = len(signal_p)
T2 = 1/samplerate_p
t2 = N2/samplerate_p
t_array_2 = np.arange(0,t2,T2)
plt.plot(t_array_2,signal_p)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Piano Graph")

plt.subplot(4,1,4)
samplerate_f,signal_f = wavfile.read('fluteC4.wav')
N3 = len(signal_f)
T3 = 1/samplerate_f
t3 = N2/samplerate_f
t_array_3 = np.arange(0,t3,T3)
plt.plot(t_array_3,signal_f)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Flute Graph")
```

Below is my plot for the input signals and fft spectrums for each instrument. While the violin reaches the highest amplitude (5000) in the input signals, it consistently varies over time. The piano input signal starts off high at an amplitude of 2500, but then gradually decreases to around 0 over 2.5 seconds. The trumpet starts off with a small amplitude, then rises to 2000 just before 1 second, and then it slowly decreases to around 1300 to around 7 seconds, before it hits zero at 8 seconds. The flute is the one that varies the most in its near oscillatory behavior as it consistently has peaks that reach 2000 over time but again fall short to values of 1500. As for the fft spectrum, the violin has the highest amplitude of 2e7 at around 250 seconds, where at this time the amplitude of the piano was 5e6, for the trumpet it was 2e6, and for the flutre it was around 6e6. The peaks for the intensity for the three remaining instruments were 5e6 for the piano (at 250 s), 6e6 for the trumper (both at 0 and 1000 s), and 1e7 for the flute at 500 s. 

<img width="465" alt="Screen Shot 2024-04-04 at 12 52 13 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/bd7f1cba-2e35-4b17-9ced-e681b33d8560">

