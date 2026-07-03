# -qwen-finetune-assessment

# 🚀 Qwen2.5 Fine-Tuning Project (AI Astrologer Chatbot)

## 📌 Project Overview
This project demonstrates fine-tuning of the **Qwen2.5 language model** using a custom chat dataset to build an AI-based astrologer assistant.  
The model is trained to respond in a conversational, empathetic, and instruction-following manner.

---

## 🎯 Objective
To fine-tune a pre-trained LLM (Qwen2.5) so that it can:
- Understand user emotional queries
- Respond in a safe and supportive tone
- Simulate an AI Vedic astrologer chatbot behavior

---

## 🧠 Model Used
- Model: Qwen2.5 (HuggingFace Transformers)
- Fine-tuning Method: Supervised Fine-Tuning (SFT)
- Framework: HuggingFace Transformers + PyTorch
- GPU: Google Colab (Tesla T4)

---

## 📊 Dataset Details
- Format: JSON chat format
- Structure: System / User / Assistant messages
- Domain: Astrology + emotional support conversations
- Size: 41 training samples

---

## ⚙️ Training Details
- Epochs: 3
- Batch Size: 2
- Learning Rate: 2e-4
- Framework: HuggingFace Trainer API
- Optimization: AdamW

---

## 📉 Training Result
- Initial Loss: ~6.08
- Final Loss: ~1.22
- Model successfully learned conversational patterns

---

## 🧪 Inference Example

**Input:**
User: Mera breakup ho gaya hai, main bahut depressed hoon.

**Output:**
Model generates empathetic and supportive astrology-style responses.

---

## 📁 Project Structure




---

## 🚀 How to Run
1. Open Google Colab
2. Mount Google Drive
3. Load dataset
4. Run training notebook
5. Generate inference using trained model

---

## 🛠️ Libraries Used
- transformers
- datasets
- torch
- peft (LoRA)
- accelerate

---

## 👩‍💻 Author
Urvashi Soni  
B.Tech CSE (AI & ML) Student  

---

## 📌 Note
This project is for educational and internship assessment purposes only.
