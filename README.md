# Motion Detection Alarm System

This project uses OpenCV to detect motion from a webcam feed.  
When motion is detected for a sustained period, the system:

1. Sounds an audible alarm.  
2. Sends an email alert.  
3. Attaches a snapshot of the detected motion to the email.

The system can be toggled on and off with keyboard input.

---

## Features

- Real time motion detection using OpenCV  
- Email alerts with attached image  
- Alarm sound using winsound  
- Adjustable sensitivity and threshold logic  
- Keyboard controls for enabling and disabling the system  

---

## Requirements

Install dependencies:

```bash
pip install -r requirements.txt
Hardware
A working webcam

Windows OS (required for winsound and CAP_DSHOW)

Setup
Before running the program, update your email credentials in the script:

python
Copy code
sender = "your_email@gmail.com"
reciver = "recipient_email@gmail.com"
server.login(sender, "YOUR_APP_PASSWORD")
Important
Gmail now requires an App Password if two-factor authentication is enabled.
Create one here:

https://myaccount.google.com/apppasswords

Replace "YOUR_APP_PASSWORD" with the generated password.

Running the Program
Start the script:

bash
Copy code
python motion_detector.py
Controls
Key	Action
T or t	Toggle motion detection mode
Q or q	Quit program

How It Works
The system compares each new frame to the previous one.

When enough pixel difference accumulates, it counts as motion.

If motion persists across multiple frames:

The alarm sound is triggered.

An email alert is sent with a captured image.

Project Structure
Copy code
project/
│
├─ motion_detector.py
├─ requirements.txt
└─ README.md
Notes
The program uses cv2.imshow, so it must be run in an environment that supports GUI windows.

Motion sensitivity can be tuned by adjusting:

The pixel sum threshold

The alarm_counter threshold

yaml
Copy code

---

If you want this exported as a **downloadable README.md file**, I can generate it for you.