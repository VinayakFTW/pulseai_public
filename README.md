# PulseAI 🎙️🤖

<div align="center">

**An Intelligent Voice-Activated AI Assistant with Local LLM Integration**

*Your proactive AI companion that understands, learns, and executes*

</div>

---

## 🌟 Overview

PulseAI is a sophisticated voice-activated AI assistant that runs entirely locally on your machine, featuring advanced natural language processing powered by Meta's Llama 3.2 model. Unlike traditional voice assistants that rely on cloud services and compromise your privacy, PulseAI is designed to be a proactive strategic partner that anticipates your needs, automates workflows, and seamlessly integrates with your digital ecosystem—all while keeping your data secure on your own hardware.

This isn't just another voice assistant. PulseAI combines cutting-edge AI technology with practical automation tools to create a truly intelligent companion that learns from your interactions and helps you work smarter, not harder.

---

## ✨ Key Features

### 🎤 Hybrid Speech Recognition
PulseAI features an intelligent speech recognition system that automatically switches between Google Web Speech API when you're online and OpenAI's Whisper model when you're offline. This ensures you always have reliable voice recognition regardless of your internet connectivity.

### 🧠 Local LLM Processing
Privacy is paramount. PulseAI uses Meta's Llama 3.2 3B Instruct model running entirely on your machine. Your conversations, commands, and data never leave your device. No cloud servers, no data collection, no privacy concerns.

### 🎵 Spotify Integration
Control your music naturally with voice commands. Play specific songs, artists, albums, or even your Liked Songs collection. PulseAI integrates directly with Spotify's API to give you seamless music control without lifting a finger.

### 💬 WhatsApp Automation
Send WhatsApp messages using natural voice commands. Simply tell PulseAI who you want to message and what you want to say, and it handles the rest. Perfect for hands-free messaging while you're busy with other tasks.

### 🔍 Intelligent Web Search
Ask PulseAI to search for anything, and it will intelligently open your browser with relevant search results. The system understands context and can help you find information quickly and efficiently.

### 📸 Screenshot Capture
Need to capture your screen? Just ask. PulseAI takes screenshots on demand and automatically saves them with timestamped filenames for easy organization.

### 🔄 Conversation Memory
PulseAI remembers your conversations across sessions. It maintains context, learns from your interactions, and provides increasingly personalized responses over time. Your conversation history is stored locally and persistently.

### 🌐 Internet-Aware Operation
The system intelligently adapts to your connectivity status, seamlessly switching between online and offline modes. Core AI features work without internet, while online services activate when available.

### 🛠️ Smart Tool Routing System
PulseAI uses advanced command classification to understand your intent and route requests to the appropriate tools. Whether you want to play music, send a message, or have a conversation, the system knows exactly what to do.

---

## 🎯 How It Works

### Wake Word Activation

PulseAI listens for the wake word "wake" to activate. Once activated, it's ready to receive your commands or engage in conversation.

**Example Interaction:**
- You: "wake"
- PulseAI: "Yes?"
- You: "Play my liked songs"
- PulseAI: *Begins playing your Spotify Liked Songs*

### Natural Conversation

PulseAI maintains context across conversations, allowing for natural, flowing dialogue. You can ask follow-up questions, request clarifications, or dive deeper into topics without repeating yourself.

**Example Conversation:**
- You: "What's machine learning?"
- PulseAI: *Provides a detailed explanation of machine learning concepts*
- You: "Give me an example"
- PulseAI: *Continues with a relevant example based on the previous context*

### Available Commands

PulseAI understands a wide variety of commands and can execute them with natural language:

- **Music Control**: "Play Bohemian Rhapsody", "Play my liked songs", "Play some jazz"
- **Messaging**: "Send a message to John saying I'll be late", "WhatsApp Sarah and tell her about the meeting"
- **Productivity**: "Take a screenshot", "Search for Python tutorials", "Open the browser"
- **Conversation**: "What's the weather like?", "Tell me about quantum computing", "How do I cook pasta?"

---

## 🏗️ Technical Architecture

### System Overview

PulseAI is built on a modular architecture that separates concerns and allows for easy extension and maintenance:

**Wake Word Detection Layer**: Constantly listens for the activation phrase using efficient speech recognition engines (Google Web Speech API or Whisper depending on connectivity).

**Command Processing Pipeline**: Once activated, captures and processes your voice input, converting speech to text with high accuracy.

**Tool Routing Intelligence**: Uses Llama 3.2 to classify your intent and determine whether to execute a tool/action or engage in conversational response.

**Execution Layer**: Routes commands to appropriate integrations (Spotify, WhatsApp, system tools) or generates AI-powered conversational responses.

### Core Technologies

**Large Language Model**: Meta's Llama 3.2 3B Instruct model via Hugging Face Transformers provides the AI brain of PulseAI.

**Speech Recognition**: Dual-mode system using Google Web Speech API for online accuracy and OpenAI Whisper Small for offline privacy.

**Text-to-Speech**: Cross-platform pyttsx3 engine for natural voice responses.

**API Integrations**: Spotify Web API for music control and pywhatkit for WhatsApp messaging.

---

## 🛠️ System Requirements

### Hardware Requirements

**Processor**: Multi-core CPU (Intel i5/Ryzen 5 or better recommended)

**Memory**: 8GB RAM minimum, 16GB recommended for optimal performance

**Graphics**: NVIDIA GPU with CUDA support is optional but highly recommended for faster AI inference

