   CONCEPTUAL DESIGN









                        Below are the identified and prioritised objectives
* Stable
* Precision
* Portability
* User friendly
* Cost efficient

                                Assigning Weightage for the stated Objectives

Objectives|weightage
-|-
Stable|8
Precision|7
Portability|6
User friendly|5
Cost efficient|4

                             PUGH Chart
Si no|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4
-|-|-|-|-|-|-
1|Stable|8|+|+|Datum|-|
2|Precision|7|++|-|Datum|+|
3|Portability|6|+|0|Datum|-|
4|User friendly|5|+|--|Datum|+|
5|Cost efficient|4|++|0|Datum|+|
6|+ Score||28|8|0|16
7|- Score||0|17|0|14
8|Total||+28|-9|0|+2

The Best Concept selected is-> Design Idea 1
***
JUSTIFICATIONS:
                                                                                                                  
Design Idea No |Objective|Score given|Justification
-|-|-|-
||stable|8|It is light weight and includes in simple sliding mechanism hence it slightly more stable than datum
||Precision|14|since it can move both vertical and horizontal direction independently with two different actuators  
1|Portability|6|Since it is light weight it can be carried form one place to another easily
||User friendly|5|Hence it is easy to control the device it is slightly more user friendly than datum
||Cost efficient|8|As it involves sliding mechanism and other simple mechanism hence it is more cost efficient than datum
||||
||stable|8|As it involves link mechanism and it involves a fixed frame hence it is slightly stable than datum 
||Precision|-7|it can't move vertically and horizontally compared to datum  
|2|Portability|0|The portability of both is almost same
||User friendly|-10|as it's precision is less than the datum hence it is not user friendly 
||Cost efficient|0|since both involves in almost similar mechanism and similar parts the cost is almost same
|||||
||stable|D| 
||Precision|D|
3|Portability|D|
||User friendly|D|
||Cost efficient|D|
||||
||stable|-8|It is mainly supported at one point due to which it becomes very difficult to maintain the stability of the bot. 
||Precision|7|due to many different joints are present the precision become greater.  
4|Portability|-6|As it is less stable than the datum and its heavier  
||User friendly|5|as it involves many joints and motors it needs a trained person to operate it  
||Cost efficient|4|since it involves many joints and it is a bit costlier than others. 
       
# Selected design
![](https://camo.githubusercontent.com/11947d75afa7a2393e9ff147b5bbc017f46965bb/68747470733a2f2f73636f6e74656e742e66626c72392d312e666e612e666263646e2e6e65742f762f74312e302d392f35323539303230375f3131333531353831393738383834335f3839353335363532303633383730393736305f6e2e6a70673f5f6e635f6361743d313032265f6e635f68743d73636f6e74656e742e66626c72392d312e666e61266f683d6335633932633461333034643532333735303335366535646633663836313131266f653d3543454337323144)

# List of subsystems
 
Sr. No.|Sub System
-|-
1|Input
2|processing
3|Display (error or completion)

## system interaction table
 # system 1

||Subsystem 2|subsystem 3
-|-|-
energy interaction|No|No
data interaction| Yes|Yes
Material interaction |No|No

# JUSTIFICATION
system one activates both the other subsystems. According to the input the bot starts the operation.      

 # system 2

||subsystem 1|subsystem 3|
-|-|-
energy interaction|No|Yes
data interaction| Yes|Yes
Material interaction |No|No

# JUSTIFICATION
system two passes the energy to the third system and even after the process is completed it even sends the completion alert.
 # system 3

||subsystem 1|subsystem 2
-|-|-
energy interaction|No|Yes
data interaction|Yes|Yes
Material interaction|No|Yes

# JUSTIFICATION
system three is completely  dependent on second subsystem where as it is dependent for only data on first subsystem   

 