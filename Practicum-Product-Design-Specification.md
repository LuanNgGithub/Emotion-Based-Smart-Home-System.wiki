# Executive Summary with Concept of Operations
The Emotion-Adaptive Smart Home system is designed to enhance user comfort by adapting the home environment based on the homeowner's real-time emotional state. It a sensor to detect users presence and facial recognition to assess the user's emotions and adjust various environmental factors such as lighting, music, and aromas. The intended users are individuals who want a more personalized and comforting home environment. This smart home system operates automatically using a controller (Nvidia Jetson Orin Nano), sensors (camera, ultrasonic sensor) and actuators (lighting, speakers, mist). Users can interact with the system through mobile notifications or voice commands to request specific actions or view emotional insights.


# Brief "Market" Analysis
Intended Customers / Users: 
Homeowners interested in personalized home automation and wellness improvement.
Competition: 
Current smart home systems focus primarily on basic automations without real time analysis of the user. The Emotion-Adaptive Smart Home stands out by actively assessing and responding to emotional states, not just static environmental triggers.
Estimated Price: 
The product could sell for approximately $500-$600, depending on the desired abilities of the device such as smart home integration and mobile notifications. 

# Requirements 
* Must automatically analyze emotional states through facial expressions using the 8MP IMX219 Camera .
* Must adjust the LED strip depending on users emotions.
* Must adjust the music according to detected emotions.
* Should detect the users presence using an ultrasonic sensor. 
* Should squirt water at the user if detected emotion is angry using the Submersible 3V DC Water Pump.
* May be able to learn the user's emotional preferences over time and provide personalized suggestions.
* May keep a room smelling fantastic with special aromas by using the heated plate to diffuse scented oil.



# System Architecture
## Level 0 Block Diagram
![image](https://github.com/user-attachments/assets/b3675b7c-e427-4720-b160-b0b5c46ecf5d)


## Level 1 Block Diagram
![image](https://github.com/user-attachments/assets/d55837c4-2c32-4c12-b008-3334578d1721)



# Design Specification
## Sensors: 
* 8MP IMX219 Camera 
* HC-SR04 Ultrasonic Sensor
## Processor: 
* Nvidia Jetson Orin Nano for real-time processing and emotion detection.
## Actuators:
* Submersible 3V DC Water Pump
  * Purpose: Spray water mist depending on the emotion analysis.
* SW280408-1 Audio Speaker
  * Purpose: Play white noise depending on the emotion analysis.
* LED strips
  * Purpose: Change color based on the emotion analysis.
* 5V Heated Plate
  * Purpose: Added a few drop of favorite scented oil on the hot plate and it will helps diffuse the aroma.
## Power: 
* Household AC converted to suitable DC levels for all components.
## Software: 
* Real-time processing implemented using Python
* Yolov8 facial recognition software
## Development Environment: 
* Nvidia Jetson SDK, OpenCV for facial recognition, Python for integration logic.
