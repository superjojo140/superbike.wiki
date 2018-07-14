# Step by step navigation

We want to show the user real time information about the next step on his route. The Google Maps API provides us the route from start to end step by step, allready with human readable instructions like `Turn right to Manchesterroad in 100 meters`.

But all theese steps and instructions are independent of our current geolocation.

That's why we need our own algorithm to calculate what the next step is on our route and generate a suitable user instruction.