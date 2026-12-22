# Vylos

**A full-stack personal finance platform for tracking, understanding, and improving day-to-day financial health.**

[Live Demo](https://vylos-final-app.vercel.app) · [Bilal Tabassum's Portfolio](https://my-portfolio-bilal-7iuu.vercel.app/)

> Vylos began as a personal software project focused on turning everyday financial data into useful, understandable insights. It combines transaction and budget management with analytics, financial-health calculations, goal tracking, imports, reminders, gamification, and an AI-assisted financial advisor.

## What it does

- **Transactions** — record, categorise, filter, import, and export financial activity.
- **Budgets** — create category budgets, monitor utilisation, and review spending.
- **Goals** — create savings goals and track progress over time.
- **Analytics** — visualise income, expenses, savings rate, net worth, and trends.
- **Financial health engine** — calculate financial-health metrics from spending, savings, budgets, and goals.
- **AI advisor** — ask questions about financial data through an integrated AI experience with usage controls.
- **Statement/data imports** — preview and normalise imported transactions before saving.
- **Reminders & calendar** — manage upcoming financial reminders and activity.
- **XP & consistency system** — reward useful financial habits and recurring engagement.
- **Onboarding & settings** — personalised setup, preferences, themes, and account-level controls.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend / Data | Supabase, PostgreSQL, Prisma |
| AI | Google Generative AI integration |
| Visualisation | Chart.js, Recharts |
| Data import/export | Papa Parse, XLSX, PDF parsing, jsPDF |
| Email | Resend |
| Deployment | Vercel |
| Tooling | ESLint, Git, npm |

## Engineering highlights

### Full-stack application architecture
Vylos combines a Next.js/React frontend with authenticated user data, database-backed application state, service-layer logic, and cloud deployment.

### Financial calculation engine
The application calculates metrics including monthly income and expenses, savings rate, net-worth trends, budget utilisation, burn-rate/runway indicators, and a composite financial-health score.

### Data import workflow
Imported financial data is normalised into transaction previews before being committed, allowing categorisation and user review before saving.

### AI integration
The AI advisor is integrated into the finance experience rather than existing as a standalone chat screen. Access and usage limits are handled at application level.

### Database evolution and security
The repository includes schema work and SQL migrations supporting application features, performance indexes, usage tracking, subscriptions, reminders, feedback, gamification, and security hardening.

## Project structure

```text
app/          Next.js application and routes
components/   Dashboard, views, modals, and reusable UI
lib/          Application state, calculations, engines, and services
prisma/       Prisma schema and database tooling
supabase/     Supabase-related database configuration
types/        Shared TypeScript types
utils/        Shared utilities
```

## Running locally

### Prerequisites

- Node.js
- npm
- A configured Supabase project
- Required environment variables for enabled integrations

### Setup

```bash
git clone https://github.com/bilxljxtt/Vylos-Final-App.git
cd Vylos-Final-App
npm install
npm run dev
```

Then open `http://localhost:3000`.

> Some functionality depends on external services and environment configuration. Credentials and private environment values are intentionally not included in the repository.

## Available scripts

```bash
npm run dev
npm run build
npm run start
npm run lint
```

## About the project

Vylos was designed and developed by **Bilal Tabassum** as a hands-on full-stack software project. It provided practical experience across frontend engineering, application architecture, databases, authentication, data processing, AI integration, financial calculations, and cloud deployment.

Development of Vylos is currently paused while I focus on newer software and automation projects, but the repository remains a portfolio example of the system I built and the engineering problems I worked through.

## Author

**Bilal Tabassum**  
BSc Software Engineering student · South Africa

[Portfolio](https://my-portfolio-bilal-7iuu.vercel.app/) · [GitHub](https://github.com/bilxljxtt)
