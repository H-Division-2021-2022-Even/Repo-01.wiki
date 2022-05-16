# Engineering Exploration
Engineering exploration is a course which will help us to solve problems through engineering solutions and designs. It will help us to use our engineering knowledge in real life application.

# Introduction:
If the recent pandemic has taught us anything, it is that its not always safe to rely on human beings to perform certain tasks. One such task is to carry and deliver object up and down the stairs. If this task is automated, then it will solve several hurdles. The step climbing bots have very little human contact which is better because there is no chance of contamination and it is hygienic. This also reduces human labour and effort required to carry objects up the stairs. This step climbing bots will be able to climb on slippery surfaces which is very risky for people to walk on and thus it will prevent injuries. This device will help old people and people with frail health as they themselves can carry objects up the stairs. It will also be helpful in factories to carry objects and goods up and down the stairs.
![Step Climbing Bot](https://www.google.com/url?sa=i&url=https%3A%2F%2Fhackaday.com%2F2017%2F08%2F12%2Fsimple-step-climbing-robot-climbs-like-its-on-mars%2F&psig=AOvVaw1VLar4sSlNN6hXSAnKZW4e&ust=1652773289738000&source=images&cd=vfe&ved=0CAwQjRxqFwoTCJDCwrnC4_cCFQAAAAAdAAAAABAJ)  


# Need Statement: Step climbing bot
# Questionaire
|SI No.|Questions|	Answers	|Objective|	Function|	Constraint|
|------|---------|--------------|--------|--------------|-----------------|
|1|What is the size of the bot?|	The size of the bot should be 2ft x 2ft x 2ft|			||Y |
|2|	What is the rate of step climbing?|	The bot should be able to climb 1 step per minute|	|	|	Y|
|3|	What is the range of the size of the step that the bot has to climb?|	It should be 15-20cm.|	|	|	Y|
|4|	What is the budget of the step climbing bot?|	The budget of the bot is Rs.3,000/-|	|		|Y |
|5|	Should the bot be compatible with every surface?|	Yes, it should be able to climb on all terrains.|	|Y|	|	
|6|	Should it also be able to climb down the stairs?|	Yes, it should be able to climb down the stairs as well.|	|Y|	|	
|7|	Should the bot be able to carry something?|	Yes, the bot should be able to carry things.|	Y|	|	|
|8|	Should the bot count the number of steps climbed?|	Yes,the bot should count the number of steps climbed.|	Y||	|	
|9|	Should the bot be automatic or user controlled?|	It should be user controlled.|	Y||	|	
|10|	Should the movement of the step climbing bot be unidirectional?|	Yes, the movement of the step bot should be unidirectional.|	|Y|	|	
|11|	How long should the step bot function?|	The step bot should be able to function continuously for 3 hours.|	||Y	|	
|12|	What will be the maximum weight of the object that the bot has to carry?|	The bot should carry a maximum weight of 100 gm|	|	|	Y|
|13|	Should it be able to detect obstacles on its path?|	Yes, it should detect obstacles.|	Y||	|	
|14|	Should it detect the presence and absence of objects placed on it?|	Yes, it should detect the presence and absence of the objects.|Y	|	|	|
# Problem Definition:
Design a bot that is controlled by the user, which is capable of climbing down and up. The bot should climb on all-terrain surfaces. The bot should climb at 1 step per minute with proportions no more than 2ft x 2ft x 2ft. It should detect and indicate the presence and absence of object placed on it. The maximum weight the bot should carry is 100 gm. The height of the stair should be between 15-20 cm. The bot should travel unidirectionally and detect any obstacles in its path, if any obstacles are found the bot should indicate the user. The bot should display the number of steps climbed. In case the bot get tilted, it should stop functioning and indicate the user. The price of the bot should not exceed more than Rs3000/- and should function for 3 hours continuously.

|SI No.|Observations|Resource|Components|
|------|------------|--------|----------|
|1|Rocker bogie mechanism|https://www.youtube.com/watch?v=dTnMKAsFVhA&t=2s|DC motors,Arduino|
|2|Triwheel mechanism|https://www.youtube.com/watch?v=jhKRoEsaNLo|DC motors,Arduino|
|3|conveyor belt mechanism|https://www.youtube.com/watch?v=VoqLz2RHDR0|DC motors,Servo motors,Arduino|
|4|elevator mechanism|https://www.youtube.com/watch?v=Yq45cpfJgtc&t=34s|DC motors,Stepper motors,Arduino,Xbee|


