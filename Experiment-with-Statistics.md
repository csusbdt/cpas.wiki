Write a program that simulates raindrops failing on a flat surface. 

Assume that the average number raindrops appearing in a unit of time is constant across all time and the appearance of one raindrop does not influence the likelihood of the appear of any other raindrop.  Under these assumptions, the time between successive raindrops follows an exponential distribution.  

If we let _lamda_ represent the average number of raindrops that appear in a unit of time, then the following expression can be used to produce a random time to the next raindrop.

~~~
import random

lamda = 1.0  # average number of raindrops per second

print(random.expovariate(lamda))
print(random.expovariate(lamda))
print(random.expovariate(lamda))
print(random.expovariate(lamda))
~~~

 
