# PUGH CHART


Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4
-- | -- | -- | -- | -- | --
Safety | 9 | Datum | 0 | - | ++
Ease of use | 7 | Datum | ++ | -- | -
Portability | 5 | Datum | + | 0 | 0
Use of standard parts | 6 | Datum | 0 | - | +
Cost | 6 | Datum | + | + | +
**Score(+)** |   | **0** | **25** | **6**|**30**
**Score (-)** |   | **0**| **0**| **29** |**7**
**Total**|   | **0** | **25** |**-23** | **23**

## 5.1 Justifications for the score given
| Design No. | Objective | Score Allocated | Justification for the Score |
|------------|-----------|----------------|------------------------------|
| **1**| Safety | 0 | Design 1 is the datum design used as the reference. Its safety level is taken as the standard for comparison with other designs. |
|  | Ease of use | 0 | Being the datum design, its ease of operation is considered the baseline for evaluating the other designs. |
|  | Portability | 0 | The portability of Design 1 is treated as the reference level, so no positive or negative comparison is assigned. |
|  | Use of standard parts | 0 | Uses standard components and therefore acts as the baseline for comparing other designs. |
|  | Cost | 0 | The cost of this design is taken as the reference value for evaluating the cost effectiveness of other designs. |
| **2** | Safety | 0 | The safety level is similar to the datum design and does not show significant improvement or reduction. |
|  | Ease of use | 14 | This design is easier to operate due to simpler controls and improved operational convenience. |
|  | Portability | 5 | The design is more compact and lighter than the datum design, improving portability. |
|  | Use of standard parts | 0 | It uses a similar number of standard components as the datum design. |
|  | Cost | 6 | The cost is slightly lower due to efficient use of materials and simple construction. |
| **3** | Safety | -9 | The design provides slightly lower safety compared to the datum due to fewer protective features. |
|  | Ease of use | -14 | The design is difficult to operate because of complex mechanisms or additional manual effort required. |
|  | Portability | 0 | The size and weight are similar to the datum design, so portability remains the same. |
|  | Use of standard parts | -6 | This design uses some non-standard components which makes maintenance and replacement difficult. |
|  | Cost | 6 | The design is cheaper because it uses fewer components and simpler construction. |
| **4** | Safety | 18 | This design provides improved safety features such as protective covers and better controlled mechanisms. |
|  | Ease of use | -7 | The operation may be slightly complex due to additional mechanisms involved. |
|  | Portability | 6 | The overall size and weight are similar to the datum design. |
|  | Use of standard parts | 6 | This design uses more standard components which simplifies maintenance and replacement. |
|  | Cost | 0 | The cost is economical due to efficient material usage and standard components. |


## 5.2 Selected Design

## 5.3 Product Architecture(Subsystems)

**1. Powder storage and feeding unit**

**Working**: Powder materials are stored in separate hoppers. When a batch is required, the feeder mechanism releases powder from the storage container.

**2. Weighing and batching unit**

**Working**: The powder coming from the feeding unit is collected in a weighing hopper. The load cell measures the weight of the powder continuously.

**3. Mixing and Control Unit**

**Working**: The measured powders enter the mixer where the motor rotates the drum to blend the materials evenly. The control unit manages the sequence of operations

## 5.4 Function Clustering
<img width="1536" height="1024" alt="469b3223-6030-4bbc-b07a-de918f60b8ab" src="https://github.com/user-attachments/assets/315087db-4b1b-48c4-9592-d832dfb03c76" />

## 5.6 Subsystem List
SL. No. | Subsystem
-- | --
1 | Powder Storage & Feeding Unit
2 | Weighing / Batching Unit
3 | Mixing and control unit

##  5.6 Interaction Details

**Subsystem 1** |**Subsystem 2**|**Subsystem 3**
-- | -- | --
Spatial | Yes | No
Data | No | Yes
Material | Yes | No
  |   |  
  
**Subsystem 2** | **Subsystem 1**|**Subsystem 3**
Spatial | Yes | Yes
Data | No | Yes
Material | Yes | Yes
  
**Subsystem 3** | **Subsystem 1** | **Subsystem 2**
Spatial | No | Yes
Data | Yes | Yes
Material | No | Yes




