# API, Evals and Guardrails

## Project Description
This project converts the TicketPilot AI support ticket triage agent into an API-based application. A `POST /triage` endpoint accepts customer support ticket information and returns the assigned category, drafted reply, and tools used. The project also incorporates input validation, evaluation, guardrails, error handling, and request logging.

## Objectives
- Develop a POST API endpoint.
- Accept and process JSON requests.
- Return structured triage responses.
- Implement input validation.
- Handle tool failures and API timeouts.
- Create an evaluation dataset.
- Calculate classification accuracy.
- Implement low-confidence escalation.
- Maintain request logs.

## Technologies Used
- Python
- FastAPI or Flask
- LLM API
- JSON
- Python Exception Handling
- Local File Logging

## Features
- `POST /triage` endpoint.
- JSON request and response handling.
- Ticket input validation.
- Safe exception handling.
- Evaluation dataset with at least ten tickets.
- Automated evaluation script.
- Accuracy calculation.
- Low-confidence escalation.
- Policy-grounding checks.
- Local request logging.

## Installation
For FastAPI:

```bash
pip install fastapi uvicorn python-dotenv google-genai
```

Alternatively, install Flask if the application uses Flask.

## API Configuration
Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key
```

## Execution
For a FastAPI implementation, start the server using:

```bash
uvicorn main:app --reload
```

Run the evaluation script separately:

```bash
python evaluate.py
```

## API Endpoint

```text
POST /triage
```

The endpoint accepts ticket information in JSON format and returns the processing result.

## Project Files
- `main.py` – API and agent integration.
- `eval_tickets.json` – Evaluation dataset.
- `evaluate.py` – Evaluation script.
- `.env` – API credentials.
- Local log file – Request history.

## Expected Result
The API receives support tickets, validates the requests, processes them through the AI agent, and returns structured triage information. Evaluation results and escalation decisions help assess the application.

## Limitations
- Requires an active LLM API connection.
- Uses a demonstration ticket dataset.
- Accuracy depends on the evaluation dataset and classification logic.
- Human review is still necessary for uncertain or sensitive cases.

## Author
M. Ayshwarya
