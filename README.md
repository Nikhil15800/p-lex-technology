# P-LAX Technologies — Next.js Website

## Tech Stack
- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Custom CSS (Glassmorphism)
- **Fonts**: Orbitron + Syne + JetBrains Mono (Google Fonts)
- **Animation**: Pure React hooks (IntersectionObserver + CSS)
- **Design**: Futuristic Glassmorphism, dark theme with cyan glow

## Features
- ✅ Interactive particle canvas with mouse repulsion (Home hero)
- ✅ Custom animated cursor (desktop)
- ✅ Glassmorphism cards with glow effects
- ✅ Scroll-triggered fade-in animations on all sections
- ✅ Animated number counters
- ✅ Interactive service grid (hover to reveal)
- ✅ Responsive hamburger menu with full-screen overlay
- ✅ WhatsApp floating button (direct chat link)
- ✅ Contact form with loading state
- ✅ Page transitions
- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ SEO meta tags

## Project Structure
```
plax-next/
├── app/
│   ├── layout.tsx        ← Root layout (cursor, navbar, WhatsApp)
│   ├── globals.css        ← Global styles + glassmorphism
│   ├── page.tsx           ← Home page
│   ├── about/
│   │   └── page.tsx       ← About page
│   ├── products/
│   │   └── page.tsx       ← Products page
│   └── contact/
│       └── page.tsx       ← Contact page
├── components/
│   ├── Navbar.tsx         ← Sticky glass navbar
│   ├── Footer.tsx         ← Footer
│   └── WhatsAppButton.tsx ← Floating WhatsApp
├── public/
│   └── images/            ← All your images
├── package.json
├── tailwind.config.ts
├── next.config.js
├── vercel.json            ← Vercel deploy config
└── netlify.toml           ← Netlify deploy config
```

---

## 🚀 Local Development

### Step 1: Install Node.js
Download from https://nodejs.org (version 18 or higher)

### Step 2: Install dependencies
```bash
cd plax-next
npm install
```

### Step 3: Run development server
```bash
npm run dev
```
Open http://localhost:3000 — your site is live locally!

---

## 🌐 Deploy to Vercel (FREE — Recommended for Next.js)

### Option A: Drag & Drop
1. Run `npm run build` locally
2. Go to https://vercel.com → New Project
3. Import from GitHub OR drag the folder

### Option B: CLI (Fastest)
```bash
npm install -g vercel
cd plax-next
vercel
```
Follow prompts → your site is live in 60 seconds!
You'll get a URL like: `plax-technologies.vercel.app`

### Custom Domain
In Vercel dashboard → Settings → Domains → Add `plaxtechnologies.com`

---

## 🌐 Deploy to Netlify

1. Go to https://app.netlify.com
2. "Add new site" → "Import an existing project"
3. Connect GitHub and select your repo
4. Build command: `npm run build`
5. Publish directory: `.next`
6. Deploy!

---

## 📱 Contact Info in Website
- 📞 +91 8952860557 / +91 8824781430
- 📧 plaxtechno@gmail.com
- 📍 B-62 Green Park, Near Rajesh Coach, Agra Road, Jaipur, Rajasthan 302031
- ⏰ Monday–Saturday: 9:00 AM – 9:00 PM
- 🔗 Facebook, Twitter, Blog links included

---

Built with ❤️ using Next.js 14, TypeScript & Tailwind CSS
© 2025 P-LAX Technologies
