# WhatsApp Group Member Tracker

An n8n automation project that tracks new members joining a WhatsApp group and automatically records their information in Google Sheets.

## Workflow Overview

1. **Whapi Trigger:** Detects when a new member joins the WhatsApp group.
2. **IF Node:** Checks the incoming event and applies conditional logic.
3. **Edit Fields:** Extracts and organizes the required information.
4. **Google Sheets:** Automatically records the processed information.

## Data Collected

- Member phone number
- Group information
- `joined_via`

## Technologies Used

- n8n
- Whapi API
- Google Sheets

## Key Learnings

- Event-driven automation
- Conditional logic
- Data extraction and transformation
- API integration
- Workflow debugging

## Project Purpose

To reduce manual work by automatically tracking WhatsApp group membership and organizing joining information in a spreadsheet.
