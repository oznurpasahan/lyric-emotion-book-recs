# 🎧 Lyric → Emotion/Theme → Book Recs

This project is a creative application that bridges **music and literature**.  
It extracts **song lyrics** from an MP3 file, analyzes their **emotion and theme** using AI,  
and recommends **books** that reflect the same emotional tone.  

---

## 🚀 Features
- 🎵 **Whisper** for MP3 → Lyric transcription  
- 🤖 **Flan-T5** for emotion & theme analysis  
- 📚 Book recommendations from a CSV dataset  
- 🌐 User-friendly **Gradio interface**  
- ⚡ Automatic GPU acceleration if CUDA is available  

---

## 📂 Project Structure
```bash
├── sarkır.py          # Main project file (application flow)
├── requirements.txt   # Required libraries
├── books.csv          # Book recommendation dataset
├── README.md          # Project documentation
└── .gitignore         # (optional) ignore unnecessary files
```

---

## ⚙️ Installation
1. Clone this repository:
```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. (Optional) If you have CUDA support, **PyTorch** will automatically use GPU.  

---

## ▶️ Usage
```bash
python sarkır.py
```

- Once started, the Gradio interface will open in your browser.  
- You can either **upload an MP3 file** or **paste lyrics manually**.  
- The system will clean the lyrics, perform **emotion & theme analysis**, and recommend relevant **books**.  

---

## 📊 Technologies Used
- **Python 3.9+**  
- [OpenAI Whisper](https://github.com/openai/whisper)  
- [Transformers (Hugging Face)](https://huggingface.co/transformers/)  
- [Torch](https://pytorch.org/)  
- [Gradio](https://www.gradio.app/)  
- **Pandas** (for CSV data handling)  

---

## 📌 Notes
- `books.csv` is required. Book recommendations are generated from this dataset.  
- The app works with both MP3 input and manual text input.  
- Analysis results are presented in the format: **Emotion: ...; Theme: ...**  
- Use `requirements.txt` for quick environment setup.  

---

## 📝 License
This project is released under the MIT License.  
You are free to use, modify, and share it.  

---

👩‍💻 Developer: Öznur  
