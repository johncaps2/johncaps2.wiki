# Goal
The goal of this lab was to look at the seismic data from the 1985 Mexico City earthquake to learn about how powerful it was. As mentioned previously in class, this earthquake was very devastating and did an enormous amount of damage because of the heights of most of the buildings (which spanned from 6-15 stories), and the soil conditions that were present in Mexico City, which carried over the seismic waves and amplified them to a high enough amplitude where they lay waste to Mexico City. The more haunting part is that an absurd amount of  damage occurred, even though the epicenter of the earthquake was approximately 300 kilometers outside of the city. We want to look at why this earthquake was so catastrophic, which we do throughout the lab as we import a datafile, call on a couple of reference links provided to learn more about the severity of other earthquakes that occurred at this time, and we measure the peaks of the acceleration/velocity/displacement for the 1985 Mexico earthquake to see where (and how) it causes the most damage at set frequencies and times. 


# Overview

The first part of this lab was doing a basic review of discrete Fourier transforms, where we went over three terms: y(t), N, and ∆t, which were the time-domain data, # of points in y(t), and the time step of y(t). The maximum frequency that we want to use, or _fmax_, is the inverse of our time step, the maximum frequency that we can measure is called the Nyquist frequency (_fNyquist_ = _fmax_/2), which is half of our fmax value, and then the smallest frequency we can determine is the frequency step. Our smallest frequency (∆f) is qeuivalent to the max frequency divided by the amount of points we take into our y(t), which is: ∆f = _fmax_/N.

Once we go through this review, we start off by looking at the list of all earthquakes that occur from 1984 to 1986. Each earthquake in the datafile we look at contained a magnitude of at least 2.5, because we want to see the distributions of where these occur and what percentage of these earthquakes have immensely high magnitudes. We first import matplotlib and numpy to do our calculations/plots, we use wget to download our data table, and then we call it in. Once this is done, we simply make a scatter plot that displays all of the earthquakes that occurred in this time range, and these were shown over a latitude/longitude coordinate system. However, it is important to note that these earthquakes were scaled by their size; we did this so that we could see a) where the larger magnitude earthquakes occurred, and b) how many large magnitude earthquakes there were. 

```python
# import numpy, pyplot
import numpy as np
from matplotlib import pyplot as plt
```

```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
```

```python
# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
```

```python
# your code here

plt.scatter(equakes['latitude'], equakes['longitude'], s = equakes['mag'])
plt.xlabel("Latitude of Earthquakes")
plt.ylabel("Longitude of Earthquakes")
plt.title("Earthquake Data Visualization")
```

<img width="389" alt="Screen Shot 2024-04-04 at 2 30 45 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/f8737c25-ca39-4dae-8f5d-ff5830190397">

From looking at these earthquakes based on their latitude and longitude coordinates, we can see that the big clusters and stretches of series of points occur at the boundaries of the tectonic plates. When we get to just  around the equator, we see a wide stretch of dots that span from -60 to 0 in latitude range. I would say that for this part the earthquakes are evenly distributed; overall on the map there is a good distribution of the range of earthquakes in this three year time period. There is one massive cluster of earthquakes, and this range is from 21-55 latitude, 0-90 longitude, and a snapshot of this big collection is dropped below. 


<img width="75" alt="Screen Shot 2024-04-04 at 3 04 47 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/aa89d122-9934-47f8-a48a-dfb1ee2445ac">

The next part is where we see the physical distribution of all the magnitudes of the earthquakes we are currently looking at. We did this by making an array for our histogram to range from 2-9 as this shows the full capacity in our graph and gives space to study the outliers on either side of this distribution. We also set the y axis to a logarithmic scale in order to see in terms of exponential power. 

```python
# plot histogram of magnitudes

plt.hist(equakes['mag'])
plt.yscale('log')
mybins = np.arange(2,9,0.5)
bins = mybins
plt.xlabel("Magnitude")
plt.ylabel("Number of Earthquakes")
plt.title("Distribution of Magnitudes")
```

