# 📝 AI-Powered Paraphrasing Tool

An AI-powered paraphrasing tool built with **Python** and **Hugging Face Transformers**.  
This application takes input text, generates paraphrased versions using a transformer model, and evaluates them with BLEU/ROUGE metrics. It also integrates grammar and fluency checking for polished outputs.

---

## 🚀 Features
- Paraphrasing with transformer models (T5-based paraphraser).
- Multiple paraphrase candidates using sampling (`top-k`, `top-p`).
- Grammar and spelling correction via **LanguageTool**.
- Evaluation metrics:
  - **BLEU** (measures word overlap)
  - **ROUGE** (measures recall and similarity)
- Console-based interaction (no GUI/web interface).

---

## 🛠️ Technologies Used
- **Python 3.8+**
- **PyTorch** (backend for Hugging Face models)
- **Transformers** (Hugging Face library)
- **NLTK** (BLEU score calculation)
- **ROUGE-score** (ROUGE metrics)
- **language-tool-python** (grammar correction)

---

## 📦 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/yourusername/paraphrasing-tool.git
cd paraphrasing-tool
pip install -r requirements.txt