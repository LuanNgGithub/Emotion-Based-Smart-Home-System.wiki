# Executive Summary with Concept of Operations
The Emotion-Adaptive Smart Home system is designed to enhance user comfort by adapting the home environment based on the homeowner's real-time emotional state. By using an ultrasonic sensor to detect users presence and facial recognition to assess the user's emotions we can adjust various environmental factors to compliment the users mood such as lighting, music, and aromas. The intended users are individuals who want a more personalized and comforting home environment. This smart home system operates automatically using a controller (Nvidia Jetson Orin Nano), sensors (camera, ultrasonic sensor) and actuators (lighting, speakers, mist).


# Brief "Market" Analysis
Intended Customers / Users: 
Homeowners interested in personalized home automation and wellness improvement.
Competition: 
Current smart home systems focus primarily on basic automations without real time analysis of the user. The Emotion-Adaptive Smart Home stands out by actively assessing and responding to emotional states, not just static environmental triggers.
Estimated Price: 
The product could sell for approximately $600-$700, depending on the desired abilities of the device such as smart home integration and mobile notifications. 

# Requirements 
* Must automatically analyze emotional states through facial expressions using the Arducam UC-844 Camera.
* Must adjust the LEDs depending on users emotions.
* Must detect the users presence using an ultrasonic sensor. 
* Should squirt water at the user if detected emotion is angry using the Submersible 3V DC Water Pump.
* May adjust the music according to detected emotions.
* May be able to learn the user's emotional preferences over time and provide personalized suggestions.
* May keep a room smelling fantastic with special aromas by using the heated plate to diffuse scented oil.



# System Architecture
## Level 0 Block Diagram
![image](https://github.com/user-attachments/assets/d732d9cf-33c9-42d7-921e-04fd01c16ec1)



## Level 1 Block Diagram
![image](https://github.com/user-attachments/assets/f9ca8d5f-4421-4e64-bd98-0d7c9113676d)



# Design Specification
## Sensors: 
* Arducam UC-844 Camera
* HC-SR04 Ultrasonic Sensor
## Processor: 
* Nvidia Jetson Orin Nano for real-time processing and emotion detection.
## Actuators:
* Submersible 3V DC Water Pump
  * Purpose: Spray water mist depending on the emotion analysis.
* SW280408-1 Audio Speaker
  * Purpose: Play white noise depending on the emotion analysis.
* 5050 WS2812B SMD RGB Tricolor LED
  * Purpose: Change color based on the emotion analysis.
* 5V Heated Plate
  * Purpose: Added a few drop of favorite scented oil on the hot plate and it will helps diffuse the aroma.
## Power: 
* Household AC converted to suitable DC levels for all components.
## Software: 
* Real-time processing implemented using Python
* Yolov11 facial recognition software
## Development Environment: 
* Nvidia Jetson SDK, OpenCV for facial recognition, Python for integration logic.
