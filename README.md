<div align="center">

# 🎓 RAG-Based AI Teaching Assistant

### Ask questions about video lessons and discover the most relevant explanations with timestamps.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Whisper](https://img.shields.io/badge/OpenAI-Whisper-412991)](https://github.com/openai/whisper)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-black)](https://ollama.com/)
[![RAG](https://img.shields.io/badge/Architecture-RAG-blueviolet)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)

**[Explore the repository](https://github.com/Sankethks27/RAG-based-AI-Teaching-Assistant)**

</div>

## 📖 Overview

**RAG-Based AI Teaching Assistant** is a Python project that applies **Retrieval-Augmented Generation (RAG)** to educational video content. It transforms video lectures into searchable, timestamped transcript chunks and uses a local large language model to answer course-related questions using the most relevant excerpts.

The example implementation is designed around a **web development video course**. Instead of searching through entire videos manually, a learner can ask a natural-language question and receive an answer informed by relevant transcript segments, including video names/numbers and time ranges.

> **Project format:** The repository documents the development process in 13 numbered stages. The latest example implementation lives under `13_Building better embeddings from updated chunks/1759242274464-Project-2-RAG-based-ai/`; run its scripts from that directory.

## ✨ Features

- 🎥 **Video-to-audio conversion:** Extracts MP3 audio from course videos using FFmpeg.
- 🗣️ **Speech recognition and translation:** Transcribes Hindi audio into English text with OpenAI Whisper `large-v2` using the `translate` task.
- 🧩 **Timestamped chunks:** Stores transcript segments with video title, video number, start time, and end time.
- 🧠 **Semantic embeddings:** Generates text vectors with Ollama's `bge-m3` model.
- 🔎 **Similarity search:** Uses cosine similarity to retrieve the five most relevant transcript segments.
- 💬 **Context-aware answers:** Supplies retrieved course excerpts to Ollama's `llama3.2` model.
- 📍 **Lecture navigation:** Instructs the model to explain where a topic appears in the course and provide relevant timestamps.
- 💾 **Reusable embeddings:** Persists the preprocessed transcript dataset to `embeddings.joblib`.

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Core processing and question-answering scripts |
| FFmpeg | Extracting audio from video files |
| OpenAI Whisper (`large-v2`) | Audio transcription and translation |
| Ollama | Running local embedding and generation models |
| `bge-m3` | Embedding transcript chunks and user questions |
| `llama3.2` | Generating natural-language answers |
| Pandas / NumPy | Managing transcript metadata and embeddings |
| scikit-learn | Cosine similarity ranking |
| Joblib | Saving and loading the embedding DataFrame |
| Requests | Calling the local Ollama HTTP API |

## ⚙️ How It Works

```mermaid
flowchart TD
    A[Course videos] --> B[FFmpeg: video_to_mp3.py]
    B --> C[Audio files]
    C --> D[Whisper: mp3_to_json.py]
    D --> E[Timestamped transcript JSON]
    E --> F[preprocess_json.py]
    F --> G[Ollama bge-m3 embeddings]
    G --> H[embeddings.joblib]
    I[Student question] --> J[Embed question with bge-m3]
    H --> K[Cosine similarity search]
    J --> K
    K --> L[Top 5 transcript segments]
    L --> M[Prompt with lecture titles and timestamps]
    M --> N[Ollama llama3.2]
    N --> O[Answer with course references]
```

1. **Prepare lectures:** Place course videos in a `videos/` directory.
2. **Extract audio:** `video_to_mp3.py` uses FFmpeg to produce files in `audios/`.
3. **Transcribe and translate:** `mp3_to_json.py` creates JSON documents containing transcript segments and timestamps.
4. **Index the text:** `preprocess_json.py` creates vector embeddings and saves a Pandas DataFrame in `embeddings.joblib`.
5. **Ask a question:** `process_incoming.py` embeds the question and uses cosine similarity to find the **top 5** matching chunks.
6. **Generate an answer:** The script supplies the selected excerpts and their metadata to `llama3.2`, which generates an answer for the learner.

## 📁 Repository Structure

The repository is organized as a series of snapshots illustrating the pipeline's evolution:

```text
RAG-based-AI-Teaching-Assistant/
├── 01_Converting Videos to mp3 for Whisper/
├── 02_Using Whisper to Translate and Transcribe mp3/
├── 03_Writing sample mp3 chunks to a json file/
├── 04_Chunking all video files with Metadata/
├── 05_Video Chunking Progress After 8 Hours/
├── 06_Creating Embeddings for our Video Chunks/
├── 07_Bulk Embeddings & Chunk Loading with Pandas/
├── 08_Pulling top Matching chunks/
├── 09_Using Joblib to save dataframe/
├── 10_Introspecting top results/
├── 11_Getting response from the LLM/
├── 12_Conclusion and Creating a Readme File/
└── 13_Building better embeddings from updated chunks/
    └── 1759242274464-Project-2-RAG-based-ai/
        ├── Readme.md
        ├── video_to_mp3.py
        ├── mp3_to_json.py
        ├── preprocess_json.py
        ├── process_incoming.py
        ├── prompt.txt
        ├── response.txt
        └── jsons/
```

*Note: The folder names above match the repository. The final implementation is nested within the stage 13 folder rather than sitting at the repository root.*

## 🚀 Getting Started

### Prerequisites

- Python 3 and `pip`
- [FFmpeg](https://ffmpeg.org/download.html) installed and accessible from your terminal
- [Ollama](https://ollama.com/download) installed and running locally
- Sufficient storage and compute resources for Whisper `large-v2` and the local Ollama models
- Your own course video files (the scripts expect specific filename conventions described below)

### 1. Clone the Repository

```bash
git clone https://github.com/Sankethks27/RAG-based-AI-Teaching-Assistant.git
cd RAG-based-AI-Teaching-Assistant
cd "13_Building better embeddings from updated chunks/1759242274464-Project-2-RAG-based-ai"
```

### 2. Set Up Python Dependencies

Create and activate a virtual environment:

```bash
python -m venv .venv
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies used by the code:

```bash
pip install openai-whisper pandas numpy scikit-learn joblib requests
```

> The repository does not currently provide a root-level `requirements.txt`. The installation command above reflects imports in the final scripts. Whisper may require additional platform-specific dependencies.

### 3. Download the Ollama Models

```bash
ollama pull bge-m3
ollama pull llama3.2
```

Start or confirm the Ollama service is running. The scripts use the default local API at `http://localhost:11434`.

### 4. Prepare the Input Folders

From the **final implementation directory**, create the required directories if they do not exist:

```bash
mkdir -p videos audios jsons
```

On Windows, create `videos`, `audios`, and `jsons` using File Explorer if preferred.

Copy your lecture videos into `videos/`.

**Important:** `video_to_mp3.py` expects names containing ` #<lesson number>` and a ` ｜ ` separator (full-width vertical bar), based on the original course naming scheme. For instance, a filename shaped like:

```text
Lecture #1 [Introduction] ｜ Topic.mp4
```

will be parsed according to those delimiters. If your files have different names, modify the filename parsing in `video_to_mp3.py` before running it. Similarly, `mp3_to_json.py` splits generated MP3 filenames at underscores to identify the lesson number and title.

### 5. Convert Videos into MP3 Files

```bash
python video_to_mp3.py
```

This produces MP3 files in the `audios/` folder.

### 6. Transcribe the Lectures

```bash
python mp3_to_json.py
```

The provided script loads Whisper `large-v2`, assumes the source speech is **Hindi** (`language="hi"`), and sets `task="translate"` to produce English text. If your lectures are in another language, adjust the Whisper language/task settings.

Outputs are saved as JSON in `jsons/`, containing fields such as `number`, `title`, `start`, `end`, and `text` for each segment.

### 7. Generate and Save Embeddings

```bash
python preprocess_json.py
```

This script uses Ollama's `bge-m3` embedding model, creates a DataFrame of transcript chunks, and writes:

```text
embeddings.joblib
```

You only need to regenerate the file when your source transcripts or indexing logic change.

### 8. Ask Questions

```bash
python process_incoming.py
```

When prompted:

```text
Ask a Question: Where is HTML concluded in this course?
```

The assistant searches for relevant chunks and generates an answer with lecture context and timestamps. It also writes the generated prompt and response to `prompt.txt` and `response.txt`.

## 💡 Example Use Case

**Question:** “Where is HTML concluded in this course?”

The repository's included example retrieves references to **Video 13: “Entities, Code tag and more on HTML”**, alongside other relevant lessons. The generated response highlights course videos containing related content, making it easier to navigate to the appropriate point in the material.

The assistant is explicitly prompted to answer **course-related questions** and decline unrelated topics. Because the answer is produced by an LLM, always verify exact references against the retrieved transcript when accuracy is important.

## 🧪 Implementation Notes

- The project currently operates through **Python command-line scripts**; the repository does not include a verified web-chat interface.
- Similarity search currently scans stored vectors using `scikit-learn` cosine similarity rather than an external vector database.
- `process_incoming.py` uses **five** retrieved transcript chunks for context.
- The example indexing and generation scripts call the **local Ollama REST API** (`/api/embed` and `/api/generate`).
- Some scripts assume existing input directories and specific file names. Follow the preparation steps and adapt the paths to your own dataset.
- The development stages contain intermediate snapshots; use the stage 13 implementation as the starting point for reproducing the final workflow.

## 🔮 Possible Future Improvements

These are ideas for future development, **not features claimed to exist today**:

- Add a Streamlit or Gradio chat interface.
- Make ingestion support a wider range of filenames and languages.
- Link timestamps directly to playable course videos.
- Add automated tests and a pinned dependency file.
- Add batch indexing, incremental updates, and configurable retrieval settings.
- Evaluate answer quality and implement stronger evidence-grounded citations.

## 🤝 Contributing

Contributions and suggestions are welcome. Open an [issue](https://github.com/Sankethks27/RAG-based-AI-Teaching-Assistant/issues) to discuss a bug or improvement, or submit a pull request with your proposed changes.

## 👨‍💻 Author

**[Sankethks27](https://github.com/Sankethks27)**

## 📄 License

No license file was found at the repository root during review. Add a `LICENSE` file if you want to specify how others may use or redistribute this project.

---

<div align="center">

**Built to make educational videos easier to search, revisit, and learn from.**

⭐ If you find this project useful, consider starring the repository!

</div>

## 🤝🏿 **Contributing**

This portfolio represents my personal learning journey through the IBM Data Science Professional Certificate. While this is primarily a showcase of my work, I welcome discussions, feedback, and collaborations on data science projects.

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
