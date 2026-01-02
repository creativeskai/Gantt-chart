# Production ERP Module

This project was manually scaffolded because `npm` and `npx` were not available in the agent's environment.

## Setup Instructions

1.  **Install Node.js**: Ensure Node.js (v18+) is installed.
2.  **Install Dependencies**: Run `npm install` in this directory.
3.  **Initialize Database**: Run `npx prisma db push` or `npx prisma migrate dev`.
4.  **Run Development Server**: Run `npm run dev`.

## Project Structure

-   `app/`: Next.js App Router pages and layouts.
-   `components/`: React components (including Shadcn UI).
-   `lib/`: Utility functions and Prisma client.
-   `prisma/`: Database schema.
