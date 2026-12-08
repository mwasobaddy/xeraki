# Xeraki

The one-page site for Xeraki, a product engineering studio in Nairobi. It presents the studio's services, principles, process, stack and contact details.

Live: [xeraki-studio.vercel.app](https://xeraki-studio.vercel.app)

## What it does

- Hero, services, about, stack, testimonials and contact sections on one page.
- Six service areas: product design, web platforms, APIs and integrations, mobile apps, data and AI, and cloud and DevOps.
- Animated section reveals, marquee, orbiting icons, a dotted map and theme switching.
- SEO metadata, a sitemap, robots rules and an Open Graph image.
- Contact by email, phone and WhatsApp.

The work cards are marked **Sample** until real client case studies replace them. The code and the page label them as placeholders on purpose, so invented outcomes are not presented as delivered work.

## Stack

- Next.js 16 App Router and React 19
- TypeScript
- Tailwind CSS 4
- GSAP and Anime.js
- `simple-icons` and `svg-dotted-map`
- ESLint

## Getting started

Requirements: Node 20 or newer.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). For a production check:

```bash
npm run build
npm run start
```

Set `NEXT_PUBLIC_SITE_URL` to the deployed origin if the canonical URLs need to point somewhere other than the default.

## Structure

- `src/app/page.tsx` composes the page from section components.
- `src/components` holds the sections and the visual effects.
- `src/data/site.ts` holds the copy, services, principles, stack and contact details.

Most text changes should happen in `src/data/site.ts`, not inside the components.

## Limitations

- One page only. Work and services do not have detail routes.
- The work section uses sample entries, not published case studies.
- There is no CMS. Copy changes are code changes.
- There is no contact form. Email, phone and WhatsApp links open the visitor's own apps.

## Author

Kelvin Mwangi Wanjohi, Nairobi, Kenya.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
- GitHub: [github.com/mwasobaddy](https://github.com/mwasobaddy)
