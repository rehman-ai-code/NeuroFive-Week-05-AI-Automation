# Week 5 — No-Code AI Automation

## Project Overview

This project is a no-code AI automation workflow that analyzes customer feedback automatically.

The workflow connects Google Forms, Google Sheets, Make, and Google Gemini AI to process new customer feedback and generate an AI-powered analysis.

## Workflow

Google Form
→ Google Sheets
→ Make Automation
→ Google Gemini AI
→ Google Sheets

## What the Automation Does

When a new customer feedback form is submitted:

1. The response is stored in Google Sheets.
2. Make detects the new row automatically.
3. The feedback is sent to Google Gemini AI.
4. Gemini analyzes the feedback.
5. The AI generates:
   - Category
   - Sentiment
   - Priority
   - Summary
6. The results are automatically added to Google Sheets.

## Technologies Used

- Google Forms
- Google Sheets
- Make
- Google Gemini AI
- No-code automation

## Testing

The workflow was tested with multiple customer feedback submissions covering positive, negative, and neutral feedback.

The test cases and results are documented in `test-cases.md`.

## Screenshots

Screenshots demonstrating the workflow are available in the `screenshots/` folder.

## AI Prompt

The prompt used for the Gemini AI analysis is available in the `prompts/` folder.

## Demo Video

A 2–3 minute demonstration video was recorded showing the complete workflow from form submission to AI-generated results.

## Learning Outcome

This project demonstrates how AI can be connected to a real-world workflow using no-code automation tools without building a traditional software application.