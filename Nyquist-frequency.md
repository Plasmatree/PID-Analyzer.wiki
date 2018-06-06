You have probably often heard the phrase: "_If you want to look at noise at 500hz, you have to set your log rate to 1khz._" Or something similar. Statements like this are based on a confusion of the [Nyquist frequency](https://en.wikipedia.org/wiki/Nyquist_frequency) f<sub>N</sub> and [Nyquist–Shannon sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem).

It is true that the max resolvable frequency of a digital signal is half the sampling rate f<sub>N</sub>. But when we look at the spectrum, we want to get a suitable representation of the vibrations in our system and these also consist of frequencies >f<sub>N</sub>. The resulting effect is called "aliasing" and basically maps vibrations with >f<sub>N</sub> to frequencies <f<sub>N</sub>.

**An analogy:**
_Think of a rotating wheel and a strobe light. The rotation of the wheel is the vibration in our system. The flash frequency of the strobe is the sampling rate and is constant. As the wheel speeds up, you see it rotating forward. As it approaches a certain speed (f<sub>rot</sub> = f<sub>strobe</sub>/2 = f<sub>N</sub>) it suddenly looks like it's slowing down, stopping and accelerating backwards. This happens at each multiple of f<sub>N</sub> as the wheel is going faster and faster._ 
That's aliasing.   

In a 2d spectrum this can easily fool you. In 3d spectrograms it might be more obvious:  
![Aliasing from too slow sampling](https://github.com/Plasmatree/PID-Analyzer/blob/master/images/aliasing.png)
The prominent motor noise cannot be resolved as it exceeds ~500hz. The aliased result looks like it is reflected at the upper edge of the spectrograms. Even though it's only visible at the motor noise, it happens everywhere! 
The bigger the difference of sample frequency vs. gyro frequency, the more often this "reflection" happens, and aliased noise is "folded" into the result. 

__Logging 32khz gyro at 2khz means 16 "reflections" --> even low-level noise adds up and results in a way higher baseline than the system really experiences.__
  

  