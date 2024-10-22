





















































































































































































































































































































































































































































































































































































































































































































































































































































































































































































































































































































































































---

# **Setting Up and Running Speech Recognition and LLM Application on Raspberry Pi 5**

## **Overview**
This guide explains how to set up and run a voice assistant project on a Raspberry Pi 5 using Python, Vosk for speech recognition, and Ollama for running local LLM models such as `tinydolphin`. It also covers downloading and installing all necessary dependencies, models, and configuring the Raspberry Pi.

---

## **1. Update and Upgrade Raspberry Pi**
Before starting, update your Raspberry Pi to ensure all packages are up to date:
```bash
sudo apt-get update
sudo apt-get upgrade
```

---

## **2. Install Python and Required Tools**

### 2.1 Install Python 3
Ensure Python 3 is installed by running:
```bash
python3 --version
```
If not installed, run:
```bash
sudo apt-get install python3
```

### 2.2 Install `pip` for Python package management
```bash
sudo apt-get install python3-pip
```

---

## **3. Set Up Virtual Environment (Optional but Recommended)**
Set up a virtual environment to keep your dependencies isolated:
```bash
sudo apt-get install python3-venv
python3 -m venv myenv
source myenv/bin/activate
```

Activate the virtual environment every time you work on this project:
```bash
source myenv/bin/activate
```

---

## **4. Install Python Dependencies**
Install the required Python libraries using `pip`:
```bash
pip install sounddevice requests pyttsx3 vosk
```

### Additional system dependencies:
```bash
sudo apt-get install portaudio19-dev espeak libespeak-ng1
```

---

## **5. Install the Ollama Application**

Ollama is used to run local LLM models.

### 5.1 Download and Install Ollama
To install Ollama, follow these steps:
```bash
curl -o ollama.deb https://ollama.com/download/Ollama_RaspberryPi5_arm64.deb
sudo dpkg -i ollama.deb
sudo apt --fix-broken install  # Resolve any missing dependencies
```

Verify that Ollama is installed and running:
```bash
ollama
```

### 5.2 Download the Tinydolphin LLM Model
Download the Tinydolphin model with the following command:
```bash
ollama pull tinydolphin
```

Start the Ollama server on port `11434`:
```bash
ollama serve &
```

---

## **6. Download Vosk Speech Recognition Model**

Vosk is an offline speech recognition engine that requires a language model.

### 6.1 Download Vosk English Model
Download and extract the Vosk English model:
```bash
mkdir -p ~/vosk_models
cd ~/vosk_models
wget https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
unzip vosk-model-small-en-us-0.15.zip
```

---

## **7. Test Audio Input and Output**

Test your microphone and speakers to ensure they work correctly by listing available devices:
```bash
python3 -m sounddevice
```

This will list all audio devices and their respective IDs. Make sure to note the device ID for your microphone.

---

## **8. Configure and Run the Code**

Now that all dependencies and models are set up, you can run the code.

### 8.1 Copy the Code to Raspberry Pi
Ensure that your Python script (`your_script.py`) is copied to the Raspberry Pi.

### 8.2 Run the Code
Run the Python script, specifying the correct input device ID and the path to the Vosk model:
```bash
python3 your_script.py --device 0 --model ~/vosk_models/vosk-model-small-en-us-0.15
```

- **`--device`**: Input device ID (check using `python3 -m sounddevice`).
- **`--model`**: Path to the Vosk model directory.

---

## **9. Set Up OpenAI API (Optional)**

If you plan to use OpenAI's GPT models, ensure you have an API key.

Replace the hardcoded OpenAI API key in your code:
```python
api_key = "sk-Your-OpenAI-API-Key"
```

Alternatively, you can use environment variables to securely store the API key:
```bash
export OPENAI_API_KEY="sk-Your-OpenAI-API-Key"
```

In the code, retrieve the API key using:
```python
import os
api_key = os.getenv("OPENAI_API_KEY")
```

---

## **10. Running the Script on Startup (Optional)**

To run the script on startup, you can create a systemd service:

### 10.1 Create a Systemd Service File
```bash
sudo nano /etc/systemd/system/voice_assistant.service
```

Add the following content to the file:
```ini
[Unit]
Description=Voice Assistant

[Service]
ExecStart=/path/to/myenv/bin/python3 /path/to/your_script.py --device 0 --model /path/to/vosk_models/vosk-model-small-en-us-0.15
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```

### 10.2 Enable and Start the Service
```bash
sudo systemctl enable voice_assistant.service
sudo systemctl start voice_assistant.service
```

The script will now run automatically when the Raspberry Pi boots.

---

## **11. Troubleshooting**
- **Microphone issues**: Ensure the correct input device ID is specified.
- **Vosk Model**: Ensure the model path is correct.
- **Ollama**: Make sure Ollama is running and accessible via `localhost:11434`.

---

## **Conclusion**

You’ve now successfully set up your Raspberry Pi 5 to run a speech recognition and LLM-based voice assistant with Ollama and OpenAI integration. This guide covers everything from installing Python, Ollama, and Vosk to setting up and running the project.

---

