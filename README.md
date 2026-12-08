# Intelligent Adaptive System for Crowd-Safe Emergency Exit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green?style=flat-square)
![YOLO](https://img.shields.io/badge/YOLO-Object_Detection-purple?style=flat-square)
![IoT](https://img.shields.io/badge/IoT-009688?style=flat-square)
![Research](https://img.shields.io/badge/Academic-Research-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-Working_Prototype-success?style=flat-square)

**Final-Year Engineering Research Project | YCCE, Nagpur | 2026–2027**

## Project Overview

The Intelligent Adaptive System for Crowd-Safe Emergency Exit is an interdisciplinary engineering project designed to explore intelligent, real-time evacuation guidance during fire emergencies.

The system integrates artificial intelligence, computer vision, embedded systems, IoT communication and multimodal guidance to evaluate changing environmental and crowd conditions and assist occupants in identifying comparatively safer emergency exits.

A functional scaled building prototype was developed to demonstrate the integration of hardware and software components under simulated emergency conditions.

## Problem Statement

Conventional emergency evacuation systems rely primarily on static exit signs and fire alarms. These systems cannot dynamically adapt to changing conditions such as blocked exits, fire hazards and crowd congestion.

The project addresses the following challenges:

- Static and non-adaptive evacuation signage.
- Congestion near emergency exits.
- Limited awareness of changing exit conditions.
- Lack of integrated fire detection and crowd monitoring.
- Limited real-time communication between monitoring and guidance systems.

The proposed approach explores a low-cost, integrated solution that responds to changing conditions rather than relying exclusively on predefined evacuation directions.

## Key Features

### Fire Detection and Environmental Monitoring

Sensor-based fire detection enables continuous monitoring of individual emergency exits.

### AI-Based Crowd Monitoring

A custom-trained YOLO object detection model, integrated with Python and OpenCV, performs camera-based crowd estimation within the scaled prototype.

### Adaptive Decision-Making

A microcontroller-based decision module combines environmental and crowd information to determine the guidance provided by the prototype.

### Dynamic LED Guidance

Addressable LED strips provide animated directional indicators that adapt to changing exit conditions.

### Intelligent Voice Assistance

A Python-based text-to-speech module provides audible evacuation instructions based on the current system state.

### Real-Time Web Dashboard

A browser-accessible dashboard provides centralized monitoring of fire detection, exit status and available crowd information.

### Wireless Communication

Wi-Fi-based communication enables data exchange between the embedded controller, computer vision module, voice guidance program and monitoring interface.

## High-Level System Architecture

The system is organized into three primary layers: sensing, processing and decision-making, and guidance and monitoring.

```mermaid
flowchart TD
    A[Environmental Sensing] --> C[Processing and Decision Layer]
    B[AI-Based Crowd Monitoring] --> C
    C --> D[Adaptive Visual Guidance]
    C --> E[Voice Assistance]
    C --> F[Web-Based Monitoring]
```

The diagram represents a simplified functional overview. Detailed implementation and decision algorithms are not publicly disclosed.

## Hardware Technologies

| Component | Application |
|---|---|
| ESP32 Development Board | Embedded processing and system control |
| Flame Sensors | Environmental hazard detection |
| WS2812B Addressable LEDs | Adaptive directional guidance |
| USB Webcams | Image acquisition for crowd monitoring |
| Computing Devices | Computer vision, AI inference and voice guidance |
| Scaled Building Model | Physical prototyping and demonstration |

## Software and Technologies

| Technology | Application |
|---|---|
| Python | Computer vision, communication and voice assistance |
| Embedded C/C++ | Microcontroller programming |
| Arduino IDE | Firmware development |
| YOLO26n | AI-based object detection |
| OpenCV | Image acquisition and processing |
| Ultralytics | Object detection model development |
| PyTorch | Deep learning framework |
| Google Colab | Model training environment |
| Adafruit NeoPixel | Addressable LED control |
| pyttsx3 | Offline text-to-speech |
| HTTP and JSON | Inter-module data communication |
| Wi-Fi | Local wireless networking |
| HTML and CSS | Web-based monitoring interface |

## Engineering and Research Approach

The project involved several stages of engineering development:

1. Problem identification and literature review.
2. Concept generation and evaluation of alternative technologies.
3. Hardware and software component selection.
4. Embedded system development.
5. Computer vision and object detection integration.
6. Wireless communication and software integration.
7. Physical prototype development.
8. Functional testing under simulated emergency conditions.
9. Technical documentation and research thesis preparation.

## My Contributions

**Prasenjeet Kaninde — Project Team Member**

As a member of the collaborative development team, my contributions included:

- **Conceptualization and Idea Generation:** Contributed to project brainstorming, concept development and identifying potential engineering solutions.
- **Feature Development:** Proposed additional system functionalities and contributed to expanding the project's capabilities.
- **Hardware Wiring and Integration:** Worked on physical wiring, electrical connections and hardware integration within the prototype.
- **Programming:** Contributed to selected portions of the software and embedded system development.
- **Image Processing and Computer Vision:** Assisted with image processing and computer vision-related development.

This project provided practical interdisciplinary engineering experience, particularly in connecting software-based intelligence with physical embedded systems.

## Prototype Development and Validation

A functional scaled prototype was developed to demonstrate the interaction between environmental sensors, AI-based crowd monitoring, embedded decision-making, visual guidance, voice assistance and web-based monitoring.

The prototype was evaluated under simulated fire and crowd conditions to examine the functional interaction of its individual modules.

The project demonstrates a proof of concept rather than a production-ready or certified life-safety system.

Detailed experimental results, performance measurements and research findings are reserved for academic publication.

## Potential Applications

Subject to further development, validation and regulatory approval, the research concept could have potential applications in:

- Commercial buildings and offices.
- Educational institutions.
- Shopping malls.
- Hospitals.
- Airports and railway stations.
- Industrial facilities.
- Smart building infrastructure.
- Public safety and emergency management systems.

## Future Scope

- **Scalability:** Extension to larger and multi-storey buildings with multiple emergency exits.
- **Enhanced Environmental Sensing:** Integration of smoke, temperature and additional hazard detection sensors.
- **Advanced Crowd Monitoring:** Improved AI-based crowd estimation under realistic environmental conditions.
- **Intelligent Route Optimization:** Development of advanced algorithms for dynamic evacuation planning.
- **Communication Reliability:** Improved network resilience, fault tolerance and backup communication mechanisms.
- **Emergency Notification:** Integration of dedicated audio systems and automated alerts to security personnel.
- **Commercial Advertising and Revenue Generation:** Utilization of addressable LED infrastructure for commercial advertisements, promotional displays and brand communication during normal building operations, creating potential additional revenue streams for building owners.
- **Architectural and Decorative Lighting:** Repurposing the LED infrastructure for customizable decorative lighting, interactive visual effects and ambient illumination, enhancing the aesthetic appeal and technological sophistication of modern buildings.
- **Dual-Purpose Smart Infrastructure:** Automatic transition from commercial and decorative lighting to emergency evacuation guidance upon hazard detection, with emergency functions taking absolute priority.
- **Smart Building Integration:** Integration with existing building management and automation systems.
- **Real-World Validation:** Comprehensive safety testing, performance evaluation and regulatory certification before commercial deployment.


## Engineering Skills Demonstrated

- Artificial intelligence and computer vision
- Embedded systems development
- Hardware and software integration
- Python and C/C++ programming
- Microcontroller interfacing
- Wireless communication and IoT
- Object detection
- System design and prototyping
- Research methodology
- Creative problem-solving
- Collaborative engineering

## Project Team

- Shrutik Gawali
- Prasenjeet Kaninde
- Samyek Dhoke
- Arjun Madavi

**Project Guide:** Prof. S. S. Chiwande

**Department:** Electronics and Telecommunication Engineering

**Institution:** Yeshwantrao Chavan College of Engineering (YCCE), Nagpur, India.

**Academic Year:** 2026–2027

## Project Status

- [x] Research and literature survey
- [x] System design
- [x] Hardware and software integration
- [x] Functional prototype development
- [x] Prototype-level demonstration
- [x] Thesis preparation
- [ ] Research publication
- [ ] Real-world validation

## Research Publication and Intellectual Property

The project is currently being considered for academic publication.

This repository serves exclusively as a research and engineering portfolio showcase.

Source code, trained model weights, datasets, detailed decision algorithms, circuit diagrams, experimental results and the complete thesis are not publicly distributed at this stage.

Additional materials may be released following academic publication and appropriate authorization from the project team and institution.

## Acknowledgements

We sincerely acknowledge the guidance and support of Prof. S. S. Chiwande and the Department of Electronics and Telecommunication Engineering, Yeshwantrao Chavan College of Engineering, Nagpur, throughout the development of this project.

## Contact & Connect

**Prasenjeet Kaninde**  
Electronics and Telecommunication Engineering  
Yeshwantrao Chavan College of Engineering, Nagpur

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prasenjeet-kaninde-01603534a)

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prasenjeet-Dev)



