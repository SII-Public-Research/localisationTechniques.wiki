The round trip time is based on the principle of time of flight.
The goal of this protocol is to make a message exchange between the two communicating modules.
By knowing the processing times, it is therefore possible to determine the time of flight of the exchanges.
We have studied the 2 main methods of Round Trip Time (RTT) before comparing them.

- [Protocols](#protocols)
  - [Simple Sided](#simple-sided)
  - [Double Sided](#double-sided)
- [Application](#application)
# Protocols

## Simple Sided

- The **A** module records the timestamp at which its message is sent, we call it T1
- **B** recovers the arrival time of this message: T2
- The **B** module anticipates the response time of its T3 message then T2 and T3 are written in its response message
- **A** recovers this message at time T4 with its content

The **A** module thus has T1, T2, T3, T4 to compute the time of flight:
**ToF = (Round A - Reply B) / 2**

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS_White_Rad.png?raw=true" alt="RTT Simple Sided" width=50%>
</p>

This method is called Simple Sided, it is not very robust because it is sensitive to the clock speed shift between the modules.
If one of the modules has a faster clock than the other, the calculated processing time is not the same on each side and a growing gap appears, until the clock loop, where the gap is reduced and so on.
This gap disturbs the distance calculations, up to a few tens of centimeters before the clock loops back.
To correct this, there is a second method: the Double Sided.

## Double Sided

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/DS_White_Rad.png?raw=true" alt="RTT Double Sided" width=50%>
</p>

The idea here is the same as for simple sided, and we add an extra message.
- The module **A** sends back to **B** its own timestamps
- **B** records the time at which this last message arrived

Here it is the **B** module that has the necessary information to calculate the distance:
**(Round A * Round B - Reply A * Reply B) / (Round A + Round B + Reply A + Reply B)**

# Application
 
During our tests, the measurements showed that the theory was correct: when the clock is looped, in Simple Sided, the offset starts again at 0 and starts to grow little by little. This clock offset can be positive or negative depending on which module counts faster than the other.

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/SS_Measures.png?raw=true" alt="SS Measures" width=75%>
</p>

For the Double Sided, the measurements remain stable, at least in a certain range of values (+/- 10cm).

<p align="center">
<img src="https://github.com/SII-Public-Research/localisationTechniques/blob/wiki_assets/images/RTT/DS_Measures.png?raw=true" alt="DS Measures" width=75%>
</p>

The stability of these measurements depends mainly on the hardware we used: UWB DW3000 modules from Qorvo (Decawave)