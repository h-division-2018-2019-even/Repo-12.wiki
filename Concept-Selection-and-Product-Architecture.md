# Weights assigned to prioritized objectives 

Serial Number | Objective | Weight |
-|-|-
1 | Mobility |   8
2 | Collecting Soil |  9
3 | User friendly |  7
4 | Portability |  5
5 | Rugged | 7 
6 | Use of Standard Part | 7

# PUGH Chart

Objectives | Weights | Concept 1 | Concept 2 | Concept 3 | Concept 4
-|-|-|-|-|-
Mobility | 8 | DATUM | 0 | - | - 
Collecting Soil | 9 | DATUM | + | - | -- 
User Friendly | 7 | DATUM | ++ | + | --
Portability | 5 | DATUM | 0 | 0 | 0
Rugged | 7 | DATUM | + | - | 0
Use of Standard Parts | 7 | DATUM | 0 | - | -
Score + |  | 0 | 30 | 0 | 0 |
Score - | | 0 | 0 | 24 | 47 | 
Total | | 0 | 30 | -24 | -47 


# Justification

### Design Number 1

 Objective | Score Given | Justification 
 -|-|-
 Mobility | 0 | DATUM
 Collecting Soil | 0 | DATUM
 User Friendly | 0 | DATUM
 Portability| 0 | DATUM
 Rugged | 0 | DATUM
 Use of Standard Parts | 0 | DATUM
### Design Number 2

 Objective | Score Given | Justification 
 -|-|-
 Mobility | 0 | Both use so there is no much difference 
 Collecting Soil | + | It collects all the soil in one click of a button
 User Friendly | ++ | Once you place the excavator and its arm in a desired location it collects soil on it's own 
 Portability| 0 | The weight of both vehicles would almost be the same and hence there is negligible difference with respect to portability 
 Rugged | + | The arm is more stable and hence it is more rugged
 Use of Standard Parts | 0 | The parts of both these excavators are easily accessible in the market
 
### Design Number 3

 Objective | Score Given | Justification 
 -|-|-
 Mobility | - | The track wheels make the DATUM more stable 
 Collecting Soil | - | The amount of soil it collects in one go is lesser 
 User Friendly | + | It is user friendly because the conveyor stores automatically  
 Portability| 0 | The weight of both vehicles would almost be the same and hence there is negligible difference with respect to portability
 Rugged | - | The conveyor attached at the back cannot be trusted in the long run  
 Use of Standard Parts | - | The driller is not easily accessible in the market 

### Design Number 4

 Objective | Score Given | Justification 
 -|-|-
 Mobility | - | The track wheels present in the DATUM gives it an edge over this design 
 Collecting Soil | - | It collects a lesser amount of soil when compared to DATUM
 User Friendly | - | It is easier to operate the DATUM
 Portability| 0 | The weight of both vehicles would almost be the same and hence there is negligible difference with respect to portability
 Rugged | - | The driller cannot be trusted in the long run
 Use of Standard Parts | - | The driller is not easily accessible in the market

# Selected Design 

## Design 2 : Bucket wheel Excavator
![ns](https://user-images.githubusercontent.com/46924054/52772842-869d6880-305f-11e9-9804-bb98f2d2b998.jpeg)

# Clustering of sub-functions and functions into sub-systems in glass box

![hhh](https://user-images.githubusercontent.com/46924054/52956460-43236100-33b5-11e9-8c80-3fcf1aa57de2.png)


# LIST OF SUB-FUNCTIONS

1. Control unit
2. Sensing unit
3. Locomotive unit
4. Collecting unit

# FUNCTIONAL TREE vs. COMPONENT HIERARCHY

## FUNCTIONAL TREE

![screenshot 14 _li](https://user-images.githubusercontent.com/46924054/52721644-1f84a300-2fd0-11e9-840a-28ec88097ebc.jpg)

## COMPONENT HIERARCHY



# System interactions details table

### Control Unit

||Sensing Unit|Locomotive Unit|Collection Unit|
|:---|:---|:---|:---|
|Energy Interaction| 1 | 1 | 1 |
|Data Interaction| 1 | 1 | 1 |
|Material Interaction| 0 | 0 | 0 |
|Spatial Interaction| 1 | 1 | 1 |

### Justification
The control unit transfers electric power to all the other sub systems. The control unit transfers data like the arduino code to the sensing unit.It transfers the commands read by the arduino to the different parts involved in locomotion and also to rotate the digger and the conveyor belt of the collection unit. The sensors in sensing unit are connected to control unit using wires.The motors of locomotive unit are connected to control unit using wires.The motors of collection unit  are connected to control unit using wires.

### Sensing Unit

||Control Unit|Locomotive Unit|Collection Unit|
|:---|:---|:---|:---|
|Energy Interaction| 1 | 0 | 0 |
|Data Interaction| 1 | 0 | 0 |
|Material Interaction| 0 | 0 | 0 |
|Spatial Interaction| 1 | 0 | 0 |

### Justification

Electrical energy is transferred from sensing unit to  control unit. When the sensing unit identifies an obstacle it transfers the information to the control unit. The sensors in sensing unit are connected to control unit using wires.


### Locomotive Unit

||Control Unit|Sensing Unit|Collection Unit|
|:---|:---|:---|:---|
|Energy Interaction| 0 | 0 | 0 |
|Data Interaction| 0 | 0 | 0 |
|Material Interaction| 0 | 0 | 0 |
|Spatial Interaction| 1 | 0 | 0 |

### Justification

The motors of locomotive unit are connected to control unit using wires.

### Collection Unit

||Control Unit|Sensing Unit|Locomotive Unit|
|:---|:---|:---|:---|
|Energy Interaction| 0 | 0 | 0 |
|Data Interaction| 0 | 0 | 0 |
|Material Interaction| 0 | 0 | 0 |
|Spatial Interaction| 1 | 0 | 0 |

### Justification

The motors of collection unit are connected to control unit using wires.
