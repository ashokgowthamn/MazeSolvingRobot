# MazeSolvingRobot
An autonomous robot built using Arduino and ultrasonic sensors to detect walls and solve a maze in real-time.   Developed as part of a college robotics project.
#  Features
- Detects **front, left, and right obstacles** using ultrasonic sensors  
- Makes **real-time navigation decisions** based on distance thresholds  
- Can **move forward, turn left/right, or go back**  
- Fully autonomous after powering on  
# Technologies Used
- Arduino UNO  
- HC-SR04 Ultrasonic Sensors × 3  
- L298N Motor Driver  
- 2 DC Motors  
- 12V Battery  
- Embedded C (Arduino)
# Team
- Mutyala Pramod Abhiram (238T1A05B2) — Team Lead, Coder  
- G Achyuth  
- Nutakki Ashok Gowtham (238T1A05C3)  
- Paidipati Naga Sumanth (238T1A05C5)
# Logic Summary
1. If **left** is open → turn left  
2. Else if **front** is open → move forward  
3. Else if **right** is open → turn right  
4. Else → turn back
# ## 📜 License
This project is licensed under the [MIT License](./LICENSE).


