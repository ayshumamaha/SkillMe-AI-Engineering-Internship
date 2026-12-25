# Multi-Tool Triage Agent

## Project Description
This project develops a multi-tool AI support ticket triage agent. It processes customer support tickets using different Python functions for ticket classification, order lookup, and refund eligibility checking. A multi-round tool-calling workflow allows the agent to execute multiple tools when required.

## Objectives
- Create a support ticket dataset.
- Classify ticket categories.
- Retrieve order information.
- Check refund eligibility.
- Integrate multiple tools with an LLM.
- Implement multi-round tool execution.
- Add a maximum-round safety limit.

## Technologies Used
- Python
- LLM API
- JSON
- Python Functions
- python-dotenv

## Features
- Support ticket processing.
- Billing, shipping, and bug classification.
- Order lookup.
- Refund eligibility checking.
- Multi-tool execution.
- Suggested reply generation.
- Maximum five-round execution limit.
- Batch ticket processing.

## Installation
Install the required packages:

```bash
pip install python-dotenv google-genai
```

## API Configuration
Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key
```

## Execution
Run the application:

```bash
python main.py
```

## Data Files
The application uses:

```text
tickets.json
```

This file contains sample support tickets for processing.

## Expected Result
The agent processes support tickets, identifies their categories, executes relevant tools, and generates suggested replies.

## Limitations
- Uses a sample ticket dataset.
- Refund decisions are based on predefined demonstration records.
- Classification accuracy depends on the implemented rules and model.

## Author
M. Ayshwarya
