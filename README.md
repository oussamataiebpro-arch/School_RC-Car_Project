# 🏎️ NITRO: ESP32 Remote-Controlled Car

![ESP32](https://img.shields.io/badge/ESP32-ESP--NOW-red)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00979D)
![Three.js](https://img.shields.io/badge/Three.js-3D%20Web-black)
![SQLite](https://img.shields.io/badge/SQLite-WebAssembly-003B57)

A radio-controlled car **and its custom controller**, built from scratch around two ESP32 boards that talk directly to each other, no router needed. An engineering school group project at ESIEE-IT (2026–2027).

**[🎮 Live demo](https://oussamataiebpro-arch.github.io/School_RC-Car_Project/)** · **[📊 Presentation (PDF)](presentation/NITRO-presentation.pdf)** · **[🎬 Car video](media/voiture.mp4)**

![The controller driving the car](media/demo.jpg)

## ✨ Highlights

- 📡 **Direct ESP32-to-ESP32 link** with ESP-NOW, 20 commands per second
- 🕹️ **Custom controller** with two joysticks and a 20×4 LCD showing steering and throttle
- 🌐 **3D web arena** that mirrors or drives the real car over USB or Bluetooth
- 📶 **Live telemetry**: signal strength (RSSI), latency and packet loss
- 🗄️ **SQLite database in the browser** that logs every driving session

## 🔧 How it works

```mermaid
flowchart LR
    J[🕹️ Joysticks] --> C[Controller ESP32]
    W[🌐 Website] <-->|USB / Bluetooth| C
    C <-->|ESP-NOW| V[Car ESP32]
    V --> S[Steering servo]
    V --> H[L298N H-bridge] --> M[Rear motor]
```

**Power:** a 7.4 V battery feeds the motor through the L298N, while a buck converter supplies 5 V to the ESP32 and the servo.

## 📸 Gallery

| Car | Controller | Soldering |
|:---:|:---:|:---:|
| ![Car](media/voiture.jpg) | ![Controller](media/manette.jpg) | ![Soldering](media/soudures.jpg) |

## 📁 Project structure

```
arduino/        car and controller firmware
index.html      3D web arena
course.html     Grand Prix mode
db.js           SQLite database and dashboard
vendor/         sql.js (SQLite in WebAssembly)
data/           project task list
media/          photos and videos
presentation/   slides (PDF and PowerPoint)
```

## 🚀 Getting started

**Website**

```bash
python -m http.server
```

Then open http://localhost:8000.

**Hardware**

1. Flash `arduino/voiture_nitro_telemetrie` to the car's ESP32.
2. Put the car's MAC address in the controller code.
3. Flash `arduino/manette_nitro_telemetrie` to the controller (Partition Scheme: **Huge APP**).

## 👥 Team

Aymen Ellili · Mohamed Ouais Hamdi · Eya Moalla · Oussama Taieb

---

Repository maintained by **[Oussama TAIEB](https://github.com/oussamataiebpro-arch)**, engineering student.
