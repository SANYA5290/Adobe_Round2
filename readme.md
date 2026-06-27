# PDF Structure Extractor using Tiny LLM

## Project Overview

The **PDF Structure Extractor** is a tool that analyzes PDF documents and automatically identifies headings, subheadings, and body text using a lightweight **Tiny LLM (~60 MB)**. Since the model supports a maximum input size of **1024 tokens**, large PDF files are automatically divided into smaller chunks before processing.

The extracted content is organized into a structured **JSON** format, and a well-formatted output PDF is generated.

---

## Project Structure

### 📁 uploads/

Stores the PDF files uploaded by users.

### 📄 index.js

Main Node.js backend file responsible for handling file uploads and coordinating the PDF processing workflow.

### 📄 processpdf.js

Extracts text from PDFs, splits large documents into manageable chunks, and prepares the data for the Tiny LLM.

### 📁 frontend/ (React + Vite)

* **public/** – Static assets
* **src/** – React components and application logic
* **package.json** – Frontend dependencies and scripts

### 📁 llm-server/ (FastAPI)

* **main.py** – API endpoints for processing text using the Tiny LLM
* **download_model.py** – Downloads and initializes the Tiny LLM
* **requirements.txt** – Python dependencies

### 📄 .gitignore

Specifies files and folders to exclude from version control.

### 📄 README.md

Project documentation.

---

## Features

* Upload PDF files through a user-friendly interface.
* Automatically split large PDFs into approximately **500-word chunks**.
* Extract headings, subheadings, and body text using a Tiny LLM.
* Generate structured JSON output.
* Create a formatted output PDF.
* Fast and lightweight processing.

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/pdf-structure-extractor.git
cd pdf-structure-extractor
```

### 2. Set Up the Python Environment

```bash
cd llm-server
python -m venv venv
```

Activate the virtual environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Install Node.js Dependencies

Run the following command in both the project root and the `frontend` folder:

```bash
npm install
```

---

## Running the Application

### Start the Node.js Backend

```bash
node index.js
```

### Start the FastAPI LLM Server

```bash
cd llm-server
uvicorn main:app --host 127.0.0.1 --port 8000
```

### Start the Frontend

```bash
cd frontend
npm run dev
```

---

## How to Use

1. Open the application at **http://localhost:5173**.
2. Upload a PDF document.
3. Wait while the document is processed.
4. View the extracted JSON structure.
5. Download the generated structured PDF.

---

## Important Notes

* Tiny LLM supports a maximum input of **1024 tokens**.
* Large PDFs are automatically divided into **~500-word chunks** for efficient processing.
* Python, pip, and a virtual environment are required.
* Run `npm install` in every directory that contains a `package.json` file before starting the application.
