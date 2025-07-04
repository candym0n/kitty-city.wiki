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
The basic idea for this algorithm is that we will look at every building on the road and check if they are special. Then we well add to this array "alreadyFoundRoads". Important note that the array alreadyFoundRoads cannot carry over to roads that led to it, as covered in [Issue #3](https://github.com/candym0n/kitty-city/issues/3).

Here it is in pseudo-code:
```
method findBuildings(building) {
  For every road connected to this building {
    If we have already checked this road then return
    If the other building on this road is special, add it
    Find all of the special buildings connected to this building (using recursion)
  }
}
```

# Caching
Of course, recalculating the connected buildings every single time a cat walks across the road is very slow, so caching was implemented. Every time a new building is created or destroyed, that information is propagated through every connected road (including distant reaches) and all of their caches are marked 'dirty'. Now, the connected buildings list (cache) is only updated when a cat walks across it and the cache is marked dirty. This way, if the player has a very large city and does not make any changes, it will run smoothly.

There are some more technical steps, and if you want the full implementation then you can refer to [this function](https://github.com/candym0n/kitty-city/blob/f5ae33b4b3f27f9ea1886671af54bc575d3604e9/frontend/scripts/buildings/road.js#L56), but the same ideas apply.