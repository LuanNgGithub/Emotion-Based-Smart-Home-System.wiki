# Executive Summary with Concept of Operations
The Emotion-Adaptive Smart Home system is designed to enhance user comfort by adapting the home environment based on the homeowner's real-time emotional state. It uses facial recognition, and body movement tracking to assess the user's emotions and adjust various environmental factors such as lighting, temperature, music, and aromas. The intended users are individuals who want a more personalized and comforting home environment. This smart home system operates automatically using a controller (Nvidia Jetson Orin Nano), sensors (camera, radar, motion detectors), and actuators (lighting, speakers, mist, etc.). Users can interact with the system through mobile notifications or voice commands to request specific actions or view emotional insights....

# Brief "Market" Analysis
Intended Customers / Users: 
Homeowners interested in personalized home automation and wellness improvement.
Competition: 
Current smart home systems focus primarily on basic automation such as temperature or lighting. Few integrate emotional analysis to enhance comfort. The Emotion-Adaptive Smart Home stands out by actively assessing and responding to emotional states, not just static environmental triggers.
Estimated Price: 
The product could sell for approximately $500-$600, depending on the desired abilities of the device such as smart home integration and mobile notifications. 

# Requirements
* Must automatically analyze emotional states through facial expressions and body movements *.
* Must adjust the environment (e.g., lighting, music, temperature) according to detected emotions.
* Must be able to run continuously for long periods of time without overheating.
* Must not compromise user privacy during facial recognition and emotion analysis.
* Must not store personal data without explicit user consent.
* Must not be overly complex to set up or use.
* Must notify users of critical system errors.
* Must not ignore user overrides.
* Must provide mobile notifications regarding emotional analysis and maintenance requirements.
* Should be compatible with existing smart home devices (e.g., smart speakers, lighting, thermostat).
* May be able to learn the user's emotional preferences over time and provide personalized suggestions.
* May integrate with voice assistants for command-based interaction.
* May keep a room smelling fantastic with special aromas.



# System Architecture
## Level 0 Block Diagram

![Screenshot 2024-10-23 193218](https://github.com/user-attachments/assets/cd966a61-3aa8-4886-bdd4-2350bb4ce63f)

## Level 1 Block Diagram

![Screenshot 2024-10-23 200933](https://github.com/user-attachments/assets/658b2570-0825-4605-95f5-79dcec471c37)

# Design Specification
## Sensors: 
* Raspberry Pi Camera Module 
* RCWL-0516 Microwave Radar Sensor
## Processor: 
* Nvidia Jetson Orin Nano for real-time processing and emotion detection.
## Actuators:
* Aquaneat Small Fountain Pump
* Spray bottle (with water)
* HC-SR04 Ultrasonic Distance Sensor 
* Wi-fi and bluetooth smart device connection
* LED Lights
* Aroma Diffuser
## Power: 
* Household AC converted to suitable DC levels for all components.
## Firmware: 
* Real-time processing implemented using Python
* Yolov8 facial recognition software
## Development Environment: 
* Nvidia Jetson SDK, OpenCV for facial recognition, Python for integration logic.
