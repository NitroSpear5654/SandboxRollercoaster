# 🎢 Apex Coaster Tycoon 3D

A browser-based 3D theme park sandbox and rollercoaster builder built in a single lightweight HTML file (< 10 KB) using **Three.js** and the **Web Audio API**.

![HTML5](https://shields.io)
![JavaScript](https://shields.io)
![Three.js](https://shields.io)

## ✨ Features

### 🏗️ 3D Track Sandbox & Physics
* **Spline Coaster Builder:** Click anywhere on the terrain to place track nodes, drag nodes to reposition them on the X/Z plane, or hold **Shift + Drag** to adjust elevation.
* **True 3D Inversions:** Inject full 360° **Vertical Loops** and **Corkscrews** using parallel-transport framing so trains and cameras flip completely upside-down without gimbal lock.
* **Real-Time Energy Physics:** Speed dynamically scales with gravitational potential energy on drops, chain-lift climbs, and aerodynamic drag.
* **3 Camera Perspectives:** Cycle between **Orbit**, **Chase**, and **First-Person POV** cameras.

### 💰 Theme Park Tycoon & Economy
* **Animated Park World:** Features a rotating Ferris wheel, a cyclic drop tower, a scenic lake, day/night lighting modes, and walking park guests.
* **Live Ride Ratings:** Automatically calculates **Excitement** and overall **Park Rating** based on track height, inversions, length, and guest count.
* **Revenue & Pricing:** Set your own ride ticket price ($2–$40) to earn cash every time the train completes a lap and boards new guests.

### 💾 3-Slot Save System & 6-Digit Share Codes
* **Persistent Save Slots:** Manage up to 3 independent parks saved automatically to browser `localStorage`.
* **Unique 6-Digit Save Codes:** Every created park generates a unique 6-digit code that can be copied and imported into any slot (with overwrite confirmation).
* **Custom Naming & Safe Deletion:** Name your park/ride directly on the save card, protected by a two-step confirmation requiring you to type the ride's exact name before deletion.

## 🚀 Getting Started

### Play Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com
