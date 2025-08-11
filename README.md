# 🤖 AI-Powered Custom Chatbot with LangChain & Hugging Face

An intelligent **document-aware chatbot** built using **LangChain**, **Hugging Face Transformers**, **Chroma Vector Database**, and **Gradio UI**, designed to handle conversational memory, dynamic context switching, and real-time document-based Q&A.

---

## 🌟 Features

- **LLM Integration**: Harnesses Hugging Face models for natural language understanding.
- **Vector Search**: Uses **ChromaDB** with **HuggingFaceEmbeddings** for semantic retrieval.
- **Multi-Format Document Loader**: Supports `.txt`, `.pdf`, and more.
- **Advanced Memory Types**:
  - `ConversationBufferMemory` – Stores complete history.
  - `ConversationSummaryMemory` – Summarizes past messages for long chats.
  - `ConversationWindowMemory` – Keeps recent message window for context.
- **Error Handling**: Built-in stability with `chat_bot_with_error_handling`.
- **Interactive UI**: User-friendly **Gradio** interface.
- **Customizable**: Easily extendable for domain-specific knowledge.

---

## 🛠️ Tech Stack

- **Programming Language**: Python
- **Frameworks**: LangChain, Gradio
- **LLMs**: Hugging Face Transformers
- **Database**: Chroma Vector Store
- **Embeddings**: HuggingFaceEmbeddings

---

## 📂 Project Structure

├── chatbot.py # Main chatbot implementation
├── requirements.txt # Required Python libraries
├── README.md # Project documentation
├── data/ # Sample documents for testing
└── notebook/Chatbot.ipynb # Development & experimentation notebook

---


---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/sourav-003/Chatbot.git
cd Chatbot
```

---

# 🗨️ AI Chatbot with Contextual Memory

An advanced chatbot built with LangChain, Chroma Vector DB, Hugging Face models, and Gradio — capable of storing conversation history, retrieving relevant context, and generating human-like responses.

🔗 **Live Demo:** [Hugging Face Space](https://huggingface.co/spaces/Sourav-003/my-chatbot-space)  
💻 **GitHub Repo:** [Chatbot](https://github.com/sourav-003/Chatbot)


---

## 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

---

## 🚀 Run & Usage

### 3️⃣ Run Locally
```bash
python chatbot.py
```

---

### 4️⃣ Try the Hugging Face Space
Live Demo: [https://huggingface.co/spaces/Sourav-003/my-chatbot-space](https://huggingface.co/spaces/Sourav-003/my-chatbot-space)

---

## 💡 How It Works
1. **Document Loading** – Upload files using `TextLoader` or other loaders.  
2. **Embedding Generation** – Documents are embedded using `HuggingFaceEmbeddings`.  
3. **Vector Storage** – Embeddings are stored in **Chroma Vector DB** for fast retrieval.  
4. **Query Processing** – User queries trigger similarity search and LLM reasoning.

---

## 📷 Screenshots

### Chatbot Interface
![LangChain Memory Chatbot Interface](Screenshot%202025-08-11%20230148.png)

---

## 🔮 Future Improvements
- Add support for **multi-modal inputs** (images + text).  
- Implement **authentication** for private spaces.  
- Improve retrieval accuracy using **hybrid search**.  

---

## 🤝 Contributing
Contributions are welcome!  
Feel free to **fork** this repository, create a new branch, and **submit a pull request**.

---

## 📬 Contact

**Sourav Kumar**  

🔗 [LinkedIn](https://www.linkedin.com/in/sourav-kumar-5814341b8)  
💻 [GitHub](https://github.com/sourav-003)  
🖥 [Hugging Face Space](https://huggingface.co/spaces/Sourav-003/my-chatbot-space)


