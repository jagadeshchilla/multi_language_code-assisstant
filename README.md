# Multi-Language Code Assistant

A web-based code teaching assistant powered by CodeLlama and Ollama, providing interactive coding help through a clean Gradio interface.

## Features

- **Interactive Code Teaching**: Get instant responses to coding questions
- **Multi-Language Support**: Works with various programming languages
- **Web Interface**: Clean and user-friendly Gradio-based UI
- **Local AI Model**: Uses Ollama with CodeLlama for privacy and performance
- **Conversation History**: Maintains context throughout your coding session

## Prerequisites

- Python 3.7+
- Ollama installed and running locally
- CodeLlama model pulled in Ollama

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd multi_language_code_assistant
```

2. Create a virtual environment:
```bash
python -m venv venv
```

3. Activate the virtual environment:
```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Set up Ollama:
```bash
# Install Ollama (if not already installed)
# Visit https://ollama.ai for installation instructions

# Pull the CodeLlama model
ollama pull codellama
```

6. Create the model file:
```bash
# The modelfile is already included in the repository
# You can customize it if needed
```

## Usage

1. Start Ollama (if not already running):
```bash
ollama serve
```

2. Create your custom model:
```bash
ollama create codeguru -f modelfile
```

3. Run the application:
```bash
python app.py
```

4. Open your web browser and navigate to the URL shown in the terminal (typically `http://localhost:7860`)

5. Start asking coding questions in the text box!

## Configuration

The application connects to Ollama running on `localhost:11434`. If your Ollama instance runs on a different port, modify the `url` variable in `app.py`.

## Model Customization

You can customize the AI assistant's behavior by editing the `modelfile`. The current configuration sets up "CodeGuru" as a code teaching assistant.

