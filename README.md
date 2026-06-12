ShopStream Enterprise AI

Overview

ShopStream Enterprise AI is an AI-powered procurement assistant designed to streamline vendor quote analysis, procurement reporting, and decision-making processes.

The application integrates procurement data, vendor responses, and AI-driven insights to help procurement teams evaluate quotations efficiently and generate actionable reports.

Features

Conversational Procurement Assistant

- Query procurement data using natural language.
- Retrieve quote details directly from the system.
- Display product and vendor information.

Quote Analysis Dashboard

- Generate procurement reports for vendor quotations.
- Display key procurement metrics:
  - Total Products
  - Total Amount
  - Quantity Match Percentage
  - Price Match Percentage

AI Procurement Insights

- Analyze vendor responses against procurement requirements.
- Generate quantity compliance insights.
- Generate pricing compliance insights.
- Provide recommendation indicators for procurement decisions.

Procurement Analysis Table

- Product-wise comparison of:
  - Requested Quantity
  - Vendor Quantity
  - Target Price
  - Vendor Price
  - Price Difference
  - Match Status
  - AI Recommendation

Quote Details Section

- Parent Quote Information
- Quote Metadata
- Product Summary
- Total Procurement Amount

Technology Stack

Frontend

- Next.js
- React
- TypeScript

Backend

- Next.js API Routes
- Firebase

AI Layer

- OpenRouter API
- Procurement Insight Generation

Development Tools

- Git
- GitHub
- VS Code
- 
Project Structure

src/
├── app/
│   ├── api/
│   │   ├── chat/
│   │   └── report/
│   │       └── route.ts
│   └── page.tsx
│
├── components/
│   └── ProcurementDashboard.tsx
│
├── lib/
│   └── firebase/
│
└── agents/

Implemented Functionalities

Report Generation API

- Generates procurement reports based on Quote ID.
- Calculates procurement metrics.
- Produces AI-generated insights.

Procurement Dashboard

- Interactive dashboard visualization.
- Product distribution analytics.
- Compliance metrics display.

AI Insights Engine

- Quantity compliance analysis.
- Pricing compliance analysis.
- Procurement recommendation support.
- 
Sample Workflow

1. User enters a procurement query.
2. System retrieves quote information.
3. Vendor response data is analyzed.
4. Procurement dashboard is generated.
5. AI insights are displayed.
6. Procurement team reviews recommendations.

Current Version

Completed

- Conversational procurement assistant
- Quote retrieval
- Report generation
- Procurement dashboard
- AI procurement insights
- Product analysis table
- GitHub integration

Running the Application

Install dependencies:

npm install

Start development server:

npm run dev

Application URL:

http://localhost:3000

Git Information

Latest Stable Commit:

9127346 - Completed report generation dashboard and AI insights implementation

Repository:

https://github.com/sonajoby24/shopstream-mine

Author

Sona Joby

MSc Data Science

ShopStream Enterprise AI – Procurement Intelligence Platform
