
# 🎯 Cursor Prompt Library for SaaSKit

This guide is a curated list of AI prompts optimized for [Cursor](https://www.cursor.sh), designed to accelerate the development of SaaSKit — a modern SaaS framework built with Next.js 15, Supabase, Prisma, and Tailwind.

---

## 🧱 Project Initialization

### 🔹 Scaffold Project
```
Create a modern SaaS boilerplate using Next.js 15 App Router, React 19, Supabase, Prisma, Tailwind CSS, MUI, and TypeScript.
```

### 🔹 Generate Folder Structure
```
Generate a folder structure for a SaaS dashboard project including app, components, lib, prisma, and layout directories.
```

### 🔹 Set up .env File
```
Add required environment variables for Supabase and describe their purpose.
```

---

## 🖥️ UI & Layout

### 🔹 Sidebar + Topbar Layout
```
Create a responsive layout with a collapsible Sidebar and a Topbar using Tailwind and MUI.
```

### 🔹 Dark Mode Support
```
Add dark mode toggle to the layout using Tailwind's dark: variant and MUI theming.
```

### 🔹 Reusable UI Components
```
Generate a Button component with variants for primary, secondary, and outline using Tailwind and MUI.
```

---

## 🔐 Authentication & RBAC

### 🔹 Supabase Login Page
```
Create a login page that authenticates users using Supabase Email Magic Link login.
```

### 🔹 RBAC Middleware
```
Write middleware that redirects non-admin users from accessing /admin routes based on user role.
```

### 🔹 Supabase RLS Policy
```
Generate a Row-Level Security policy for Supabase that allows users to access only their own records.
```

---

## 🧬 Prisma & Database

### 🔹 Define Models
```
Create a Prisma schema with User, Project, and Team models. Link Project to User with a foreign key.
```

### 🔹 Push Schema
```
Generate the command and instructions to push the Prisma schema to Supabase.
```

---

## ⚙️ Server Actions

### 🔹 Create Project Action
```
Create a Server Action that accepts form data, validates input, and inserts a new project into the database.
```

### 🔹 Add Error Handling
```
Add try-catch error handling to this Server Action with a user-friendly error message.
```

### 🔹 Form + Server Action Example
```
Build a form component that submits data to a Server Action and displays loading and error states.
```

---

## 🚀 Deployment & CI/CD

### 🔹 Vercel Deployment Guide
```
Write deployment steps for deploying a Next.js 15 app to Vercel including environment variables and Supabase setup.
```

---

## 🧪 Testing & Refactoring

### 🔹 Unit Test Generator
```
Write unit tests for this function using Jest, including success and error cases.
```

### 🔹 Refactor for Readability
```
Refactor this function to improve readability and maintainability.
```

### 🔹 Performance Optimization
```
Optimize this React component for rendering performance and memoization.
```

---

## 📚 Documentation & Comments

### 🔹 Generate JSDoc
```
Add JSDoc comments to this function explaining its parameters, return values, and usage.
```

### 🔹 README.md Generator
```
Generate a README.md file for this SaaSKit project with sections for setup, usage, and deployment.
```

---

## 🧠 Cursor Pro Tips

- Use `// describe:` comments to help Cursor understand the file's intent.
- Prefer small, atomic prompts over large, vague requests.
- Use ⌘+K to access "Explain", "Refactor", and "Generate Tests" on selected code.

---

This prompt library is designed to help you build, extend, and optimize SaaSKit rapidly with Cursor as your AI pair programmer.
