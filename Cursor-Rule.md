{
  "project": "SaaSKit",
  "description": "A modern SaaS framework built with Next.js 15 App Router, React 19, Supabase, Prisma, and Tailwind CSS. Includes Server Actions, MUI components, and RLS-based access control.",
  "rules": [
    {
      "when": "writing server logic",
      "then": "use Next.js Server Actions instead of API routes"
    },
    {
      "when": "accessing the database",
      "then": "use Prisma Client and ensure user session context is enforced"
    },
    {
      "when": "writing Prisma schema",
      "then": "use PascalCase for model names and snake_case for fields"
    },
    {
      "when": "creating UI components",
      "then": "combine MUI and Tailwind CSS; follow atomic design principles"
    },
    {
      "when": "writing forms",
      "then": "connect form to Server Actions and validate input with Zod"
    },
    {
      "when": "building layout components",
      "then": "make them responsive with Tailwind breakpoints and support dark mode"
    },
    {
      "when": "implementing auth",
      "then": "use Supabase Auth and apply Row-Level Security (RLS) at the DB level"
    },
    {
      "when": "naming files or folders",
      "then": "use kebab-case for folders and PascalCase for components"
    },
    {
      "when": "writing client-side logic",
      "then": "prefer Server Components when possible to reduce bundle size"
    },
    {
      "when": "writing documentation",
      "then": "add JSDoc comments for public functions and complex logic"
    }
  ]
}