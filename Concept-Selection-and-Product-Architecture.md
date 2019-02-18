# Prioritized Objectives
**Design 1**


![1](https://user-images.githubusercontent.com/46948347/52944913-95a15500-3396-11e9-999e-9897a8bfe241.PNG)

**Design 2**

![2](https://user-images.githubusercontent.com/46948347/52944640-e6fd1480-3395-11e9-8ee2-0ec981985d26.PNG)




**Design 3**


![3](https://user-images.githubusercontent.com/46948347/52942931-fda16c80-3391-11e9-833b-3f361f502530.jpg)

**Design 4**


![4](https://user-images.githubusercontent.com/46948347/52944721-1b70d080-3396-11e9-8228-5847df7c5fd4.PNG)


Objectives|Weightage
-|-
Ease of use|8 
Portability|6
Cost|5
Aesthetic|5
Efficiency|8
# PUGH Chart 
Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4
-|-|-|-|-|-
Ease of use|8|Datum|0|-|+
Portability|6|Datum|+|--|+
Cost|5|Datum|+|0|-
Aesthetic|5|Datum|+|-|++
Efficiency|8|Datum|++|+|++
+Score|32|0|27|13|40
-Score|0|0|0|-20|-5
Total|32|0|19|-7|35
### The Best Concept Selected is Design 4
# Justification Of PUGH Chart 
Design Idea No.|Objective|Score Given|Justification
-|-|-|-
 ||Ease of Use|0|Datum
 ||Portability|0|Datum
1|Cost|0|Datum
||Aesthetic|0|Datum
||Efficiency|0|Datum
||
||Ease of Use|0|Using ease at same level
||Portability|6|Easily carriable
2|Cost|5|Materials cost less
||Aesthetic|5|Looks systematic
||Efficiency|8|Produces more bubbles
||
||Ease of Use|-8|More manual force is required
||Portability|-12|Carrying it is difficult
3|Cost|0|Cost is same
||Aesthetic|-5|Looks are not so quite appealing
||Efficiency|8|Using multiple arms produces more bubbles
||
||Ease of Use|8|Controlling with phone app is more user friendly
||Portability|8|More compact
4|Cost|-5|Costing less
||Aesthetic|10|Has a better robotic design
||Efficiency|16|Power used is more

# Selected Design
# CLUSTERING SUB SYSTEMS

![subbs](https://user-images.githubusercontent.com/46948347/52944559-aef5d180-3395-11e9-8e81-cea994879730.PNG)



![](blob:https://web.whatsapp.com/50f005f9-fb7c-457d-aa73-979690e4fd8d)
 
**Identified Subsystem Unit:**

1.Input Controlling unit

2.Receiving/Detecting Unit
 
3.Storage Unit

4.Mobility unit




# Component Hierarchy

![88](https://user-images.githubusercontent.com/46948347/52944777-3ba08f80-3396-11e9-91dc-6ec36166ba40.jpg)


# INTERACTION DETAILS::

**1.Input Controlling unit(SUBSYSTEM 1)**

1|Subsystem 2|Subsystem 3|Subsystem 4
-|-|-|-
Energy interaction|1|1|1|
Data Interaction|0|0|0|
Material Interaction|0|0|0|
Spatial Interaction|0|0|0|

 ***JUSTIFICATION***

CONTROLLING INPUT UNIT to RECEIVING/DETECTING UNIT (ENERGY) : There is flow of energy from power supply unit to the Receiving and Detecting unit.

CONTROLLING INPUT UNIT TO STORAGE UNIT (ENERGY) : CONTROLLING INPUT UNIT supplies energy to storage unit to perform storage functions.

 CONTROLLING INPUT UNIT TO MOBILITY UNIT (ENERGY) : CONTROLLING INPUT UNIT supplies energy to MOBILITY unit to perform MOBILE actions.

**2.RECEIVING/DETECTING SIGNAL UNIT(SUBSYSTEM 2)**

1|Subsystem 2|Subsystem 3|Subsystem 4
-|-|-|-
Energy interaction|1|0|0|
Data Interaction|0|0|1|
Material Interaction|0|0|0|
Spatial Interaction|0|0|1|


 ***JUSTIFICATION***

RECEIVING/DETECTING UNIT to  CONTROLLING INPUT UNIT ( ENERGY ) : Receiving and detecting unit receives energy from the  CONTROLLING INPUT UNIT. Only after receiving signals it inputs some work and performs the functions.

RECEIVING/DETECTING UNIT to STORAGE UNIT ( MOBILITY ): In order to move the arm(s) the signal needs to be delivered to the arm through the RECEIVING AND DETECTING UNIT.


RECEIVING/DETECTING UNIT to Mobility unit(Spatial): When the signal is received and the arm starts to move then there is a certain degree of freedom available for the arm to possess.

**3.Storage Unit**

1|Subsystem 2|Subsystem 3|Subsystem 4
-|-|-|-
Energy interaction|1|0|0|
Data Interaction|0|1|1|
Material Interaction|0|0|0|
Spatial Interaction|0|1|0|

 ***JUSTIFICATION***


 STORAGE UNIT CONTROLLING INPUT UNIT TO (ENERGY) : CONTROLLING INPUT UNIT supplies energy to storage unit to perform storage functions.

Storage Unit to RECEIVING/DETECTING UNIT(Data): As it is important for the storage unit to process its task it need to input signal from the receiving and detecting unit.

Storage Unit to Mobility Unit(Data): Since there needs to be some flow if information from storage unit so as to process the further steps so data interaction occurs.

Storage Unit to Receiving/Detecting Unit(Spatial) :  A part of receiving & detecting unit is connected to the storage unit in order to detect the liquid solution.



**4.Mobility unit:**

1|Subsystem 2|Subsystem 3|Subsystem 4
-|-|-|-
Energy interaction|1|0|0|
Data Interaction|0|1|1|
Material Interaction|0|0|0|
Spatial Interaction|0|1|0|

 ***JUSTIFICATION***

  Mobility unit to CONTROLLING INPUT UNIT  (ENERGY) : CONTROLLING INPUT UNIT supplies energy to storage unit to perform the mobile functions.

  Mobility unit to RECEIVING/DETECTING UNIT(Data): It is important for the  RECEIVING/DETECTING UNIT  to do send input signal to the mobility unit.

Mobility Unit to Storage Unit(Data): Since there needs to be some flow if information from storage unit so as to process the mobile functions data interaction is involved. 

Mobility Unit to Storage Unit  (Spatial) :  A part of mobility is connected to the storage unit in order to transfer the solution to the liquid solution through the arm.
