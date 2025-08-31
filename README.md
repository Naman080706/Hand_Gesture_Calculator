# ✋🤖 Gesture-Based Math Solver

This project is a **real-time gesture-controlled math solver** that uses **MediaPipe, OpenCV, NumPy, and pyttsx3**.  
The webcam detects hand poses, maps them to digits or operators, builds mathematical expressions, and evaluates them with **voice feedback**.

---

## 🚀 Features
- Real-time **hand tracking** using MediaPipe.
- Gesture-to-digit/operator mapping.
- **Expression builder** for multi-digit numbers.
- **Gesture-based operators** (`+`, `-`, `*`, `/`).
- **Debounce & cooldown** to avoid accidental inputs.
- **Text-to-Speech (TTS)** feedback using pyttsx3.
- Live **UI overlay** of expressions on webcam feed.

---

## 📦 Libraries Used
- **cv2 (OpenCV):** Captures webcam & processes video frames.  
- **mediapipe:** Detects hands & landmarks.  
- **numpy:** Angle calculations.  
- **time:** Gesture timing & cooldown.  
- **pyttsx3:** Text-to-Speech feedback.  

---

## 🗣️ TTS (Text-to-Speech) Setup
- **Engine:** `pyttsx3`  
- **Speech Rate:** 150 wpm  
- Speaks out each digit/operator as confirmation.  

---

## ✋ Hand & Gesture Detection
- **MediaPipe Hands Model**
  - `max_num_hands=2` → supports both hands.  
  - `min_detection_confidence=0.7` → reliable recognition.  

- **Finger Detection**
  - 21 landmarks per hand.  
  - Thumb → angle-based check.  
  - Other fingers → fingertip y-position vs middle joint.  

---

## 🔢 Custom Gesture Mapping
| Gesture Pattern (Thumb→Pinky) | Mapped To |
|-------------------------------|------------|
| `[1,0,0,0,0]` | `+` |
| `[1,1,0,0,0]` | `-` |
| `[1,1,1,0,0]` | `*` |
| `[1,1,1,1,0]` | `/` |
| `[0,0,0,0,0]` | `=` (evaluate) |
| `[1,0,0,0,1]` | `C` (clear) |
| Any other combo | Counts total fingers → digit (1–9) |

---

## ⏳ Debounce & Cooldown
- **Debounce:** Gesture must be stable for **10 frames**.  
- **Cooldown:** Wait **1.5s** before accepting new input.  

---

## 🧮 Expression Building Logic
- **Digits** concatenate naturally (`2 + 3` → `23`).  
- **Operators** are spaced (` + `).  
- `=` → evaluates expression using Python `eval()`.  
- `C` → clears entire expression.  

---

## 🎙️ Feedback
- pyttsx3 speaks each gesture confirmation.  
- Expression is displayed live on webcam feed with **cv2.putText()**.  

---

## 🖥️ Usage
1. Run the script.  
2. Show gestures in front of the camera.  
3. Expression builds in real-time.  
4. Press **'Q'** to quit.  

---

## ⚙️ Recommendations
- Keep **`min_detection_confidence = 0.7`** for a good balance.  
- Increase for stricter accuracy, decrease for higher sensitivity.

---

## 🤝 Contribution
Feel free to **fork**, raise **issues**, or submit **PRs** for improvements.  

-Naman Jain

---

## 📄 License
This project is licensed under the **MIT License**.  
