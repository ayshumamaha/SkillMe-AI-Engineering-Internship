# Your First Tool-Calling LLM Call

## Project Description
This project demonstrates how a Large Language Model can interact with external Python functions through tool calling. A basic order lookup application is developed in which the AI model identifies when order information is required, invokes a Python function, and generates a response based on the retrieved result.

## Objectives
- Understand LLM tool calling.
- Develop an order lookup function.
- Define a JSON tool schema.
- Integrate Python functions with an LLM API.
- Execute model-requested tool calls.
- Generate responses using retrieved information.

## Technologies Used
- Python
- Google Gemini API or Groq
- LLM Python SDK
- JSON
- python-dotenv

## Features
- Sample order database.
- Order status lookup.
- Structured tool schema.
- LLM tool calling.
- Function execution.
- Natural-language response generation.
- API error handling.

## Installation
Install the required packages:

```bash
pip install python-dotenv google-genai
```

Install the appropriate SDK if using another supported provider.

## API Configuration
Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key
```

Keep the API key private.

## Execution
Run the application:

```bash
python main.py
```

Enter an order-related question to test the tool-calling workflow.

## Expected Result
The application identifies the required order lookup operation, retrieves information using Python, and generates a response based on the retrieved result.

## Limitations
- Uses sample order records.
- Requires an LLM API connection.
- Does not connect to a real order management system.

## Author
M. Ayshwarya
