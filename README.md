# Weekly Market & Competitor Intelligence

An AI-powered market intelligence workflow built with n8n. It collects electric vehicle industry news and uses AI agents to generate competitor research, market analysis, and strategic recommendations.

## Workflow Overview

1. Runs automatically every Monday at 08:00.
2. Collects industry news from the Electrive RSS feed.
3. Aggregates news titles, links, publication dates, and summaries.
4. Uses three AI agents:
   - Competitor Research Agent
   - Product & Market Analysis Agent
   - Strategy Agent
5. Compiles the results into a structured Markdown report.
6. Saves the report in an n8n Data Table.

## Configuration

- Company: Tesla
- Competitors: BYD, Volkswagen, Hyundai
- Market: European electric vehicle and automotive industry
- News source: Electrive RSS
- AI model: Claude Sonnet 5.6 via n8n AI Gateway

## Technology Stack

- n8n workflow automation
- AI agents and LLM integration
- Claude via n8n AI Gateway
- RSS news ingestion
- Automated Markdown report generation
- n8n Data Tables

## Setup

1. Import `workflow.json` into your n8n instance.
2. Configure your own AI credentials.
3. Create your own n8n Data Table.
4. Replace the placeholder Data Table reference with your own table.
5. Review the configuration before execution.

## Current Status

The workflow architecture and node configuration are in place. Initial execution was performed, but AI agent output and complete end-to-end execution still require validation.

This repository contains a reusable development template, not a fully validated production workflow.

## Security

The workflow template does not contain API keys or personal credentials. Always use your own credentials and resource identifiers.

## Author

Jürgen Vagt — [GitHub](https://github.com/JuergenVagt)

## License

Not specified.
