# Establishing Functions
Table 1: List of all identified functions
|Sl.no|Functions|
|-----|---------|
|01|The bot should be able to detect any object placed on it|
|02|It should indicate the presence and absence of object placed on it|
|03|The bot should be able to climb and descend the stairs|
|04|The bot should count the number of steps climbed or descended and display it|
|05|Any obstacle in the path of the bot should be detected|
|06|The bot should stop its motion whenever any obstacle is detected|
|07|The bot should stop its motion when it topples from the stair|

## Function tree
![function tree](https://user-images.githubusercontent.com/105345345/169771023-ee5c7260-1fab-47ff-a672-e883303d46df.png)
## Function Clustering
![function clustering2](https://user-images.githubusercontent.com/105345345/170409091-c371f3e0-da4d-46e5-8eef-e95b4d2ebf1f.png)


## Sub Systems Identified
1-Motion unit 

2-Obstacle unit

3-Object unit

## Morphological Chart
![finaledit](https://user-images.githubusercontent.com/105197869/170347141-fa0b04d6-e5ac-4c37-87fd-d3b700a01204.png)


## Concept Generation
### Concept 1: Rocker bogie mechanism
![rocker](https://user-images.githubusercontent.com/105032267/170305696-509d0410-ada6-46fa-b8eb-5af3d4a8d604.jpeg)

### Concept 2: Tri-wheel mechanism 
![triwheel](https://user-images.githubusercontent.com/105032267/170307082-0643fad4-e29e-4726-867f-ca69c42b9e9a.jpeg)

### Concept 3: conveyor belt mechanism 
![conveyor](https://user-images.githubusercontent.com/105032267/170307164-5b4f76cf-61c1-4dcf-8fc9-b6ab06cbc71e.jpeg)

### Concept 4: Elevator mechanism
![elevator](https://user-images.githubusercontent.com/105032267/170307224-2ad7b3f9-996f-44ae-abcd-ef161dcaa298.jpeg)

## Concept Selection

###  Assign weights to the objectives

|Objectives| Weights|
|----------|--------|
|Safety| 7|
|Efficient method of step climbing| 9|
|Object and obstacle detection| 8|
|Counting number of steps climbed| 8|
|Cost of the bot| 5|


## PUGH chart

|Design objectives|Weights|Design 1|Design 2|Design 3|Design 4|
|-----------------|-------|--------|--------|--------|--------|
|Safety|7|Datum|--|--|+|
|Efficient method of step climbing|9|Datum|--|+|-|
|Object and obstacle detection|8|Datum|-|+|++
|Counting number of steps climbed|8|Datum|-|+|++|
|Cost of the bot|5|Datum|+|+|0|
|Positve score| |0|5|28|35|
|Negative score| |0|-39|14|9|
|Total score| |0|-34|14|26|

## Interaction Details

|_Subsystem 1_|Subsystem 2|Subsystem 3|
|---------------|-----------|-----------|
|_Obstacle unit_|Object unit|Motion unit|
|_Spatial_|--|--|
|_Data_|--|+|
|_Material_|--|--|

|_Subsystem 1_|Subsystem 2|Subsystem 3|
|---------------|-----------|-----------|
|_Object unit_|Obstalce unit|Motion unit|
|_Spatial_|--|--|
|_Data_|--|--|
|_Material_|--|--|

|_Subsystem 1_|Subsystem 2|Subsystem 3|
|---------------|-----------|-----------|
|_Motion unit_|Obstalce unit|object unit|
|_Spatial_|--|--|
|_Data_|+|--|
|_Material_|--|--|

