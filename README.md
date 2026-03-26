🚨 Violence Detection System v1.0

A real-time computer vision surveillance system that detects sudden aggressive actions from video input using motion analysis. The system automatically identifies high-speed movements such as hits or grabs and triggers visual and audio alerts.

🟢 Safe Mode: Normal activity detected
🔴 Danger Mode: Aggressive motion detected → Warning + Alarm

This project demonstrates how AI-powered monitoring can enhance safety using only a standard webcam — no expensive hardware required.

---
| Condition         | System Response   |
| ----------------- | ----------------- |
| Normal Activity   | SAFE 🟢           |
| Aggressive Motion | DANGER 🔴 + Alarm |
| Threat Area       | Highlighted       |


## 🎯 Features

✅ Real-time monitoring using webcam
✅ Detection of high-speed aggressive motion
✅ Safe/Danger status classification
✅ Visual alert with highlighted impact area
✅ Automatic alarm triggering
✅ Lightweight and efficient
✅ Works on live camera feed and recorded video

---

 🧠 How It Works

The system analyzes motion between consecutive video frames using optical flow techniques. Sudden, fast, or abnormal movement patterns are classified as potential violent behavior.


When a threat is detected:

* A bounding box highlights the impact region
* Status changes to DANGER 🔴
* Alarm sound is triggered
* Monitoring continues in real time

  

| Technology      | Purpose                    |
| --------------- | -------------------------- |
| Python 🐍       | Core programming language  |
| OpenCV 👁️      | Computer vision processing |
| Optical Flow    | Motion detection           |
| NumPy           | Numerical operations       |
| Computer Vision | Behavioral analysis        |


🏗️ System Requirements

* Python 3.x
* Webcam (for live detection)
* Windows/Linux/Mac

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/violence-detection-system.git
cd violence-detection-system
```

Install dependencies:

```bash
pip install opencv-python numpy
```

---

## ▶️ Usage

Run the main script:

```bash
python violence_detection.py
```

Press **Q** to quit the application.

---

## 🌍 Real-World Applications

🏠 Home security systems
🏫 Schools & campuses
🏢 Workplace monitoring
🚇 Public safety surveillance
🛡️ Smart security solutions

---

## 🚀 Future Improvements (v1.1+)

⭐ Face recognition
⭐ Weapon detection
⭐ Deep learning–based fight detection
⭐ Save video evidence automatically
⭐ Mobile/email alert system
⭐ Web dashboard for monitoring
⭐ Multi-camera support

---

👨‍💻 Author

Munim
CSE Student | Cybersecurity Enthusiast | AI & Computer Vision Learner

Passionate about building intelligent security systems using AI.

---

📜 License

This project is for educational and research purposes.

---
⭐ Support & Feedback

If you found this project interesting or useful:

⭐ Star the repository
📝 Share feedback or suggestions
🚀 Follow for future updates
