# Smart Attendance System with Face Recognition (LBPH)

<p align="center">
  <img src="Source/face-detection-banner.png" width="100%" alt="Smart Attendance System - Face Recognition">
</p>

A Python-based attendance management system that uses computer vision and facial recognition to automate attendance recording through a webcam.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![LBPH](https://img.shields.io/badge/Algorithm-LBPH-orange)
![Project Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

## Project Overview

This project implements an automated attendance system using **face recognition with the Local Binary Patterns Histograms (LBPH) algorithm**.

The application captures facial image samples, trains a recognition model, and uses a webcam to identify registered users. When a face is successfully recognized, the system records the attendance information and generates attendance reports.

The project demonstrates the practical application of computer vision, facial recognition, and automated data recording in an attendance management scenario.

## Project Objectives

- **Attendance Automation:** Simplify attendance recording through facial recognition.
- **Identity Verification:** Identify registered users based on their facial data.
- **Reduce Manual Errors:** Minimize repetitive manual attendance input.
- **Computer Vision Application:** Apply image processing and face recognition techniques in a practical application.
- **Automated Reporting:** Generate attendance records in structured file formats.

## Key Features

- **Real-Time Face Detection:** Detects faces through a live webcam feed.
- **LBPH Face Recognition:** Uses the Local Binary Patterns Histograms algorithm to recognize registered faces.
- **Facial Dataset Collection:** Captures and stores facial image samples for registered users.
- **Model Training:** Trains an LBPH recognition model using the collected facial dataset.
- **Automated Attendance Logging:** Records attendance when a registered face is successfully recognized.
- **Attendance Export:** Generates attendance reports in CSV and Excel formats.
- **Desktop GUI:** Provides an interactive graphical interface using Tkinter.

## System Workflow

The application follows a sequence of facial data collection, model training, recognition, and attendance recording.

```mermaid
graph TD
    A[Register User: Name / ID] --> B[Capture Facial Images]
    B --> C[Store Facial Dataset]
    C --> D[Train LBPH Recognition Model]
    D --> E[Activate Webcam]
    E --> F[Detect Face]
    F --> G[Recognize Registered User]
    G --> H[Record Attendance]
    H --> I[Export CSV / Excel Report]
```

### 1. User Registration & Dataset Collection

The system collects facial image samples through a webcam and stores them as a dataset for model training.

### 2. Model Training

The collected facial images are used to train an LBPH recognition model. The trained model is stored for subsequent recognition sessions.

### 3. Face Detection & Recognition

The application processes the webcam feed to detect faces and compare facial patterns against the trained recognition model.

### 4. Attendance Recording

When a registered user is successfully recognized, the application records the attendance information.

### 5. Report Generation

Attendance records can be exported into CSV and Excel formats for further review and documentation.

## Preview & Demo

The following screenshots illustrate the application interface, facial recognition process, and attendance report output.

| User Interface | Face Recognition | Excel Output |
|:---:|:---:|:---:|
| <img src="https://github.com/imammularif/TA/blob/main/Source/SS%20DEMO.png?raw=true" width="280" alt="Application interface"/> | <img src="https://github.com/imammularif/SMART-ABSENSI-WITH-FACE-RECOGNITION-LBPH-USING-PYTHON/blob/main/Source/Face_Detection.jpg?raw=true" width="280" alt="Face recognition preview"/> | <img src="https://github.com/imammularif/SMART-ABSENSI-WITH-FACE-RECOGNITION-LBPH-USING-PYTHON/blob/main/Source/Screenshot%202026-04-20%20155518.png?raw=true" width="280" alt="Attendance Excel output"/> |

*Application interface, facial recognition, and automated attendance reporting.*

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.x | Core programming language |
| OpenCV | Image processing and computer vision |
| LBPH | Facial recognition algorithm |
| NumPy | Numerical operations and array processing |
| Pandas | Data handling and reporting |
| Tkinter | Desktop graphical user interface |
| CSV / Excel | Attendance data storage and export |

## Project Structure

```text
SMART-ABSENSI-WITH-FACE-RECOGNITION-LBPH-USING-PYTHON/
├── Source/             # Application source code and assets
├── dataset/            # Collected facial image datasets
├── trainer/            # Trained LBPH model files
├── Attendance/         # Generated attendance records
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Installation & Setup

### Prerequisites

Make sure the following requirements are available:

- Python 3.x
- Internal or external webcam
- Working camera access
- Adequate lighting for facial image capture

### 1. Clone the Repository

```bash
git clone https://github.com/imammularif/SMART-ABSENSI-WITH-FACE-RECOGNITION-LBPH-USING-PYTHON.git

cd SMART-ABSENSI-WITH-FACE-RECOGNITION-LBPH-USING-PYTHON
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Application

```bash
python main.py
```

*Note: The execution command assumes that `main.py` is available in the repository root directory.*

## System Requirements & Considerations

- **Camera:** A functioning internal or external webcam is required.
- **Lighting:** Sufficient lighting helps improve facial image quality.
- **Face Visibility:** Facial images should be clear during dataset collection and recognition.
- **Recognition Limitations:** Recognition performance may vary depending on lighting, camera quality, facial position, and dataset quality.

## Future Improvements

Potential enhancements for the project include:

- Improving the graphical interface using CustomTkinter.
- Integrating a relational database such as MySQL or PostgreSQL.
- Developing a web-based version using Flask or Django.
- Building a centralized attendance dashboard.
- Improving attendance reporting and data management capabilities.

## Project Reflection

Developing this project provided practical experience in applying computer vision concepts to a real-world attendance management scenario.

The implementation covered several stages of application development, including facial image collection, dataset preparation, model training, real-time recognition, and automated attendance reporting.

This project also strengthened my understanding of how Python libraries such as OpenCV, NumPy, and Pandas can work together to build an integrated application.

It represents part of my learning journey in **Python Programming, Computer Vision, and Software Development**.

## License & Usage

This project is intended for educational and portfolio purposes.

## Author

**Imammul Arif**

- **LinkedIn:** [linkedin.com/in/imammularif](https://www.linkedin.com/in/imammularif/)
- **GitHub:** [github.com/imammularif](https://github.com/imammularif)
- **Portfolio:** [imammularif.github.io](https://imammularif.github.io/)
