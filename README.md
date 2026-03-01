# n8n 3D Product Render Automation

An automated video generation pipeline that transforms static product photos into cinematic 180-degree rotating 3D-style showcases.

## 🚀 Overview
This workflow takes multiple photos of a product and uses the "Kling" generative video model via PiAPI to create a professional 5-second studio presentation. It handles everything from image hosting to complex prompt engineering.

## ✨ Features
- **Auto-Hosting**: Uploads user-submitted images to **imgbb** to generate public URLs required for video APIs.
- **High-Fidelity Rendering**: Utilizes the **Kling model (v1.6)** via PiAPI to generate "Pro" mode 16:9 videos.
- **Cinematic Motion**: Automates a 180-degree rotation with professional studio lighting and smooth camera motion.
- **Advanced Quality Control**: Employs a massive negative prompt to eliminate artifacts like warped text, flickering, or inconsistent lighting.
- **Status Monitoring**: Includes a polling mechanism to check task status and retrieve the final video URL once generation is complete.

## 🛠️ Requirements
- **n8n** (v1.0+)
- **PiAPI Key** (for Kling video generation)
- **imgbb API Key** (for image hosting)

## 📝 Setup
1. Import `3D Render v2.0.json` into n8n.
2. Enter your **PiAPI** key in the HTTP Request header parameters.
3. Enter your **imgbb** API key in the Photo URL upload nodes.
4. Use the n8n form to upload up to 4 angles of your product to start the render.
