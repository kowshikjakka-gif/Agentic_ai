# Sweet Crumbs Home Bakery — Conversational CLI Chatbot

An interactive, multi-turn command-line chatbot for **Sweet Crumbs Home Bakery**. It remembers customer details across a conversation, calculates item pricing, supports bilingual replies (English and Telugu), and gracefully handles API errors.

## Features

- **Stateful Conversation History**: Maintains a rolling window (`MAX_TURNS = 8`) of recent messages so the assistant remembers the customer's name and order details during the session.
- **Bilingual Support**: Responds in under 50 words in either English or Telugu, matching the customer's language.
- **Price Calculation with Logging**: Includes a `@log_call` decorator on the `get_price()` helper function to log item price calculations in Indian Rupees (`₹`).
- **Error Handling**: Gracefully catches `RateLimitError` and `APIConnectionError` to provide user-friendly fallback messages.

## Menu & Pricing

| Item | Price (₹) |
| :--- | :---: |
| Plum Cake | 500 |
| Chocolate Cake | 650 |
| Cupcake | 80 |

## Prerequisites

- Python 3.8+
- An OpenAI-compatible Python client (`openai`) configured with an initialized `client` instance targeting `openai/gpt-oss-20b` (e.g., via OpenRouter, Groq, or a local endpoint).

## Installation

```bash
pip install openai
```

## Setup & Usage

1. Ensure your OpenAI-compatible `client` is initialized before running the chat loop:

```python
from openai import OpenAI
client = OpenAI(api_key="your_api_key", base_url="your_provider_base_url")
```

2. Run the script to test the price calculator and start the interactive terminal chat:

```bash
python bakery_chat.py
```

3. Type your messages at the `You: ` prompt. Type `bye`, `exit`, or `quit` to end the session.

### Example Interaction

```text
   [log] get_price('cupcake', 6) -> 480
Total for 6 cupcakes: 480
You: 2 cupcakes in 5 hours
Bot: Hi! We need 24‑hour notice for orders. I’ll check with the owner and get back to you. Thanks!
You: ok by tomorrow i need 2 cupcakes
Bot: Sure! 2 cupcakes for tomorrow. May I have your name to place the order? I’ll check with the owner and confirm the details. Thanks!
You: i am dhanush
Bot: Got it, Dhanush! 2 cupcakes for tomorrow. I’ll check with the owner and confirm. Thanks!
You: bye
Bot: Thank you for visiting Sweet Crumbs!
```