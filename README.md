This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).
# 🎬 Md.Amanot Islam: Portfolio

## Getting Started
A cinema-themed personal portfolio built with Next.js. Scroll through the "movie": the plot (about), special effects (skills), flashbacks (education), now showing (projects) and credits (contact).

First, run the development server:
**Live site:** _add your Vercel link here_

## ✨ Features

- Cinema theme: countdown leader, opening curtains, clapperboard, film strip and a scrolling credits screen
- Popcorn cursor and click bursts
- Horizontal-scroll **Now Showing** project posters
- Animated skill bars, draggable prop tickets, sepia "flashback" cards
- Dynamic project detail pages (`/projects/[id]`) with stack, challenges and future improvements
- Fully responsive

## 🛠️ Tech Stack

- **Framework:** Next.js (App Router), React
- **Styling:** Custom CSS (`movie.css`), Tailwind CSS
- **Animation:** Framer Motion
- **Icons:** react-icons
- **Deployment:** Vercel

## 📁 Project Structure

```
src/
  app/
    page.js              # Home page (cinema theme)
    movie.css            # Home page styles
    layout.js            # Root layout
    projects/[id]/
      page.js            # Project detail page
      project.css        # Detail page styles
  data/
    projects.js          # Project data (name, stack, challenges, links)
public/
  me.jpeg                # Profile photo
  projects/              # Project screenshots
```

## 🚀 Getting Started

```bash
# clone
git clone https://github.com/nafisa-israt/<repo-name>.git
cd <repo-name>

# install
npm install

# run dev server
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.
Open [http://localhost:3000](http://localhost:3000).

You can start editing the page by modifying `app/page.js`. The page auto-updates as you edit the file.
```bash
# production build
npm run build
npm start
```

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.
## 🎞️ Projects Featured

## Learn More
| Project | Stack | Links |
| --- | --- | --- |
| **Bazar Dor** | Next.js, React, Tailwind | [Live](https://bazar-dor-ten-brown.vercel.app) · [Code](https://github.com/nafisa-israt/bazar-dor) |
| **FitLog** | Next.js, React, Tailwind | [Live](https://fit-log-app-self.vercel.app/) · [Code](https://github.com/nafisa-israt/fit-log-app) |
| **BookNook** | Next.js, Express, MongoDB | [Live](https://booknook-nafisa7.vercel.app/) · [Code](https://github.com/nafisa-israt/booknook) |
| **WedPlan** | Next.js, Express, MongoDB | [Live](https://wedplan-client-omega-beryl.vercel.app/) · [Code](https://github.com/nafisa-israt/wedplan-client) |

To learn more about Next.js, take a look at the following resources:
## ✏️ Customising

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
- Edit text, skills, education and project cards at the top of `src/app/page.js`
- Edit detailed project info in `src/data/projects.js`
- Change colours in the `.mv{ --night, --gold, --rose ... }` variables in `movie.css`

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!
## 📬 Contact

## Deploy on Vercel
- GitHub: 
- LinkedIn:
- Email: amanotislam.abir@gmail.com

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.
---

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
© 2026 Nafisa Anjum Israt. The End. (Or is it?)
