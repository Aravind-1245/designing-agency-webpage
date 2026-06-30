# NEXUS | Next-Gen Digital Design & Development Studio

This project is an alternated premium variation of the **Design Agency Homepage** built as a part of the Next.js Developer Internship Task evaluation. This version features the **NEXUS** branding with gold and emerald-teal design configurations.

## 🌐 Live Demo & Repository
*   **GitHub Repository:** [designing-agency-webpage](https://github.com/Aravind-1245/designing-agency-webpage)
*   **Vercel Live Deployment:** `(To be configured upon Vercel link)`

---

## 🚀 Tech Stack Used

- **Framework**: [Next.js 13+ (App Router)](https://nextjs.org/) — Utilizing standard Server & Client Component separation, routing, optimization features, and viewport boundaries.
- **Language**: [TypeScript](https://www.typescriptlang.org/) — For type-safety and robust code patterns.
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) — For rapid styling, fully custom scrollbars, and dark mode variant classes.
- **Animations**: [AOS (Animate On Scroll)](https://michalsnik.github.io/aos/) — Supporting smooth scroll-triggered slide and fade animations on sections and cards.
- **Icons**: [Lucide React](https://lucide.dev/) — High-quality, clean, and customizable icon set.

---

## ✨ Features & Design Highlights (NEXUS Alternation)

1.  **Luxury Brand Aesthetics**: Fuses high-contrast emerald-teal, emerald-green, and warm amber-gold highlights on dark-gray layouts (`dark:bg-[#070b13]`). Includes custom ambient radial blurs.
2.  **Swapped Column Layout**: The Hero section displays custom circular frame illustration layouts on the left column, balancing text headers on the right column.
3.  **Numbered Services Card Grid**: Cards list index indicators (`01`, `02`, etc.) in place of default grids, leveraging top-right positions and glass-morphic backgrounds.
4.  **Minimalist 3-Column Portfolio Grid**: Expands the showcase grid into 3 columns, showing category labels and summaries below project images permanently, rather than purely overlaying them on hover.
5.  **Ultra-Minimalist Contact Inputs**: Inputs use bottom-borders and transparent inputs rather than fully bordered fields, resembling boutique design portfolios.
6.  **Dark Mode Toggle**: A responsive theme toggler in the header with persistent preferences stored in `localStorage`, using head scripts to prevent layout hydration flashes.
7.  **Performance Optimization**: Utilizes `next/image` for responsive, optimized, and layout-shift-free rendering of portfolio and background images.

---

## 🛠️ Setup & Running Locally

Ensure you have [Node.js (v18+)](https://nodejs.org/) installed on your machine.

1.  **Clone the Repository**:
    ```bash
    git clone <repository-url>
    cd design-agency-homepage
    ```

2.  **Install Dependencies**:
    ```bash
    npm install
    ```

3.  **Run Development Server**:
    ```bash
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) with your browser to view the homepage.

4.  **Build Production Bundle**:
    ```bash
    npm run build
    ```
