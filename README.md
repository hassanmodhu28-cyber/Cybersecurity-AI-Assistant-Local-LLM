Overview

This project is an offline AI chatbot for answering cybersecurity questions. It uses a local LLM (Hermes-2-Pro-Mistral-7B) running via Oobabooga WebUI — no internet required. Perfect for learning, testing, and privacy-conscious usage.

Step-by-Step Setup
1️⃣ Download Oobabooga WebUI

Go to the Oobabooga releases page

Download the latest Windows CUDA build (e.g., textgen-portable-3.16-windows-cuda12.4.zip) if you have an NVIDIA GPU.

Extract it to a folder (e.g., C:\AI\oobabooga)

2️⃣ Download the LLM Model

Open the WebUI folder

Run start-webui.bat once to launch the interface

Go to the “Model” tab → Download model

Paste the model path:

NousResearch/Hermes-2-Pro-Mistral-7B-GGUF


Select Hermes-2-Pro-Mistral-7B.Q5_K_M.gguf (4.78 GB) for best performance on 8 GB GPU

3️⃣ Launch the AI Chatbot

If you want to manually start with GPU optimizations, run in CMD:

start-webui.bat --model Hermes-2-Pro-Mistral-7B.Q5_K_M --load-in-4bit --xformers --chat


Open your browser at http://127.0.0.1:7860

4️⃣ Configure System Prompt

Set the system prompt to guide the AI:

You are a cybersecurity expert. Analyze network, malware, and coding questions step by step and give clear answers.

5️⃣ Try a Demo Question

Question:

A USB drive plugged into a company laptop starts creating hidden files and tries to connect to 192.168.1.50 on port 4444.  
1. What is likely happening?  
2. Name one quick action to stop it.


Expected AI Answer:

Likely a malware infection or remote access Trojan (RAT) running from the USB.

Quick action: Unplug the USB and disconnect the laptop from the network, then run antivirus scans.

6️⃣ Notes & Tips

Ensure your GPU has enough VRAM for the model (RTX 3050 Ti works with 4-bit quantization).

Use Python extension / Code Interpreter in WebUI for math or coding questions.

Everything runs offline — your data never leaves your machine.
