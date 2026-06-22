# Godot 4 Simple FPS Controller

A lightweight and easy-to-use first-person controller for Godot 4 using `CharacterBody3D`.

This project provides a clean starting point for FPS games with basic movement, mouse look, jumping, and gravity.

---

## 🎮 Features

- WASD movement
- Mouse look (FPS style camera control)
- Jumping with gravity
- Smooth directional movement
- Mouse capture / release (Escape key)
- Simple and easy-to-expand structure

---

## 🧱 Scene Setup

Your player scene should look like this:
Player (CharacterBody3D)
├── Head (Node3D)
│ └── Camera3D
├── CollisionShape3D

Author Ninnie Johansson <3



🚀 Getting Started
Clone or download the project
Open in Godot 4.x
Set up Input Map actions
Run the scene
Move with WASD + mouse
🔧 Customization

You can easily tweak:
speed → movement speed
jump_velocity → jump height
mouse_sensitivity → camera speed

📌 Future Improvements (optional)
Sprint system
Crouch / slide movement
Head bobbing
Weapon system
Footstep sounds
Controller support
