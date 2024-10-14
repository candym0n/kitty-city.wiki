# Problem statement
The goal that we want to solve using this algorithm is given a set of roads, which one will provide the best results for the cat? This means it has
1. Matches cat's goal (Cat's home for sleeping, workplace for working)
2. Has high profit (for workplaces)
3. Has short distance

# High level overview
The Algorithm will go something like this:
1. Find all of the possible roads we can use
2. Calculate the profability of each road
3. Find the road with the highest profability

Steps 1 and 3 are easy, so I will not cover them. Believe it or not, step 2 is the hardest part of the entire algorithm. Our goal now is to develop some function `FindProfit` that calculates the profability of a particular road. It will go something like:

1. Find all of the buildings that the road leads to (or what buildings can the cat reach by walking down this road, and how long?)
2. Check if it includes the building we want (cat's home for sleep, workplace for working), if not, profability is a big fat ZERO!
3. Calculate the profability as 1 / length for sleeping and profit / length for working
Now steps 2 and 3 are pretty easy, so the hardest thing that we have left to implement is step 1.

# Finding connected buildings
The basic idea for this algorithm is that we will look at every building on the road