<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=190&section=header&color=0%3A334155%2C100%3A6B8F71&text=Folio&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=A%20calmer%20workspace%20for%20projects%2C%20tasks%2C%20notes%20and%20teams.&descAlignY=60&animation=fadeIn" alt="Folio banner">
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/Folio"><img src="https://img.shields.io/github/stars/Vvixek-Personal/Folio?style=flat-square&logo=github&label=stars" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/commit-activity/m/Vvixek-Personal/Folio?style=flat-square&logo=git&label=commit%20activity" alt="Monthly commit activity">
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/Folio?style=flat-square&logo=github&label=last%20updated" alt="Last commit">
  <a href="https://github.com/Vvixek-Personal/Folio">Repository</a> · <a href="https://github.com/Vvixek-Personal/Folio/issues">Issues and feedback</a>
</p>

<div align="center">

# Folio

### A calmer workspace for projects, tasks, notes and teams.

**Vivek Singh · Glow Labs**

</div>

---

## Overview

Folio is a web-based workspace built with Next.js, React, TypeScript and PostgreSQL. It brings structured work—tasks, due dates, projects and team assignments—together with flexible work such as notes, documents and planning pages.

## Workspace features

- **Overview and inbox:** a central view of workspace activity and items that need attention.
- **Tasks and projects:** organise work by status, priority, project, due date and assignee.
- **Pages and notes:** write rich-text documents with formatting, highlights, task lists, icons and cover styles.
- **Templates:** start from meeting notes, project briefs, weekly plans and journal layouts.
- **Calendar and planning:** work with dated tasks and planning areas.
- **Team workspace:** manage members, roles, invitations and activity history.
- **Goals and decisions:** keep related planning information together.
- **Profile and connectors:** manage personal and workspace settings.
- **Google Drive connector:** authorize a Drive account and view connection information. The current connector interface does not browse or synchronize Drive files.

## Technology

| Area | Stack |
|---|---|
| Web framework | Next.js 16 |
| UI | React 19 · TypeScript |
| Styling | Tailwind CSS 4 |
| Rich-text editor | Tiptap |
| Database | PostgreSQL |
| Data access | Drizzle ORM |
| Authentication | Email/guest sessions · Google OAuth |
| Icons | Lucide |

## Run locally

### Requirements

- Node.js compatible with the Next.js version in the package manifest.
- npm.
- PostgreSQL for persistent workspace features.

~~~bash
git clone https://github.com/Vvixek-Personal/Folio.git
cd Folio
npm install
~~~

Copy <code>.env.example</code> to <code>.env.local</code>, set the database connection and required application/authentication values, then run:

~~~bash
npm run dev
~~~

### Useful commands

| Command | Purpose |
|---|---|
| <code>npm run dev</code> | Start the Next.js development server |
| <code>npm run build</code> | Build the production application |
| <code>npm start</code> | Start the production server |
| <code>npm run lint</code> | Run ESLint |
| <code>npm run typecheck</code> | Run TypeScript checks |

## Security and privacy

Folio uses server-side session handling and stores hashed session tokens in the database. Production deployments should use HTTPS, a trusted PostgreSQL service, restricted environment variables and a reviewed OAuth configuration.

Google Drive is an optional connector. Grant only the permissions needed and review the consent screen before authorizing an account. Do not commit populated environment files or production secrets.

## Project status

Folio is evolving. Some areas and connectors may be incomplete or change as development continues. Refer to the current source and issue tracker for implementation status.

---

## Connect with me

- **Developer:** Vivek Singh
- **Studio:** Glow Labs
- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Project:** [Folio](https://github.com/Vvixek-Personal/Folio)

_No LICENSE file is currently included in this repository._

