<!-- GLOW-LABS-README-HERO:START -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&color=0%3A334155%2C100%3A6B8F71&text=Folio&fontSize=54&fontColor=FFFFFF&fontAlignY=36&desc=A%20calmer%20workspace%20for%20meaningful%20work&descAlignY=60&animation=fadeIn" alt="Folio banner" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/Folio"><img src="https://img.shields.io/github/stars/Vvixek-Personal/Folio?style=for-the-badge&logo=github&label=stars" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/commit-activity/t/Vvixek-Personal/Folio?style=for-the-badge&logo=git&label=commit%20activity" alt="Commit activity" />
  <img src="https://img.shields.io/github/forks/Vvixek-Personal/Folio?style=for-the-badge&logo=github&label=forks" alt="Forks" />
  <img src="https://img.shields.io/github/issues/Vvixek-Personal/Folio?style=for-the-badge&logo=github&label=issues" alt="Open issues" />
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/Folio/main?style=for-the-badge&logo=github&label=last%20commit" alt="Last commit" />
  <img src="https://img.shields.io/github/contributors/Vvixek-Personal/Folio?style=for-the-badge&logo=github&label=contributors" alt="Contributors" />
  <img src="https://img.shields.io/github/repo-size/Vvixek-Personal/Folio?style=for-the-badge&label=repository%20size" alt="Repository size" />
  <img src="https://img.shields.io/github/languages/top/Vvixek-Personal/Folio?style=for-the-badge&label=primary%20language" alt="Primary language" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/Folio"><img src="https://img.shields.io/badge/EXPLORE-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Explore repository" /></a>
  <a href="https://github.com/Vvixek-Personal/Folio/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>
  <a href="https://github.com/Vvixek-Personal/Folio/releases"><img src="https://img.shields.io/badge/VIEW-RELEASES-238636?style=for-the-badge&logo=github&logoColor=white" alt="View releases" /></a>
</p>
<p align="center"><strong>Vivek Singh · Glow Labs</strong> &nbsp; <img src="https://img.shields.io/badge/DOCS-26%20DEC%202026-64748B?style=flat-square" alt="Documentation refreshed 26 December 2026" /></p>
<!-- GLOW-LABS-README-HERO:END -->

<div align="center">

# Folio

### A calmer workspace for projects, tasks, notes and teams.

Bring everyday planning and collaborative work into one structured workspace.

<br/>

<img src="https://img.shields.io/badge/NEXT.JS-16-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
<img src="https://img.shields.io/badge/TYPESCRIPT-WEB-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/POSTGRESQL-DATABASE-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/Folio"><img src="https://img.shields.io/badge/VIEW-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="View repository" /></a>
<a href="https://github.com/Vvixek-Personal/Folio/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>

<br/><br/>

**Created by Vivek Singh · Glow Labs**

</div>

---

## Overview

Folio is a web-based workspace built with Next.js, React, TypeScript and PostgreSQL. It combines task management, project planning, editable pages and team activity in one application.

It is designed for both structured work (tasks, due dates and team assignments) and less structured work (notes, plans and documents).

## Workspace features

- **Overview and inbox:** a central view for workspace activity and items that need attention.
- **Tasks and projects:** organize work by status, priority, project, due date and assignee.
- **Pages and notes:** create documents with a rich-text editor, formatting, highlights, task lists, icons and cover styles.
- **Page templates:** start from meeting notes, project briefs, weekly plans or journal layouts.
- **Calendar and planning views:** work with dated tasks and workspace planning areas.
- **Team workspace:** manage members, roles, invitations and activity history.
- **Goals, decisions and focus areas:** keep related planning material together.
- **Apps and studio areas:** access app and studio surfaces included in the current interface.
- **Profile and connectors:** manage profile and connection settings.
- **Google Drive connector:** authorize a Drive account and view its connection/storage summary. The current connector UI does not browse or sync Drive files.

Available sections may evolve as development continues. Check the current source for the latest behavior.

## Stack