<img width="380" alt="Screen Shot 2024-04-04 at 3 32 01 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/4cf1f849-4a7d-41fc-ba7c-d23e6f5a1ec0">



When studying how many earthquakes occur with a magnitude of 8 (like the Mexico City one), I did this by performing a calculation that took the length of the highest magnitude that occurred for all of these earthquakes in our histogram and divided this number by every earthquake in the range of this histogram. This is very uncommon to occur, as we got a number of 
0.0001016002032004064 being the possibility that a magnitude of 8 would occur. This calculation was done below, where we set a flag command to have the magnitudes equivalent to 8 and then divided by the amount of magnitudes present. 

```python
magequakes = equakes['mag']
flag = equakes['mag'] == 8
len(equakes['mag'][flag])/len(magequakes)
```

The second part of this lab was analyzing the seismic waves that we got from a csv data file. This contained important information regarding the Mexico City earthquake and 5 inputs that were columnized in the file: n (the measurement number), the time of the measurement, acceleration, velocity, and the displacement. With these five columns, we are able to set up three amplitude plots later on to see how all three kinematics are prevalent during this earthquake. Below firstly is our code to bring in the data file and to read it that we need. 

```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
```

```python
# your code to read in the file use Table.read
from astropy.table import Table

# print the table so you can see the names of the columns
mexquakes = Table.read('mex1985_waveform.csv')
```

Now, we are able to plot the amplitudes of the acceleration, velocity and displacement all against time. We do this in a subplot that contains 3 rows and 1 column. 

```python
# plot the amplitude of acceleration, velocity, and displacement versus time
plt.figure(figsize = (6,12))
plt.subplot(3,1,1)
plt.plot(mexquakes['time'], mexquakes['accel'], color = 'olive')

plt.ylabel("Acceleration")
plt.title("Acceleration vs. Time")

plt.subplot(3,1,2)
plt.plot(mexquakes['time'], mexquakes['vel'], color = 'red')

plt.ylabel("Velocity")
plt.title("Velocity vs. Time")

plt.subplot(3,1,3)
plt.plot(mexquakes['time'], mexquakes['displ'], color = 'blue')
plt.xlabel("Time")
plt.ylabel("Displacement")
plt.title("Displacement vs. Time")
```

<img width="276" alt="Screen Shot 2024-04-04 at 3 40 39 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/addb2423-62f6-4c90-a780-3b58ecd29a96">

There are small oscillations that occur in each of these graphs; the smaller ones occur from 0 to 25 seconds, and we begin to see more small oscillations with increasing amplitudes as we move from 25-60 seconds. Once we again pass through 75 seconds, we see more oscillations but the amplitudes are small for each range. The highest amplitudes touched in the acceleration vs. time graph occurs just after 50 seconds three times, and these values range from 130-150 in value of cm/s^2. The highest velocity amplitudes in the velocity vs. time graph occur at the same time location, with two values that range from 50-55 cm/s. For the displacement vs. time graph, we see that the highest displacement values also occur in this time range, with two values that are greater than 20 cm. 


# Important Figures


Next, we want to find the frequency spectrum based off our seismic data. To do this, we set up three separate Fourier spectrums for our acceleration, velocity and displacement data. We also need to set a command to record the length of the time of the earthquakes and how they occurred (which we set equal to n), and we set a frequency command that takes the integers of our n range and multiply this by 1 divided by the second and first time commands for our mexquakes data. This is so that we can advance towards our Nyquist frequency, which is critical because it shows the highest frequency value that we can rely on due to it being half of the maximum frequency, resulting in more accurate data to be taken. 

```python
# your code to calculate fft here
accelFourier = np.fft.rfft(mexquakes['accel'])

velFourier = np.fft.rfft(mexquakes['vel'])

displFourier = np.fft.rfft(mexquakes['displ'])

n = len(mexquakes['time'])

f = np.arange(int(n/2)+1) * (1/((mexquakes['time'][1] - mexquakes['time'][0])*(n-1)))
```

