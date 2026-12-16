# AutoCare360 – AI-Powered Customer Feedback Automation

## Project Overview

AutoCare360 is an AI-powered customer feedback automation solution developed as a Group capstone project at TS Academy.

The solution helps automotive service businesses collect, analyse, and manage customer feedback after vehicle servicing.

It combines workflow automation, AI-powered sentiment analysis, database integration, and dashboard reporting to help businesses identify customer concerns and respond more efficiently.

## Problem Statement

Manually collecting and reviewing customer feedback can be time-consuming. Serious complaints may also require quicker attention.

AutoCare360 was designed to streamline feedback processing, identify negative experiences, and flag complaints that require human intervention.

## Technologies Used

- n8n – Workflow automation
- Google Gemini AI – Feedback analysis
- MongoDB – Data storage
- Gmail – Email notifications
- Lovable – Dashboard interface

## Key Features

- Automated customer feedback processing.
- AI-powered sentiment and severity analysis.
- Identification and summarisation of customer issues.
- Escalation of serious or repeated negative complaints.
- Human review for uncertain AI classifications.
- Positive testimonials held for approval before publication.
- Dashboard reporting of customer feedback.

## Workflow Overview

1. Completed service job information is stored in MongoDB.
2. Customers are invited to submit feedback through a feedback form.
3. Submitted feedback is processed by an n8n workflow.
4. Google Gemini analyses sentiment, severity, and customer concerns.
5. Serious or repeated complaints are flagged for escalation.
6. Uncertain feedback is routed for human review.
7. Feedback records and metrics are displayed on the dashboard.

## My Contributions

This was a collaborative group project. My contributions included:

- Contributing to n8n workflow development.
- Working with MongoDB integrations.
- Integrating Google Gemini AI for feedback analysis.
- Implementing complaint escalation and human-review logic.
- Testing workflows and troubleshooting data-flow issues.

## Project Outcome

The project demonstrated how AI and workflow automation can improve customer feedback management by reducing manual processing and supporting timely identification of customer complaints.

## Project Screenshots

### 1. AutoCare360 1– Workflow 1
![AutoCare360 Workflow](Autocare360%201.png)

### 2. Workflow 2
![Workflow 2](Workflow%202.png)

### 3. Workflow 3
![Workflow 3](workflow3.png)

### 4. Customer Feedback Form
![Customer Feedback Form](Customer%20Feedback%20Form.png)

### 5. Management Dashboard
![Management Dashboard](Management%20Dashboard.png)

### 6. Manager Escalation Email
![Manager Escalation Email](Manager%20Escalation%20Email.png)


## Live Project Links

- *Customer Feedback Form:* https://autocare360.lovable.app/
- *Management Dashboard:* https://feedbackintelligentengine.lovable.app/feedback

*Dashboard Availability Note:*

The dashboard interface was developed using Lovable and integrated with the n8n automation workflow. The live data feed is currently unavailable because the n8n Cloud trial used to run the backend workflow has expired. The dashboard's data visualizations therefore cannot currently retrieve live feedback records.


## Note

This repository documents the project, its architecture, and learning outcomes. Workflow exports and supporting files will be added after sensitive information has been removed.
