# n8n Weather Workflow

## Overview
This project is a visual AI workflow built in n8n.

It gets current weather data for Almaty from an external API, formats the result with an OpenAI model, and sends the final message to Telegram.

## Workflow Structure
Manual Trigger → HTTP Request → Message a model → Telegram

## Tools Used
- n8n
- Open-Meteo API
- OpenAI
- Telegram Bot

## How It Works
1. The workflow starts with a manual trigger.
2. It sends an HTTP request to Open-Meteo API.
3. The weather data is passed to an OpenAI model.
4. The model creates a short friendly weather message.
5. The message is sent to Telegram.

## Files in This Project
- workflow.json
- README.md
- report.md
- workflow-success.png
- telegram-result.png

## Notes
Credentials such as API keys and bot tokens are stored in n8n credentials and are not hardcoded in the workflow.