```python
# your code to plot the results here for frequencies up to the Nyquist frequency
plt.figure(figsize = (6,12))
plt.subplot(3,1,1)
plt.plot(f, np.abs(accelFourier)) # we need the absolute values for these because we want to eliminate imaginary values for the fft
plt.ylabel("Acceleration (m/s^2)")
plt.title("Acceleration Frequencies up to Nyquist Frequency")

plt.subplot(3,1,2)
plt.plot(f, np.abs(velFourier))
plt.ylabel("Velocity (m/s)")
plt.title("Velocity Frequencies up to Nyquist Frequency")

plt.subplot(3,1,3)
plt.plot(f, np.abs(displFourier))
plt.ylabel("Displacement (m)")
plt.title("Displacement Frequencies up to Nyquist Frequency")
# then plot rYa versus frequency


plt.figure(figsize = (6,12))

rYa = np.fft.rfft(mexquakes['accel'])
rYv = np.fft.rfft(mexquakes['vel'])
rYd = np.fft.rfft(mexquakes['displ'])

N = len(mexquakes['time'])
dt = mexquakes['time'][1]-mexquakes['time'][0] # time between samples
fsampling = 1/dt
freq = np.fft.rfftfreq(len(mexquakes),d=1/fsampling)

plt.subplot(3,1,1)
plt.plot(freq, np.abs(rYa))
plt.ylabel("rYa")
plt.title("rYa vs. Frequency")

plt.subplot(3,1,2)
plt.plot(freq, np.abs(rYv))
plt.ylabel("rYv")
plt.title("rYv vs. Frequency")

plt.subplot(3,1,3)
plt.plot(freq, np.abs(rYd))
plt.ylabel("rYd")
plt.xlabel("Frequency")
plt.title("rYd vs. Frequency")
```

This is our first set of graphs, where we plot the results for the frequencies that go only up to the Nyquist frequency. For these three plots, we also use the absolute values because we want to get rid of any imaginary values for our fft. 


<img width="186" alt="Screen Shot 2024-04-04 at 3 57 40 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/48e695be-a819-44e1-ae8a-87dafe7e241a">


This is our second plot, where we test the ranges of our rYa, rYv and rYd values against our frequency. 


<img width="188" alt="Screen Shot 2024-04-04 at 4 03 48 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/ac96b294-ee28-45ea-ac34-5e027bc5d367">


1) The amplitude is at its highest value at frequencies that are just greater than zero for the first three graphs. The range that we see the frequencies show larger amplitudes are from 0-1, where the acceleration amplitude is 60000 m/s^2, the velocity amplitude is 20000 m/s, and the displacement frequency is over 6000 m. When we go on to plot in more detail to see where the largest spikes are, we concur that they occur at a frequency of 0.5, as we saw when we zoomed into our plots. 

2) While the second plot shows that the rYa, rYv and rYd vs. frequency graphs all appear to be similar, there are small variances in each of these plots. This is seen when we zoom into the frames to see the highest peaks and ranges for each of these plots, but all of these graphs have the same max frequencies of 25 for these graphs. While their amplitude values may differ due to the fact that they reach different height values (for acceleration, velocity, displacement amplitudes), they all exhibit the same frequency range. 

3) The third plot that we set up in this part was a code to determine the frequency range where the largest amplitudes occur. This is important because we want to determine at what frequencies the earthquakes have the highest values and how they can do the most damage. We observed that the large amplitudes commonly occur between frequencies of 0-1, but more specifically for each graph there was a spike at a frequency value of 0.5. Frequencies of 0.4 contained the next highest values for all three plots, and there was a small spike at a frequency of 0.1 for the rYd vs. frequency graph. 


```python
# your code to plot the results here for the frequency range where the amplitudes are large
#############################################################
# Plot with setting up x limits
plt.figure(figsize = (6,12))


plt.subplot(3,1,1)
plt.plot(freq, np.abs(rYa))
plt.xlim(0,1)
plt.ylabel("rYa")

plt.subplot(3,1,2)
plt.plot(freq, np.abs(rYv))
plt.xlim(0,1)
plt.ylabel("rYv")

plt.subplot(3,1,3)
plt.plot(freq, np.abs(rYd))
plt.xlim(0,1)
plt.ylabel("rYd")
plt.xlabel("Frequency")
```

