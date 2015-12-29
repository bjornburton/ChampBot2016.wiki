The Dive computer may be part of the Propulsion computer.

We need to use the ADC.
The ADC is fed by the MUX.
The MUX feeds the Input Capture of Timer 1 and must have the ADC disabled to do so.
This means that we need to enable the ADC periodically and connect is to the MUX.
We don't want to interfere with Input Captures too much.
How do we do this?



Motors will be controlled equally. It will proportional using the propulsion computer. Feedback will be through a pressure-[[Transducer]]. See [[Hold depth]].



 