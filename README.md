# AI Agent with Long Context caching facility 

This is an AI agent designed for professional coding environments, capable of analyzing codebases, providing suggestions, and optimizing itself through user feedback.

## Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Set up Google API key: Create a `.env` file with `GOOGLE_API_KEY=your_key_here`.
3. (Optional) Set a custom Gemini model: To use a different model, add `GEMINI_MODEL=your_model_name` to your `.env` file. The default is `gemini-1.5-flash-latest`.
4. Run the agent: `python main.py`

## Features

- Codebase analysis using tools like read, search, list, run commands
- Interactive user input and directory navigation
- Self-optimization via feedback loop
- Configurable Gemini model to avoid rate limiting issues

## Usage

Enter coding tasks when prompted. The agent will analyze and provide responses.

### Handling API Quota Errors

If you encounter a `ResourceExhausted` error, it means you have exceeded the free tier's rate limits for the Gemini API. You can resolve this by:

1.  **Waiting:** The error message usually specifies a wait time before you can make another request.
2.  **Upgrading your plan:** For higher rate limits, you may need to upgrade to a paid plan on the Google AI Platform.
3.  **Switching models:** Try using a different model by setting the `GEMINI_MODEL` environment variable, as some models may have different rate limits.