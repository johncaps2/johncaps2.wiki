# Goal
### The goal of this lab was to practice plotting and data visualization in different ways.
# Overview
### Mainly, today we did a lot of plotting with matplotlib, and we incorporated several different types of graphs. We did a bar graph, a linear graph, a 3D Plot, a plot-line on a polar set of coordinates, a histogram, and we did scatter plots as well. 
# Important Figures
### Warm-Up Functions
### Reading Data Files
### Polar Plots
### Displaying Images
### Fitting a Straight Line to Data
### Histogram
### Multipanel Plot
### 3D Plot
### My Plot

## We started off with a warmup of functions with trying to produce a code that generates odd or even numbers only. 
```
def oddeven(number):
  try:
    if isinstance(number, int):
      if number % 2 == 0:
        print("even steven")
      else:
         print("that's odd")
  except Exception as e:
      print("An error has occured:", e)

oddeven(9)
oddeven(2)
```
## We then moved on by reading a data file and plotting it. We did this for a magnitude vs. temperature graph, and marked where both little dwarves and giants were on the graph. 
```
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
!ls
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]

plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
plt.plot(temp,mag,'b*', alpha = 0.2, label="Magnitude v. Temperature")
# plot the points using blue stars
# set alpha=.2 so you can see the points better


# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Magnitude')
plt.ylabel('Temperature')
# the sequence in the lower left is white dwarfs
plt.text(10000,15,"Here are the white dwarfs", fontsize = 6)
# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(5000, 0, 'Here are the giants', fontsize = 6)
```
## We moved onto a different type of plot next - Polar Plots. We generated a graph that had values in r and theta to make a line plot different radial angles. 
```
r = np.array([0,2,200])
# create an array of angles, theta, that is 2*np.pi*r
theta = np.array(2*np.pi*r)

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
## Our next task was to display an image. I picked one from my laptop that was myself playing in my last collegiate match against NDC.
```
from google.colab import files
uploaded = files.upload()
myimage1 = image.imread("Screen Shot 2023-11-28 at 1.38.13 PM.png")
plt.imshow(myimage1)
```



## Following this, we wanted to try and incorporate data from a file regarding the photoelectric effect, where we read in data, plotted a line of best fit, and then determined the values for the Work function and Planck's constant. 
```
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt

data = np.loadtxt("millikan.txt")
freq = data[:,0]
volt = data[:,1]
e = 1.6 * 10 ** -19



c = np.polyfit(freq,volt,1)

xline = np.linspace(np.min([data]), np.max([freq]), 100)
yline = np.polyval(c, xline)

h = c[0]*e

work_func = -c[1]*e

plt.figure(figsize = (10,10))
plt.plot(xline, yline, 'k*')
xlabel = "Frequency"
ylabel = "Voltage"
plt.title("Newman 3.8 Graph")
print(f"H is equal to {h}")
print(f"Work is equal to {work_func}")
plt.show()
```
## Our next category was to develop a histogram that made 100 random values based off a Gaussian distribution, plotted the values in a histogram, and then observed the changes to the mean and standard deviation as we adjust the sample size. 
### We deduced that when we altered the sample size, the mean drew closer to zero, and the Standard Deviation will draw closer to -1 and 1, resulting in a more normal distribution. 
```
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=10000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a vertical line at the average
# use plt.axvline()

avgval = np.mean(gauss_values)
plt.axvline(avgval, color = 'orange')
# add code to plot dotted vertical lines at
# average + std
# average - std

stdval = np.std(gauss_values)
plt.axvline(stdval, color = 'black', linestyle = '--')
plt.axvline(-stdval, color = 'black', linestyle = '--')
# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
```
## Next, we created a multi-panel plot that consisted of four subplots - 2 columns and 2 rows. The first panel was Sin(theta) vs. theta, the second panel was Cos(theta) vs. theta, the third panel was Tan(theta) vs. theta, and the fourth panel consisted of all three trigonometric functions plotted together in one plane. 
```
theta = np.linspace(0,2*np.pi, 100)
plt.subplot(2,2,1)
plt.plot(theta,np.sin(theta), 'b')
plt.title("Sin(theta) vs. Theta", fontsize = 10)
plt.xlabel("Theta", fontsize = 4)
plt.ylabel("Sin(theta)", fontsize = 4)

plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta), 'r')
plt.title("Cos(theta) vs. Theta", fontsize = 10)
plt.xlabel("Theta", fontsize = 4)
plt.ylabel("Cos(theta)", fontsize = 4)

plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta), 'g')
plt.title("Tan(theta) vs. Theta", fontsize = 10)
plt.xlabel("Theta", fontsize = 4)
plt.ylabel("Tan(theta)", fontsize = 4)

plt.subplot(2,2,4)
plt.plot(theta, np.sin(theta), label="sin(theta)")
plt.plot(theta, np.cos(theta), label="cos(theta)")
plt.plot(theta, np.tan(theta), label="tan(theta)")
plt.title("All Trig Functions", fontsize = 10)
plt.xlabel("Theta", fontsize = 4)
plt.legend()
plt.show()
```
<img width="457" alt="Screen Shot 2024-02-07 at 4 18 46 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/cc42bc83-1f30-4054-acd9-ce58f905d318">

## We looked at a 3D plot, studied how it looks, and even gave it a new title!
```
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)


# add your title here!
plt.title("Downwards Spiraling Staircase")
```
<img width="326" alt="Screen Shot 2024-02-07 at 4 18 15 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/2f3b28f2-f36b-45e5-a38a-4b636010ec60">

## Finally, we went over to the Matplotlib website, where we picked out a graph design that we liked and incorporated our own style to make a unique plot. 
```
person = ("Alec", "Brian", "John")
pints_consumed = {
    'Pints in January': (65, 77, 68),
    'Pints in February': (73, 57, 70),
    'Pints in March': (68, 62, 73),
}

x = np.arange(len(person))  # the label locations
width = 0.25  # the width of the bars
multiplier = 0

fig, ax = plt.subplots(layout='constrained')

for attribute, measurement in pints_consumed.items():
    offset = width * multiplier
    rects = ax.bar(x + offset, measurement, width, label=attribute)
    ax.bar_label(rects, padding=3)
    multiplier += 1

# Add some text for labels, title and custom x-axis tick labels, etc.
ax.set_ylabel('Amount of Pints')
ax.set_title('Pints consumed by 3 friends in Early 2024')
ax.set_xlabel('Months of the Year')
ax.set_xticks(x + width, person)
ax.legend(loc='upper left', ncols=3)
ax.set_ylim(0, 100)

plt.show()
```
<img width="522" alt="Screen Shot 2024-02-07 at 4 17 54 PM" src="https://github.com/johncaps2/johncaps2/assets/156860695/3a7d3fbc-2aa2-4d55-ba16-e2b7bbc7dc7c">
