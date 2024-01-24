# Main Goal
In this lab, we covered a lot of material that was based off of the first week's review session. 
## Overview
## The first topic that we covered was python syntax and fixing simple errors that can come up in code. 
```song = "Believer"
artist = "Imagine Dragons"

print (f"{song} is sung by \n\t {artist}")```
This is an example of a piece of code that we fixed; at first, the P in print was capitalized, which resulted in a syntax error that we had to fix. 

## The second topic we looked at was the Markdown. Here, we wrote statements in text, made written lists and even listed some Kinematic equations. 

𝑉𝑓=𝑉𝑖+𝛼τ 
Δ𝑥=𝑣𝑖τ+12α𝑡2 
𝑉2𝑓=𝑉2𝑖+2αΔ𝑋

## The third topic that we worked on was formatted printing, where we began to organize different print commands to show our answers in code. 
``` 
import numpy as np

print(f"pi = {np.pi:.6}") ```

## The fourth topic we covered was lists. For this, we looked at Fibonacci's sequence to understand how to call certain terms and to print specific entries in a list. 

## Make a list of two lists. Add to the first ``sub" list the following words: 'One', 'Two', 'Three'; add to the second list 1, 2, 3.
```
mylist1 = ['One','Two', 'Three']
mylist2 = ('1', '2', '3')
print(mylist1[1]) ```

## The fifth topic we covered this lab was loops. We previously discussed the fundamentals of loops, but this class we got more practice problems for For and While loops. 
```
total = 0

for i in np.arange(100):
  if i %3 ==0:
    total += i
print(total)
```

## We then covered conditionals so we could get a chance to work on more statements and to understand them. 
```
if (25*32) > (17*49):
  print(25*32)
elif (25*32) < (17*49):
  print(17*49)
```
## We then went onto functions, began to see how we could call and define them, and then tested out different functions. 
```
def feet2miles(feet):
  miles = feet / 5280
  return miles


miles = feet2miles(5280)
print(miles) # Should be 1

miles = feet2miles(1)
print(miles)

miles = feet2miles(1000)
print(miles)
```
## Finally, we finished the lab by wrapping up with graphing. We made two separate plots for our code, and one of them was used to show sin(theta) vs. cos(theta). 
``` theta = np.linspace(0,2*pi,100)

y1 = np.sin(theta)
y2 = np.cos(theta)
plt.figure(figsize = (10,8))

plt.subplot(2,1,1)
plt.plot(theta, y1, 'r--', markersize = 10)
plt.title("Sin(Θ)", fontsize = 6)
plt.xlabel("x")
plt.ylabel("y")

plt.subplot(2,1,2)
plt.plot(theta, y2, 'g^')
plt.title("Cos(Θ)", fontsize = 6)
plt.xlabel("x")
plt.ylabel("y") ```