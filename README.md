# Expert Bot

Expert Bot is a small, general-purpose chatbot MVP. It provides a responsive chat interface, an honest local demo mode, and an optional connection to an OpenAI-compatible chat-completions API. The original implementation was unreadable, so this is a practical rebuild rather than a claim to have recovered the old behavior.

## Features

- Responsive chat interface with a welcome screen and example prompts.
- User and assistant message bubbles, typing indicator, and visible errors.
- New-chat control; conversation history stays in browser memory and is not persisted.
- Demo mode works without an API key and clearly identifies its local example replies.
- Optional AI-generated responses through a configurable OpenAI-compatible endpoint.
- Backend-only API credentials; the browser never receives the API key.
- Message and request-size validation.
- No database, dataset, or third-party Python packages required.

## Verified technology stack

- Python 3.9 or later, using only the Python standard library for the backend.
- HTML, CSS, and vanilla JavaScript for the frontend.
- `urllib` sends optional backend-to-provider requests using the chat-completions API shape.

## Architecture

The Python server serves the frontend and its API from the same origin. The browser sends chat messages and recent conversation turns to `POST /api/chat`. In demo mode, the server returns a clearly labeled local example. In `openai_compatible` mode, the server forwards the request to the configured provider and returns its reply. The API key remains on the server.

This MVP has no authentication, database, saved history, or dataset integration. A remote knowledge source can later be added behind the backend without exposing provider credentials to the browser.

## Project structure

```text
ExpertBot/
├── server.py
├── web/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── tests/
│   └── test_server.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

The unreadable originals and a verified local backup are kept out of the public Git snapshot by `.gitignore`.

## Requirements

- Python 3.9+
- A modern browser
- An API key only if you want AI-generated responses from an external provider

No package installation is needed for the MVP.

## Run locally

From the project directory:

```powershell
python server.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Demo mode is the default and does not require network access or an API key.

To run the tests:

```powershell
python -m unittest discover -s tests -v
```

## Configure an AI provider

The backend supports providers that implement the OpenAI-compatible `POST /chat/completions` API shape. The default endpoint and model are OpenAI's API and `gpt-4o-mini`; other compatible services can use their own base URL and model identifier.

`.env.example` is a placeholder reference only. For this dependency-free version, set configuration in the shell that starts the server. In PowerShell:

```powershell
$env:AI_PROVIDER = "openai_compatible"
$env:AI_API_KEY = "your-provider-api-key"
$env:AI_BASE_URL = "https://api.openai.com/v1"
$env:AI_MODEL = "gpt-4o-mini"
python server.py
```

Keep the real key in your local environment or deployment provider's secret settings. Never put it in frontend files or commit it. To return to local demo mode, unset `AI_PROVIDER` or set it to `demo`.

## Deployment notes

The same-origin server is convenient for local development and a small demo. A hosting platform must run `python server.py` and set `HOST=0.0.0.0` plus the platform-provided `PORT`. Configure the AI variables as private backend environment variables. Provider usage may incur costs and is subject to that provider's limits. This MVP has no user authentication or rate limiting, so add suitable abuse protection before exposing a paid API key through a public service.

## Screenshots

Add screenshots here after running the application:

```text
![Expert Bot welcome screen](docs/screenshots/expert-bot-welcome.png)
![Expert Bot conversation](docs/screenshots/expert-bot-chat.png)
```

Recommended captures: the welcome screen with the demo-mode badge, and a short conversation showing user and assistant bubbles. Avoid including real API keys or personal information.

## Future improvements

- Integrate a remote dataset or retrieval service behind the backend when one is available.
- Add rate limiting and authentication before a public, paid-API deployment.
- Add persistent conversation storage only if the product needs it.
- Capture final screenshots and update this README after deployment.
