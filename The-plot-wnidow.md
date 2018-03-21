# Overview
PID-Analyzer generates a separate plot window per log. If there are several logs in a single file, these will be separated. Additionally, each plot is saved as a png image which makes it easy to compare previous results or share and compare with others. 

The typical plot looks like this:
![plot window](https://github.com/Plasmatree/PID-Analyzer/blob/master/wiki_example_plot_maked.png)

* Each column belongs to the denoted axis.
* The first row (a) shows the PID-loop input and the gyro signal. The loop input consists primarily of your stick input but also includes everything the firmware does to it before it reaches the PID-loop. This is necessary to make the analysis independent of your rates and flight mode.
* Following is a representation of the applied throttle (b). The red line marks the TPA threshold at which the dynamic PID attenuation is applied if set.
* The third row (c) depicts the continuous response for the whole log ad is the heart of the analysis. Each column of pixels corresponds to a region of +-1s and is the momentary response at that time. The response is calculated via Wiener deconvolution of loop input and gyro. Momentary deconvolution of non-periodic signals requires windowing of the signals. The chosen window function is a Hanning window of 2s length (thus the -+1s 😉) 
 