| Area | Technology |
| --- | --- |
| Web framework | Next.js 16 |
| UI | React 19 and TypeScript |
| Styling | Tailwind CSS |
| Rich-text editing | Tiptap |
| Database | PostgreSQL |
| Data access | Drizzle ORM |
| Authentication | Email/guest sessions and Google OAuth |
| Icons | Lucide |

## Run locally

Requirements: Node.js supported by the installed Next.js release, npm and a PostgreSQL database for persistent workspace features.

~~~bash
git clone https://github.com/Vvixek-Personal/Folio.git
cd Folio
npm install
cp .env.example .env.local
~~~

On Windows, copy .env.example to .env.local using File Explorer or PowerShell.

### Configure environment

| Variable | Purpose |
| --- | --- |
| <code>DATABASE_URL</code> | PostgreSQL connection string; required for database-backed features |
| <code>GOOGLE_CLIENT_ID</code> | Google OAuth client ID |
| <code>GOOGLE_CLIENT_SECRET</code> | Google OAuth client secret |
| <code>GOOGLE_REDIRECT_URI</code> | Must match an authorized redirect URI in Google Cloud Console |

The example local redirect URI is <code>http://localhost:3000/api/auth/google/callback</code>. Configure the same URI in your Google OAuth client if you enable that flow.

Keep .env.local out of version control. Never commit a database password, OAuth client secret or other private credential.

### Start development

~~~bash
npm run dev
~~~

Open <code>http://localhost:3000</code>.

### Other commands

| Command | Purpose |
| --- | --- |
| <code>npm run build</code> | Build the Alkane app bundle and Next.js application |
| <code>npm run start</code> | Start the production server |
| <code>npm run lint</code> | Run ESLint |
| <code>npm run typecheck</code> | Run TypeScript checks |

## Database

The schema is defined in <code>src/db/schema.ts</code>, with PostgreSQL tables for users, sessions, workspaces, members, pages, tasks, activity and invitations. SQL migration files are stored in <code>drizzle/</code>.

Set up a development database and apply the checked-in schema changes before relying on persistent workspace features. Review migrations before applying them to any database containing valuable data.

## Security and privacy

Folio uses server-side session handling and stores hashed session tokens in the database. Password handling and Google OAuth flows are implemented in the source. Production deployments should use HTTPS, a trusted PostgreSQL service, restricted environment variables and a reviewed OAuth configuration.

Google Drive is an optional connector. Grant only the permissions needed for the integration and review the consent screen before authorizing an account.

## Project structure

~~~text
src/
├── app/        # Next.js pages and API route handlers
├── components/ # Workspace views, editors and shared UI
├── db/         # Drizzle database connection and schema
└── lib/        # Authentication, workspace services and shared types
drizzle/        # PostgreSQL SQL migrations
apps/alkane/    # Bundled companion application and build assets
scripts/        # Build helpers
~~~

## License

No LICENSE file is currently present. All rights remain with the respective copyright holder unless a license is added.

## Maintainer & project links

> **Documentation refreshed:** 26 December 2026. This README was checked against the current `main` branch; use the linked Releases page to confirm which packaged builds are published.

Maintained by **Vivek Singh** · **Glow Labs**.

- **Repository:** [Folio](https://github.com/Vvixek-Personal/Folio)
- **Issues and feedback:** [Open an issue](https://github.com/Vvixek-Personal/Folio/issues)
- **Releases:** [View all releases](https://github.com/Vvixek-Personal/Folio/releases)
- **GitHub profile:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs.

## Connect with me

- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Studio:** Glow Labs

---

## Additional project notes


## Project usage and customization

Folio is intended to present work and project information in a clear portfolio format. When customizing it, update the content, links and visual assets together so that the public-facing page remains consistent and all navigation targets work.

### Content checklist

- Use concise project descriptions that explain the problem, approach and outcome.
- Link only to repositories, demos and social profiles that are intended to be public.
- Add meaningful alternative text to informative images and avoid using text embedded only inside images.
- Check that external links, contact actions and project cards resolve correctly.
- Review the page on mobile, tablet and desktop widths before publishing.

### Maintenance

Keep dependencies aligned with the package manager lockfile, run the available lint/build checks before deployment, and avoid committing local environment files or private credentials. Replace sample content with verified project information rather than invented metrics or testimonials.
