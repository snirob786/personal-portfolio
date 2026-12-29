# Saifur Rahman Nirob | Personal Portfolio

A portfolio for a full-stack software engineer based in Dhaka, Bangladesh, with experience in web applications, API development, and cloud-based systems.

- [GitHub profile](https://github.com/snirob786)
- [LinkedIn profile](https://www.linkedin.com/in/snirob786/)

## Selected work

| Project | Focus | Reference |
| --- | --- | --- |
| Fixlytics | Website lead discovery, saved searches, and structured scoring workflows. The analyzer currently uses prototype heuristics rather than production performance measurements. | [Source](https://github.com/snirob786/Fixlytics) |
| Pulse | Real-time messaging backend, conversation rooms, message persistence, and JWT-based API authentication. | [Backend](https://github.com/snirob786/pulse) |
| Ticket Tomorrow | Team-built event ticketing platform with a Next.js frontend and AWS serverless backend. | [Project website](https://www.tickettomorrow.com/) |
| Wozaif | Team-built bilingual job portal using React and AWS serverless services. | [Project website](https://www.wozaif.com/) |

Fixlytics and Pulse are personal engineering projects; Ticket Tomorrow and Wozaif are professional team projects. Private or client source repositories are not included.

## Portfolio stack

- Next.js App Router, React, JavaScript
- Tailwind CSS, Sass, React Icons, Lottie animations
- Next.js API route for optional email and Telegram contact notifications

## Run locally

Use Node.js 20 or newer with npm.

```bash
git clone https://github.com/snirob786/personal-portfolio.git
cd personal-portfolio
npm ci
npm run dev
```

The development server serves [http://localhost:3000](http://localhost:3000).

No credentials are needed to view the main portfolio. If you want to configure the contact form or analytics, copy `.env.example` to `.env.local` and set the applicable values for an environment you control. Contact delivery requires email and Telegram settings; keep credentials server-side and never commit them. `NEXT_PUBLIC_GTM` and `NEXT_PUBLIC_APP_URL` are public configuration.

The site is not a static export: deploy it to a Next.js-compatible runtime when hosting its contact API.

## Quality checks

```bash
npm run lint
npm run build
```

## Update the portfolio

The main content lives in [`utils/data/`](utils/data):

- `personal-data.js`: profile, introduction, and links
- `experience.js`: employment history
- `skills.js`: technical skills
- `projects-data.js`: selected projects
- `educations.js`: education

The portfolio's homepage and sections are in `app/`.

## Credits

The visual foundation is adapted from [Abu Said's developer-portfolio template](https://github.com/said7388/developer-portfolio). The profile, career details, and project case studies here are Saifur Rahman Nirob's.
