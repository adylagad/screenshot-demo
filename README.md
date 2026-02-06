# Demo E-commerce API

This is a sample API project for demonstrating the gh-api-graveyard tool.

## Project Structure

- `openapi.yaml` - OpenAPI specification with 11 endpoints
- `logs/access.jsonl` - Sample access logs (20 entries over 5 days)
- `.graveyard.yml` - Configuration for gh-api-graveyard

## Expected Results

The following endpoints should be flagged as unused:
- DELETE /products/{id} (never called)
- GET /admin/debug (never called)
- GET /admin/stats (never called)
- POST /legacy/export (never called)

## Usage

Follow the commands in `SCREENSHOT_COMMANDS.txt` to run the demo and capture screenshots.
