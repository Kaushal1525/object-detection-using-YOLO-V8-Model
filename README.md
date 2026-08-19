# Traffic Object Detection using YOLOv8

## Overview

This project implements a real-time traffic object detection system using the YOLOv8 deep learning model and OpenCV. The application processes a video stream to detect and classify common road objects including pedestrians, cars, motorcycles, buses, trucks, traffic lights, and stop signs.

The system draws bounding boxes around detected objects, displays confidence scores, and visualizes the results in real time. This project demonstrates the perception component commonly used in Autonomous Vehicles, Advanced Driver Assistance Systems (ADAS), and Intelligent Transportation Systems (ITS).

---

# Features

* Real-time traffic object detection
* YOLOv8 deep learning model
* Pedestrian detection
* Vehicle detection
* Traffic light detection
* Stop sign detection
* Bounding box visualization
* Confidence score display
* Video file processing
* Easy webcam integration

---

# Technologies Used

* Python 3
* OpenCV
* Ultralytics YOLOv8

---

# Project Structure

```text
Traffic-Object-Detection/
│
├── traffic_detection.py
├── README.md
├── requirements.txt
└── Video.mp4
```

---

# Installation

## Clone the repository

```bash
git clone https://github.com/Kaushal1525/Traffic-Object-Detection.git
```

## Navigate to the project directory

```bash
cd Traffic-Object-Detection
```

## Install the required dependencies

```bash
pip install -r requirements.txt
```

or

```bash
pip install ultralytics opencv-python
```

---

# Running the Project

Run the application using:

```bash
python traffic_detection.py
```

The program will:

1. Load the pretrained YOLOv8 Nano model.
2. Read frames from the input video.
3. Detect traffic-related objects.
4. Draw bounding boxes with confidence scores.
5. Display the processed video in real time.

Press **Q** to exit the application.

To use a webcam instead of a video file, replace:

```python
cap = cv2.VideoCapture(video_path)
```

with:

```python
cap = cv2.VideoCapture(0)
```

---

# Working Principle

The application follows these steps:

1. Load the pretrained YOLOv8 model.
2. Capture frames from the input video.
3. Perform object detection for each frame.
4. Filter detections to the selected traffic classes.
5. Draw bounding boxes around detected objects.
6. Display object labels and confidence scores.
7. Continue processing until the video ends or the user exits.

---

# Detected Object Classes

The project detects the following road objects:

| Class         | Description                    |
| ------------- | ------------------------------ |
| Person        | Pedestrian detection           |
| Car           | Passenger vehicles             |
| Motorcycle    | Two-wheeled vehicles           |
| Bus           | Public transportation vehicles |
| Truck         | Heavy vehicles                 |
| Traffic Light | Road traffic signals           |
| Stop Sign     | Regulatory traffic signs       |

---

# System Workflow

```text
Input Video
      │
      ▼
Frame Acquisition
      │
      ▼
YOLOv8 Object Detection
      │
      ▼
Traffic Object Filtering
      │
      ▼
Bounding Box Generation
      │
      ▼
Confidence Score Calculation
      │
      ▼
Real-Time Display
```

---

# Output

The application displays:

* Processed video stream
* Bounding boxes
* Object labels
* Confidence scores

Example detections:

```text
person : 0.96
car : 0.93
traffic light : 0.91
truck : 0.88
stop sign : 0.95
```

---

# Applications

* Autonomous Vehicles
* Advanced Driver Assistance Systems (ADAS)
* Intelligent Transportation Systems
* Smart Traffic Monitoring
* Road Scene Understanding
* Robotics Vision
* Traffic Surveillance
* Driver Assistance Systems
* Computer Vision Research
* Autonomous Navigation

---

# Future Enhancements

* Custom-trained YOLO models
* Multi-object tracking
* Lane detection integration
* Traffic sign classification
* Distance estimation
* Vehicle speed estimation
* Collision prediction
* Driver behavior analysis
* Sensor fusion with LiDAR and Radar
* ROS 2 integration
* Edge AI deployment
* Jetson Nano optimization
* Real-time dashboard
* Autonomous driving perception pipeline

---

# Requirements

* Python 3.8 or later

---

# Dependencies

* ultralytics
* opencv-python

---

# Author

Kaushal Jammula

Graduate | Former Vice President @Aprameya | Entrepreneur | Focused - Automotive Systems Specialist | Space Tech Enthusiast | Researcher | Emerging Tech Innovator| Engineering Beyond Limits

GitHub: https://github.com/Kaushal1525
