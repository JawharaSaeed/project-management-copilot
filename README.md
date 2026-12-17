# Project Management Copilot

An AI-powered project monitoring solution built with **n8n, Google Sheets, and Google Gemini** to help users monitor project performance, track tasks and risks, and generate actionable insights.

## Overview

Project Management Copilot consists of two independent workflows connected to the same Google Sheets database:

- **AI Chatbot:** Answers project management questions in Arabic and English, analyzes project status, and provides insights and recommendations.
- **Interactive PMO Dashboard:** Displays project KPIs, progress, task status, overdue tasks, and active risks through an interactive dashboard.

## Key Features

### AI Chatbot
- Natural language interaction in Arabic and English.
- Project status and progress analysis.
- Task and overdue task analysis.
- Risk identification and analysis.
- AI-generated insights and recommendations.

### Interactive Dashboard
- Portfolio-level KPIs.
- Project progress and health status.
- Task completion and overdue tracking.
- Risk monitoring.
- Interactive charts, filters, and project details.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Sheets | Project data storage |
| Google Gemini | AI-powered analysis and responses |
| HTML, CSS, JavaScript | Interactive dashboard |

## System Architecture

![System Architecture](architecture/system-architecture.png)

Google Sheets provides the project data. n8n processes the data and calculates project KPIs, while Gemini supports the chatbot's interpretation and recommendations. The solution provides two outputs: an AI chatbot and an interactive dashboard.

## Screenshots

### Dashboard

![Dashboard overview](screenshots/dashboard/01-dashboard-overview.png)

![Project performance](screenshots/dashboard/02-project-performance.png)

![Tasks and risks](screenshots/dashboard/03-tasks-and-active-risks-page1.png)

### Chatbot

![Project overview](screenshots/chatbot/01-project-overview.png)

![Overdue task analysis](screenshots/chatbot/02-overdue-task-analysis.png)

![Risk analysis](screenshots/chatbot/03-risk-analysis-english.png)

## Data Structure

The Google Sheets database contains four sheets: **Read Me**, **Projects**, **Tasks**, and **Risks**. The included workbook contains sample data for demonstration purposes.

## Project Health Logic

- **Red:** An active high-level risk or a critical blocked task exists.
- **Amber:** An overdue task or an active medium-level risk exists.
- **Green:** No conditions for Red or Amber are present.

KPI calculations and health classification are rule-based to ensure consistent results.

## Repository Structure

```text
project-management-copilot/
├── README.md
├── workflows/
│   ├── chat-copilot.json
│   └── interactive-dashboard.json
├── database/
│   └── project-management-database.xlsx
├── screenshots/
│   ├── dashboard/
│   └── chatbot/
├── architecture/
│   └── system-architecture.png
└── .gitignore
```

## Setup

1. Import the workflow JSON files into your n8n instance.
2. Configure your own Google Sheets and Gemini credentials.
3. Connect the workflows to your own Google Sheets database.
4. Update the spreadsheet references in the workflows.
5. Activate the workflows and test the chatbot and dashboard.

**Note:** Credentials and personal connection details are not included in this repository. Configure your own credentials before running the workflows.

## Limitations

- This is a prototype developed for demonstration purposes.
- The solution uses sample project data.
- The workflows are read-only and do not modify the source database.
- Automated weekly PDF reporting and email delivery are not currently implemented.

## Future Enhancements

- Automated project status reports.
- PDF report generation.
- Scheduled email delivery with user approval.
- Additional project performance metrics.

## Author

Developed as a portfolio project exploring AI-powered business process automation and project management.
