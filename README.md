<div align="center">

# 🍅 PomoFocusTrack

### *Next-Gen 3D Ambient Pomodoro Focus & Productivity Intelligence Suite*

[![Live App](https://img.shields.io/badge/Live_App-pomodoro--focus.onrender.com-00C7B7?style=for-the-badge&logo=render&logoColor=white)](https://pomodoro-focus.onrender.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-v20+-green.svg?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-v18-blue.svg?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-v3.4-38bdf8.svg?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![Spline 3D](https://img.shields.io/badge/Spline_3D-WebGL-ff4081.svg?style=for-the-badge&logo=spline)](https://spline.design/)

**PomoFocusTrack** is a production-grade, cloud-synchronized Pomodoro productivity suite. Engineered with an agency-grade design philosophy, it bridges the gap between high-end aesthetic beauty and high-performance focus tools.

🚀 **Try Live Application**: [**https://pomodoro-focus.onrender.com**](https://pomodoro-focus.onrender.com)

---

### 🖥️ Main Dashboard Overview
![PomoFocusTrack Hero Dashboard](assets/pomofocus_hero_dashboard.png)
*Figure 1: Full-bleed main Pomodoro focus interface featuring 3D glowing red grid backlight, circular progress indicator, task tag presets, live streak counter, and current session progress.*

</div>

---

## 🌟 What's New in v1.6.0

### 🌌 Spline 3D & 60FPS Ambient Backlight Engine
- **Spline 3D Viewport Background**: Integrated Spline 3D red grid backlight scene (`https://my.spline.design/backlightbgeffect-IMEktNLLr2dW8STNHisJr7RZ/`) as a full-bleed viewport canvas with radial vignetting.
- **Hardware-Accelerated 60FPS Mode**: Fallback CSS 3D GPU Grid engine running at native 60–120 FPS with 0% CPU overhead to ensure ultra-smooth performance on any mobile device or low-spec hardware.
- **Interactive Backlight Popover**: Dedicated Sparkles control drawer in the navigation sidebar allowing users to toggle 3D background ON/OFF, adjust backlight glow intensity (10%–100%), and switch engine modes (`Ultra 60FPS` vs `Spline 3D`).

### 🔐 Password Reset & Resend Email Integration
- **Transactional Password Recovery**: Request a secure 6-digit verification code sent directly to your inbox via the Resend API or generic SMTP fallback.
- **Resilient Auth Handling**: Hardened Passport.js session deserialization (`deserializeUser`) to handle stale browser cookies gracefully without server drops or `502 Bad Gateway` errors.

### 📱 Adaptive 100vh Layout & Glassmorphism Design System
- **Single-Screen Responsiveness**: Auto-fitting layout engineered to fit within `100vh` on standard laptops, desktop monitors, and 4K displays.
- **Zero Scrollbar Distractions**: Hidden scrollbar tracks (`no-scrollbar`) for an immersive presentation.
- **Translucent Backdrop Blur**: Layered glassmorphism overlays (`backdrop-blur-md bg-[#0f1019]/80 border-[#1e1f2b]/80`) across timer cards, header widgets, and statistics grids.

---

## 📸 High-Resolution Visual Tour

### ⏱️ Session Modes & Custom Glow Themes
Track deep work, short breaks, and long breaks with dynamic ambient lighting transitions.

| **Short Break Mode (Teal Glow)** | **Long Break Mode (Amber Glow)** |
| :---: | :---: |
| ![Short Break Mode](assets/pomofocus_short_break.png) | ![Long Break Mode](assets/pomofocus_long_break.png) |
| *Teal ambient lighting during 5-minute break sessions* | *Warm amber lighting during 15-minute long break sessions* |

---

### 🎛️ 3D Backlight Controls & PRODUCTIVE+ Analytics

| **Spline 3D Backlight Controls** | **Productivity Intelligence & Heatmap** |
| :---: | :---: |
| ![3D Spline Controls Popover](assets/pomofocus_spline_controls.png) | ![Analytics Dashboard](assets/pomofocus_analytics_dashboard.png) |
| *Adjust glow intensity and toggle between 60FPS GPU & Spline 3D* | *GitHub-style weekly contribution heatmaps & focus logs* |

---

### 🏆 Achievements, Settings & Desktop Mini-Window

| **Streaks & Achievement Badges** | **Timer Settings Drawer** |
| :---: | :---: |
| ![Achievements and Badges Panel](assets/pomofocus_achievements_badges.png) | ![Timer Settings Panel](assets/pomofocus_settings_panel.png) |
| *Unlockable milestone badges (Novice, Scholar, Zenith)* | *Configure work durations, chimes, and auto-start rules* |

<br/>

<div align="center">

| **Desktop Pop-Out Mini Timer (`/mini`)** | **Transactional Authentication Portal** |
| :---: | :---: |
| <img src="assets/pomofocus_mini_timer.png" width="340" alt="Mini Window Timer"/> | <img src="assets/pomofocus_auth_login.png" width="480" alt="Auth Portal"/> |
| *Compact, always-on-top floating timer window for desktop workflows* | *Secure login, signup, and transactional password reset interface* |

</div>

---

## ✨ Core Features

- ☁️ **Cloud Synchronization**: Every focus session, streak counter, and achievement milestone is persisted to a serverless PostgreSQL database (Neon).
- 🔐 **Secure Session Auth**: Passport.js session-based authentication backed by `connect-pg-simple` and encrypted cookies.
- 🪟 **Desktop Mini-Window Mode**: Pop out a compact, content-only timer window (`/mini`) that stays alongside your code editor or notes.
- 📡 **Real-Time Cross-Window Sync**: Instant multi-tab state synchronization via the native BroadcastChannel API.
- 📊 **Productivity Intelligence**: GitHub-style activity heatmaps, streak maintenance, daily goal progress, and session breakdown charts.
- 🏆 **Gamified Achievements**: Milestone badges (Novice, Scholar, Deep Work Master, Zenith) with unlock notifications and share cards.
- 🎙️ **Synthesized Audio Announcements**: Customizable startup chimes and web speech audio feedback for hands-free productivity.

---


---

## Problem Statement & Solution

- **Problem:** Most browser timers lack cross-device persistence, distract users with cluttered layouts, or fail to maintain smooth visual responsiveness alongside audio/session telemetry.
- **Solution:** **PomoFocusTrack** combines a distraction-free `100vh` React 18 interface and WebGL/CSS ambient lighting with Express + Passport session auth, BroadcastChannel tab sync, and Neon Serverless PostgreSQL persistence via Drizzle ORM.

---

## System Architecture

```mermaid
flowchart LR
    Browser["React 18 + Vite UI (Tailwind · TanStack Query · BroadcastChannel)"] <-->|REST / Session Cookies| Express["Node.js + Express API"]
    Browser -->|WebGL Scene| Spline["Spline 3D / 60FPS GPU Backlight"]
    Express --> Auth["Passport.js + connect-pg-simple"]
    Express --> Drizzle["Drizzle ORM + Zod Validators"]
    Drizzle <--> Neon[("Neon Serverless PostgreSQL")]
    Express -->|Password Reset| Mail["Resend API / SMTP Nodemailer"]
```

## 📁 Project Architecture

```text
PomoFocusTrack/
├── assets/                     # HD Application screenshots & UI mockups
│   ├── pomofocus_hero_dashboard.png
│   ├── pomofocus_short_break.png
│   ├── pomofocus_long_break.png
│   ├── pomofocus_spline_controls.png
│   ├── pomofocus_analytics_dashboard.png
│   ├── pomofocus_achievements_badges.png
│   ├── pomofocus_settings_panel.png
│   ├── pomofocus_mini_timer.png
│   └── pomofocus_auth_login.png
├── client/                     # Frontend Application (React 18 + Vite)
│   ├── public/                 # Static web assets (favicon, docs.html)
│   └── src/
│       ├── components/         # Timer, Analytics, SplineBackground, SplineControls, Stats, Badges
│       ├── hooks/              # useAuth, useSessions, useToast hooks
│       ├── lib/                # React Query client & utility helpers
│       ├── pages/              # Home, AuthPage, MiniTimer, NotFound
│       └── index.css           # Design tokens, Tailwind utilities & custom keyframe animations
├── docs/                       # Project specifications & design docs
│   └── superpowers/specs/      # Spline 3D background technical specifications
├── server/                     # Backend API & Express Server
│   ├── auth.ts                 # Passport.js strategy & session handling
│   ├── db.ts                   # Neon PostgreSQL connection client
│   ├── email.ts                # Resend API & Nodemailer password reset service
│   ├── routes.ts               # REST API endpoints (/api/sessions, /api/auth)
│   ├── storage.ts              # Database access layer (Drizzle ORM)
│   └── index.ts                # Express entry point & static file server
├── shared/                     # Shared TypeScript Schemas & Zod Validators
│   └── schema.ts               # Database tables (users, pomodoro_sessions, settings)
└── dist/                       # Production bundle output (vite build + esbuild)
```

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, Tailwind CSS, Framer Motion, TanStack Query v5, Wouter, Lucide Icons |
| **Backend** | Node.js, Express, Passport.js, Zod, express-session, Connect-PG-Simple |
| **Database** | Neon PostgreSQL (Serverless), Drizzle ORM |
| **Integrations**| Resend API (Emails), Spline 3D WebGL, BroadcastChannel API, Web Audio API |

---

## 🌐 Live Application & Deployment

The application is deployed live and hosted on Render:

👉 **[Launch PomoFocusTrack](https://pomodoro-focus.onrender.com)**

---

---

## Installation & Environment Configuration

```bash
git clone https://github.com/sirshivansh/pomodoro-focus.git
cd pomodoro-focus
npm install
```

Create a `.env` file from `.env.example`:

```env
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
SESSION_SECRET=replace_with_a_strong_random_secret
RESEND_API_KEY=your_resend_api_key
FROM_EMAIL=noreply@yourdomain.com
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
NODE_ENV=development
PORT=5000
```

### Usage & Type Checking

```bash
# Push Drizzle schema to PostgreSQL
npm run db:push

# Start development server (Express + Vite)
npm run dev

# Type-check TypeScript across client, server, and shared
npm run check

# Production build & start
npm run build
npm start
```

*(Note: Type checking is configured via `npm run check`; no automated unit test runner is configured yet.)*

---

## Future Enhancements

- Add automated unit and API integration tests (`Vitest`) for session auth and timer state routes.
- Add focus session CSV/JSON export and calendar integration.

---

## Author & License

- **Author:** [Shivansh Mishra](https://github.com/sirshivansh)
- **License:** Distributed under the [MIT License](./LICENSE).

<div align="center">
  <br/>
  <p>Crafted with precision for modern focus enthusiasts.</p>
  <strong>POMOFOCUS TRACK</strong>
</div>
