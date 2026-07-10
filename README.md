# 🚗 Driver Drowsiness Detection System

A real-time Driver Drowsiness Detection System that monitors the driver's eye movements using Computer Vision and Machine Learning techniques to detect fatigue and alert the driver, helping prevent road accidents.

---

## 📌 Project Overview

Driver fatigue is one of the leading causes of road accidents worldwide. This project provides a lightweight, real-time driver monitoring system that continuously analyzes the driver's eye status using image processing and machine learning.

When signs of drowsiness are detected, the system immediately generates an alert to wake the driver and improve road safety.

---

## 🎯 Objectives

- Detect driver drowsiness in real time.
- Monitor eye status continuously using a webcam.
- Improve road safety by providing instant alerts.
- Develop a lightweight solution suitable for low-resource devices.

---

## ✨ Features

- 👁️ Real-time eye monitoring
- 🎥 Live webcam video processing
- 🧠 Machine Learning based eye-state classification
- 🔍 Face and eye detection
- 🚨 Automatic alarm when drowsiness is detected
- ⚡ Lightweight and efficient implementation
- 💻 Easy to deploy on standard computers

---

## 🏗️ System Architecture

```
Webcam
   │
   ▼
Image Acquisition
   │
   ▼
Image Preprocessing
   │
   ▼
Face Detection
   │
   ▼
Eye Detection
   │
   ▼
Feature Extraction
(DCT + SURF)
   │
   ▼
Machine Learning
(KNN + Random Forest)
   │
   ▼
Fusion Score
   │
   ▼
Alert Generation
```

---

## 🛠 Technologies Used

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Machine Learning | Scikit-learn |
| Numerical Computing | NumPy |
| Deep Learning | TensorFlow / PyTorch |
| IDE | Visual Studio Code |
| Notebook | Jupyter Notebook |

---

## 📚 Machine Learning Algorithms

- K-Nearest Neighbors (KNN)
- Random Forest
- Feature Fusion for improved prediction

---

## 🔍 Image Processing Techniques

- RGB to Grayscale Conversion
- Face Detection
- Eye Detection
- Iris Segmentation
- Feature Extraction using:
  - DCT (Discrete Cosine Transform)
  - SURF (Speeded-Up Robust Features)

---

## 🚨 Alert Mechanism

When the system detects prolonged eye closure:

- Audio Alarm
- Visual Warning
- Continuous monitoring resumes after alert

---

## 📂 Project Structure

```
Driver-Drowsiness-Detection-System/
│
├── media/
├── models/
├── static/
├── templates/
├── dataset/
├── manage.py
├── requirements.txt
├── README.md
└── ...
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/driver-drowsiness-detection-system.git
```

### Navigate to Project

```bash
cd driver-drowsiness-detection-system
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

```bash
python manage.py runserver
```

or

```bash
python app.py
```

*(Run the appropriate command based on your project structure.)*

---

## 📊 Performance

- ✅ Accuracy: **~97%**
- ⚡ Real-time Processing
- 💻 Lightweight Implementation
- 🚗 Suitable for Smart Vehicle Applications

---

## 💡 Applications

- Driver Monitoring Systems
- Smart Vehicles
- Advanced Driver Assistance Systems (ADAS)
- Fleet Management
- Transportation Safety

---

## 🚀 Future Enhancements

- Night vision support
- Mobile application integration
- Cloud-based monitoring
- Head pose estimation
- Yawning detection
- GPS emergency notification
- Deep Learning model optimization

---

## 📷 Screenshots

> Add screenshots of:
>
> - Home Page
> - Live Camera Detection
> - Alert Detection
> - Eye Detection Output

Example:

```
screenshots/
    home.png
    detection.png
    alert.png
```

---

## 📖 Documentation

The repository includes detailed project documentation covering:

- Literature Survey
- System Analysis
- System Design
- UML Diagrams
- DFD Diagrams
- Algorithms
- Testing
- Results

---

## 👩‍💻 Author

**Poojitha Manige**

Bachelor of Technology (Computer Science & Engineering)
