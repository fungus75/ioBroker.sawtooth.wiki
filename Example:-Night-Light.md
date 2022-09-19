# Example Child Night Light

Assumption: Child Room has a Philips HUE light and the HUE Adapter is installed and configured in ioBroker

![image](https://user-images.githubusercontent.com/2380224/191014944-33d86f87-6c09-4f5c-9ca2-3cd781f4fc19.png)

In this example there is at least one SawTooth configured with the technical name "zimmerdavid". For SawTooth-Configuration see the documentation in the wiki.

Because HUE has the following behavier:
* Level = 0 means: Light turned off
* Level = 100 means: Light fully turned on.

I wanted to have a light, 
* that works as normal during the day (the day started at 06:00).
* starting at 20:00: if someone turns the light on, the light should start from fully turned on down to off in a period of about 30 minutes
* starting at 22:00: if someone turns the light on, the light should start from fully turned on down to off in a period of about 10 minutes

Slow-Mode:

Because the SawTooth adapter incremets once a minute, and the increment has to go down from 100 to 0 in 30 minutes, it has to decrease 3 numbers a step. 3 multiplied with 30 equals round about 100.

Fast-Mode:

If the adapter decreases 10 numbers a step (or a minute), it takes 10 minutes (10 multiplied with 10 equals 100) it takes around 10 minutes to fully decrease


Now the output of the HUE adapter and the SawTooth adapter has to be linked together. I have done this with a blocky-script:

![image](https://user-images.githubusercontent.com/2380224/191016848-d900e6c8-ed47-43bb-85d6-fdb12d052f28.png)


The first if block checks, if the hue-level equals to 0. If so, it also sets on to false to really turns the HUE of.


