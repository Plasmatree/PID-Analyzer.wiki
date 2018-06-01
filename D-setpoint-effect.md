D-setpoint weight adjusts your D-term according to the change of rate of rc-input (rate='velocity'; change of rate='acceleration'). Higher faster change of RC-Command = temporarily lower D 
The result is an intentional overreaction to your input. The quick overswing can compensate for the natural lag of the system by moving faster than requested for a short time. The quad basically "catches up". 

BUT the reaction will not only be faster but also rougher. 
Experiment and find the sweetspot for your style of flight! 

The influence on the system response on pitch is shown below (mind that the response now depends on the style of input you give, even with the same setting the result can vary. And it will only work in acro mode):
![Influence of D-setpoint](https://github.com/Plasmatree/PID-Analyzer/blob/master/images/d-setpoitwheight.png)
 