**Storage**: At least 10GB of free space for AI models and dependencies

**Audio**: Working microphone and speakers/headphones

### Software Requirements

**Operating System**: Windows 10/11, Linux, or macOS

**Python**: Version 3.8 or higher

**CUDA Toolkit**: Version 11.8 or higher (for GPU acceleration, optional)

**Spotify**: Premium account required for music integration

**Internet Connection**: Required for initial setup and online features (optional for core functionality)

---

## 🔒 Privacy & Security

### Local-First Architecture

All AI processing happens on your machine. Your conversations, voice data, and personal information never leave your device. PulseAI is designed with privacy as a core principle, not an afterthought.

### No Data Collection

Unlike cloud-based assistants, PulseAI doesn't send your data to remote servers for processing. What you say to PulseAI stays on your machine.

### Offline Capability

Core AI features work completely offline. You can have conversations, get information, and control your system without an internet connection.

### Limited External Dependencies

Only Spotify and WhatsApp integrations require external API calls, and these are explicitly user-initiated actions. The AI brain operates independently of external services.

---

## 📋 Project Structure

PulseAI is organized into logical modules that handle specific aspects of functionality:

**Main Application**: The core application file that orchestrates all components and manages the main event loop.

**Brain Module**: Houses the LLM interface, model loading, and tool dispatching logic. This is where the AI decision-making happens.

**Configuration Module**: Contains system prompts, conversation history management, and configuration settings.

**Ear Module**: Handles all speech-related functionality including recognition (listening) and synthesis (speaking).

**Tools Module**: Contains all integration modules including Spotify control, WhatsApp messaging, screenshot capture, web search, and other utility functions.

**Conversation History**: Persistent JSON storage of conversation context that allows PulseAI to remember past interactions.

**Contacts**: User-provided VCF file for WhatsApp contact integration.

---

## 🚀 Getting Started

### Prerequisites

Before you can run PulseAI, you'll need:

- Python 3.8 or higher installed on your system
- A CUDA-compatible GPU (optional but recommended)
- At least 8GB of RAM (16GB recommended)
- A Spotify Premium account for music integration
- Internet connection for initial model download and setup

### Setup Process

Setting up PulseAI involves installing Python dependencies, configuring environment variables for API access, downloading the required AI models, and optionally adding your contacts for WhatsApp integration.

The system will automatically download the Llama 3.2 model on first run, which may take some time depending on your internet connection. Once set up, PulseAI can operate offline for most features.

---

## 🔧 Extensibility

### Adding Custom Tools

PulseAI's architecture is designed to be easily extensible. You can add new tools and integrations by:

1. Defining the tool in the system prompt configuration
2. Implementing the tool function with your desired functionality
3. Adding the tool to the dispatcher routing system

This modular design allows developers to extend PulseAI's capabilities without modifying core functionality.

### Conversation History

All conversations are automatically saved in a structured JSON format that maintains context across sessions. The system stores user queries, AI responses, and system messages in a format that allows for easy retrieval and context management.

---

## 🗺️ Development Roadmap

### Completed Features
- ✅ Multi-language speech recognition support
- ✅ Local LLM integration
- ✅ Spotify music control
- ✅ WhatsApp messaging
- ✅ Persistent conversation memory

### Planned Features
- 📧 Email integration for voice-controlled email management
- 📅 Calendar management and appointment scheduling
- 📁 Intelligent file organization and search
- 🔄 Custom workflow creation and automation
- 📱 Mobile companion app for remote access
- 🔌 Plugin system for community-driven extensions

---

## 🤝 Collaboration & Access

PulseAI is currently a **private project** with restricted access. If you're interested in collaborating on this project or would like to request access for development purposes, please reach out with the following information:

### What to Include in Your Request

**Your Background**: Tell me about your technical expertise, programming experience, and relevant skills.

**Your Capabilities**: What specific areas can you contribute to? (AI/ML, backend development, API integration, UI/UX, testing, documentation, etc.)

**How You Can Help**: Explain what value you can bring to the project. Are you interested in adding new features, improving existing functionality, optimizing performance, or something else?

**Your Motivation**: Why are you interested in PulseAI? What excites you about this project?

### Demo Requests

If you'd like to see a demonstration of PulseAI before requesting access, please mention this in your email. Demos are conducted on a case-by-case basis and require a signed non-disclosure agreement.

### Contact Information

**Email**: vinayak.varshney.dev@gmail.com  
**GitHub**: @VinayakFTW  
**Subject Line**: "PulseAI Collaboration Request" or "PulseAI Demo Request"

Please allow up to 5 business days for a response. I review all requests personally and appreciate your interest in contributing to PulseAI.

---

## 🙏 Acknowledgments

PulseAI wouldn't be possible without these incredible open-source projects and technologies:

- **Meta AI** for developing and releasing Llama 3.2
- **Hugging Face** for the Transformers library and model hosting
- **OpenAI** for the Whisper speech recognition model
- **Spotify** for their comprehensive Web API
- The entire **open-source community** for the countless libraries and tools that make projects like this possible

---

## 📝 License

This project is proprietary software. All rights reserved.

**Copyright © 2025 Vinayak Varshney**

Unauthorized copying, distribution, modification, or use of this software is strictly prohibited. See the [LICENSE.md](LICENSE.md) file for complete terms and conditions.

---

<div align="center">

**⭐ Interested in PulseAI?**

Reach out to discuss collaboration opportunities

*Made with ❤️ and powered by local AI*

</div>