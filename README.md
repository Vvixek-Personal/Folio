<div align="center">

# Folio

### A collaborative workspace for tasks, projects, pages, planning and team activity.

<sub>WEB APPLICATION · A project by **Vivek Singh / Glow Labs**</sub>

<br/><br/>

<img src="https://img.shields.io/badge/NEXT.JS-16-000000?style=for-the-badge" alt="NEXT.JS 16" />
<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge" alt="REACT 19" />
<img src="https://img.shields.io/badge/TYPESCRIPT-WEB-3178C6?style=for-the-badge" alt="TYPESCRIPT WEB" />
<img src="https://img.shields.io/badge/POSTGRESQL-DATABASE-4169E1?style=for-the-badge" alt="POSTGRESQL DATABASE" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/Folio"><img src="https://img.shields.io/badge/EXPLORE%20SOURCE-24292F?style=for-the-badge&logo=github&logoColor=white" alt="EXPLORE SOURCE" /></a>
&nbsp;
<a href="https://github.com/Vvixek-Personal/Folio#local-development"><img src="https://img.shields.io/badge/GET%20STARTED-2563EB?style=for-the-badge&logo=rocket&logoColor=white" alt="GET STARTED" /></a>
&nbsp;
<a href="https://github.com/Vvixek-Personal/Folio/issues"><img src="https://img.shields.io/badge/ISSUES%20%26%20FEEDBACK-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="ISSUES & FEEDBACK" /></a>
&nbsp;
<a href="https://github.com/Vvixek-Personal"><img src="https://img.shields.io/badge/CONNECT%20WITH%20ME-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="CONNECT WITH ME" /></a>

<br/><br/>

<sub>Created and maintained by **Vivek Singh · Glow Labs**</sub>

</div>

---

Folio is a calm, collaborative workspace for tasks, projects, pages, calendar planning, team activity, and Google Drive connections.

## What is included

- **Authentication**: Google OAuth, email/password, and guest (anonymous) accounts with server-side sessions
- Workspace dashboard with tasks, projects, pages, calendar, team members, activity, Studio (events, library, goals, decisions, rituals, focus sessions), and saved editable Alkane diagrams
- Profile, Connectors, and Workspace Settings views
- Optional Google Drive connector with storage quota metrics (no file sync)

## Local development

```bash
npm install
npm run dev
```

Useful checks:

```bash
npm run typecheck
npm run build
```

## Environment variables

Copy `.env.example` to `.env.local` and set:

```env
DATABASE_URL=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback
GOOGLE_DRIVE_REDIRECT_URI=http://localhost:3000/api/connectors/google/callback
DRIVE_TOKEN_ENCRYPTION_KEY=
```

`DRIVE_TOKEN_ENCRYPTION_KEY` is a private random value. Never commit it or share it publicly.

## Database migrations

Run these SQL migrations against the configured PostgreSQL database:

1. `drizzle/0001_add_google_auth.sql`
2. `drizzle/0002_drive_connections.sql`
3. `drizzle/0003_studio.sql`
4. `drizzle/0004_alkane_documents.sql`

The Drive connector stores an encrypted refresh token and account metadata. Folio does not read or sync Drive files.

## Google OAuth setup

Create a Google OAuth 2.0 Web application client and add the exact origins and callback URLs:

- JavaScript origin: `http://localhost:3000`
- JavaScript origin: your production domain
- Sign-in callback: `http://localhost:3000/api/auth/google/callback`
- Drive callback: `http://localhost:3000/api/connectors/google/callback`

For production, replace local URLs with the deployed domain. Enable the Google Drive API in the same Google Cloud project. During OAuth testing, add the Gmail under **Google Auth Platform → Audience → Test users**.

## Deployment

Push the `main` branch to the connected GitHub repository. Vercel builds and deploys automatically. Add all environment variables to the Vercel Production environment, then redeploy after changing them.

---

---

## ✦ Connect with me

<div align="center">

<a href="https://github.com/Vvixek-Personal">
  <img src="https://avatars.githubusercontent.com/u/291766505?v=4" alt="Vivek Singh — GitHub profile avatar" width="112" />
</a>

### Vivek Singh

**Glow Labs** · Independent software projects and product experiments

<a href="https://github.com/Vvixek-Personal">
  <img src="https://img.shields.io/badge/GITHUB-@Vvixek-Personal-181717?style=for-the-badge&logo=github&logoColor=white" alt="Visit Vivek Singh on GitHub" />
</a>
&nbsp;
<a href="https://github.com/Vvixek-Personal?tab=repositories">
  <img src="https://img.shields.io/badge/ALL%20PROJECTS-EXPLORE-4C6EF5?style=for-the-badge&logo=github&logoColor=white" alt="Explore all public repositories" />
</a>

<br/><br/>

[GitHub Profile](https://github.com/Vvixek-Personal) · [All Repositories](https://github.com/Vvixek-Personal?tab=repositories) · [Folio Source Code](https://github.com/Vvixek-Personal/Folio)

<br/>

<sub>Built and maintained by **Vivek Singh · Glow Labs**</sub>

</div>

© 2026 Vivek Singh · Glow Labs.