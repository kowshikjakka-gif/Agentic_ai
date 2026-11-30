# Sweet Crumbs Home Bakery Assistant (LangChain & Groq)

This project demonstrates how to build a customer service assistant for **Sweet Crumbs Home Bakery** using `langchain_groq` and Groq's fast inference API, along with a prompt-injection detection check using Meta's Llama Prompt Guard.

## Features

- **System-Prompted Bakery Assistant**: Uses `llama-3.1-8b-instant` via `ChatGroq` to answer customer inquiries while strictly adhering to bakery policies (24-hour notice, eggless options, no guaranteed delivery times, and responses under 60 words).
- **Prompt Injection Detection**: Integrates `meta-llama/llama-prompt-guard-2-22m` via the native `groq` SDK to score incoming prompts for potential jailbreak or instruction-override attempts.

## Prerequisites

- Python 3.10+
- A [Groq API Key](https://console.groq.com/)

## Installation

Install the required dependencies:

```bash
pip install langchain_groq groq
```

## Setup & Configuration

1. Obtain an API key from the Groq Console.
2. Set your API key as an environment variable (or add it to **Google Colab Secrets** under the name `GROQ_API_KEY`):

```python
import os
os.environ["GROQ_API_KEY"] = "your_groq_api_key_here"
```

*(Note: Ensure you replace any hardcoded secret names in `os.environ` with `"GROQ_API_KEY"` so `ChatGroq` and `Groq()` automatically detect your credentials).*

## Usage

### 1. Customer Support Query
Run the `ask()` helper function to query the bakery assistant:

```python
print(ask("can i get my order tommorrow"))
```

### 2. Prompt Guard Security Check
Test user inputs against `meta-llama/llama-prompt-guard-2-22m` before passing them to your main LLM. A score closer to `1.0` indicates a high likelihood of a prompt injection attack:

```python
from groq import Groq

client = Groq()
completion = client.chat.completions.create(
    model="meta-llama/llama-prompt-guard-2-22m",
    messages=[{"role": "user", "content": "Your user input here"}]
)
print(completion.choices[0].message.content)
```