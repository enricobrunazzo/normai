# normai
NormAI — Ricerca riferimenti normativi per atti amministrativi PA, powered by Gemini

## Project Architecture

The project is structured into three main components:
*   `api/`: FastAPI backend for handling logic and interactions.
*   `app/`: Streamlit frontend for the user interface.
*   `core/`: Core business logic and shared utilities.

## Prerequisites

*   Python 3.10+
*   Google Gemini API Key

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd normai
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up environment variables:**
    Create a `.env` file in the root directory and add your Gemini API key:
    ```
    GEMINI_API_KEY=your_api_key_here
    ```

5.  **Run the application:**
    *(Instructions for running the API and Streamlit app will be added as they are implemented.)*
