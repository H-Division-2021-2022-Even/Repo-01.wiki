## PUGH CHART
###  Assigning weights to the objectives

|Objectives| Weights|
|----------|--------|
|Efficient method of step climbing| 9|
|Object and obstacle detection| 8|
|Counting number of steps climbed| 7|
|Cost of the bot| 6|


|Design objectives|Weights|Design 1|Design 2|Design 3|Design 4|
|-----------------|-------|--------|--------|--------|--------|
|Efficient method of step climbing|9|++|Datum|-|+|
|Detection|8|0|Datum|-|++|
|Counting number of steps climbed|7|0|Datum|+|++|
|Cost of the bot|6|--|Datum|-|-|
|Positve score||18|0|7|39|
|Negative score| |-14|0|-21|-6|
|Total score| |4|0|-14|33|

## 5.1 Justifications for the score given

## 5.2 Selected design

Concept design 4.4.4 Lifting mechanism

![elevator](https://user-images.githubusercontent.com/105032267/170855384-cb3f030c-8e54-421d-bae6-eb96c409cdba.jpeg)

## 5.3 Product architecture
## 5.4 Function clustering
![function clustering2](https://user-images.githubusercontent.com/105345345/170409091-c371f3e0-da4d-46e5-8eef-e95b4d2ebf1f.png)

## Sub Systems Identified
1-Motion unit 

2-Detection unit

3-Interface unit

## 5.5 Interaction between subsystems

|_Subsystem 1_|Subsystem 2|Subsystem 3|
|---------------|-----------|-----------|
|_Interface unit_|Detection unit|Motion unit|
|_Spatial_|--|--|
|_Data_|✓|--|
|_Material_|--|--|

|_Subsystem 1_|Subsystem 2|Subsystem 3|
|---------------|-----------|-----------|
|_Detection unit_|Interface unit|Motion unit|
|_Spatial_|--|--|
|_Data_|✓|✓|
|_Material_|--|--|

|_Subsystem 1_|Subsystem 2|Subsystem 3|
|---------------|-----------|-----------|
|_Motion unit_|Detection unit|Interface unit|
|_Spatial_|--|--|
|_Data_|✓|--|
|_Material_|--|--|
