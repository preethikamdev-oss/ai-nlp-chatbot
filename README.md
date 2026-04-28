# 🤖 AI NLP Chatbot

An NLP-based chatbot built on a **fully connected neural network** using **TensorFlow** and **TFLearn**. Supports both **text GUI** and **voice recognition** modes.

![GUI Screenshot](img/gui.png)

---

## 🚀 Features

- **Intent Classification** – Neural network classifies user input into intents
- **NLP Preprocessing** – Tokenization & stemming using NLTK Lancaster Stemmer
- **Text GUI** – Clean Tkinter-based chat interface
- **Voice Bot** – Voice recognition support via PyAudio
- **Custom Dataset** – Easily extend `dataset/dataset.json` with new intents

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| TensorFlow | Deep learning backend |
| TFLearn | High-level neural network API |
| NLTK | Tokenization & stemming |
| Tkinter | GUI interface |
| PyAudio | Voice input |

---

## 📁 Project Structure

```
ai-nlp-chatbot/
├── dataset/
│   └── dataset.json        # Intents, patterns, and responses
├── models/                 # Saved trained model weights
├── img/
│   ├── bot.png             # Bot avatar
│   └── gui.png             # GUI screenshot
├── chatbot.py              # Core chatbot logic
├── trainModel.py           # Train the neural network
├── textChatbot.py          # Text-based GUI chatbot
├── voiceBot.py             # Voice-based chatbot
├── gui.py                  # GUI components
├── requirements.txt        # Python dependencies
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/preethikamdev-oss/ai-nlp-chatbot.git
cd ai-nlp-chatbot
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install PyAudio (for voice bot)

**Windows:**
```bash
pip install pipwin
pipwin install pyaudio
```

**Ubuntu/Linux:**
```bash
sudo apt-get install python3-pyaudio
```

---

## 🏃 Running the Chatbot

### Step 1: Train the model (first time only)

```bash
python trainModel.py
```

This trains the neural network and saves the model in the `models/` folder.

### Step 2: Run text chatbot (GUI)

```bash
python textChatbot.py
```

### Step 3: Run voice chatbot (optional)

```bash
python voiceBot.py
```

---

## 📊 Dataset Format (`dataset/dataset.json`)

```json
{
  "intents": [
    {
      "tag": "greeting",
      "patterns": ["Hi", "Hello", "Hey there"],
      "responses": ["Hello!", "Hi there!", "Hey! How can I help?"]
    }
  ]
}
```

Add your own intents by editing this file, then re-run `trainModel.py`.

---

## 🔮 Future Enhancements

- [ ] Upgrade to TensorFlow 2.x native API
- [ ] Add transformer-based models (BERT/GPT)
- [ ] Web interface using Flask or Streamlit
- [ ] Multi-language support

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
