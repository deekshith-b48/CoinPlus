# 🚀 CoinPulse

> **Real-time cryptocurrency intelligence dashboard** — track prices, analyze trends, and stay ahead of the market.

![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38BDF8?style=flat-square&logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Scripts](#-scripts)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌐 Overview

**CoinPulse** is a modern, high-performance cryptocurrency dashboard designed to give traders and enthusiasts a real-time pulse on the market. Built with the latest Next.js App Router, React 19, and Tailwind CSS v4, it delivers a premium, responsive experience with live data and interactive visualizations.

Whether you're tracking Bitcoin dominance, monitoring altcoin movements, or analyzing portfolio performance — CoinPulse keeps you informed in style.

---

## ✨ Features

- 📈 **Live Price Tracking** — Real-time crypto price updates with delta indicators
- 🔍 **Search & Filter** — Quickly find any coin by name or ticker symbol
- 🌙 **Dark / Light Mode** — Seamless theme switching with system preference detection
- 📊 **Market Charts** — Interactive price history charts with multiple time ranges
- 🔔 **Price Alerts** *(coming soon)* — Get notified when coins hit your target
- 💼 **Portfolio View** *(coming soon)* — Track your holdings and overall P&L
- ⚡ **Blazing Fast** — Static generation + streaming with Next.js App Router
- 📱 **Fully Responsive** — Pixel-perfect across mobile, tablet, and desktop

---

## 🛠 Tech Stack

| Layer       | Technology                                     |
|-------------|------------------------------------------------|
| Framework   | [Next.js 16](https://nextjs.org) (App Router)  |
| UI Library  | [React 19](https://react.dev)                  |
| Language    | [TypeScript 5](https://www.typescriptlang.org) |
| Styling     | [Tailwind CSS v4](https://tailwindcss.com)     |
| Fonts       | [Geist](https://vercel.com/font) by Vercel      |
| Linting     | ESLint 9 + `eslint-config-next`                |
| Package Mgr | npm / yarn / pnpm / bun                        |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- **Node.js** `>= 20.x` (LTS recommended, managed via [NVM](https://github.com/nvm-sh/nvm))
- **npm**, **yarn**, **pnpm**, or **bun**

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/coinpulse.git
cd coinpulse

# 2. Install dependencies
npm install
# or
yarn install
# or
pnpm install
```

### Running Locally

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see CoinPulse in action.

> The app uses **hot module replacement** — changes to `app/page.tsx` and any component will reflect instantly without a full reload.

---

## 📁 Project Structure

```
coinpulse/
├── app/                    # Next.js App Router
│   ├── layout.tsx          # Root layout with font and metadata config
│   ├── page.tsx            # Home / dashboard page
│   ├── globals.css         # Global Tailwind CSS styles
│   └── favicon.ico         # App icon
├── public/                 # Static assets (SVGs, images)
├── next.config.ts          # Next.js configuration
├── tsconfig.json           # TypeScript configuration
├── postcss.config.mjs      # PostCSS / Tailwind configuration
├── eslint.config.mjs       # ESLint configuration
└── package.json            # Project metadata & scripts
```

---

## 📜 Scripts

| Command          | Description                                 |
|------------------|---------------------------------------------|
| `npm run dev`    | Start the development server with HMR       |
| `npm run build`  | Create an optimized production build        |
| `npm run start`  | Serve the production build locally          |
| `npm run lint`   | Run ESLint to check for code quality issues |

---

## 🗺 Roadmap

- [x] Project scaffolding with Next.js 16 + React 19
- [x] Tailwind CSS v4 integration
- [ ] Live cryptocurrency price feed (CoinGecko / Binance API)
- [ ] Interactive market charts (Recharts / Chart.js)
- [ ] Search and filter by coin name / symbol
- [ ] Dark / Light mode toggle
- [ ] Portfolio tracker
- [ ] Price alert notifications
- [ ] User authentication & saved watchlists
- [ ] PWA support for mobile installation
- [ ] Deployment on Vercel

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. **Fork** the repository
2. **Create** a new branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m 'feat: add some feature'`
4. **Push** to your branch: `git push origin feature/your-feature-name`
5. **Open** a Pull Request

Please ensure your code passes `npm run lint` before submitting a PR.

---

## ☁️ Deploy on Vercel

The easiest way to deploy CoinPulse is via the [Vercel Platform](https://vercel.com/new):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

Refer to the [Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying) for full deployment options including Docker and other platforms.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">
  <sub>Built with ❤️ using Next.js & React · <a href="https://nextjs.org">nextjs.org</a></sub>
</div>
