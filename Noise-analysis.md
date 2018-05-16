# Introduction
The PID controller relays on gyro data. With too much noise reaching the PID input, the controller cannot function properly because all useful information regarding movement is submerged in useless noise. It consists of several different parts like electronic sensor noise (including voltage spikes from ESCs), resonances in frame/props/setup and motor vibrations. 
A common way to analyze the noise of a system is looking at the spectrum which is computed via Fourier transform. Spikes indicate common frequencies and are often seen as the main target for filters. 
Something to know about this: It is cumulative. 
If you look at the spectrum of a 30s long flight consisting mostly of 30% throttle and only some punchouts with 100%, the cumulative spectrum will also mostly consist of noise that is happening at 30%, even though the vibrations during a punchout might be stronger. 
This is very likely the reason for mid-throttle oscillations: The filters (especially static notches!) are tuned to noise that happens <50% throttle and everything is fine. Throttling up >50% changes the spectrum, the filters are less effective and consequently the signal to noise ratio at the PID controller goes down. This is even worse on a straight flight, since a steady quad means small signal for the gyro. The oscillations you are seeing are effectively happening within this window of uncertainty, resulting from noise on top of a flat signal.
# The noise plot     
![Noise of a 3" quad ](https://github.com/Plasmatree/PID-Analyzer/blob/master/3inch_example_noise.png)
  