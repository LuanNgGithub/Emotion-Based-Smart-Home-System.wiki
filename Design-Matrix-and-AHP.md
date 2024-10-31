# Design Matrix and AHP
10/28/2024
Group 6: Samuel Shen, Luan Nguyen, Kilo Bao, Kamal Smith

Using a decision matrix and AHP, we decided on a vital sensor that we would use. This
essentially is the sensor that will be telling our microcontroller that it’s time to wake up
so we can start adapting the home to the user's emotions. We decided on 6 main criteria
that we felt were useful for deciding on a product.
1. Reliability
1. Cost
1. Difficulty of Use
1. Quality
1. Size
1. Safety/Health

We questioned our choice on a couple of them because of the similarity in the types of
products as well as the lack of information on the criteria of each component, but worked
as a team to decide on what we felt was most accurate for both weight and rating.
![image](https://github.com/user-attachments/assets/0e4d45c7-f30c-4f40-b9db-ffa8169967c7)

The rating scale used in this was as follows
1. Doesn’t Meet Criteria
1. Somewhat Meets Criteria
1. Meets Criteria
1. Exceeds Criteria
1. Significantly Exceeds Criteria

As you can see from our Design matrix, the Ultrasonic distance sensor ended up with the
best score which surprised some of us. To confirm these results were reliable, we
continued by making an AHP.

![image](https://github.com/user-attachments/assets/061301a4-cc38-4013-9500-859dd3c77b4f)

Our pairwise numbering was based off of this scale
1. equal
1. “moderately” more important
1. “strongly” more important
1. "very strongly” more important
1. “extremely” more important
1. "over extremely" more important
1. Reciprocal (1/n) for less important

Using these weights, we were able to compute these scores for all of our options.

![image](https://github.com/user-attachments/assets/dd3b8f4f-7aa2-4936-aa79-f717df41c570)

Cost, and Size were the two criteria that we found we could use some sort of quantity
with.
1. Cost: We used the (lowest cost)/(cost of sensor A,B or C). This gave us a number that when divided over all the others gave us a normalized value to use with the weight.
1. Size: Because of our design, we easily could just use (Base * Width) of the sensor. Where the sensor will be sitting we don’t care as much about the height. After calculating the size, we normalized that value to use with the weight.

The other criteria we decided on had no quantitative value we could use, so we just
pulled our original values from the decision matrix and normalized those values by the
simple calculation (current sensor rating) / (current sensor rating + Sensor 2 rating +
Sensor 3 rating). These criteria were.

1. Reliability: We felt like this was our most important criteria, if our sensor is not reliable and is not detecting when you are there or possibly detecting “something” when you are not even home, this would mean the product is not up to our standards. We based our rating off of many different aspects ranging from detection ranges to how sensitive the devices were. We attempted to find some more quantitative data like MTTF or MTBF, but surprisingly could not find these on any of the data sheets.
1. Difficulty: This one was more about the difficulty we would have setting up the device. Some of these devices like the PIR Sensor have additional tuning abilities on it which may just add to the complexity of getting it set the way we want.

[Design Matrix and AHP.pdf](https://github.com/user-attachments/files/17580767/Design.Matrix.and.AHP.pdf)