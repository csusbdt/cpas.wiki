## Reference

* [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution)
* [9.6. random — Generate pseudo-random numbers](https://docs.python.org/3/library/random.html#module-random)

## Instructions

Write a program that simulates raindrops failing on a flat surface. 

Assume that the average number raindrops appearing in a unit of time is constant across all time and the appearance of one raindrop does not influence the likelihood of the appear of any other raindrop.  Under these assumptions, the time between successive raindrops follows an exponential distribution.  

If we let _lambda_ represent the average number of raindrops that appear in a unit of time, then `random.expovariate(1/lambda)` will produce times to the next raindrop that appear random and occur lambda times per second on average.  The following is an example of its use in a program.

~~~
import random

lambda = 1.0  # average number of raindrops per second

print(random.expovariate(1/lambda))
print(random.expovariate(1/lambda))
print(random.expovariate(1/lambda))
print(random.expovariate(1/lambda))
~~~

After determining the time to the next raindrop, you need to determine a random position on the screen to display a dot to represent the raindrop appearing on the flat surface.  For this purpose, you should use one of the other functions of the random module to compute random x and y coordinates.

Experiment with different values for _lambda_ to see the effects.

After getting the basic animation code running, re-write your code so that when a raindrop hits the flat surface, it will be visible only for a short time before disappearing through evaporation.  Experiment with different evaporation times.

Extend your program further by making the evaporation times normally distributed.  Does this added work produce an animation that is more convincing?

Experiment with the following approach to generating values that are Normally distributed.  The code is in C++ so you'll need to convert it to Python.

~~~
double randomDouble(double a = 0, double b = 1) {
	return a + (b - a) * rand() / (double) RAND_MAX;
}

const int N = 12;

double normal(double mean = 0, double std = 1) {
	double x = 0;
	for (unsigned int i = 0; i < N; ++i) {
		x += randomDouble() - .5;
	}
	return mean + std * x;
}
~~~

Research the Internet to see if you can find a similarly simple approach to generating start times that follow an exponential distribution.
