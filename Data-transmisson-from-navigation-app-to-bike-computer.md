# Data transmisson from navigation app to bike computer

Cause the AT-09 Bluetooth Module can only receive 20 Bytes at once, we need to specify a start- and end character. Now we can split up a message into serveral parts of 20 Bytes. The Arduino combines everything written between the start and end character. This is done by `sendToBluetooth(message)` function. 


- Start character: `STX` or 2 in decimal
- End character: `ETX` or 3 in decimal

The `sendToBluetooth(message)` function queues the text chunks to the `bluetoothQueue` and triggers the `triggerBluetoothQueue()` fucntion. 

**WARNING:** Before triggering the `triggerBluetoothQueue()` function , make sure, the global variable `bluetoothQueueBusy` is `false`.

## Messages

- Step Description
  - `STX` `M` `M-ID` `STEP MESSAGE` `ETX`
  - where `M` stands for maneuver, `M-ID` gives the id of the maneuver and the assigned arrow and `STEP MESSAGE` gives the info text for this step
  - Use ```sendStepDescription(maneuverName, stepInstructions)``` to send a step Description
  
ID|maneuver
--- | --- 
0|TURN_LEFT
1|TURN_SHARP_LEFT
2|TURN_SLIGHT_LEFT
3|TURN_RIGHT
4|TURN_SHARP_RIGHT
5|TURN_SLIGHT_RIGHT
6|STRAIGHT
7|UTURN

- Distance to next step
  - `STX` `N` `XX` `ETX`
  - where `N` stands for distance to **n**ext step (don't ask why this letters are so random), `XX` gives the meters to next step as **16Bit** number
  - you should regularly update the distance to destination by sending a new command based on your navigation calculation.
   - Use ```sendDistanceToNextStep(distance)``` to send new distance to next step from WebApp. `distance` should be given in meters. This function cares about rounding to an integer and split up into the two 8Bit parts of an 16Bit number.
    - Use ```receiveTimeToDestination(hh,mm)``` to receive new time to destination on Arduino. `hh` are the seconds to destination (Google maps API provides time to destination this way)

- Time to destination
  - `STX` `D` `HH` `MM` `ETX`
  - where `D` stands for time to **d**estination, `HH` gives the hours and `MM` gives the minutes
  - Once transmitted a time, the bike computer counts down the time independently until power down
  - you should regularly update the time to destination by sending a new time to destination command based on your navigation calculation
   - Use ```sendTimeToDestination(seconds)``` to send new time to destination from WebApp. `seconds` are the seconds to destination (Google maps API provides time to destination this way)
    - Use ```receiveTimeToDestination(hh,mm)``` to receive new time to destination on Arduino. `hh` are the seconds to destination (Google maps API provides time to destination this way)
- Time
  - `STX` `T` `HH` `MM` `ETX`
  - where `T` stands for time, `HH` gives the hours and `MM` gives the minutes
  - Once transmitted a time, the bike computer handles the time independently until power down
  - You can overwrite the bike computer's time by sending a new time command
- Speed
  - `STX` `S` `X` `ETX`
  - where `S` stands for speed and `X` (numeric) gives the speed in km/h


### Notes
- *Please keep in mind that messages are case sensitive*
- *When a numeric value is transmitted, it's always transmitted as **number** (0-255 1Byte)*