<img width="286" alt="Screen Shot 2024-04-04 at 4 14 04 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/4da22509-0917-4b18-8a71-ce30fc25cfd3">

The third part of this lab was looking at the initial resonant frequency and period values that are stored for a building, which are pictures below.

<img width="84" alt="Screen Shot 2024-04-04 at 4 19 04 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/d5947092-d78f-4249-8759-1185d25069ca">


We looked at these values because we wanted to find a number where the frequencies would not resonate with those of the earthquakes, because this would lead to maximum damage. 

If we want to focus on building structures that don't resonate at the frequencies with earthquakes, then we should avoid to have buildings be the size of greater than 15 stories. In the Mexico City earthquake, we saw that buildings from 6-15 stories in height were the most damaged, because this is where the highest peaks in destruction occured. However, in our graphs we see that for the rYa, rYv and rYd were all at their peak values of around half the frequency occur when we see the spikes in our amplitudes. This would point to the stories being at least 20 or more in some cases, which points to more damage that we would aim to avoid due to how it would resonate greatly.

For this reason, I would recommend that the building code for multisory buildings in Mexico City to aim to have lower story buildings. This would lead to a higher frequency for our buildings, but when we observe our graphs, we see that at a value where the frequency is greater than one, the amplitudes of the rYa/rYv/rYd graphs greatly subside. If buildings would have at most 10 stories and decrease from there on, then we would see much lower amplitudes.



Part 4 Recap

In this lab, we are analyzing the seismic data from the Mexico city earthquake because we want to see why buildings that had heights ranging from 6 to 15 stories received the level of damage that they did. While the earthquake was well outside of the city, the seismic waves were still able to produce a lot of damage, and a lot of buildings were susceptible to collapsing. This occurred by the Pacific Plate with different shear distributed zones that took place at the Rivera and Cocos plates. With different convergence rates that pressed into North America from convection, stress kept building up around the boundaries that were outside the state of Michoacan, which led to more tension rising between these plates and the eventual earthquake to follow. 

As previously mentioned, I had to incorporate a datafile that had all of the information regarding earthquakes over a 3-year span to analyze what the severity of each one was, how often high-intensity earthquakes were to occur and also to find the strongest frequencies that occurred in the surface waves that travelled to Mexico City. There were peaks in the acceleration, velocity and displacement for these seismic waves after approximately 60 seconds, which shows that at this time massive amounts of damage occurred in Mexico City. We also measured our plots against the Nyquist frequency, which is half of the maximum frequency that we want to use. We do this in order to see where the maximum amplitudes occur for us, and these are all at 60000 rYa, 18500 rYv, and 6000 rYd. For these maximum peaks, they were at half of the highest frequency level, and these amounts of damage were prevalent, especially at buildings from 6-15 stories. 

When looking at the scaling relation between the resonant frequency and period that are prevalent regarding the amount of stories a building has, it is important to try and avoid creating a structure that would match the frequency of the earthquake waves so that maximum damage is avoided. For this reason, buildings that have more than 15 stories should be avoided; as the amount of stories increases, the frequency decreases but at a frequency of 0.5 we saw the most damage occur for our rYa, rYv and rYd over time. More stories for a building would also increase the period time (in multiples) for how long the earthquake waves actually carry through and persist, so avoiding a longer period time would be critical. Essentially, the higher the frequency that we measure over time, the lower damage it is doing, which is visible in our graphs from part 2, where we study that as the frequency approaches values of 10-25, the acceleration, velocity and displacement of the earthquake wave decrease and progress to zero for each of these graphs. As for the surrounding area, it may be hard to implement soil or erosion changes to the landscape, but due to how these waves carried through this domain and performed a lot of destruction, changes to the area in this sense would not be a bad change to make if possible to do so. 