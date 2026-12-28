Reflex 2 x Frame Gen — Crimson Desert
Lower perceived latency. Smoother camera movement. A more responsive experience.

Developed by alucardDLL
Overview
DLSS Frame Generation delivers significantly higher frame rates, but the additional visual fluidity does not always translate into equally responsive camera movement.

Reflex 2 x Frame Gen is a custom low-latency modification designed specifically for Crimson Desert. It combines late-stage camera reprojection, adaptive mouse input processing and FrameWarp technology to reduce the perceived delay between mouse movement and the displayed image.

The goal is simple. Enjoy the visual smoothness of Frame Generation while bringing camera responsiveness closer to the experience of playing without it.
Key Features

<img width="137" height="28" alt="image" src="https://github.com/user-attachments/assets/980b322b-a4dd-4b2f-88b8-bc4001b0f628" /> <img width="210" height="28" alt="image" src="https://github.com/user-attachments/assets/ad47446e-a191-4d49-8e32-39593cb3170a" />  <img width="118" height="28" alt="image" src="https://github.com/user-attachments/assets/9a2407ac-2c09-4c7b-a93b-d543cd29c40e" /> <img width="125" height="28" alt="image" src="https://github.com/user-attachments/assets/405a0f61-270e-4aea-84bd-b6bd365fdaf1" />

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/a060c492-da13-46f3-9ba3-440364ba3b06" />


⚡ Low-Latency Camera Response
- Late-stage mouse input sampling
- Independent mouse input processing
- Adaptive motion prediction
- Direction reversal detection
- Dynamic prediction confidence
- Automatic overshoot prevention

🎯 FrameWarp Integration
- NVIDIA Latewarp backend
- Custom DirectX 12 reprojection
- Generated frame-aware camera correction
- Subpixel motion reconstruction
- Native DLSS Frame Generation compatibility

🖼️ Image Stability
- Adaptive edge protection
- Character stabilization
- HUD and minimap protection
- Diagonal motion correction
- Reduced geometric distortion
- Improved detail preservation during camera movement

🚀 Performance Optimized
- No built-in benchmarking overhead
- No telemetry or diagnostic recording by CDWarp
- No additional frame buffering by the correction algorithm
- Lightweight GPU processing
- ReShade-free integration

How It Works
The game renders a frame using camera information sampled during the rendering process. By the time that frame is ready for presentation, the mouse may have already moved further.

FrameWarp uses more recent mouse movement to update the displayed camera perspective before presentation.

This helps reduce perceived camera latency while retaining the benefits of DLSS Frame Generation.

Requirements
- Crimson Desert
- Windows x64
- DirectX 12
- Compatible NVIDIA GeForce RTX GPU
- Native DLSS Frame Generation support
- Microsoft Visual C++ x64 Runtime

Installation
1. Download the latest release.
2. Extract the archive.
3. Run Setup_EN.bat or Setup_TR.bat.
4. Select Steam or Epic Games.
5. Launch Crimson Desert.
6. Enable DLSS Frame Generation.
7. Press Insert and open the FrameWarp tab.

Controls
Key	Function
Insert	Open OptiScaler menu
F10	Enable or disable FrameWarp
Recommended Settings
Setting	Recommended
FrameWarp	Enabled
Subpixel Motion	Enabled
HUD Protection	Standard
DLSS Frame Generation	Enabled
OptiScaler FG Input	NoFG
OptiScaler FG Output	NoFG
Uninstallation
Close the game and run Uninstall.bat.

Known Limitations
Minor visual distortion may occur around nearby objects, screen boundaries and HUD elements during rapid camera movements.

FrameWarp primarily improves perceived camera responsiveness. It does not accelerate game simulation or eliminate every source of input latency.
Disclaimer
This is an independent community-developed modification inspired by NVIDIA Reflex 2 Frame Warp technology.

It is not an official NVIDIA Reflex 2 game integration and is not affiliated with or endorsed by NVIDIA, Pearl Abyss or OptiScaler.
License
Copyright © 2026 alucardDLL

The original CDWarp components are distributed under the MIT License. Third-party components remain subject to their respective licenses.
