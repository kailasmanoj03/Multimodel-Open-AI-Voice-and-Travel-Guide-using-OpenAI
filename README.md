# Multimodel Open AI Voice and Travel Guide using OpenAI

An OpenAI-powered multimodal travel assistant for FlightAI. The Gradio app chats with travelers, looks up ticket prices from a local SQLite database via function calling, generates a destination image with DALL·E 3, and replies with text plus TTS audio.

## Features
- Chat-driven assistant with OpenAI `gpt-4.1-mini` and tool-calling
- SQLite-backed ticket prices seeded with example cities (London, Paris, Tokyo, Sydney)
- DALL·E 3 image generation for the requested destination
- Text-to-speech responses with `gpt-4o-mini-tts`
- Gradio UI that returns chat, audio, and an image in one interaction

## Project layout
- `Multimodal_gradio.ipynb` — main notebook with database seeding, tool-calling logic, image/TTS helpers, and the Gradio interface
- `prices.db` — created at runtime; holds destination price data (recreated automatically)

## Prerequisites
- Python 3.10+
- OpenAI account with access to `gpt-4.1-mini`, `dall-e-3`, and `gpt-4o-mini-tts`
- Recommended: virtual environment

## Setup
1) Install dependencies
```
pip install -U openai gradio python-dotenv pillow
```
2) Create a `.env` file in this folder with your API key:
```
OPENAI_API_KEY=sk-...
```

## Running the app
1) Launch Jupyter and open `Multimodal_gradio.ipynb`.
2) Run all cells. The last cell starts the Gradio UI in the browser (`ui.launch(...)`), currently protected with `auth=("kailas", "passsword")`.
3) Chat about flights; when a city is mentioned, the app fetches the price from SQLite, returns the answer with speech, and generates a destination image.

Notes:
- `prices.db` is created automatically; update `ticket_prices` in the notebook to change defaults.
- Network access to OpenAI is required.
- If you prefer script mode, you can export the notebook to `.py` and run the Gradio block as a standard Python app.

