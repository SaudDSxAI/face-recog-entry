# Face Recognition Entry System

## Overview
This project is a comprehensive face recognition entry and attendance system built with Python, OpenCV, and face_recognition. It integrates real-time face detection, automated entry/exit logging, sensor integration, GUI visualization, and data analytics. The system is designed for secure, automated access control and attendance management, reflecting my journey in computer vision, automation, and data-driven application development.

## Features
- **Real-Time Face Recognition:** Detects and recognizes faces from a webcam feed using pre-encoded images.
- **Automated Entry/Exit Logging:** Integrates with Arduino sensors and CoolTerm for real-time entry/exit detection and logging.
- **Attendance Management:** Records time and date of entry/exit for each recognized individual in a CSV file.
- **Data Analytics & Visualization:** Provides batch, faculty, and individual student attendance analytics with matplotlib plots.
- **GUI Interface:** Tkinter-based menu for easy access to analytics and system functions.
- **Modular Codebase:** Separate scripts for face recognition, data logging, analytics, and GUI.

## How It Works
1. **Face Encoding:**
   - `simple_facerec.py` encodes known faces from a folder of images.
2. **Real-Time Recognition:**
   - `main_video.py` captures webcam frames, detects faces, and extracts user details from filenames.
3. **Sensor Integration:**
   - `IN_OUT.py` reads sensor data (entry/exit) via CoolTerm, triggers face recognition, and logs attendance.
4. **Data Logging:**
   - Attendance is recorded in `Students_Data.csv` with timestamps, batch, and faculty info.
5. **Analytics & GUI:**
   - `PLOTS.py` and `gui.py` provide batch/faculty/student analytics and a Tkinter menu for visualization.

## My Learning Journey
Through this project, I learned:
- Integrating computer vision with hardware sensors and external applications.
- Real-time face recognition and data extraction from images.
- Automating attendance and access control workflows.
- Building GUIs and data analytics dashboards in Python.
- Managing modular, scalable codebases for complex systems.

## Usage Instructions
1. **Install Dependencies:**
   - Required: `opencv-python`, `face_recognition`, `numpy`, `pandas`, `matplotlib`, `pywinauto`, `Pillow`, `tkinter` (standard library).
   - Install with: `pip install opencv-python face_recognition numpy pandas matplotlib pywinauto Pillow`
2. **Prepare Images:**
   - Place known face images in the `Pictures/` directory, with filenames encoding name, reg number, batch, and faculty.
3. **Connect Hardware:**
   - Set up Arduino sensor and CoolTerm for entry/exit detection.
4. **Run System:**
   - Start `IN_OUT.py` for automated entry/exit and attendance logging.
   - Use `gui.py` for analytics and visualization.
5. **Review Data:**
   - Attendance is logged in `Students_Data.csv`.
   - Use analytics scripts to visualize attendance by batch, faculty, or student.

## File Structure
- `simple_facerec.py`: Face encoding and recognition class.
- `main_video.py`: Real-time face recognition and user detail extraction.
- `IN_OUT.py`: Sensor integration, entry/exit detection, and attendance logging.
- `PLOTS.py`: Data analytics and visualization functions.
- `gui.py`: Tkinter GUI for analytics and system access.
- `sensor_detection.py`: (Reserved for future sensor integration logic.)
- `Students_Data.csv`: Attendance log (not included).
- `Pictures/`: Folder for known face images.

## Acknowledgements
- Inspired by open-source face recognition and attendance systems.
- Thanks to the Python, OpenCV, and Arduino communities for resources and support.

---
*Created by Saud Ahmad – Computer Vision & Automation Enthusiast*
