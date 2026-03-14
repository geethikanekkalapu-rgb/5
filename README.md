# Code Analyzer Chatbot

## Project Overview

This project is a **Code Analyzer Chatbot** that helps analyze code snippets and provide explanations, possible issues, and improvement suggestions.
The application uses a **Large Language Model (LLM)** with a **LangGraph workflow** to process user-submitted code and generate structured analysis.

Users can paste a code snippet in the interface, and the system analyzes it to identify syntax issues, logic problems, and best practice recommendations.

---

## Features

* Analyze code snippets pasted by the user
* Identify potential syntax or logic issues
* Provide step-by-step explanations
* Suggest improvements for readability and performance
* Uses a tool-based reasoning agent
* Interactive web interface built with Streamlit
* Maintains conversation history

---

## Technologies Used

* Python
* Streamlit
* LangChain
* LangGraph
* Groq LLM

---

## Project Architecture

The application follows a **LangGraph workflow** to analyze the code.

### 1. User Input

The user pastes a code snippet into the Streamlit text area.

### 2. Context Creation

A helper function analyzes the code snippet and prepares contextual information about the input.

### 3. Prompt Generation

A structured prompt is created that instructs the language model to:

* analyze the code
* identify issues
* explain reasoning step by step

### 4. Tool-Based Agent

A tool is defined to guide the agent on how to properly analyze code by focusing on:

* syntax
* logic errors
* performance
* readability
* best practices

### 5. Response Generation

The LangGraph workflow sends the prompt to the language model, which generates the final analysis.

### 6. Output Display

The Streamlit interface displays:

* the original code snippet
* the generated analysis
* conversation history

---

## Project Structure

```
project-folder
│
├── app.py / code_analyzer.py   # Main Streamlit application
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

---

## Installation

### Clone the repository

```
git clone https://github.com/your-username/code-analyzer-chatbot.git
cd code-analyzer-chatbot
```

### Install dependencies

```
pip install -r requirements.txt
```

### Set Groq API Key

Windows:

```
set GROQ_API_KEY=your_api_key_here
```

Linux / Mac:

```
export GROQ_API_KEY=your_api_key_here
```

---

## Run the Application

```
streamlit run app.py
```

Then open the browser at:

```
http://localhost:8501
```

---

## How to Use

1. Paste your code snippet in the text area.
2. The system analyzes the code using the language model.
3. The chatbot returns a detailed explanation and suggestions for improvement.
4. Previous analyses are stored in the conversation history.
