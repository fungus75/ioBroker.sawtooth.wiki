# How To configure the adapter

## Adatper-Config
![image](https://user-images.githubusercontent.com/2380224/191014473-bf33fe75-f443-46bb-a22b-082d019eca4e.png)

* Technical name: Short description for the sawtooth (do not use blanks or similar in name). This name will be used in objects view
* Description: Description, just for better understanding.

Use (+) to add a new sawtooth and (x) to delete one.


## Objects
After 1 minute the following objects would be created:

![image](https://user-images.githubusercontent.com/2380224/191014944-33d86f87-6c09-4f5c-9ca2-3cd781f4fc19.png)

* currentValue = actual Value of the increment (could be written also, if readOnly was set to false)
* increment = the number will be added or removed (if less than 0) each run. One run is once a minute
* lastValue = for internal use, do not change it!
* maxValue = the maximum Value. currentValue wont go higher than that value
* minValue = the minimum Value, currentValue wont go lower than that value
* readOnly = if set to true, the currentValue could not be changed from outside, only from the adapter itself
* reset = if set to yes (or if pushed) the currentValue would be set to ether minValue or maxValue (as configured by resetMode)
* resetMode = configures if the currentValue should be set to minValue or maxValue as soon as reset was pushed
* bounceMode = what to do, if boundaries (maxValue/minValue) are reached:
  * Stay = stay at the value
  * JumpToOtherEnd = Jump from Min-Value to Max-Value and vice/versa
  * InvertIncrement = Flip Increment from positive to negative value (turn increasing sawtooth to decreasing one and vice/versa)

