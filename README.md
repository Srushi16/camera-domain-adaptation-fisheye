# camera-domain-adaptation-fisheye
Geometric and color domain adaptation between cameras using OpenCV (intrinsics, distortion correction, and color space transfer).
# 📷 Camera Domain Adaptation using OpenCV

This project implements a **camera-to-camera domain adaptation pipeline** that transforms images from a **source camera** to match the **geometric and color characteristics of a target camera**.

It addresses a real-world problem where models trained on one camera fail when deployed on another due to differences in **intrinsics, distortion, and color response**.

---

## 🚀 Key Features

- 🔧 Camera intrinsic transformation (focal length, principal point)
- 🌀 Fisheye distortion correction and remapping
- ✂️ Resolution scaling + structured cropping
- 🎨 Color space transformation using Color Correction Matrices (CCM)
- 🌗 Gamma correction (linear ↔ nonlinear space)
- ⚡ Fully implemented using OpenCV + NumPy

---

## 🧠 Problem Statement

Machine learning models often fail when deployed on images from a **different camera sensor**.

This project solves that by:
> Transforming source camera images to **visually match the target camera domain**

---

## 🛠️ Methodology

### 1. Geometric Alignment
- Apply camera intrinsics transformation
- Handle fisheye distortion using remapping
- Match target camera projection

### 2. Resolution Adjustment
- Scale source image to match target
- Crop 128 pixels from top and bottom (as required)

### 3. Color Transformation
- Convert image to linear space using gamma correction
- Apply:
  bgr_common = ccm @ bgr_camera

- Map from source → common → target color space

---

## 📂 Project Structure
camera-domain-adaptation/
│
├── main.py # Core implementation
├── source.png # Source camera image
├── target.png # Target camera reference
├── solution.png # Expected output (for validation)
└── README.md


---

## ▶️ Usage

```bash
python main.py
```
⚠️ Assumptions
OpenCV fisheye distortion model
Gamma applied after image loading
Color correction matrices map to a common color space
💡 Applications
Autonomous driving perception systems
Cross-device image normalization
Dataset augmentation for robust ML models
Camera calibration pipelines
🧰 Tech Stack
OpenCV
NumPy
👨‍💻 Author

Rushikesh Sonawane
📧 rushikesh.sonawane16598@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/rushikesh-sonawane2025

  
