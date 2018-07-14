# Step by step navigation

We want to show the user real time information about the next step on his route. The Google Maps API provides us the route from start to end step by step, allready with human readable instructions like `Turn right to Manchesterroad in 100 meters`.

But all theese steps and instructions are independent of our current geolocation.

That's why we need our own algorithm to calculate what the next step is on our route and generate a suitable user instruction.

### Algorithm
To do this we need some basic informations dependent on our current location:
1. What is the next step?
    - This is tracked by `myRoute.currentIndex`
1. Have we allready reached this step?
    - Compare our current location's coordinates with the next stap's coordinates.
    - Cause we will never reach exactly the step's coordinates, we should define a rectangular around our next step's coordinates (orange rectangular in sketch). If our current location's coordinates are within this rectangular, we assume that we have reached this step.
1. If not: How far is it away (in meters)?
    - using [Conversion between Coordinates and Meters](https://github.com/superjojo140/superbike/wiki/Conversion-between-Coordinates-and-Meters
1. Are we still on the route or complete wrong?
    - To do this, we generate another rectangular around our last step and the next step (red rectangular in the sketch).
    - If our current position is not inside this rectangular, we assume that the user is on the wrong way.
1. When should we call this algorithm again?
    - This should be relative to the time till the next maneuver is necessary.


![Step by step algorithm](https://github.com/superjojo140/superbike/blob/master/Documentation/Assets/Step%20by%20step%20algorithm.svg)



### Let's now try to define the algortihm a little more formal

- Calculate current speed from `distanceSinceLastCall`/`timesinceLastCall`
- Calculate distance to next step (using [Conversion between Coordinates and Meters](https://github.com/superjojo140/superbike/wiki/Conversion-between-Coordinates-and-Meters)

