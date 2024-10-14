# Cats
The meat of your city - literally.
Cats are the source of your money. Without cats, you are nothing.
Cats are created every time you place down a house.
Every cat is assigned a random image, and might play a song if you get a special image!

# Cat states
Cats can be in one of four states:
- Sleeping
  - Cats are sleeping inside of their house
- Working
  - Cats are working in ANY workplace
- Waiting
  - Cats are waiting for an available road
- Walking
  - Cats are walking on a road
Cats switch from state to state after finishing walking

# Cat properties
Cats have the following properties:
- Sleep time
  - The amount of time it takes to sleep before heading out to work
- Work time
  - The amount of time it takes to work before heading back to sleep
- Location
  - Which building is the cat or where is it coming from?
- Walking goal
  - What is the purpose of walking - do you want to sleep or work?
- Current road
  - Which road is the cat walking on?
- Percent walked
  - How long has the cat walked
- Time accumulator
  - The amount of time since the cat first started sleeping / working
- Backwards
  - Is the cat walking from A to B or B to A (see the road page)
- Status
  - What is the current status of the cat?
- Image
  - What is the image of the cat?
# Cat implementation
A cat has a very strict routine (it is not conscious, or maybe it is...)
1. A cat will sleep until it is done sleeping, and now has a goal of work
2. The cat will wait for a road to be available.
3. The cat will select the most optimized road (see road selection page)
4. The cat will walk on the road until it has reached the other side
5. If the cat is at it's destination, it starts working or sleeping depending on the goal, otherwise it goes back to 2
6. The cat finishes working, goal is sleep
7. Go back to 2

Here it is in pseudo-code
```
method Update {
  Add to the accumulator
  If we are done sleeping {
    Set walking goal to work
    Set the current state to wait
    Now we just wait until we find a road
  }
  If we are done working {
    Add to the money
    Set the walking goal to sleep
    Set the current state to wait
    Now we just wait until we find a road
  }
  If we are waiting {
    Continue waiting. I know, right?
  }
  If we are walking {
    Add to the amount walked
    If we are done walking {
      Set the current location to the end of the road we just walked
      If we are on the building that matches with our goal, start doing what we have to do
      Else Switch to waiting
    }
}
```

Whenever we are waiting, we are just constantly searching for an available road. The implementation for this is described in another page (it has a lot of steps), but it just first assigns a profitability score to every connected road (if any), and picks the one with the highest.