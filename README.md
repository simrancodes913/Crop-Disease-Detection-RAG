# 🌾 CropCare AI
### AI-Powered Crop Disease Detection & Treatment Recommendation using CNN + RAG

An intelligent web application that detects diseases in corn and grape leaves using Deep Learning and provides AI-powered prevention and treatment recommendations through Retrieval-Augmented Generation (RAG).

---

## 📌 Project Overview

CropCare AI combines **Computer Vision** and **Generative AI** to help farmers identify crop diseases from leaf images and receive reliable recommendations.

The system uses:

- 🌿 EfficientNet-B0 for crop disease classification
- 🤖 Retrieval-Augmented Generation (RAG)
- 📚 FAISS Vector Database
- 🤗 Hugging Face Embeddings
- 🌐 Streamlit Web Application

---

## ✨ Features

- 🍃 Corn Leaf Disease Detection
- 🍇 Grape Leaf Disease Detection
- 🤖 AI-powered disease prevention recommendations
- 💊 Suggested treatment methods
- 🧪 Recommended fungicides
- 🌐 Interactive Streamlit interface

---

## 🏗 Project Architecture

```text
          Leaf Image
               │
               ▼
     EfficientNet-B0 Model
               │
               ▼
      Disease Prediction
               │
               ▼
     FAISS Vector Database
               │
               ▼
      RAG Retrieval Pipeline
               │
               ▼
 AI-generated Prevention &
 Treatment Recommendation
```

---

## 🛠 Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Deep Learning | TensorFlow, Keras |
| Computer Vision | OpenCV |
| RAG | LangChain, FAISS |
| Embeddings | Hugging Face Transformers |
| Web Framework | Streamlit |
| Version Control | Git, GitHub |

---



## 📊 Dataset

The project was trained using publicly available crop disease datasets.

### Corn Classes

- Healthy
- Common Rust
- Cercospora Leaf Spot
- Northern Leaf Blight

### Grape Classes

- Healthy
- Black Rot
- Esca
- Leaf Blight

**Total Images:** 8000+

---

## 📈 Model Performance

| Model | Validation Accuracy |
|--------|--------------------:|
| EfficientNet-B0 | **96.29%** |

---


## 📚 Documentation

- 📄 Final Project Report → `docs/Final_Report.pdf`
- 📑 Project Presentation → `docs/Presentation.pdf`

---

## 🔮 Future Scope

- Support additional crop species
- Mobile application
- Multilingual recommendations
- Cloud deployment
- Real-time disease detection

---
