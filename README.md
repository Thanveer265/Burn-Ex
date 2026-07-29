<div align="center">

# 🔥 BURN-EX AI

### **Next-Gen AI Vision & Sensor-Fusion Fitness, Nutrition & Kinetic Intelligence Ecosystem**

[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Express.js](https://img.shields.io/badge/Express.js-4.21-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-4.22-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/js)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-Pub%2FSub-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

<br/>

</div>

---

## 🌟 Overview

**Burn-Ex AI** turns standard personal devices into a privacy-first, real-time AI personal trainer and nutrition ecosystem. By leveraging client-side edge computer vision (WASM MediaPipe BlazePose) combined with smartphone IMU sensor fusion, **Burn-Ex AI** delivers instant workout form feedback, dynamic metabolic rate calculation, kinetic tracking, and AI-driven meal analysis—all without sending raw camera feeds to the cloud.

---

## ✨ Key Features

- 🏋️ **Edge Vision & Pose Analytics**: Zero-latency body tracking using MediaPipe BlazePose in WASM. Video frames remain strictly on-device for total user privacy.
- 📱 **Mobile IMU Sensor Fusion**: Real-time 50Hz accelerometer and gyroscope telemetry paired seamlessly via Socket.IO for kinetic biomechanics.
- ⏱️ **NTP-Style Dual Clock Sync**: High-precision temporal alignment bridging independent laptop cameras and smartphone sensor data.
- 🥗 **Smart AI Vision Meal Tracker**: Multimodal food detection and automated nutritional macro estimation.
- ⚡ **Dual-Engine Hybrid Backend**: High-concurrency Express.js WebSocket gateway backed by FastAPI microservices for machine learning inference.
- 🎨 **Kinetic 3D Dashboard**: Premium, interactive interface featuring Three.js 3D renderings, GSAP dynamic micro-animations, and real-time Recharts analytics.

---

## 🏛️ System Architecture

```mermaid
graph TD
    subgraph Client ["💻 Client Side (Browser & Mobile)"]
        UI["React 19 Dashboard + Three.js"]
        Pose["MediaPipe BlazePose (WASM)"]
        IMU["Phone Accelerometer / Gyro (50Hz)"]
    end

    subgraph Gateway ["⚙️ Backend Gateway (Node.js/Express)"]
        WS["Socket.IO Server"]
        Redis["Redis Pub/Sub & Caching"]
        Auth["Firebase Auth Admin"]
    end

    subgraph AIService ["🧠 AI Microservices (FastAPI/Python)"]
        FastAPI["FastAPI Inference Service"]
        ML["Kinetic LSTM / Biomechanics Engine"]
        YOLO["YOLO / Gemini Vision Food Model"]
    end

    subgraph Data ["🗄️ Database Layer"]
        Mongo[(MongoDB Atlas)]
    end

    UI -->|Render & Pose Landmarks| Pose
    Pose -->|Extract Keypoints| UI
    IMU -->|Stream Sensor Telemetry| WS
    UI <-->|WebSocket Connection| WS
    WS <--> Redis
    WS <--> Mongo
    WS <-->|HTTP/WS Ingestion| FastAPI
    FastAPI <--> ML
    FastAPI <--> YOLO
```

---

## 🛠️ Tech Stack

| Domain | Technologies Used |
| :--- | :--- |
| **Frontend Platform** | React 19, Vite, TypeScript, Tailwind CSS v4 |
| **3D & Animations** | Three.js, `@react-three/fiber`, `@react-three/drei`, GSAP, Framer Motion |
| **Edge Computer Vision** | MediaPipe BlazePose, TensorFlow.js (`@tensorflow/tfjs`) |
| **Backend Gateway** | Express.js, Socket.IO, Redis Pub/Sub, Firebase Admin SDK |
| **AI / ML Microservices** | Python, FastAPI, NumPy, SciKit-Learn, PyTest, Ultralytics YOLO |
| **Database & Auth** | MongoDB Atlas (Mongoose), Redis Cache, Firebase Authentication |

---

## 👥 Core Engineering Team

<div align="center">

| Avatar | Engineer | Core Focus & Responsibilities | GitHub Profile |
| :---: | :--- | :--- | :---: |
| <img src="https://github.com/Thanveer265.png" width="80" style="border-radius:50%"/> | **Thanveer** | **Lead Frontend Engineer**<br/>• React 19 SPA Architecture & Responsive UI Design System<br/>• MediaPipe BlazePose WASM Integration & Camera Pose Overlay<br/>• Three.js 3D Visualizations & GSAP Kinetic Animations | [@Thanveer265](https://github.com/Thanveer265) |
| <img src="https://github.com/MR-WHOAMEYE.png" width="80" style="border-radius:50%"/> | **MR-WHOAMEYE** | **Lead Backend Engineer**<br/>• Express.js Gateway Architecture & RESTful API Infrastructure<br/>• Low-Latency Socket.IO Relay & Redis Pub/Sub Adapter<br/>• Firebase Authentication & Device Pairing Engine | [@MR-WHOAMEYE](https://github.com/MR-WHOAMEYE) |
| <img src="https://github.com/Mohan-kumar-12.png" width="80" style="border-radius:50%"/> | **Mohan Kumar** | **Database & ML Training Engineer**<br/>• MongoDB Atlas Schema Design & Time-Series Data Pipelines<br/>• Biomechanical IMU Dataset Training & Sensor Fusion Models<br/>• AI Model Optimization & Data Preprocessing Pipeline | [@Mohan-kumar-12](https://github.com/Mohan-kumar-12) |

</div>

---

## 🚀 Quick Start Guide

### Prerequisites
- **Node.js**: `v20.x` or higher
- **Python**: `v3.10` or higher
- **Redis Server**: Running locally or on cloud
- **MongoDB**: MongoDB Atlas connection string

### 1. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### 2. Backend Gateway Setup
```bash
cd backend-node
npm install
npm run dev
```

### 3. AI Service Setup
```bash
cd backend-ai
python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

---

## 📂 Repository Structure

```
burn-ex-ai/
├── 🎨 frontend/             # React 19 SPA (Vite + TypeScript + Tailwind + Three.js + TF.js)
├── ⚙️ backend-node/         # Express Gateway (Socket.IO + Redis + Firebase + MongoDB)
├── 🧠 backend-ai/           # FastAPI AI Service (Python + Sensor Fusion + Pose ML)
└── 📊 burnex_tfjs_model/    # Web-optimized TensorFlow.js model artifacts
```

---

<div align="center">
<p>Crafted with ❤️ by the <b>Burn-Ex AI Team</b></p>
</div>
