# Introduction
The PID controller relays on gyro data. With too much noise reaching the PID input, the controller cannot function properly because all useful information regarding movement is submerged in useless noise. It consists of several different parts like electronic sensor noise (including voltage spikes from ESCs), resonances in frame/props/setup and motor vibrations. 
A common way to analyze the noise of a system is looking at the spectrum which is computed via Fourier transform. Spikes indicate common frequencies and are often seen as the main target for filters. 
Something to know about this: It is cumulative. 
If you look at the spectrum of a 30s long flight consisting mostly of 30% throttle and only some punchouts with 100%, the cumulative spectrum will also mostly consist of noise that is happening at 30%, even though the vibrations during a punchout might be stronger. 
This is very likely the reason for mid-throttle oscillations: The filters (especially static notches!) are tuned to noise that happens <50% throttle and everything is fine. Throttling up >50% changes the spectrum, the filters are less effective and consequently the signal to noise ratio at the PID controller goes down. This is even worse on a straight flight, since a steady quad means small signal for the gyro. The oscillations you are seeing are effectively happening within this window of uncertainty, resulting from noise on top of a flat signal.
# The noise plot     
![Noise of a 3" quad ](https://github.com/Plasmatree/PID-Analyzer/blob/master/3inch_example_noise.png)
* The colour plots represent the spectrum in relation to throttle input. 
* The colour grading is on a logarithmic scale to improve details (10^0=1, 10^1=10, 10^2=100…) 
* Each column is plotted with the same colour scale (gyro roll can be compared with gyro pitch/yaw… etc.)
* The ‘debug’ column is using what you have set in CLI. Use debug_mode=NOTCH or debug_mode=GYRO. Putting your esc telemetry there is pretty useless. 😉 
* D-term does only exist on roll and pitch. Instead of D-term-yaw you get some statistics on your throttle usage. Useful to identify the length and style of flight.
* On top of the right column you see your filter settings. If there are blank entries of stuff is missing, please post the log. Different firmwares and even versions have different names for the same things. 
* Below you see the average (non-cumulative) spectrum, more or less independent of throttle usage. 
* The blue line is the average filter transmission as calculated form gyro/debug. This means it shows you what’s happening between your debug point and PI(D).  In case it’s only a static notch, you will [only see the static notch](https://github.com/Plasmatree/PID-Analyzer/blob/master/2.5inch_example_noise_notch.png). If PT1 and dynamic notch are in between, you will see that (that’s the setting in this example). 

  