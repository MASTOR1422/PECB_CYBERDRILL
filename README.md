<!DOCTYPE html>
<html lang="fr" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PECB Certified Lead Ethical Hacker (CLEH) — K-2 GLOBAL BUSINESS SARLU</title>
  <style>
    /* ==========================================================================
       DESIGN SYSTEM & VARIABLES (100% OFFLINE / ZERO EXTERNAL DEPENDENCIES)
       ========================================================================== */
    :root {
      --bg-base: #060b14;
      --bg-surface: #0d1525;
      --bg-card: #121d33;
      --bg-card-hover: #172540;
      --bg-code: #080e1a;
      --border-subtle: #1e2e4d;
      --border-accent: #0ea5e9;
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --accent-cyan: #06b6d4;
      --accent-cyan-dim: rgba(6, 182, 212, 0.14);
      --accent-emerald: #10b981;
      --accent-emerald-dim: rgba(16, 185, 129, 0.15);
      --accent-amber: #f59e0b;
      --accent-amber-dim: rgba(245, 158, 11, 0.15);
      --accent-rose: #f43f5e;
      --accent-rose-dim: rgba(244, 63, 94, 0.15);
      --accent-indigo: #6366f1;
      --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
      --shadow-card: 0 10px 25px -5px rgba(0, 0, 0, 0.45), 0 8px 10px -6px rgba(0, 0, 0, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-base);
      background-image:
        radial-gradient(circle at 15% 0%, rgba(6, 182, 212, 0.08) 0%, transparent 40%),
        radial-gradient(circle at 85% 10%, rgba(99, 102, 241, 0.08) 0%, transparent 45%);
      color: var(--text-primary);
      line-height: 1.55;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
    }

    code, pre, .mono {
      font-family: var(--font-mono);
      background: var(--bg-code);
      color: #38bdf8;
      padding: 0.15rem 0.4rem;
      border-radius: 5px;
      border: 1px solid rgba(56, 189, 248, 0.2);
      font-size: 0.88em;
    }

    /* ==========================================================================
       HEADER & BRANDING
       ========================================================================== */
    header {
      background: rgba(13, 21, 37, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-subtle);
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .header-top {
      max-width: 1400px;
      margin: 0 auto;
      padding: 0.75rem 1.25rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .brand-block {
      display: flex;
      align-items: center;
      gap: 0.85rem;
    }

    .brand-shield {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: linear-gradient(135deg, #0284c7, #10b981);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 20px rgba(6, 182, 212, 0.35);
      flex-shrink: 0;
    }

    .brand-title h1 {
      font-size: 1.05rem;
      font-weight: 800;
      letter-spacing: 0.02em;
      color: var(--text-primary);
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .badge-total {
      background: var(--accent-cyan-dim);
      color: var(--accent-cyan);
      border: 1px solid rgba(6, 182, 212, 0.4);
      font-size: 0.75rem;
      padding: 0.12rem 0.55rem;
      border-radius: 999px;
      font-weight: 700;
    }

    .brand-signature {
      font-size: 0.76rem;
      color: var(--text-secondary);
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      align-items: center;
      margin-top: 0.15rem;
    }

    .brand-signature strong {
      color: var(--accent-emerald);
      font-weight: 700;
    }

    .header-nav {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      align-items: center;
    }

    .nav-btn {
      background: var(--bg-card);
      color: var(--text-secondary);
      border: 1px solid var(--border-subtle);
      padding: 0.48rem 0.85rem;
      border-radius: var(--radius-sm);
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.18s ease;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
    }

    .nav-btn:hover {
      background: var(--bg-card-hover);
      color: var(--text-primary);
      border-color: var(--accent-cyan);
    }

    .nav-btn.active {
      background: var(--accent-cyan-dim);
      color: var(--accent-cyan);
      border-color: var(--accent-cyan);
    }

    /* ==========================================================================
       MAIN CONTAINER
       ========================================================================== */
    main {
      flex: 1;
      max-width: 1400px;
      width: 100%;
      margin: 0 auto;
      padding: 1.5rem 1.25rem 2.5rem;
    }

    .hidden {
      display: none !important;
    }

    /* ==========================================================================
       DASHBOARD VIEW
       ========================================================================== */
    .hero-banner {
      background: linear-gradient(135deg, rgba(18, 29, 51, 0.95), rgba(13, 21, 37, 0.95));
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 1.5rem;
      margin-bottom: 1.5rem;
      box-shadow: var(--shadow-card);
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 1.5rem;
      align-items: center;
    }

    @media (max-width: 900px) {
      .hero-banner {
        grid-template-columns: 1fr;
      }
    }

    .hero-title {
      font-size: 1.45rem;
      font-weight: 800;
      margin-bottom: 0.5rem;
      background: linear-gradient(90deg, #f8fafc, #38bdf8);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-desc {
      color: var(--text-secondary);
      font-size: 0.92rem;
      margin-bottom: 1.1rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
    }

    .btn-primary {
      background: linear-gradient(135deg, #0284c7, #06b6d4);
      color: #fff;
      border: none;
      padding: 0.68rem 1.15rem;
      border-radius: var(--radius-sm);
      font-weight: 700;
      font-size: 0.88rem;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      box-shadow: 0 4px 14px rgba(6, 182, 212, 0.35);
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 6px 20px rgba(6, 182, 212, 0.5);
    }

    .btn-emerald {
      background: linear-gradient(135deg, #059669, #10b981);
      color: #fff;
      border: none;
      padding: 0.68rem 1.15rem;
      border-radius: var(--radius-sm);
      font-weight: 700;
      font-size: 0.88rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      box-shadow: 0 4px 14px rgba(16, 185, 129, 0.3);
    }

    .btn-emerald:hover {
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: var(--bg-surface);
      color: var(--text-primary);
      border: 1px solid var(--border-subtle);
      padding: 0.65rem 1rem;
      border-radius: var(--radius-sm);
      font-weight: 600;
      font-size: 0.86rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      transition: all 0.15s ease;
    }

    .btn-secondary:hover {
      border-color: var(--accent-cyan);
      background: var(--bg-card-hover);
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.75rem;
    }

    .stat-box {
      background: var(--bg-base);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 0.9rem 1rem;
    }

    .stat-label {
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      font-weight: 700;
    }

    .stat-value {
      font-size: 1.45rem;
      font-weight: 800;
      margin-top: 0.2rem;
      color: var(--text-primary);
    }

    .stat-sub {
      font-size: 0.76rem;
      color: var(--text-secondary);
      margin-top: 0.15rem;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1rem;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .section-title {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-primary);
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .modules-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(380px, 1fr));
      gap: 1rem;
    }

    @media (max-width: 460px) {
      .modules-grid {
        grid-template-columns: 1fr;
      }
    }

    .module-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1.2rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.18s ease, border-color 0.18s ease;
      box-shadow: 0 4px 15px rgba(0, 0, 0, 0.25);
    }

    .module-card:hover {
      transform: translateY(-2px);
      border-color: var(--accent-cyan);
    }

    .module-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 0.75rem;
      margin-bottom: 0.65rem;
    }

    .module-badge {
      font-size: 0.72rem;
      font-weight: 800;
      text-transform: uppercase;
      padding: 0.2rem 0.6rem;
      border-radius: 6px;
      background: var(--accent-cyan-dim);
      color: var(--accent-cyan);
      border: 1px solid rgba(6, 182, 212, 0.3);
    }

    .module-count {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--text-secondary);
      font-family: var(--font-mono);
    }

    .module-title {
      font-size: 1.02rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 0.4rem;
    }

    .module-desc {
      font-size: 0.83rem;
      color: var(--text-secondary);
      margin-bottom: 1rem;
    }

    .progress-wrap {
      margin-bottom: 0.9rem;
    }

    .progress-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.76rem;
      color: var(--text-secondary);
      margin-bottom: 0.3rem;
    }

    .progress-bar {
      width: 100%;
      height: 7px;
      background: var(--bg-base);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid var(--border-subtle);
    }

    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--accent-cyan), var(--accent-emerald));
      border-radius: 999px;
      transition: width 0.35s ease;
    }

    .module-footer {
      display: flex;
      gap: 0.5rem;
    }

    .module-footer button {
      flex: 1;
      justify-content: center;
    }

    /* ==========================================================================
       QUIZ / EXAM WORKSPACE
       ========================================================================== */
    .quiz-toolbar {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 0.85rem 1.1rem;
      margin-bottom: 1rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .quiz-info {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.6rem;
    }

    .q-counter-badge {
      background: var(--bg-base);
      border: 1px solid var(--accent-cyan);
      color: var(--accent-cyan);
      font-family: var(--font-mono);
      font-weight: 800;
      font-size: 0.88rem;
      padding: 0.3rem 0.7rem;
      border-radius: var(--radius-sm);
    }

    .diff-badge {
      font-size: 0.74rem;
      font-weight: 700;
      padding: 0.25rem 0.6rem;
      border-radius: 6px;
      text-transform: uppercase;
    }

    .diff-Fondamental { background: var(--accent-emerald-dim); color: var(--accent-emerald); }
    .diff-Intermédiaire { background: var(--accent-amber-dim); color: var(--accent-amber); }
    .diff-Avancé { background: var(--accent-rose-dim); color: var(--accent-rose); }

    .lang-switcher {
      display: inline-flex;
      background: var(--bg-base);
      padding: 0.22rem;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-subtle);
      gap: 0.2rem;
    }

    .lang-btn {
      background: transparent;
      border: none;
      color: var(--text-secondary);
      font-size: 0.78rem;
      font-weight: 700;
      padding: 0.32rem 0.65rem;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .lang-btn.active {
      background: var(--accent-cyan);
      color: #04101d;
    }

    .timer-box {
      font-family: var(--font-mono);
      font-weight: 800;
      font-size: 0.95rem;
      padding: 0.3rem 0.75rem;
      border-radius: var(--radius-sm);
      background: var(--accent-amber-dim);
      color: var(--accent-amber);
      border: 1px solid rgba(245, 158, 11, 0.4);
    }

    .jump-box {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      font-size: 0.8rem;
      color: var(--text-secondary);
    }

    .jump-box input {
      width: 68px;
      background: var(--bg-base);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      padding: 0.3rem 0.45rem;
      border-radius: 6px;
      font-family: var(--font-mono);
      font-size: 0.82rem;
    }

    /* BILINGUAL SIDE-BY-SIDE GRID */
    .bilingual-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      margin-bottom: 1rem;
    }

    .bilingual-grid.mode-en {
      grid-template-columns: 1fr;
    }
    .bilingual-grid.mode-en .col-fr {
      display: none;
    }

    .bilingual-grid.mode-fr {
      grid-template-columns: 1fr;
    }
    .bilingual-grid.mode-fr .col-en {
      display: none;
    }

    @media (max-width: 860px) {
      .bilingual-grid {
        grid-template-columns: 1fr;
      }
    }

    .lang-pane {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-card);
    }

    .lang-pane.col-en {
      border-top: 3px solid var(--accent-cyan);
    }

    .lang-pane.col-fr {
      border-top: 3px solid var(--accent-emerald);
    }

    .pane-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 0.85rem;
      padding-bottom: 0.55rem;
      border-bottom: 1px solid var(--border-subtle);
    }

    .pane-tag {
      font-size: 0.74rem;
      font-weight: 800;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
    }

    .col-en .pane-tag { color: var(--accent-cyan); }
    .col-fr .pane-tag { color: var(--accent-emerald); }

    .question-stem {
      font-size: 1.02rem;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 1.15rem;
      line-height: 1.6;
    }

    .options-list {
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
      margin-top: auto;
    }

    .option-item {
      background: var(--bg-surface);
      border: 1.5px solid var(--border-subtle);
      border-radius: var(--radius-sm);
      padding: 0.75rem 0.9rem;
      cursor: pointer;
      display: flex;
      align-items: flex-start;
      gap: 0.75rem;
      transition: all 0.15s ease;
      text-align: left;
      color: var(--text-primary);
      font-size: 0.92rem;
    }

    .option-item:hover {
      background: var(--bg-card-hover);
      border-color: var(--accent-cyan);
    }

    .option-letter {
      width: 26px;
      height: 26px;
      border-radius: 6px;
      background: var(--bg-base);
      border: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 0.8rem;
      font-family: var(--font-mono);
      flex-shrink: 0;
      color: var(--text-secondary);
    }

    .option-item.selected {
      background: var(--accent-cyan-dim);
      border-color: var(--accent-cyan);
    }

    .option-item.selected .option-letter {
      background: var(--accent-cyan);
      color: #04101d;
      border-color: var(--accent-cyan);
    }

    .option-item.correct {
      background: var(--accent-emerald-dim) !important;
      border-color: var(--accent-emerald) !important;
    }

    .option-item.correct .option-letter {
      background: var(--accent-emerald) !important;
      color: #03150e !important;
      border-color: var(--accent-emerald) !important;
    }

    .option-item.wrong {
      background: var(--accent-rose-dim) !important;
      border-color: var(--accent-rose) !important;
    }

    .option-item.wrong .option-letter {
      background: var(--accent-rose) !important;
      color: #fff !important;
      border-color: var(--accent-rose) !important;
    }

    /* EXPLANATION PANEL */
    .explanation-box {
      background: var(--bg-card);
      border: 1px solid var(--accent-emerald);
      border-radius: var(--radius-md);
      padding: 1.2rem;
      margin-bottom: 1rem;
      box-shadow: var(--shadow-card);
    }

    .explanation-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 0.8rem;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .exp-status {
      font-weight: 800;
      font-size: 0.95rem;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
    }

    .exp-ref {
      font-size: 0.78rem;
      font-family: var(--font-mono);
      color: var(--accent-cyan);
      background: var(--bg-base);
      padding: 0.25rem 0.6rem;
      border-radius: 6px;
      border: 1px solid var(--border-subtle);
    }

    .exp-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
    }

    @media (max-width: 860px) {
      .exp-grid {
        grid-template-columns: 1fr;
      }
    }

    .exp-col {
      background: var(--bg-surface);
      padding: 0.9rem;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-subtle);
      font-size: 0.88rem;
      color: var(--text-secondary);
    }

    .exp-col strong {
      display: block;
      margin-bottom: 0.35rem;
      font-size: 0.76rem;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .exp-col.en strong { color: var(--accent-cyan); }
    .exp-col.fr strong { color: var(--accent-emerald); }

    /* QUIZ BOTTOM NAV */
    .quiz-footer-nav {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      padding: 0.9rem 1.1rem;
      border-radius: var(--radius-md);
    }

    .palette-drawer {
      margin-top: 1rem;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1rem;
    }

    .palette-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(40px, 1fr));
      gap: 0.35rem;
      max-height: 220px;
      overflow-y: auto;
      padding-right: 0.25rem;
    }

    .pal-btn {
      background: var(--bg-base);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 0.74rem;
      padding: 0.35rem 0;
      border-radius: 5px;
      cursor: pointer;
    }

    .pal-btn.current {
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
      font-weight: 800;
    }

    .pal-btn.answered-ok {
      background: var(--accent-emerald-dim);
      border-color: var(--accent-emerald);
      color: var(--accent-emerald);
    }

    .pal-btn.answered-ko {
      background: var(--accent-rose-dim);
      border-color: var(--accent-rose);
      color: var(--accent-rose);
    }

    .pal-btn.answered-exam {
      background: var(--accent-cyan-dim);
      border-color: var(--accent-cyan);
      color: var(--text-primary);
    }

    /* ==========================================================================
       EXPLORER & GLOSSARY VIEWS
       ========================================================================== */
    .search-bar-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 1.2rem;
      background: var(--bg-card);
      padding: 1rem;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-subtle);
    }

    .search-input {
      flex: 1;
      min-width: 240px;
      background: var(--bg-base);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      padding: 0.65rem 0.9rem;
      border-radius: var(--radius-sm);
      font-size: 0.9rem;
    }

    .search-input:focus {
      outline: none;
      border-color: var(--accent-cyan);
    }

    .filter-select {
      background: var(--bg-base);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      padding: 0.65rem 0.9rem;
      border-radius: var(--radius-sm);
      font-size: 0.88rem;
    }

    .explorer-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1.1rem;
      margin-bottom: 0.85rem;
    }

    .glossary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
      gap: 0.9rem;
    }

    .glossary-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1rem;
    }

    .glossary-term {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
      padding-bottom: 0.45rem;
      border-bottom: 1px solid var(--border-subtle);
    }

    .term-en {
      font-weight: 800;
      color: var(--accent-cyan);
      font-size: 0.95rem;
    }

    .term-fr {
      font-weight: 700;
      color: var(--accent-emerald);
      font-size: 0.88rem;
    }

    /* ==========================================================================
       EXAM RESULT SUMMARY
       ========================================================================== */
    .result-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 2rem;
      text-align: center;
      max-width: 720px;
      margin: 1rem auto;
      box-shadow: var(--shadow-card);
    }

    .score-circle {
      width: 130px;
      height: 130px;
      border-radius: 50%;
      margin: 0 auto 1.2rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      border: 5px solid var(--accent-cyan);
      background: var(--bg-base);
    }

    /* ==========================================================================
       CUSTOM TOAST / MODAL (NO ALERT/CONFIRM)
       ========================================================================== */
    .toast {
      position: fixed;
      bottom: 1.25rem;
      right: 1.25rem;
      background: var(--bg-card);
      border: 1px solid var(--accent-cyan);
      color: var(--text-primary);
      padding: 0.8rem 1.1rem;
      border-radius: var(--radius-sm);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
      z-index: 100;
      font-size: 0.86rem;
      font-weight: 600;
      display: none;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(3, 7, 15, 0.8);
      backdrop-filter: blur(4px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 90;
      padding: 1rem;
    }

    .modal-box {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1.5rem;
      max-width: 440px;
      width: 100%;
    }

    /* ==========================================================================
       FOOTER SIGNATURE
       ========================================================================== */
    footer {
      background: var(--bg-surface);
      border-top: 1px solid var(--border-subtle);
      padding: 1.25rem;
      margin-top: auto;
    }

    .footer-inner {
      max-width: 1400px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 0.75rem;
      font-size: 0.8rem;
      color: var(--text-secondary);
    }

    .footer-brand {
      color: var(--text-primary);
      font-weight: 700;
    }

    .footer-contact {
      color: var(--accent-cyan);
      font-family: var(--font-mono);
      font-weight: 600;
    }

    /* ==========================================================================
       COURSES & LABS TAB + ANALYTICS RUBRICS (RESPONSIVE)
       ========================================================================== */
    .course-tabs-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-bottom: 1.15rem;
      background: var(--bg-card);
      padding: 0.65rem;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-subtle);
    }

    .course-pill {
      background: var(--bg-base);
      color: var(--text-secondary);
      border: 1px solid var(--border-subtle);
      padding: 0.45rem 0.85rem;
      border-radius: var(--radius-sm);
      font-size: 0.8rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .course-pill:hover, .course-pill.active {
      background: var(--accent-cyan-dim);
      color: var(--accent-cyan);
      border-color: var(--accent-cyan);
    }

    .lesson-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(360px, 1fr));
      gap: 1rem;
    }

    @media (max-width: 440px) {
      .lesson-grid {
        grid-template-columns: 1fr;
      }
    }

    .lesson-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 1.2rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: var(--shadow-card);
    }

    .lesson-card h3 {
      font-size: 1rem;
      color: var(--text-primary);
      margin: 0.45rem 0;
    }

    .lesson-points {
      margin: 0.65rem 0 1rem 1.1rem;
      font-size: 0.84rem;
      color: var(--text-secondary);
    }

    .lesson-points li {
      margin-bottom: 0.35rem;
    }

    .rubric-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.45rem;
      margin-bottom: 1rem;
    }

    .rubric-chip {
      background: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      padding: 0.38rem 0.75rem;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
    }

    .rubric-chip.active {
      background: var(--accent-emerald-dim);
      border-color: var(--accent-emerald);
      color: var(--accent-emerald);
    }

    .exp-deep-box {
      margin-top: 0.75rem;
      padding-top: 0.65rem;
      border-top: 1px dashed var(--border-subtle);
      font-size: 0.82rem;
      color: var(--text-muted);
    }
  </style>
</head>
<body>

  <!-- ========================================================================
       HEADER OFFICIEL SIGNÉ K-2 GLOBAL BUSINESS SARLU
       ======================================================================== -->
  <header>
    <div class="header-top">
      <div class="brand-block">
        <div class="brand-shield" aria-hidden="true">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
            <path d="m9 12 2 2 4-4"/>
          </svg>
        </div>
        <div class="brand-title">
          <h1>
            PECB Certified Lead Ethical Hacker (CLEH)
            <span class="badge-total" id="headerTotalBadge">2 000 QCM</span>
          </h1>
          <div class="brand-signature">
            <span><strong>K-2 GLOBAL BUSINESS SARLU</strong></span>
            <span>•</span>
            <span>Département : <strong>IT-DevSecOps</strong></span>
            <span>•</span>
            <span>Créateur : <strong>ANANIAS KASANDA</strong></span>
            <span>•</span>
            <span class="mono">+243 81 997 8801</span>
          </div>
        </div>
      </div>

      <nav class="header-nav" aria-label="Navigation principale">
        <button class="nav-btn active" id="nav-dashboard" onclick="switchView('dashboard')">📊 Tableau de bord</button>
        <button class="nav-btn" id="nav-courses" onclick="switchView('courses')">📖 Cours & Labs (Day 1–4)</button>
        <button class="nav-btn" id="nav-quiz" onclick="startAllPractice()">🎯 Entraînement (2000 QCM)</button>
        <button class="nav-btn" id="nav-exam" onclick="startMockExam()">⏱️ Examen Blanc (80 QCM)</button>
        <button class="nav-btn" id="nav-explorer" onclick="switchView('explorer')">🔍 Explorateur EN/FR</button>
        <button class="nav-btn" id="nav-glossary" onclick="switchView('glossary')">📘 Glossaire CLEH</button>
      </nav>
    </div>
  </header>

  <!-- ========================================================================
       MAIN CONTENT AREA
       ======================================================================== -->
  <main>
    <!-- 1. DASHBOARD VIEW -->
    <section id="view-dashboard">
      <div class="hero-banner">
        <div>
          <div class="hero-title">Plateforme Intégrale PECB CLEH (Day 1 à Day 4) — 2 000 Scénarios & Cours</div>
          <p class="hero-desc">
            Préparation haute fidélité à la certification <strong>PECB Certified Lead Ethical Hacker (CLEH v2.0)</strong>. Intègre les cours complets <strong>Day 1, Day 2, Day 3 &amp; Day 4</strong> (nettoyage des artefacts, anti-incident response &amp; anti-forensics, exfiltration HTTP/DNS/SMTP/Cloud/Stéganographie, rapport final et processus de certification PECB), les travaux pratiques officiels et <strong>2 000 QCM situationnels bilingues (EN/FR)</strong> sans indices évidents.
          </p>
          <div class="hero-actions">
            <button class="btn-primary" onclick="startMockExam()">⏱️ Examen Blanc PECB (80 QCM / 3h)</button>
            <button class="btn-emerald" onclick="startAllPractice()">🚀 Pratiquer les 2 000 QCM</button>
            <button class="btn-secondary" onclick="switchView('courses')">📖 Étudier les Cours (Day 1–4)</button>
            <button class="btn-secondary" onclick="startMistakesReview()">⚠️ Réviser mes erreurs (<span id="mistakeCountBtn">0</span>)</button>
            <button class="btn-secondary" onclick="startFavoritesReview()">⭐ Favoris (<span id="favCountBtn">0</span>)</button>
          </div>
        </div>

        <div class="stats-grid">
          <div class="stat-box">
            <div class="stat-label">Banque Certifiée</div>
            <div class="stat-value" style="color: var(--accent-cyan);" id="statTotalQ">2 000 QCM</div>
            <div class="stat-sub">15 rubriques • Day 1 à Day 4 + Labs</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">Progression Temps Réel</div>
            <div class="stat-value" id="statAnswered">0 / 2000</div>
            <div class="stat-sub" id="statProgressPct">0% complété</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">Taux de Réussite</div>
            <div class="stat-value" style="color: var(--accent-emerald);" id="statAccuracy">0%</div>
            <div class="stat-sub">Seuil PECB officiel : 70%</div>
          </div>
          <div class="stat-box">
            <div class="stat-label">Gestion Sauvegarde</div>
            <div style="margin-top: 0.45rem;">
              <button class="btn-secondary" style="padding: 0.35rem 0.65rem; font-size: 0.76rem; color: var(--accent-rose);" onclick="openResetModal()">🗑️ Réinitialiser progrès</button>
            </div>
            <div class="stat-sub">Stockage local hors-ligne</div>
          </div>
        </div>
      </div>

      <div class="section-header">
        <h2 class="section-title">📚 Rubriques &amp; Domaines de Compétence PECB CLEH (2 000 Questions)</h2>
        <span style="font-size: 0.82rem; color: var(--text-secondary);">Filtrez par jour de cours (Day 1 à Day 4) ou lancez une rubrique ciblée</span>
      </div>

      <div class="rubric-bar" id="dashboardRubricFilter">
        <button class="rubric-chip active" onclick="filterDashboardModules('all', this)">Toutes les rubriques (15)</button>
        <button class="rubric-chip" onclick="filterDashboardModules('Day 1', this)">📘 Day 1 : Cadre, Standards &amp; Linux</button>
        <button class="rubric-chip" onclick="filterDashboardModules('Day 2', this)">📗 Day 2 : OSINT, Recon &amp; Vulnérabilités</button>
        <button class="rubric-chip" onclick="filterDashboardModules('Day 3', this)">📙 Day 3 : Threat Modeling, Web &amp; Exploit</button>
        <button class="rubric-chip" onclick="filterDashboardModules('Day 4', this)">📕 Day 4 : Post-Engagement, Exfiltration &amp; Rapport</button>
        <button class="rubric-chip" onclick="filterDashboardModules('Labs', this)">🧪 Labs Pratiques (Day 1–4)</button>
      </div>

      <div class="modules-grid" id="modulesContainer"></div>
    </section>

    <!-- 1B. COURSES & LABS VIEW -->
    <section id="view-courses" class="hidden">
      <div class="section-header">
        <h2 class="section-title">📖 Cours Officiels PECB CLEH (Day 1, Day 2, Day 3, Day 4) &amp; Guides de Labs</h2>
        <span style="font-size: 0.82rem; color: var(--text-secondary);">Fiches synthétiques bilingues alignées avec les 2 000 QCM</span>
      </div>

      <div class="course-tabs-bar" id="courseCategoryTabs">
        <button class="course-pill active" onclick="renderCourseLessons('all', this)">Tous les cours &amp; labs</button>
        <button class="course-pill" onclick="renderCourseLessons('Day 1', this)">Day 1 : Fondamentaux, Standards &amp; Pré-engagement</button>
        <button class="course-pill" onclick="renderCourseLessons('Day 2', this)">Day 2 : Anonymat, OSINT, Recon Active &amp; CVE/CVSS</button>
        <button class="course-pill" onclick="renderCourseLessons('Day 3', this)">Day 3 : Threat Modeling, Server/Client-Side &amp; Hardening</button>
        <button class="course-pill" onclick="renderCourseLessons('Day 4', this)">Day 4 : Artefacts, Exfiltration, Rapport &amp; Certification</button>
        <button class="course-pill" onclick="renderCourseLessons('Lab', this)">Labs : NodeJS, ADExplorer, Active Recon &amp; Day 4</button>
      </div>

      <div class="lesson-grid" id="courseLessonsGrid"></div>
    </section>

    <!-- 2. QUIZ / EXAM VIEW -->
    <section id="view-quiz" class="hidden">
      <div class="quiz-toolbar">
        <div class="quiz-info">
          <span class="q-counter-badge" id="quizCounter">Q. 1 / 2000</span>
          <span class="module-badge" id="quizModuleBadge">Rubrique 1</span>
          <span class="diff-badge diff-Fondamental" id="quizDiffBadge">Fondamental</span>
          <button class="btn-secondary" id="favToggleBtn" style="padding: 0.28rem 0.6rem; font-size: 0.8rem;" onclick="toggleFavoriteCurrent()">☆ Favori</button>
        </div>

        <div style="display: flex; flex-wrap: wrap; align-items: center; gap: 0.6rem;">
          <div class="timer-box hidden" id="examTimerBox">⏱️ 03:00:00</div>

          <div class="lang-switcher" role="group" aria-label="Mode d'affichage linguistique">
            <button class="lang-btn active" id="btn-lang-both" onclick="setLangMode('both')">🇬🇧 / 🇫🇷 Côte à côte</button>
            <button class="lang-btn" id="btn-lang-en" onclick="setLangMode('en')">🇬🇧 EN Seul</button>
            <button class="lang-btn" id="btn-lang-fr" onclick="setLangMode('fr')">🇫🇷 FR Seul</button>
          </div>

          <div class="jump-box">
            <label for="jumpInput">Aller à :</label>
            <input type="number" id="jumpInput" min="1" max="2000" placeholder="1-2000" onkeydown="if(event.key==='Enter') jumpToQuestion()" />
            <button class="btn-secondary" style="padding: 0.28rem 0.55rem; font-size: 0.78rem;" onclick="jumpToQuestion()">OK</button>
          </div>
        </div>
      </div>

      <!-- BILINGUAL 2-COLUMN QUESTION & OPTIONS -->
      <div class="bilingual-grid" id="bilingualGrid">
        <!-- LEFT COLUMN: ENGLISH -->
        <div class="lang-pane col-en">
          <div class="pane-header">
            <span class="pane-tag">🇬🇧 EN — Official PECB Exam Scenario</span>
            <span style="font-size: 0.74rem; color: var(--text-muted);" id="qIdEn">#CLEH-0001</span>
          </div>
          <div class="question-stem" id="stemEn"></div>
          <div class="options-list" id="optionsEn"></div>
        </div>

        <!-- RIGHT COLUMN: FRENCH -->
        <div class="lang-pane col-fr">
          <div class="pane-header">
            <span class="pane-tag">🇫🇷 FR — Scénario & Analyse Approfondie</span>
            <span style="font-size: 0.74rem; color: var(--text-muted);" id="qIdFr">#CLEH-0001</span>
          </div>
          <div class="question-stem" id="stemFr"></div>
          <div class="options-list" id="optionsFr"></div>
        </div>
      </div>

      <!-- BILINGUAL EXPLANATION PANEL -->
      <div class="explanation-box hidden" id="explanationBox">
        <div class="explanation-header">
          <span class="exp-status" id="expStatusText"></span>
          <span class="exp-ref" id="expRefText"></span>
        </div>
        <div class="exp-grid">
          <div class="exp-col en">
            <strong>🇬🇧 Official Rationale & Distractor Elimination (English)</strong>
            <div id="expTextEn"></div>
          </div>
          <div class="exp-col fr">
            <strong>🇫🇷 Correction Détaillée & Analyse des Pièges (Français)</strong>
            <div id="expTextFr"></div>
          </div>
        </div>
      </div>

      <!-- NAVIGATION CONTROLS -->
      <div class="quiz-footer-nav">
        <div style="display: flex; gap: 0.5rem; flex-wrap: wrap;">
          <button class="btn-secondary" onclick="prevQuestion()">⬅️ Précédente</button>
          <button class="btn-primary" onclick="nextQuestion()">Suivante ➡️</button>
        </div>

        <div style="display: flex; gap: 0.5rem; flex-wrap: wrap;">
          <button class="btn-secondary" onclick="togglePalette()">🔢 Grille des questions</button>
          <button class="btn-emerald hidden" id="submitExamBtn" onclick="finishMockExam()">✅ Terminer & Noter l'Examen Blanc</button>
        </div>
      </div>

      <!-- QUESTION PALETTE -->
      <div class="palette-drawer hidden" id="paletteDrawer">
        <div style="display: flex; justify-content: space-between; margin-bottom: 0.6rem; font-size: 0.82rem; color: var(--text-secondary);">
          <span>Navigation rapide dans la session active</span>
          <span>Vert = Réussi | Rouge = À revoir | Cyan = En cours</span>
        </div>
        <div class="palette-grid" id="paletteGrid"></div>
      </div>
    </section>

    <!-- 3. EXAM RESULT VIEW -->
    <section id="view-result" class="hidden">
      <div class="result-card">
        <div class="score-circle" id="resultCircle">
          <span style="font-size: 1.8rem;" id="resultPct">0%</span>
          <span style="font-size: 0.72rem; color: var(--text-secondary);" id="resultFraction">0 / 80</span>
        </div>
        <h2 style="font-size: 1.45rem; margin-bottom: 0.5rem;" id="resultHeadline">Résultat de l'Examen Blanc</h2>
        <p style="color: var(--text-secondary); margin-bottom: 1.5rem;" id="resultSubtext"></p>
        <div style="display: flex; justify-content: center; gap: 0.75rem; flex-wrap: wrap;">
          <button class="btn-primary" onclick="reviewExamAnswers()">🔍 Revoir les corrections côte à côte</button>
          <button class="btn-secondary" onclick="switchView('dashboard')">📊 Retour au tableau de bord</button>
        </div>
      </div>
    </section>

    <!-- 4. EXPLORER VIEW (ALL 2000 QUESTIONS SEARCHABLE) -->
    <section id="view-explorer" class="hidden">
      <div class="section-header">
        <h2 class="section-title">🔍 Explorateur Intégral (2 000 QCM Bilingues EN / FR)</h2>
        <span style="font-size: 0.82rem; color: var(--text-secondary);" id="explorerCountLabel">Affichage de 2 000 questions</span>
      </div>

      <div class="search-bar-wrap">
        <input type="text" class="search-input" id="explorerSearch" placeholder="Rechercher un concept EN ou FR (ex: Auditpol, elsave, WinZapper, DNS Tunneling, dnscat2, Rclone, VeraCrypt, 31 CPD, AMF, STRIDE, EternalBlue)..." oninput="renderExplorer()" />
        <select class="filter-select" id="explorerModuleFilter" onchange="renderExplorer()">
          <option value="all">Toutes les rubriques (2 000 QCM)</option>
          <option value="1">Rubrique 1 : Day 1 — Cadre PECB, ISO 27001/27032, PTES, OSSTMM, ISSAF</option>
          <option value="2">Rubrique 2 : Day 1 — CIA Triad, Stratégies, Acteurs &amp; Cyberattaques</option>
          <option value="3">Rubrique 3 : Day 1 — Linux FHS, Commandes CLI, Kali &amp; Outils</option>
          <option value="4">Rubrique 4 : Day 1 — Pré-engagement, Scope, SOW, RoE &amp; GDPR/PCI/HIPAA</option>
          <option value="5">Rubrique 5 : Day 2 — Anonymat (Tor, VPN, Proxy) &amp; OSINT (Shodan, Maltego, SecurityTrails)</option>
          <option value="6">Rubrique 6 : Day 2 — Recon Active (Ping TTL, Traceroute, Nslookup, Whois, Recon-ng, Nmap)</option>
          <option value="7">Rubrique 7 : Day 2 — Ingénierie Sociale, Whaling, Clone Phishing &amp; Gophish/M365</option>
          <option value="8">Rubrique 8 : Day 2 — Vulnérabilités ISO 27005, Zero-Day, CVE, CVSS &amp; ExploitDB</option>
          <option value="9">Rubrique 9 : Day 3 — Threat Modeling (STRIDE, PASTA, Attack Trees, Diamond Model)</option>
          <option value="10">Rubrique 10 : Day 3 — Attaques Server-Side &amp; Client-Side, EternalBlue, DoublePulsar &amp; Hardening</option>
          <option value="11">Rubrique 11 : Day 4 — Nettoyage &amp; Destruction d'Artefacts (Anti-IR, Anti-Forensics, Auditpol, elsave)</option>
          <option value="12">Rubrique 12 : Day 4 — Exfiltration de Données (HTTP/User-Agent, DNS Tunneling, SMTP, Cloud, Stéganographie)</option>
          <option value="13">Rubrique 13 : Day 4 — Rapport de Pentest (Classification Top Secret, 7-Zip/VeraCrypt) &amp; Processus PECB</option>
          <option value="14">Rubrique 14 : Lab — NodeJS File Upload &amp; Path Traversal (Angels &amp; Scooters)</option>
          <option value="15">Rubrique 15 : Labs — Active Directory (ADExplorer), Active Recon &amp; Day 4 Post-Exploit</option>
        </select>
      </div>

      <div id="explorerList"></div>
    </section>

    <!-- 5. GLOSSARY VIEW -->
    <section id="view-glossary" class="hidden">
      <div class="section-header">
        <h2 class="section-title">📘 Glossaire Officiel Bilingue PECB CLEH (Day 1 – Day 4 &amp; Labs)</h2>
        <span style="font-size: 0.82rem; color: var(--text-secondary);">Terminologie clé Anglais ↔ Français</span>
      </div>

      <div class="search-bar-wrap">
        <input type="text" class="search-input" id="glossarySearch" placeholder="Filtrer le glossaire (ex: Anti-forensics, Auditpol, DNS Tunneling, Rclone, VeraCrypt, AMF, CPD, DoublePulsar, STRIDE)..." oninput="renderGlossary()" />
      </div>

      <div class="glossary-grid" id="glossaryGrid"></div>
    </section>
  </main>

  <!-- ========================================================================
       FOOTER OFFICIEL SIGNÉ K-2 GLOBAL BUSINESS SARLU
       ======================================================================== -->
  <footer>
    <div class="footer-inner">
      <div>
        <span class="footer-brand">K-2 GLOBAL BUSINESS SARLU</span> (K-2 GLOBAL BUSINESS) — Département <span class="footer-brand">IT-DevSecOps</span>
      </div>
      <div>
        Conception &amp; Ingénierie Pédagogique : <span class="footer-brand">ANANIAS KASANDA</span> | Contact : <span class="footer-contact">+243 81 997 8801 (+243819978801)</span>
      </div>
      <div>
        Certification : <strong>PECB Certified Lead Ethical Hacker (CLEH)</strong> • Programme Complet : <strong>Day 1 – Day 4 (2 000 QCM &amp; Cours)</strong>
      </div>
    </div>
  </footer>

  <!-- CUSTOM MODAL FOR RESET CONFIRMATION (NO NATIVE CONFIRM/ALERT) -->
  <div class="modal-backdrop hidden" id="resetModal">
    <div class="modal-box">
      <h3 style="margin-bottom: 0.5rem; font-size: 1.1rem;">Réinitialiser la progression ?</h3>
      <p style="font-size: 0.88rem; color: var(--text-secondary); margin-bottom: 1.2rem;">
        Toutes vos réponses enregistrées, vos statistiques par module et vos favoris seront effacés de ce navigateur.
      </p>
      <div style="display: flex; justify-content: flex-end; gap: 0.6rem;">
        <button class="btn-secondary" onclick="closeResetModal()">Annuler</button>
        <button class="btn-primary" style="background: var(--accent-rose);" onclick="confirmResetProgress()">Confirmer la réinitialisation</button>
      </div>
    </div>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div class="toast" id="toastBox"></div>

  <!-- ========================================================================
       APPLICATION LOGIC & 2000-QUESTION BILINGUAL ENGINE (DAY 1 TO DAY 4)
       ======================================================================== -->
  <script>
    /* ========================================================================
       1. 15 MODULES / RUBRICS METADATA (DAY 1 TO DAY 4 + LABS = EXACTLY 2000 QCM)
       ======================================================================== */
    const MODULES = [
      {
        id: 1, day: "Day 1", target: 135, code: "RUB-01",
        title: "Day 1 — Cadre PECB CLEH, Standards & Méthodologies",
        desc: "Prerequis CLEH, ISO/IEC 27001 (93 contrôles), ISO/IEC 27032, PTES (7 phases), OSSTMM (6 sections), ISSAF (3 phases), NIST CSF, OWASP TG v4.2, Cyber Kill Chain, MITRE ATT&CK (14 tactiques), Unified Kill Chain (18 phases)."
      },
      {
        id: 2, day: "Day 1", target: 135, code: "RUB-02",
        title: "Day 1 — Concepts Fondamentaux, Stratégies & Acteurs",
        desc: "ISO/IEC 27000 (Confidentialité, Intégrité, Disponibilité, Authenticité, Non-répudiation, Fiabilité), RFC 1392 (Hacker vs Cracker), Black/White/Grey Box, Externe/Interne, Annoncé/Non-annoncé, Acteurs, DoS/DDoS, MitM, Ransomware."
      },
      {
        id: 3, day: "Day 1", target: 130, code: "RUB-03",
        title: "Day 1 — Outils de Pentesting & Maîtrise Linux / Kali",
        desc: "Arborescence FHS (/bin, /sbin, /etc, /var, /tmp, /opt, /proc, /dev), sensibilité à la casse Unix, commandes CLI (ls -la, mkdir -p, touch -t, mv, cp -r, rm -r, nano, vim, sudo -i, type, which, apropos, whatis), Nmap, Metasploit, Netcat, Wireshark."
      },
      {
        id: 4, day: "Day 1", target: 130, code: "RUB-04",
        title: "Day 1 — Pré-engagement, Périmètre (Scope), SOW, RoE & Légal",
        desc: "In-scope vs Out-of-scope, estimation budgétaire, Statement of Work (9 éléments dont Get-out-of-jail-free card), Rules of Engagement (escalade immédiate, assurance RC pro), GDPR, PCI DSS, HIPAA, NIST, NDA (divulgation obligatoire), environnement durci."
      },
      {
        id: 5, day: "Day 2", target: 135, code: "RUB-05",
        title: "Day 2 — Anonymat, Évitement de Détection & OSINT Avancé",
        desc: "Règle des 90% en reconnaissance, Proxy HTTP/HTTPS/SOCKS vs VPN (encapsulation, IKE/IPsec, certificat machine) vs Tor, chaînage VPN->Tor->VPN, OSINT Framework (Justin Nordine), Maltego, Shodan, SecurityTrails API (SQL API, IPv4 user-agents)."
      },
      {
        id: 6, day: "Day 2", target: 135, code: "RUB-06",
        title: "Day 2 — Reconnaissance Active & Fingerprinting Réseau",
        desc: "Ping (Linux infini vs Windows 4 paquets), Traceroute et mécanisme TTL (**** = pare-feu), empreinte OS par TTL (Linux=64, macOS=60, Windows=128), Nslookup (set type=mx), Whois, Recon-ng, Nmap (-sP, -O, -sT, -sV) et bannières Netcat."
      },
      {
        id: 7, day: "Day 2", target: 130, code: "RUB-07",
        title: "Day 2 — Ingénierie Sociale & Campagnes de Phishing",
        desc: "Ingénierie sociale humaine (Shoulder surfing, Dumpster diving, Vishing) vs informatique (Spear phishing, Whaling/CEO fraud, Clone phishing, Watering hole), Midnight Blizzard (RDP), Microsoft Attack Simulation Training et GoPhish."
      },
      {
        id: 8, day: "Day 2", target: 135, code: "RUB-08",
        title: "Day 2 — Identification des Vulnérabilités, CVE, CVSS & ExploitDB",
        desc: "ISO/IEC 27032 clause 8.3, taxonomie ISO/IEC 27005 Annex A (menaces D/A/E), Zero-day (0-day), base CVE (MITRE), notation CVSS (0 à 10), ExploitDB (Offensive Security) et scripts Nmap --script=vuln (vsFTPd CVE-2011-2523 port 6200)."
      },
      {
        id: 9, day: "Day 3", target: 130, code: "RUB-09",
        title: "Day 3 — Threat Modeling Offensif & Défensif",
        desc: "Threat modeling défensif vs offensif, 6 catégories d'acteurs (Cybercriminals, Nation-state, Hacktivists, Thrill seekers, Insider threats, Cyberterrorists), techniques (Attack tree, STRIDE, CVSS, Security Cards, PASTA), MITRE ATT&CK, Diamond Model."
      },
      {
        id: 10, day: "Day 3", target: 135, code: "RUB-10",
        title: "Day 3 — Attaques Server-Side, Client-Side, EternalBlue & Hardening",
        desc: "Server-side vs Client-side (XSS, Magecart, extensions malveillantes, broken link hijacking), EternalBlue (MS17-010, SMBv1, Shadow Brokers, WannaCry), DoublePulsar (ring 0 kernel payload : ping, kill, exec) et OS Hardening (CIS Benchmarks, RBAC)."
      },
      {
        id: 11, day: "Day 4", target: 135, code: "RUB-11",
        title: "Day 4 (Sec. 14) — Nettoyage & Destruction d'Artefacts",
        desc: "Anti-incident response (prévention détection temps réel) vs Anti-forensics (prévention collecte preuves post-factum), Auditpol (désactivation audit Windows), elsave.exe, WinZapper, Evidence Eliminator, suppression agents, scripts, keyloggers, backdoors, rootkits et restauration état initial."
      },
      {
        id: 12, day: "Day 4", target: 140, code: "RUB-12",
        title: "Day 4 (Sec. 15) — Exfiltration de Données & Canaux Cachés",
        desc: "Exfiltration HTTP/HTTPS (POST body, User-Agent avec nc/curl/base64, Cookie, GET), DNS Tunneling (Payload > 52 chars, Traffic 512 bytes, dnscat2, IODINE, DNS2TCP, Fast Flux, DGA), SMTP/Email C2, Cloud Storage Abuse (MegaSync + Velociraptor, Rclone rclone.conf), Stéganographie LSB (OpenStego, OpenPuff)."
      },
      {
        id: 13, day: "Day 4", target: 135, code: "RUB-13",
        title: "Day 4 (Sec. 16–17) — Rapport de Pentest & Certification PECB",
        desc: "Timeline non-répudiable, audience (CISO, managers, tech), classification (Public, Internal, Confidential, Top Secret), contrôle de distribution, livraison sécurisée (courrier certifié, PDF chiffré 7-Zip / VeraCrypt), Attestation 31 CPD, examen open-book (zéro IA/ChatGPT), 6 étapes certification, CPD & AMF (120$/an)."
      },
      {
        id: 14, day: "Labs", target: 130, code: "RUB-14",
        title: "Lab Pratique — Unrestricted File Upload & Path Traversal (NodeJS)",
        desc: "Cible Angels & Scooters : téléversement sur Profile vers api/public/uploads/users/, écrasement de fichiers, analyse de index.js (port 3000, child_process.exec via query.cmd), interception Burp Suite (../competitions/index.js puis ../../../index.js) et RCE."
      },
      {
        id: 15, day: "Labs", target: 130, code: "RUB-15",
        title: "Labs Pratiques — Active Directory, Active Recon & Day 4 Post-Exploit",
        desc: "PowerShell dir Env: & ADExplorer64.exe (snapshots .dat, Server Throttle, diff.csv, sAMAccountName & description) ; Nmap -A, FileZilla FTP anonyme, DirBuster, OWASP ZAP (/etc/passwd) ; Day 4 Labs : Privilege escalation SUID Bit, Lateral movement, Metasploit Reverse Shell, File transfers & Exfiltration."
      }
    ];

    /* ========================================================================
       2. STRUCTURED COURSE & LAB LESSONS (DAY 1 TO DAY 4 + LABS)
       ======================================================================== */
    const COURSE_LESSONS = [
      {
        cat: "Day 1", badge: "Day 1 • Section 1–2", modId: 1,
        titleEn: "PECB CLEH Certification, ISO 27001/27032 & Pentest Frameworks",
        titleFr: "Certification PECB CLEH, ISO 27001/27032 & Cadres de Pentest",
        pointsFr: [
          "<strong>Prérequis CLEH :</strong> Réussir l'examen, 5 ans d'expérience professionnelle (dont 2 ans en pentest/cybersécurité), 300 heures d'activités liées, 2 références professionnelles et signature du Code d'Éthique PECB (validité 3 ans).",
          "<strong>ISO/IEC 27001 vs 27032 :</strong> ISO 27001 certifie un SMSI (Annexe A : 14 clauses, 35 objectifs, 93 contrôles). ISO 27032 fournit des lignes directrices pour le cyberespace (non certifiable).",
          "<strong>Méthodologies :</strong> PTES (7 phases), OSSTMM (6 sections ISECOM), ISSAF (3 phases incluant nettoyage des artefacts), NIST CSF (Identify, Protect, Detect, Respond, Recover — non certifiable), OWASP TG v4.2 (mode passif + mode actif en 9 sous-catégories / 66 contrôles).",
          "<strong>Kill Chains :</strong> Cyber Kill Chain (7 étapes), MITRE ATT&CK (14 tactiques Enterprise), Unified Kill Chain (18 phases unifiant périmètre et propagation interne)."
        ]
      },
      {
        cat: "Day 1", badge: "Day 1 • Section 3–5", modId: 4,
        titleEn: "Security Principles, Hacker Typology, Linux FHS & Legal Scoping",
        titleFr: "Principes de Sécurité, Typologie des Hackers, Linux & Cadre Légal",
        pointsFr: [
          "<strong>ISO/IEC 27000 :</strong> Confidentialité (clause 3.10), Intégrité (3.36), Disponibilité (3.7), Authenticité (3.6), Non-répudiation (3.48), Fiabilité (3.55). RFC 1392 distingue le Hacker (curieux/créatif) du Cracker (malveillant).",
          "<strong>Stratégies & Acteurs :</strong> Black Box, Grey Box, White Box ; Externe vs Interne ; Annoncé vs Non-annoncé. Script Kiddies, Black Hat, White Hat, Grey Hat, Hacktivists, Nation-State (APT), Organized Crime.",
          "<strong>Linux FHS & CLI :</strong> Racine <code>/</code>, <code>/bin</code>, <code>/sbin</code>, <code>/etc</code>, <code>/var</code>, <code>/tmp</code>, <code>/opt</code>, <code>/proc</code>. Sensibilité à la casse Unix (<code>a.txt</code> ≠ <code>A.TXT</code>). Commandes <code>ls -la</code>, <code>mkdir -p</code>, <code>touch -t</code>, <code>sudo -i</code>, <code>type</code> vs <code>which</code>, <code>apropos</code>.",
          "<strong>Pré-engagement :</strong> SOW en 9 points (incluant la clause légale 'get out of jail free card'), Rules of Engagement (escalade immédiate sans surprise dans le rapport), NDA, GDPR, PCI DSS, HIPAA, NIST."
        ]
      },
      {
        cat: "Day 2", badge: "Day 2 • Section 6", modId: 5,
        titleEn: "Detection Avoidance (Proxy, VPN, Tor) & Advanced OSINT",
        titleFr: "Évitement de Détection (Proxy, VPN, Tor) & OSINT Avancé",
        pointsFr: [
          "<strong>Règle des 90% :</strong> La phase de reconnaissance peut représenter jusqu'à 90% du temps total d'un test d'intrusion.",
          "<strong>Proxy vs VPN vs Tor :</strong> Les proxys HTTP/SOCKS agissent par application et ne chiffrent pas. Le VPN chiffre tout le trafic machine via tunnel (L2TP/IPsec, IKE avec authentification utilisateur et certificat machine). Tor utilise un routage en oignon multi-sauts.",
          "<strong>Chaînage VPN & Tor :</strong> <code>Computer → VPN → Tor → Internet</code> cache Tor au FAI mais expose aux nœuds de sortie Tor bloqués. <code>Computer → VPN → Tor → VPN → Internet</code> contourne le blocage des nœuds de sortie Tor.",
          "<strong>Outils OSINT :</strong> OSINT Framework (Justin Nordine), Maltego (cartographie relationnelle), Shodan (moteur d'appareils connectés), SecurityTrails API (SQL API & Domain/IP Intelligence API)."
        ]
      },
      {
        cat: "Day 2", badge: "Day 2 • Section 7–8", modId: 6,
        titleEn: "Active Recon, Social Engineering & Vulnerability Databases",
        titleFr: "Reconnaissance Active, Ingénierie Sociale & Bases de Vulnérabilités",
        pointsFr: [
          "<strong>Diagnostic Réseau :</strong> <code>ping</code> (continu sous Linux vs 4 paquets sous Windows), <code>traceroute</code> incrémente le TTL (<code>****</code> indique un pare-feu). Empreinte OS par TTL par défaut : <strong>Linux = 64</strong>, <strong>macOS = 60</strong>, <strong>Windows = 128</strong>.",
          "<strong>Énumération DNS & Ports :</strong> <code>nslookup</code> mode interactif (<code>set type=mx</code>), <code>whois</code>, <code>recon-ng</code>, <code>nmap -sP</code>, <code>nmap -O</code>, <code>nmap -sT</code>, <code>nmap -sV</code>, et bannières Netcat (<code>nc IP 21</code>).",
          "<strong>Ingénierie Sociale :</strong> Humaine (Shoulder surfing, Dumpster diving, Phone phishing) vs Informatique (Spear phishing — ex. Midnight Blizzard avec fichiers RDP, Whaling/fraude au PDG, Clone phishing, Watering hole). Campagnes via GoPhish et Microsoft Attack Simulation Training.",
          "<strong>Vulnérabilités & CVSS :</strong> ISO/IEC 27005 Annex A classe les menaces en <strong>D</strong> (Deliberate), <strong>A</strong> (Accidental), <strong>E</strong> (Environmental). Zero-day, CVE, CVSS (0 à 10), ExploitDB, et <code>nmap --script=vuln</code> (vsFTPd CVE-2011-2523 port 6200)."
        ]
      },
      {
        cat: "Day 3", badge: "Day 3 • Section 9–10", modId: 10,
        titleEn: "Threat Modeling, Server/Client Attacks, EternalBlue & OS Hardening",
        titleFr: "Threat Modeling, Attaques Server/Client-Side, EternalBlue & Hardening",
        pointsFr: [
          "<strong>Threat Modeling :</strong> Défensif vs Offensif. Techniques : Attack trees, <strong>STRIDE</strong>, CVSS, Security Cards, <strong>PASTA</strong>. Frameworks : MITRE ATT&CK, Diamond Model, Cyber Kill Chain.",
          "<strong>6 Acteurs de Menace (Day 3) :</strong> Cybercriminals, Nation-state actors, Hacktivists, Thrill seekers, Insider threats (intentionnels ou accidentels), Cyberterrorists.",
          "<strong>Server-Side vs Client-Side :</strong> Server-side cible les services en écoute (SQLi, DDoS, misconfigurations, API). Client-side cible le navigateur/poste : XSS, <strong>Magecart</strong>, extensions malveillantes, <strong>Broken link hijacking</strong>.",
          "<strong>EternalBlue & DoublePulsar :</strong> MS17-010 exploite SMBv1 (Shadow Brokers 2017, WannaCry). <strong>DoublePulsar</strong> est un implant noyau (ring 0) supportant 3 commandes : <code>ping</code>, <code>kill</code> et <code>exec</code>. Défense : CIS Benchmarks, RBAC, isolation, chiffrement HDD/SSD."
        ]
      },
      {
        cat: "Day 4", badge: "Day 4 • Section 14–15", modId: 11,
        titleEn: "Post-Engagement: Artifact Cleanup, Anti-Forensics & Data Exfiltration",
        titleFr: "Post-Engagement : Nettoyage d'Artefacts, Anti-Forensics & Exfiltration",
        pointsFr: [
          "<strong>Couvrir ses traces (Sec. 14) :</strong> Distingue l'<strong>anti-incident response</strong> (empêcher la détection en temps réel) de l'<strong>anti-forensics</strong> (empêcher la collecte de preuves numériques post-factum). Outils Windows : <code>Auditpol</code> (désactiver l'audit), <code>elsave.exe</code> (vider l'Event Log), <code>WinZapper</code> (effacement sélectif Windows 2000), <code>Evidence Eliminator</code>.",
          "<strong>Restauration état initial :</strong> Supprimer agents, scripts, keyloggers, backdoors, rootkits, sessions shell, fichiers temporaires, binaires implantés et comptes de test ; documenter dans le rapport tout artefact distant non supprimable.",
          "<strong>Exfiltration HTTP/HTTPS & DNS (Sec. 15) :</strong> Injection dans corps POST, <code>User-Agent</code> (<code>nc -lk 80</code> + <code>curl -A</code> en Base64), <code>Cookie</code> (logs personnalisés Apache) ou GET. <strong>DNS Tunneling</strong> : détection par analyse de charge utile (labels > 52 caractères) et trafic (limite 512 octets/requête) ; outils <code>dnscat2</code>, <code>IODINE</code>, <code>DNS2TCP</code>, Fast Flux, DGA.",
          "<strong>SMTP, Cloud & Stéganographie :</strong> Exfiltration SMTP/TLS (Gmail/Outlook) comme canal C2 ; abus cloud via <code>MegaSync</code> (décodable par <code>Velociraptor</code>) et <code>Rclone</code> (<code>rclone.conf</code> sur > 40 plateformes) ; stéganographie LSB (<code>OpenStego</code>, <code>OpenPuff</code>)."
        ]
      },
      {
        cat: "Day 4", badge: "Day 4 • Section 16–17", modId: 13,
        titleEn: "Penetration Test Findings Report, Delivery & PECB Certification Scheme",
        titleFr: "Rapport de Pentest, Classification, Livraison & Schéma PECB",
        pointsFr: [
          "<strong>Structure & Chronologie (Sec. 16) :</strong> Timeline explicite (non-répudiable). Deux parties majeures : <strong>Executive Summary</strong> (objectif, description système, constats/graphiques de risque, conclusion) et <strong>Technical Management Overview</strong> (scope, PoC, cibles, précautions/cautions, cotation des risques).",
          "<strong>Classification & Livraison :</strong> 4 niveaux : <em>Public</em>, <em>Internal Use Only</em>, <em>Confidential</em>, et <strong>Top Secret</strong> (recommandé pour les rapports complets contenant IP, exploits, identifiants). Papier : impression/reliure pro + courrier certifié. Électronique : PDF chiffré via <strong>7-Zip</strong> ou <strong>VeraCrypt</strong>.",
          "<strong>Examen & Attestation PECB (Sec. 17) :</strong> L'attestation de fin de cours vaut <strong>31 crédits CPD</strong> (différente du certificat). Examen technique pratique à livre ouvert (supports PECB, notes personnelles, dictionnaire papier autorisés ; <strong>interdiction stricte de ChatGPT/IA</strong>, captures d'écran ou enregistrement sous peine d'annulation immédiate sans reprise gratuite). En cas d'échec normal : 1 reprise gratuite sous 12 mois.",
          "<strong>Cycle de Certification (6 étapes) :</strong> Examen → Résultats → Demande sous 3 ans max (CV, 300h, 5 ans exp. dont 2 en pentest/cybersécurité, 2 références selon ISO 19011) → Évaluation → Certificat + badge Credly → Renouvellement tous les 3 ans (crédits CPD + AMF de <strong>120 $/an</strong> dès la 2e année)."
        ]
      },
      {
        cat: "Lab", badge: "Labs • Day 1 à Day 4", modId: 15,
        titleEn: "Hands-On Labs: NodeJS Path Traversal, ADExplorer, Active Recon & Day 4",
        titleFr: "Travaux Pratiques : NodeJS Path Traversal, ADExplorer, Active Recon & Day 4",
        pointsFr: [
          "<strong>Lab NodeJS (Angels & Scooters) :</strong> Téléversement sur Profile vers <code>api/public/uploads/users/</code>, interception Burp Suite de <code>POST /api/user/avatar/upload</code> avec <code>filename=\"../../../index.js\"</code> pour écraser <code>api/index.js</code> (port 3000, <code>child_process.exec</code> via <code>?cmd=</code>).",
          "<strong>Lab Active Directory (ADExplorer) :</strong> PowerShell <code>dir Env:</code>, extraction <code>ADExplorer64.exe</code>, capture de snapshots <code>.dat</code> (Server Throttle), comparaison et export <code>diff.csv</code>, lecture de <code>sAMAccountName</code> et <code>description</code>.",
          "<strong>Lab Active Recon :</strong> <code>nmap -A</code> (ports 21, 22, 80, 443), FileZilla FTP anonyme (<code>secret.txt</code>), DirBuster (<code>private/README.php</code>), OWASP ZAP Automated Scan (CWE-22 Path Traversal sur <code>/etc/passwd</code>).",
          "<strong>Labs Day 4 (Post-Exploitation) :</strong> 1. Élévation de privilèges par bit <strong>SUID</strong> ; 2. Mouvement latéral et <strong>Reverse Shell Metasploit</strong> ; 3. Transferts de fichiers et simulation d'<strong>exfiltration de données</strong>."
        ]
      }
    ];

    /* ========================================================================
       3. EXPANDED GLOSSARY TERMS (DAY 1 TO DAY 4 & LABS)
       ======================================================================== */
    const GLOSSARY_TERMS = [
      { en: "Anti-Incident Response vs Anti-Forensics", fr: "Anti-Réponse à Incident vs Anti-Forensics", defEn: "Anti-incident response prevents real-time detection to maintain foothold, whereas anti-forensics deletes or hides digital artifacts to prevent post-factum legal/forensic investigation.", defFr: "L'anti-incident response empêche la détection en temps réel pour maintenir l'accès, tandis que l'anti-forensics supprime ou masque les preuves numériques lors d'une enquête post-factum." },
      { en: "Auditpol, elsave.exe & WinZapper", fr: "Outils de nettoyage de journaux Windows", defEn: "Windows utilities referenced in Day 4: Auditpol disables/queries Windows auditing policies, elsave.exe clears event logs via CLI, and WinZapper selectively erases security event records.", defFr: "Utilitaires Windows cités dans le Day 4 : Auditpol désactive/interroge les stratégies d'audit, elsave.exe vide les journaux d'événements en ligne de commande et WinZapper efface sélectivement des entrées de sécurité." },
      { en: "DNS Tunneling (dnscat2, IODINE, DNS2TCP)", fr: "Tunneling DNS (dnscat2, IODINE, DNS2TCP)", defEn: "Covert exfiltration and C2 technique encapsulating data inside DNS queries/responses (detected via hostnames >52 chars or 512-byte packet patterns), using tools like dnscat2, IODINE, and DNS2TCP.", defFr: "Technique d'exfiltration et de C2 encapsulant des données dans les requêtes DNS (détectée via noms d'hôtes >52 caractères ou paquets de 512 octets) avec dnscat2, IODINE et DNS2TCP." },
      { en: "Rclone & MegaSync Exfiltration", fr: "Exfiltration Cloud via Rclone & MegaSync", defEn: "Abusing legitimate cloud storage for stealthy exfiltration: Rclone syncs across 40+ cloud providers using rclone.conf, while MegaSync encrypts transfers (leaving binary logs decodable by Velociraptor).", defFr: "Abus de services cloud légitimes pour exfiltrer des données : Rclone synchronise plus de 40 plateformes via rclone.conf, tandis que MegaSync chiffre les transferts (laissant des journaux binaires analysables par Velociraptor)." },
      { en: "Steganography (OpenStego & OpenPuff)", fr: "Stéganographie (OpenStego & OpenPuff)", defEn: "Concealing secret data within Least Significant Bits (LSB) of images, audio, video, or network packets using tools like OpenStego (images) and OpenPuff (images, audio, video).", defFr: "Dissimulation de données secrètes dans les bits de poids faible (LSB) d'images, fichiers audio, vidéo ou paquets réseau à l'aide d'outils comme OpenStego et OpenPuff." },
      { en: "Report Classification (Top Secret) & Delivery", fr: "Classification (Top Secret) & Livraison du Rapport", defEn: "PECB recommends classifying full pentest reports as Top Secret; hard copies are bound and sent via certified mail, while PDFs are encrypted with 7-Zip or VeraCrypt.", defFr: "PECB recommande de classer les rapports complets en Top Secret ; les versions papier sont reliées et envoyées par courrier certifié, et les PDF chiffrés via 7-Zip ou VeraCrypt." },
      { en: "PECB CPD & Annual Maintenance Fee (AMF)", fr: "Crédits CPD & Frais Annuels de Maintien (AMF)", defEn: "PECB certifications last 3 years and require Continuing Professional Development (CPD) hours plus a $120/year AMF (years 2 and 3; year 1 is included in application fee) to prevent downgrading.", defFr: "Les certifications PECB sont valables 3 ans et exigent des heures de formation continue (CPD) ainsi que 120 $/an d'AMF (années 2 et 3 ; la 1re année est incluse) pour éviter la rétrogradation." },
      { en: "DoublePulsar & EternalBlue (MS17-010)", fr: "Implant Noyau DoublePulsar & EternalBlue", defEn: "SMBv1 exploit paired with a ring-0 kernel payload backdoor leaked by Shadow Brokers supporting three commands: ping, kill, and exec.", defFr: "Exploit SMBv1 couplé à une porte dérobée en mode noyau (ring 0) divulguée par Shadow Brokers supportant trois commandes : ping, kill et exec." },
      { en: "STRIDE & PASTA", fr: "Modèles de Menaces STRIDE & PASTA", defEn: "Threat modeling methodologies used to classify threats (Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege) and simulate risk-centric attacks.", defFr: "Méthodologies de modélisation des menaces permettant de classifier les risques (STRIDE) et de simuler des attaques centrées sur le risque métier (PASTA)." },
      { en: "Path Traversal (CWE-22)", fr: "Traversée de Répertoires (CWE-22)", defEn: "Vulnerability allowing attackers to manipulate file path sequences (such as ../) to read or overwrite sensitive files like /etc/passwd or index.js outside the web root.", defFr: "Vulnérabilité permettant de manipuler les chemins de fichiers (ex. ../) pour lire ou écraser des fichiers sensibles comme /etc/passwd ou index.js hors de la racine web." },
      { en: "ADExplorer Snapshots (.dat)", fr: "Instantanés Active Directory (.dat)", defEn: "Offline point-in-time captures of an Active Directory database allowing pentesters to compare states and detect modified objects or attributes like sAMAccountName.", defFr: "Captures hors-ligne horodatées d'une base Active Directory permettant de comparer deux états et détecter les objets ou attributs modifiés comme sAMAccountName." },
      { en: "Default OS TTL Fingerprinting", fr: "Empreinte OS par TTL par défaut", defEn: "Identifying target operating systems from ICMP Echo Reply Time-To-Live values: Linux = 64, macOS = 60, Windows = 128.", defFr: "Identification du système d'exploitation cible via la valeur Time-To-Live ICMP : Linux = 64, macOS = 60, Windows = 128." }
    ];

    /* ========================================================================
       4. CURATED EXAM-GRADE SCENARIO QUESTIONS (DAY 1 TO DAY 4 & LABS)
       ======================================================================== */
    const HAND_CRAFTED_QUESTIONS = [
      // --- RUBRIC 1: STANDARDS & FRAMEWORKS ---
      {
        m: 1, diff: "Avancé", ref: "Day 1 - Section 1 & 2 (PECB CLEH & ISO 27001/27032)",
        en: {
          q: "A financial institution wants an external audit that results in formal accredited certification for its Information Security Management System, alongside technical guidance on collaborating with external CERTs on cyberspace threats. Which combination of standards meets both needs?",
          opts: [
            "ISO/IEC 27001 for accredited ISMS certification and ISO/IEC 27032 for non-certifiable cyberspace security collaboration guidelines",
            "ISO/IEC 27032 for accredited ISMS certification and NIST CSF for mandatory federal certification",
            "PTES for accredited ISMS certification and ISO/IEC 27001 for non-certifiable cyberspace guidelines",
            "OSSTMM for accredited ISMS certification and OWASP WSTG v4.2 for physical data center certification"
          ],
          exp: "ISO/IEC 27001 (with Annex A's 14 clauses, 35 control objectives, and 93 controls) is a certifiable ISMS standard, whereas ISO/IEC 27032 provides non-certifiable guidelines for cybersecurity practices in cyberspace."
        },
        fr: {
          q: "Une institution financière souhaite un audit aboutissant à une certification accréditée de son Système de Management de la Sécurité de l'Information, accompagné de lignes directrices pour collaborer avec des CERT externes sur les menaces du cyberespace. Quelle combinaison de normes répond à ces deux besoins ?",
          opts: [
            "ISO/IEC 27001 pour la certification accréditée du SMSI et ISO/IEC 27032 pour les lignes directrices non certifiables de cybersécurité",
            "ISO/IEC 27032 pour la certification accréditée du SMSI et NIST CSF pour une certification fédérale obligatoire",
            "PTES pour la certification accréditée du SMSI et ISO/IEC 27001 pour les lignes directrices non certifiables du cyberespace",
            "OSSTMM pour la certification accréditée du SMSI et OWASP WSTG v4.2 pour la certification physique des datacenters"
          ],
          exp: "La norme ISO/IEC 27001 (Annexe A : 14 clauses, 35 objectifs et 93 contrôles) permet la certification d'un SMSI, tandis qu'ISO/IEC 27032 est un cadre de bonnes pratiques non certifiable pour le cyberespace."
        },
        ans: 0
      },
      {
        m: 1, diff: "Intermédiaire", ref: "Day 1 - Section 1 & Day 4 - Section 17 (CLEH Prerequisites)",
        en: {
          q: "A candidate passes the PECB Certified Lead Ethical Hacker (CLEH) exam today and holds 18 months of penetration testing experience with 220 logged hours of related activities. What is the candidate's exact eligibility status?",
          opts: [
            "The candidate cannot claim to be PECB CLEH-certified yet, and has up to 3 years after passing the exam to fulfill the experience and 300-hour prerequisites",
            "The candidate is immediately certified as a Lead Ethical Hacker for 5 years upon receiving the passing exam score",
            "The candidate is automatically downgraded to ISO/IEC 27001 Lead Auditor without needing professional references",
            "The candidate must retake the written exam every 6 months until reaching 500 hours of penetration testing"
          ],
          exp: "To earn the PECB CLEH credential, candidates must pass the exam, meet the experience requirements (5 years total / 2 years in pentest & cybersecurity, 300 hours of activity), provide 2 professional references, and sign the Code of Ethics within 3 years."
        },
        fr: {
          q: "Un candidat réussit aujourd'hui l'examen PECB Certified Lead Ethical Hacker (CLEH) mais ne possède que 18 mois d'expérience en tests d'intrusion et 220 heures d'activités liées. Quel est son statut exact d'éligibilité ?",
          opts: [
            "Il ne peut pas encore se déclarer certifié PECB CLEH et dispose d'un délai maximal de 3 ans après l'examen pour atteindre l'expérience et les 300 heures requises",
            "Il est immédiatement certifié Lead Ethical Hacker pour 5 ans dès la réception de sa note de réussite",
            "Il obtient automatiquement le titre d'Auditeur Principal ISO/IEC 27001 sans avoir besoin de références professionnelles",
            "Il doit repasser l'examen écrit tous les 6 mois jusqu'à atteindre 500 heures de tests d'intrusion"
          ],
          exp: "L'obtention du certificat PECB CLEH exige la réussite à l'examen, les années d'expérience requises (5 ans au total dont 2 ans en pentest/cybersécurité), 300 heures d'activités, 2 références et la signature du Code d'éthique sous 3 ans."
        },
        ans: 0
      },
      {
        m: 1, diff: "Avancé", ref: "Day 1 - Section 2 (Unified Kill Chain vs Cyber Kill Chain)",
        en: {
          q: "Why did cybersecurity architects introduce the 18-phase Unified Kill Chain (UKC) as an evolution over Lockheed Martin's 7-step Cyber Kill Chain?",
          opts: [
            "Because the traditional Cyber Kill Chain focused heavily on perimeter malware delivery and lacked granularity for internal pivoting, credential access, and lateral movement",
            "Because Lockheed Martin deprecated the Cyber Kill Chain and replaced it with ISO/IEC 27005 Annex A",
            "Because the Cyber Kill Chain only applied to physical lockpicking and wireless Bluetooth attacks",
            "Because MITRE ATT&CK contained only 3 tactics and needed 15 perimeter firewall rules"
          ],
          exp: "The Unified Kill Chain bridges the Cyber Kill Chain and MITRE ATT&CK into 18 phases covering initial foothold, internal network propagation (pivoting, lateral movement), and action on objectives."
        },
        fr: {
          q: "Pourquoi les architectes en cybersécurité ont-ils introduit la Unified Kill Chain (UKC) en 18 phases pour compléter la Cyber Kill Chain en 7 étapes de Lockheed Martin ?",
          opts: [
            "Parce que la Cyber Kill Chain traditionnelle se concentrait surtout sur le périmètre et manquait de granularité pour le pivot interne, l'accès aux identifiants et le mouvement latéral",
            "Parce que Lockheed Martin a abandonné la Cyber Kill Chain au profit de l'Annexe A d'ISO/IEC 27005",
            "Parce que la Cyber Kill Chain ne s'appliquait qu'au crochetage physique et aux attaques Bluetooth",
            "Parce que MITRE ATT&CK ne contenait que 3 tactiques et nécessitait 15 règles de pare-feu périmétrique"
          ],
          exp: "La Unified Kill Chain fusionne la Cyber Kill Chain et MITRE ATT&CK en 18 phases couvrant l'accès initial, la propagation interne (pivot, mouvement latéral) et les actions sur les objectifs."
        },
        ans: 0
      },

      // --- RUBRIC 2: FUNDAMENTALS, STRATEGIES & ACTORS ---
      {
        m: 2, diff: "Avancé", ref: "Day 1 - Section 3 (ISO/IEC 27000 Security Properties)",
        en: {
          q: "A trader submits a signed buy order on an electronic exchange and later claims the transaction was forged by another broker. Cryptographic audit logs verify the trader's digital signature and timestamp. Which specific ISO/IEC 27000 security property defeats this false denial?",
          opts: [
            "Non-repudiation (ISO/IEC 27000, clause 3.48)",
            "Availability (ISO/IEC 27000, clause 3.7)",
            "Reliability (ISO/IEC 27000, clause 3.55)",
            "Confidentiality (ISO/IEC 27000, clause 3.10)"
          ],
          exp: "Non-repudiation (ISO/IEC 27000, clause 3.48) is the ability to prove the occurrence of a claimed event or action and its originating entities."
        },
        fr: {
          q: "Un opérateur soumet un ordre d'achat signé sur une plateforme boursière puis prétend ultérieurement que la transaction a été falsifiée par un tiers. Les journaux d'audit prouvent sa signature numérique et l'horodatage. Quelle propriété ISO/IEC 27000 réfute ce déni ?",
          opts: [
            "La Non-répudiation (ISO/IEC 27000, clause 3.48)",
            "La Disponibilité (ISO/IEC 27000, clause 3.7)",
            "La Fiabilité (ISO/IEC 27000, clause 3.55)",
            "La Confidentialité (ISO/IEC 27000, clause 3.10)"
          ],
          exp: "La non-répudiation (ISO/IEC 27000, clause 3.48) est la capacité de prouver qu'un événement ou une action a bien eu lieu ainsi que l'identité des entités à son origine."
        },
        ans: 0
      },
      {
        m: 2, diff: "Intermédiaire", ref: "Day 1 - Section 3 (Grey Hat vs White Hat vs Hacktivist)",
        en: {
          q: "An independent researcher discovers an unauthenticated API flaw on a municipal water utility without prior permission, notifies the utility privately, and threatens to publish the exploit online if it is not patched within 14 days. How does PECB CLEH classify this actor?",
          opts: [
            "Grey Hat hacker, because they lack malicious extortion intent to steal funds yet bypassed authorization and may disclose the flaw publicly",
            "White Hat hacker, because notifying the system owner retroactively makes unauthorized intrusion completely legal",
            "Script Kiddie, because only teenagers use automated API scanners without permission",
            "Nation-State APT actor, because municipal water utilities are exclusively targeted by intelligence agencies"
          ],
          exp: "Grey Hat hackers operate between White and Black Hats: they access systems without permission (which remains illegal) without malicious theft intent, often demanding fixes or small bounties under threat of public disclosure."
        },
        fr: {
          q: "Un chercheur indépendant découvre sans autorisation préalable une faille d'API sur une régie municipale des eaux, avertit la régie en privé et menace de publier l'exploit en ligne si le correctif n'est pas appliqué sous 14 jours. Comment le cursus PECB CLEH classe-t-il cet acteur ?",
          opts: [
            "Hacker Grey Hat, car il agit sans intention de vol financier mais sans autorisation légale et sous menace de divulgation publique",
            "Hacker White Hat, car avertir le propriétaire du système rend rétroactivement l'intrusion tout à fait légale",
            "Script Kiddie, car seuls des adolescents utilisent des scanners d'API sans autorisation",
            "Acteur étatique APT, car les régies municipales ne sont ciblées que par des services de renseignement"
          ],
          exp: "Les hackers Grey Hat se situent entre White Hat et Black Hat : ils pénètrent dans un système sans autorisation (acte illégal) sans intention de nuire directement, mais peuvent divulguer la faille publiquement."
        },
        ans: 0
      },

      // --- RUBRIC 3: PENTEST TOOLS & LINUX BASICS ---
      {
        m: 3, diff: "Intermédiaire", ref: "Day 1 - Section 4 (Linux Case Sensitivity & File Redirection)",
        en: {
          q: "A pentester runs the following three commands sequentially in an empty Linux directory:\n<code>echo \"Lower case\" > a.txt</code>\n<code>echo \"Upper case\" > A.TXT</code>\n<code>echo \"Mixed case\" > A.txt</code>\nHow many files exist in the directory afterward, and what is inside <code>A.txt</code>?",
          opts: [
            "3 distinct files exist (a.txt, A.TXT, A.txt), and A.txt contains \"Mixed case\"",
            "1 single file exists because Linux filesystems ignore letter case, containing \"Mixed case\"",
            "2 files exist (a.txt and A.TXT), and A.txt fails with a permission denied error",
            "3 files exist, and A.txt contains both \"Upper case\" and \"Mixed case\" appended together"
          ],
          exp: "Unix/Linux filesystems are strictly case-sensitive: a.txt, A.TXT, and A.txt are three separate files, and single '>' overwrites the contents of A.txt."
        },
        fr: {
          q: "Un pentester exécute séquentiellement les trois commandes suivantes dans un répertoire Linux vide :\n<code>echo \"Lower case\" > a.txt</code>\n<code>echo \"Upper case\" > A.TXT</code>\n<code>echo \"Mixed case\" > A.txt</code>\nCombien de fichiers existent ensuite dans le répertoire et quel est le contenu de <code>A.txt</code> ?",
          opts: [
            "3 fichiers distincts existent (a.txt, A.TXT, A.txt), et A.txt contient « Mixed case »",
            "1 seul fichier existe car Linux ignore la casse, et il contient « Mixed case »",
            "2 fichiers existent (a.txt et A.TXT), tandis que A.txt échoue avec une erreur de permission",
            "3 fichiers existent, et A.txt contient « Upper case » et « Mixed case » concaténés"
          ],
          exp: "Les systèmes Unix/Linux sont sensibles à la casse : a.txt, A.TXT et A.txt sont trois fichiers différents, et l'opérateur '>' écrase le contenu du fichier cible."
        },
        ans: 0
      },

      // --- RUBRIC 4: PRE-ENGAGEMENT, SCOPE, SOW & LEGAL ---
      {
        m: 4, diff: "Avancé", ref: "Day 1 - Section 5 (Rules of Engagement & Scope Extension)",
        en: {
          q: "While testing an in-scope web server, you discover an unauthenticated database backup link pointing to a staging IP address that is explicitly listed as Out-of-Scope in the SOW. What is the mandatory action under PECB CLEH Rules of Engagement?",
          opts: [
            "Do not interact with the Out-of-Scope IP; immediately report the observation and business risk to the client and await formal written authorization before extending the scope",
            "Briefly port-scan and dump the staging database to prove the severity before the client patches it",
            "Proceed with testing the staging IP as long as it occurs outside business hours under the existing NDA",
            "Wait until the final closing meeting to reveal the discovery as a surprise finding in the executive report"
          ],
          exp: "Testing Out-of-Scope assets without prior formal written authorization violates Rules of Engagement, invalidates professional indemnity insurance, and can constitute a criminal offense."
        },
        fr: {
          q: "Lors du test d'un serveur web dans le périmètre, vous découvrez un lien de sauvegarde pointant vers une adresse IP de préproduction explicitement classée hors périmètre (Out-of-Scope) dans le SOW. Quelle est l'action obligatoire selon les Rules of Engagement PECB CLEH ?",
          opts: [
            "Ne pas interagir avec l'IP hors périmètre ; signaler immédiatement le constat au client et attendre une autorisation écrite formelle avant toute extension de périmètre",
            "Scanner brièvement les ports et extraire la base de préproduction pour prouver la gravité avant correction",
            "Tester l'IP de préproduction uniquement en dehors des heures ouvrées sous couvert du NDA existant",
            "Attendre la réunion de clôture finale pour révéler cette découverte par surprise dans le rapport exécutif"
          ],
          exp: "Tester un actif hors périmètre sans autorisation écrite préalable enfreint les Rules of Engagement, annule l'assurance responsabilité civile professionnelle et peut constituer une infraction pénale."
        },
        ans: 0
      },

      // --- RUBRIC 5: DAY 2 - DETECTION AVOIDANCE & OSINT ---
      {
        m: 5, diff: "Avancé", ref: "Day 2 - Section 6 (VPN + Tor Chaining Architectures)",
        en: {
          q: "An ethical hacker wants to use both a VPN and Tor during reconnaissance so that target web servers do not block known Tor exit nodes, while ensuring the ISP cannot see Tor traffic. Which architecture achieves this, and what trade-off remains?",
          opts: [
            "Computer -> VPN -> Tor -> VPN -> Internet; it hides Tor from the ISP and bypasses Tor exit-node blocks, though the second VPN provider sees the unencrypted exit traffic",
            "Computer -> HTTP Proxy -> Tor -> Internet; HTTP proxies encrypt all system-wide UDP packets automatically",
            "Computer -> Tor -> ISP -> SOCKS4; SOCKS4 encrypts DNS queries with AES-256-GCM by default",
            "Computer -> Direct Ethernet -> Shodan; Shodan routes packets through volunteer onion relays"
          ],
          exp: "In the 'Computer -> VPN -> Tor -> VPN -> Internet' setup, the destination sees the second VPN's IP rather than a blocked Tor exit node, while the ISP only sees the first VPN."
        },
        fr: {
          q: "Un hacker éthique souhaite combiner un VPN et Tor durant la reconnaissance afin que les serveurs cibles ne bloquent pas les nœuds de sortie Tor, tout en masquant l'usage de Tor à son FAI. Quelle architecture répond à ce besoin et quelle limite subsiste ?",
          opts: [
            "Ordinateur -> VPN -> Tor -> VPN -> Internet ; cela cache Tor au FAI et contourne le blocage des nœuds de sortie, mais le second fournisseur VPN voit le trafic sortant",
            "Ordinateur -> Proxy HTTP -> Tor -> Internet ; les proxys HTTP chiffrent automatiquement tous les paquets UDP du système",
            "Ordinateur -> Tor -> FAI -> SOCKS4 ; SOCKS4 chiffre par défaut les requêtes DNS en AES-256-GCM",
            "Ordinateur -> Ethernet direct -> Shodan ; Shodan achemine les paquets via des relais en oignon bénévoles"
          ],
          exp: "Le chaînage « Ordinateur -> VPN -> Tor -> VPN -> Internet » masque Tor au FAI et évite les blocages des nœuds de sortie Tor, mais le fournisseur VPN de sortie peut observer le trafic non chiffré."
        },
        ans: 0
      },

      // --- RUBRIC 6: DAY 2 - ACTIVE RECON & TTL FINGERPRINTING ---
      {
        m: 6, diff: "Intermédiaire", ref: "Day 2 - Section 7 (OS Fingerprinting via Default TTL & Traceroute)",
        en: {
          q: "You ping three internal hosts across a single router hop (TTL decremented by 1) and observe ICMP Echo Reply TTL values of 63, 127, and 59 respectively. Based on the PECB CLEH reference table, what are the respective operating systems?",
          opts: [
            "Linux (default TTL 64), Windows (default TTL 128), and macOS (default TTL 60)",
            "Windows (default TTL 64), Linux (default TTL 128), and Cisco IOS (default TTL 60)",
            "macOS (default TTL 64), Windows (default TTL 128), and Linux (default TTL 60)",
            "Linux (default TTL 64), macOS (default TTL 128), and Windows (default TTL 60)"
          ],
          exp: "According to the PECB CLEH Day 2 curriculum, default TTL values are 64 for Linux, 128 for Windows, and 60 for macOS. After 1 hop, they appear as 63, 127, and 59."
        },
        fr: {
          q: "Vous effectuez un ping vers trois hôtes internes situés derrière un routeur (TTL décrémenté de 1) et observez des valeurs TTL de réponse ICMP de 63, 127 et 59 respectivement. Selon le tableau de référence PECB CLEH, quels sont les systèmes d'exploitation correspondants ?",
          opts: [
            "Linux (TTL par défaut 64), Windows (TTL par défaut 128) et macOS (TTL par défaut 60)",
            "Windows (TTL par défaut 64), Linux (TTL par défaut 128) et Cisco IOS (TTL par défaut 60)",
            "macOS (TTL par défaut 64), Windows (TTL par défaut 128) et Linux (TTL par défaut 60)",
            "Linux (TTL par défaut 64), macOS (TTL par défaut 128) et Windows (TTL par défaut 60)"
          ],
          exp: "D'après le cours PECB CLEH Day 2, les valeurs TTL par défaut sont de 64 pour Linux, 128 pour Windows et 60 pour macOS (soit 63, 127 et 59 après un saut de routeur)."
        },
        ans: 0
      },

      // --- RUBRIC 7: DAY 2 - SOCIAL ENGINEERING & PHISHING ---
      {
        m: 7, diff: "Intermédiaire", ref: "Day 2 - Section 7 (Whaling vs Clone Phishing vs Spear Phishing)",
        en: {
          q: "An attacker compromises a supplier's mailbox, finds a legitimate invoice email sent to a client's CFO last week, copies the exact message body, replaces the PDF attachment with a trojanized file, and resends it from a spoofed address claiming it is an 'updated invoice'. Which attack technique is this?",
          opts: [
            "Clone phishing",
            "Dumpster diving",
            "Shoulder surfing",
            "Watering hole attack"
          ],
          exp: "Clone phishing involves copying a legitimate, previously delivered email containing an attachment or link, replacing it with a malicious version, and resending it from a spoofed sender."
        },
        fr: {
          q: "Un attaquant compromet la boîte mail d'un fournisseur, repère une facture légitime envoyée la semaine précédente au directeur financier d'un client, copie exactement le corps du message, remplace la pièce jointe PDF par un fichier piégé et le renvoie depuis une adresse usurpée comme « facture mise à jour ». De quelle technique s'agit-il ?",
          opts: [
            "Clone phishing (phishing par clonage)",
            "Dumpster diving (fouille de poubelles)",
            "Shoulder surfing (espionnage par-dessus l'épaule)",
            "Attaque par point d'eau (Watering hole)"
          ],
          exp: "Le Clone phishing consiste à dupliquer un courriel légitime déjà transmis contenant un lien ou une pièce jointe, à remplacer cet élément par une version malveillante et à le renvoyer en usurpant l'expéditeur."
        },
        ans: 0
      },

      // --- RUBRIC 8: DAY 2 - VULNERABILITIES, CVE, CVSS & EXPLOITDB ---
      {
        m: 8, diff: "Avancé", ref: "Day 2 - Section 8 (Nmap --script=vuln & vsFTPd 2.3.4 Backdoor)",
        en: {
          q: "Running <code>nmap --script=vuln 192.168.10.25 -p 21</code> identifies <code>CVE-2011-2523</code> on vsFTPd 2.3.4. According to the CVE advisory shown in the CLEH training, what exact behavior does this backdoor trigger?",
          opts: [
            "It opens a bind command shell listening on TCP port 6200",
            "It downgrades TLS 1.3 connections to SSLv2 DROWN on UDP port 53",
            "It dumps the Windows SAM registry hive over SMB port 445",
            "It overwrites /etc/shadow with an empty root password via ICMP"
          ],
          exp: "CVE-2011-2523 is the infamous vsFTPd 2.3.4 backdoor (July 2011) that opens a shell on TCP port 6200 when triggered."
        },
        fr: {
          q: "L'exécution de <code>nmap --script=vuln 192.168.10.25 -p 21</code> détecte la faille <code>CVE-2011-2523</code> sur vsFTPd 2.3.4. Selon l'avis CVE présenté dans le cours CLEH, quel comportement exact cette porte dérobée déclenche-t-elle ?",
          opts: [
            "Elle ouvre un shell de commande en écoute sur le port TCP 6200",
            "Elle rétrograde les connexions TLS 1.3 vers SSLv2 DROWN sur le port UDP 53",
            "Elle extrait la ruche de registre Windows SAM via le port SMB 445",
            "Elle écrase /etc/shadow avec un mot de passe root vide via ICMP"
          ],
          exp: "La vulnérabilité CVE-2011-2523 correspond à la porte dérobée de vsFTPd 2.3.4 qui ouvre un shell sur le port TCP 6200."
        },
        ans: 0
      },

      // --- RUBRIC 9: DAY 3 - THREAT MODELING ---
      {
        m: 9, diff: "Intermédiaire", ref: "Day 3 - Section 9 (Offensive vs Defensive Threat Modeling & STRIDE/PASTA)",
        en: {
          q: "How does Offensive Threat Modeling differ from Defensive Threat Modeling during a penetration test, and which technique decomposes threats into Spoofing, Tampering, Repudiation, Information Disclosure, DoS, and Elevation of Privilege?",
          opts: [
            "Offensive threat modeling analyzes the target system from the attacker's perspective to expose viable attack paths and minimize failure risk, using techniques like STRIDE",
            "Offensive threat modeling focuses solely on writing HR acceptable-use policies, using techniques like ISO 9001",
            "Offensive threat modeling requires disabling all firewalls permanently, using techniques like GDPR Article 32",
            "Offensive threat modeling is only performed after the client has patched all findings, using techniques like PCI DSS"
          ],
          exp: "Offensive threat modeling adopts the attacker's lens to expose threat vectors against 'crown jewel' assets, leveraging structured models such as STRIDE, PASTA, Attack Trees, and the Diamond Model."
        },
        fr: {
          q: "En quoi la modélisation offensive des menaces (Offensive Threat Modeling) diffère-t-elle de l'approche défensive lors d'un pentest, et quelle technique décompose les menaces en Spoofing, Tampering, Repudiation, Information Disclosure, DoS et Elevation of Privilege ?",
          opts: [
            "L'approche offensive analyse le système cible du point de vue de l'attaquant pour exposer les vecteurs d'attaque viables et réduire le risque d'échec, via des techniques comme STRIDE",
            "L'approche offensive consiste uniquement à rédiger des chartes informatiques RH via la norme ISO 9001",
            "L'approche offensive exige de désactiver définitivement tous les pare-feu via l'article 32 du RGPD",
            "L'approche offensive n'est réalisée qu'une fois tous les correctifs appliqués via PCI DSS"
          ],
          exp: "L'Offensive Threat Modeling adopte la perspective de l'attaquant pour cibler les actifs critiques (« crown jewels ») en s'appuyant sur des techniques telles que STRIDE, PASTA, les arbres d'attaque et le Diamond Model."
        },
        ans: 0
      },

      // --- RUBRIC 10: DAY 3 - SERVER-SIDE, CLIENT-SIDE, ETERNALBLUE & HARDENING ---
      {
        m: 10, diff: "Avancé", ref: "Day 3 - Section 10 (EternalBlue & DoublePulsar)",
        en: {
          q: "During the EternalBlue (MS17-010) case study, attackers pair the SMBv1 kernel pool corruption exploit with 'DoublePulsar'. What is DoublePulsar and what three commands does it expose in kernel mode (ring 0)?",
          opts: [
            "A memory-based kernel payload backdoor leaked by Shadow Brokers that supports ping, kill, and exec to load raw shellcode",
            "A passive DNS enumeration script in Recon-ng that supports whois, dig, and nslookup",
            "A Linux terminal multiplexer that supports split, detach, and kill-session",
            "A Gophish SMTP relay module that supports send, bounce, and track"
          ],
          exp: "DoublePulsar is an NSA/Equation Group ring-0 kernel payload leaked by Shadow Brokers in 2017; once implanted via EternalBlue, it listens for ping, kill, and exec commands."
        },
        fr: {
          q: "Dans l'étude de cas EternalBlue (MS17-010), les attaquants associent l'exploit SMBv1 à « DoublePulsar ». Qu'est-ce que DoublePulsar et quelles sont les trois commandes qu'il exécute en mode noyau (ring 0) ?",
          opts: [
            "Une porte dérobée résidente en mémoire noyau divulguée par Shadow Brokers supportant ping, kill et exec pour charger du shellcode",
            "Un script d'énumération DNS passif dans Recon-ng supportant whois, dig et nslookup",
            "Un multiplexeur de terminal Linux supportant split, detach et kill-session",
            "Un module relais SMTP Gophish supportant send, bounce et track"
          ],
          exp: "DoublePulsar est une charge utile noyau (ring 0) divulguée par Shadow Brokers en 2017 ; une fois implantée via EternalBlue, elle accepte les commandes ping, kill et exec."
        },
        ans: 0
      },

      // --- RUBRIC 11: DAY 4 (SEC 14) - ARTIFACT CLEANUP & COVERING TRACKS ---
      {
        m: 11, diff: "Avancé", ref: "Day 4 - Section 14 (Anti-Incident Response vs Anti-Forensics & Auditpol)",
        en: {
          q: "During the post-exploitation cleanup stage of a penetration test, how does PECB CLEH Day 4 distinguish 'anti-incident response' from 'anti-forensics', and which built-in Windows command-line utility is used to query or disable Windows Event Viewer auditing policies?",
          opts: [
            "Anti-incident response prevents real-time detection to preserve foothold, whereas anti-forensics prevents post-factum digital evidence collection; Auditpol disables/queries Windows auditing",
            "Anti-incident response encrypts PDF reports with 7-Zip, whereas anti-forensics sends certified hard copies; Rclone disables Windows auditing",
            "Anti-incident response runs Nmap -sP sweeps, whereas anti-forensics performs OSINT on Shodan; ADExplorer disables Windows auditing",
            "Anti-incident response triggers MS17-010 kernel exploits, whereas anti-forensics configures SMTP relays; OpenStego disables Windows auditing"
          ],
          exp: "Day 4 Section 14 defines anti-incident response as measures preventing real-time detection and anti-forensics as measures preventing post-factum evidence collection, noting Auditpol for managing Windows auditing and elsave.exe / WinZapper for clearing event logs."
        },
        fr: {
          q: "Lors de la phase de nettoyage post-exploitation d'un test d'intrusion, comment le cours PECB CLEH Day 4 distingue-t-il l'« anti-incident response » de l'« anti-forensics », et quel utilitaire Windows en ligne de commande permet d'interroger ou désactiver la stratégie d'audit ?",
          opts: [
            "L'anti-incident response empêche la détection en temps réel pour préserver l'accès, tandis que l'anti-forensics empêche la collecte de preuves post-factum ; Auditpol gère l'audit Windows",
            "L'anti-incident response chiffre les rapports PDF avec 7-Zip, tandis que l'anti-forensics envoie des copies papier certifiées ; Rclone désactive l'audit Windows",
            "L'anti-incident response lance des balayages Nmap -sP, tandis que l'anti-forensics fait de l'OSINT sur Shodan ; ADExplorer désactive l'audit Windows",
            "L'anti-incident response déclenche MS17-010, tandis que l'anti-forensics configure des relais SMTP ; OpenStego désactive l'audit Windows"
          ],
          exp: "La Section 14 du Day 4 distingue l'anti-incident response (prévention de la détection temps réel) de l'anti-forensics (prévention de la collecte de preuves post-factum) et cite Auditpol pour l'audit Windows ainsi que elsave.exe et WinZapper pour l'effacement des journaux."
        },
        ans: 0
      },
      {
        m: 11, diff: "Intermédiaire", ref: "Day 4 - Section 14 (Unreachable Remote Artifacts in Findings Report)",
        en: {
          q: "Before finalizing the engagement report, you discover that a temporary test payload planted on a remote cloud container can no longer be deleted directly because your temporary shell session expired at the end of the testing window. What is the mandatory procedure according to Day 4 Section 14?",
          opts: [
            "Clearly document the exact file path and nature of the remaining artifact in the technical findings report so the client's IT team can locate and eliminate it",
            "Omit the remaining artifact from the report so the client assumes the cleanup was 100% automated",
            "Re-exploit the production environment outside the authorized testing window without permission to delete the file",
            "Format the entire remote container volume to destroy all logs and application data simultaneously"
          ],
          exp: "PECB CLEH Day 4 (Slide 7) explicitly states that if removing an artifact is not possible because the system is remote, the pentester must clearly state its location in the technical findings report as a guide for the client's IT team."
        },
        fr: {
          q: "Avant de finaliser le rapport de mission, vous constatez qu'une charge utile de test déposée sur un conteneur distant ne peut plus être supprimée directement car votre session shell a expiré à la fin de la fenêtre de test. Quelle est la procédure obligatoire selon la Section 14 du Day 4 ?",
          opts: [
            "Indiquer clairement l'emplacement exact et la nature de l'artefact restant dans le rapport technique afin que l'équipe IT du client puisse le localiser et l'éliminer",
            "Omettre cet artefact du rapport afin que le client pense que le nettoyage a été entièrement automatisé",
            "Ré-exploiter l'environnement de production en dehors de la fenêtre autorisée sans permission pour supprimer le fichier",
            "Formater l'intégralité du volume du conteneur distant pour détruire simultanément journaux et données"
          ],
          exp: "Le cours PECB CLEH Day 4 (Slide 7) précise que lorsqu'un artefact ne peut pas être supprimé sur un système distant, le pentester doit indiquer clairement son emplacement dans le rapport technique pour guider l'équipe IT du client."
        },
        ans: 0
      },

      // --- RUBRIC 12: DAY 4 (SEC 15) - DATA EXFILTRATION ---
      {
        m: 12, diff: "Avancé", ref: "Day 4 - Section 15 (HTTP User-Agent Exfiltration & DNS Tunneling Detection)",
        en: {
          q: "In the Day 4 HTTP exfiltration lab example, an attacker encodes <code>/etc/passwd</code> in Base64, splits it into 20-character chunks, and sends each chunk via <code>curl localhost -A \"$i\"</code> to a Netcat listener (<code>nc -lk 80</code>). Simultaneously, the SOC detects a separate DNS tunneling channel. Which two indicators identify DNS tunneling?",
          opts: [
            "Payload analysis (unusually long DNS hostnames/labels exceeding 52 characters) and Traffic analysis (high request volume caused by the 512-byte DNS packet size limit)",
            "ICMP Time-Exceeded TTL values of 128 and anonymous FTP 230 login banners on port 21",
            "Multipart filename path traversal sequences (../../../index.js) and Burp Suite Repeater headers",
            "Active Directory sAMAccountName modifications and Windows Auditpol registry keys"
          ],
          exp: "Day 4 Section 15 demonstrates User-Agent exfiltration via curl -A and explains that DNS tunneling (dnscat2, IODINE, DNS2TCP) is detected via Payload Analysis (labels >52 chars) and Traffic Analysis (many small packets due to the 512-byte DNS limit)."
        },
        fr: {
          q: "Dans l'exemple d'exfiltration HTTP du Day 4, un attaquant encode <code>/etc/passwd</code> en Base64 par blocs de 20 caractères via <code>curl localhost -A \"$i\"</code> vers <code>nc -lk 80</code>. Parallèlement, le SOC détecte un tunnel DNS. Quels deux indicateurs caractérisent le DNS tunneling ?",
          opts: [
            "L'analyse de la charge utile (noms d'hôtes/labels DNS anormalement longs > 52 caractères) et l'analyse du trafic (volume élevé dû à la limite de 512 octets par requête DNS)",
            "Des valeurs TTL ICMP de 128 et des bannières FTP anonymes code 230 sur le port 21",
            "Des séquences de traversée de répertoires multipart (../../../index.js) et des en-têtes Burp Repeater",
            "Des modifications de l'attribut Active Directory sAMAccountName et des clés de registre Auditpol"
          ],
          exp: "La Section 15 du Day 4 illustre l'exfiltration via l'en-tête User-Agent (curl -A) et précise que le DNS tunneling (dnscat2, IODINE, DNS2TCP) se détecte par l'analyse des labels (>52 caractères) et du trafic (limite de 512 octets)."
        },
        ans: 0
      },
      {
        m: 12, diff: "Intermédiaire", ref: "Day 4 - Section 15 (Cloud Storage Abuse: MegaSync & Rclone)",
        en: {
          q: "During a forensic investigation of suspected cloud data exfiltration, analysts find a pre-configured <code>rclone.conf</code> file alongside binary log artifacts from <code>MegaSync</code>. How do these two tools facilitate data theft and how can MegaSync logs be decoded?",
          opts: [
            "Rclone automates transfers across 40+ cloud providers using saved credentials in rclone.conf, while MegaSync provides end-to-end encrypted syncing whose binary logs can be decoded with Velociraptor",
            "Rclone exploits SMBv1 buffer overflows on port 445, while MegaSync cracks NTLMv2 hashes on GPUs",
            "Rclone captures 802.11 wireless handshakes, while MegaSync performs SQL queries against SecurityTrails",
            "Rclone disables Windows Event Viewer auditing, while MegaSync sends certified paper reports via postal mail"
          ],
          exp: "Day 4 Section 15 highlights Rclone (CLI tool supporting >40 cloud platforms via rclone.conf) and MegaSync (end-to-end encrypted desktop sync app whose binary log files can be decoded using Velociraptor)."
        },
        fr: {
          q: "Lors d'une investigation sur une exfiltration vers le cloud, les analystes découvrent un fichier <code>rclone.conf</code> préconfiguré ainsi que des journaux binaires de <code>MegaSync</code>. Comment ces deux outils facilitent-ils le vol de données et comment décoder les logs MegaSync ?",
          opts: [
            "Rclone automatise les transferts vers plus de 40 plateformes cloud via rclone.conf, tandis que MegaSync chiffre les synchronisations de bout en bout et laisse des journaux binaires décodables avec Velociraptor",
            "Rclone exploite les débordements SMBv1 sur le port 445, tandis que MegaSync casse les empreintes NTLMv2 sur GPU",
            "Rclone capture les handshakes sans fil 802.11, tandis que MegaSync exécute des requêtes SQL sur SecurityTrails",
            "Rclone désactive l'audit de l'Observateur d'événements Windows, tandis que MegaSync envoie des rapports papier certifiés"
          ],
          exp: "La Section 15 du Day 4 présente Rclone (outil CLI gérant plus de 40 services cloud via rclone.conf) et MegaSync (client de synchronisation chiffré dont les journaux binaires s'analysent avec Velociraptor)."
        },
        ans: 0
      },

      // --- RUBRIC 13: DAY 4 (SEC 16-17) - FINDINGS REPORT & PECB CERTIFICATION ---
      {
        m: 13, diff: "Avancé", ref: "Day 4 - Section 16 (Report Classification, Timeline & Secure Delivery)",
        en: {
          q: "You have finalized a penetration test report containing internal IP mappings, verified exploit Proof-of-Concepts, and compromised user credentials. According to PECB CLEH Day 4 guidelines, how should this report be classified and delivered electronically?",
          opts: [
            "Classify it as 'Top Secret' (Critical Sensitivity) and deliver it as an encrypted PDF protected with tools such as 7-Zip (password-protected archive) or VeraCrypt",
            "Classify it as 'Public' (Low Sensitivity) and attach it as an unencrypted Word document in a standard cleartext email",
            "Classify it as 'Internal Use Only' and upload it to a public pastebin link expiring in 30 days",
            "Omit the non-repudiable timeline and proof-of-concept sections so the report remains unclassified"
          ],
          exp: "Day 4 Section 16 advises classifying full penetration test reports containing IP addresses, exploits, vulnerabilities, and credentials as 'Top Secret' and delivering electronic PDFs encrypted with 7-Zip or VeraCrypt."
        },
        fr: {
          q: "Vous avez finalisé un rapport de test d'intrusion contenant le plan d'adressage IP interne, des preuves de concept (PoC) d'exploits et des identifiants compromis. Selon le cours PECB CLEH Day 4, comment ce rapport doit-il être classifié et livré par voie électronique ?",
          opts: [
            "Le classifier en « Top Secret » (sensibilité critique) et le livrer au format PDF chiffré à l'aide d'outils tels que 7-Zip (archive protégée par mot de passe) ou VeraCrypt",
            "Le classifier en « Public » (faible sensibilité) et l'envoyer en pièce jointe Word non chiffrée par e-mail standard",
            "Le classifier en « Internal Use Only » et l'héberger sur un lien public expirant sous 30 jours",
            "Supprimer la chronologie non-répudiable et les preuves de concept afin que le rapport reste non classifié"
          ],
          exp: "La Section 16 du Day 4 recommande de classifier les rapports complets (IP, exploits, vulnérabilités, identifiants) en « Top Secret » et de transmettre les PDF chiffrés via 7-Zip ou VeraCrypt."
        },
        ans: 0
      },
      {
        m: 13, diff: "Intermédiaire", ref: "Day 4 - Section 17 (PECB Open-Book Exam Rules, CPD & AMF)",
        en: {
          q: "During a remote proctored PECB CLEH open-book technical exam, a candidate opens ChatGPT in a browser tab to verify a Linux command syntax. Additionally, after passing and earning the credential, what annual maintenance fee (AMF) applies in Years 2 and 3 of the 3-year cycle?",
          opts: [
            "The invigilator terminates the exam immediately without granting a free retake; once certified, an AMF of $120/year applies in Years 2 and 3 alongside CPD submissions",
            "The candidate receives a 5-minute warning to close ChatGPT and keeps a free retake; once certified, no AMF is ever required for Lead credentials",
            "AI tools are permitted during open-book PECB exams alongside personal notes; once certified, the AMF is $500 per month",
            "The Attestation of Course Completion (worth 31 CPD credits) automatically replaces the exam and waives all AMF payments"
          ],
          exp: "Day 4 Section 17 strictly prohibits AI tools (such as ChatGPT), screenshots, or recording during the open-book exam (resulting in immediate termination and forfeiture of the free retake), and specifies a $120/year AMF in Years 2 and 3 (Year 1 is included in the application fee)."
        },
        fr: {
          q: "Lors d'un examen technique PECB CLEH en ligne à livre ouvert, un candidat ouvre ChatGPT dans un onglet pour vérifier une commande Linux. De plus, une fois certifié, quels frais annuels de maintien (AMF) s'appliquent aux années 2 et 3 du cycle de 3 ans ?",
          opts: [
            "Le surveillant met immédiatement fin à l'examen sans accorder de reprise gratuite ; une fois certifié, des AMF de 120 $/an s'appliquent aux années 2 et 3 en plus des heures CPD",
            "Le candidat reçoit un avertissement de 5 minutes pour fermer ChatGPT et conserve sa reprise gratuite ; aucun AMF n'est requis pour les titres Lead",
            "Les outils d'IA sont autorisés pendant les examens à livre ouvert PECB ; une fois certifié, l'AMF s'élève à 500 $ par mois",
            "L'attestation de fin de formation (31 crédits CPD) remplace automatiquement l'examen et dispense de tout paiement d'AMF"
          ],
          exp: "La Section 17 du Day 4 interdit strictement les outils d'IA (ChatGPT), captures d'écran ou enregistrements durant l'examen (entraînant l'arrêt immédiat et la perte de la reprise gratuite) et fixe l'AMF à 120 $/an pour les années 2 et 3 (la 1re année étant incluse)."
        },
        ans: 0
      },

      // --- RUBRIC 14: LAB - NODEJS FILE UPLOAD & PATH TRAVERSAL ---
      {
        m: 14, diff: "Avancé", ref: "Lab PDF 12_2 - Unrestricted File Upload & Path Traversal (NodeJS)",
        en: {
          q: "In the 'Angels & Scooters' NodeJS lab, uploading <code>banana.png</code> stores it at <code>api/public/uploads/users/banana.png</code>. To overwrite the main application file <code>api/index.js</code> using Burp Suite, which exact filename traversal payload is required and how is the resulting webshell triggered?",
          opts: [
            "Set <code>filename=\"../../../index.js\"</code> in the multipart POST request, then browse to <code>http://angelsscooters.lab/api/?cmd=&lt;command&gt;</code>",
            "Set <code>filename=\"../competitions/index.js\"</code> in the GET request, then connect via FTP on port 21",
            "Set <code>filename=\"../../../../etc/passwd\"</code> in OWASP ZAP, then run <code>pypykatz</code> on the response",
            "Set <code>filename=\"banana.png.exe\"</code> on the Contact page, then connect with <code>xfreerdp</code>"
          ],
          exp: "Because uploads are stored three levels below <code>api/</code> (<code>api/public/uploads/users/</code>), setting <code>filename=\"../../../index.js\"</code> overwrites <code>api/index.js</code>, which reloads automatically and executes shell commands via <code>?cmd=</code>."
        },
        fr: {
          q: "Dans le laboratoire NodeJS « Angels & Scooters », l'envoi de <code>banana.png</code> le stocke dans <code>api/public/uploads/users/banana.png</code>. Pour écraser le fichier principal <code>api/index.js</code> via Burp Suite, quelle charge utile de traversée de répertoires est requise et comment déclenche-t-on le webshell ?",
          opts: [
            "Définir <code>filename=\"../../../index.js\"</code> dans la requête POST multipart, puis accéder à <code>http://angelsscooters.lab/api/?cmd=&lt;commande&gt;</code>",
            "Définir <code>filename=\"../competitions/index.js\"</code> dans une requête GET, puis se connecter en FTP sur le port 21",
            "Définir <code>filename=\"../../../../etc/passwd\"</code> dans OWASP ZAP, puis analyser la réponse avec <code>pypykatz</code>",
            "Définir <code>filename=\"banana.png.exe\"</code> sur la page Contact, puis se connecter via <code>xfreerdp</code>"
          ],
          exp: "Les fichiers téléversés étant placés trois niveaux sous <code>api/</code> (<code>api/public/uploads/users/</code>), <code>filename=\"../../../index.js\"</code> écrase <code>api/index.js</code>, qui se recharge automatiquement et exécute les commandes via <code>?cmd=</code>."
        },
        ans: 0
      },

      // --- RUBRIC 15: LABS - ACTIVE DIRECTORY, ACTIVE RECON & DAY 4 LABS ---
      {
        m: 15, diff: "Avancé", ref: "Lab PDF 13_2 - Windows AD Recon with ADExplorer & PowerShell",
        en: {
          q: "In the Active Directory reconnaissance lab, you compare two ADExplorer snapshots (<code>previous-snapshot.dat</code> and <code>new-snapshot.dat</code>), export <code>diff.csv</code>, and discover that <code>CN=temp_test_account</code> is missing in the second snapshot. Where do you find its logon username and plaintext password?",
          opts: [
            "By opening <code>previous-snapshot.dat</code> in ADExplorer, navigating to the object, and reading its <code>sAMAccountName</code> and <code>description</code> attributes",
            "By running <code>nmap -sV</code> against port 21 on the Domain Controller",
            "By uploading <code>diff.csv</code> into Burp Suite Repeater and decoding Base64 headers",
            "By inspecting <code>/etc/passwd</code> on the Windows 10 workstation via OWASP ZAP"
          ],
          exp: "Opening the earlier <code>previous-snapshot.dat</code> reveals the deleted account's <code>sAMAccountName</code> (<code>J.Robinson</code>) and the cleartext password left inside its <code>description</code> attribute."
        },
        fr: {
          q: "Dans le laboratoire de reconnaissance Active Directory, vous comparez deux instantanés ADExplorer (<code>previous-snapshot.dat</code> et <code>new-snapshot.dat</code>), exportez <code>diff.csv</code> et découvrez que <code>CN=temp_test_account</code> a disparu dans le second. Où retrouvez-vous son identifiant et son mot de passe en clair ?",
          opts: [
            "En ouvrant <code>previous-snapshot.dat</code> dans ADExplorer, en naviguant jusqu'à l'objet et en lisant ses attributs <code>sAMAccountName</code> et <code>description</code>",
            "En exécutant <code>nmap -sV</code> sur le port 21 du contrôleur de domaine",
            "En chargeant <code>diff.csv</code> dans Burp Suite Repeater et en décodant les en-têtes Base64",
            "En inspectant <code>/etc/passwd</code> sur le poste Windows 10 via OWASP ZAP"
          ],
          exp: "L'ouverture de l'instantané antérieur <code>previous-snapshot.dat</code> permet de consulter le <code>sAMAccountName</code> (<code>J.Robinson</code>) et le mot de passe en clair laissé dans l'attribut <code>description</code>."
        },
        ans: 0
      },
      {
        m: 15, diff: "Intermédiaire", ref: "Day 4 - Slide 42 (Day 4 Hands-on Labs Curriculum)",
        en: {
          q: "According to the Day 4 Hands-on Lab overview in the PECB CLEH v2.0 curriculum, which four practical exercises conclude the post-engagement training phase?",
          opts: [
            "Privilege escalation (SUID Bit), Lateral movement, Metasploit Reverse Shell, and File transfers & Data exfiltration",
            "Passive WHOIS lookup, Shodan webcam search, GoPhish campaign setup, and Maltego entity graphing",
            "ISO/IEC 27001 Annex A gap audit, GDPR cookie banner review, PCI DSS physical lock inspection, and HIPAA training",
            "Kali Linux installation, nano shortcut practice, ping TTL calculation, and nslookup MX queries"
          ],
          exp: "Slide 42 of Day 4 lists the four Day 4 hands-on labs: 1. Privilege escalation: SUID Bit, 2. Lateral movement, 3. Metasploit Reverse Shell, and 4. File transfers and data exfiltration."
        },
        fr: {
          q: "Selon le programme des travaux pratiques du Day 4 (Slide 42) du cursus PECB CLEH v2.0, quels quatre exercices pratiques clôturent la phase post-exploitation ?",
          opts: [
            "Élévation de privilèges (bit SUID), Mouvement latéral, Reverse Shell Metasploit, et Transferts de fichiers & Exfiltration de données",
            "Recherche passive WHOIS, recherche Shodan, configuration d'une campagne GoPhish, et graphe d'entités Maltego",
            "Audit d'écart ISO/IEC 27001 Annexe A, revue des bannières cookies RGPD, inspection physique PCI DSS, et formation HIPAA",
            "Installation de Kali Linux, raccourcis nano, calcul TTL ping, et requêtes DNS MX nslookup"
          ],
          exp: "La diapositive 42 du Day 4 énumère les quatre laboratoires pratiques du jour 4 : 1. Élévation de privilèges (SUID Bit), 2. Mouvement latéral, 3. Metasploit Reverse Shell, et 4. Transferts de fichiers et exfiltration de données."
        },
        ans: 0
      }
    ];

    /* ========================================================================
       5. RICH KNOWLEDGE FACTS ACROSS ALL 15 RUBRICS (DAY 1 TO DAY 4 + LABS)
       ======================================================================== */
    const KNOWLEDGE_FACTS = {
      1: [
        {
          topicEn: "PTES 7-Phase Structure", topicFr: "Structure en 7 phases du standard PTES",
          factEn: "sequencing Pre-engagement Interactions, Intelligence Gathering, Threat Modeling, Vulnerability Analysis, Exploitation, Post-Exploitation, and Reporting",
          factFr: "l'enchaînement des interactions de pré-engagement, collecte de renseignements, modélisation des menaces, analyse de vulnérabilités, exploitation, post-exploitation et rapport",
          d1En: "grouping security controls into 14 Annex A clauses and 93 organizational controls for ISMS certification",
          d1Fr: "le regroupement des contrôles en 14 clauses d'Annexe A et 93 mesures pour la certification d'un SMSI",
          d2En: "dividing web testing exclusively into 66 black-box controls across 9 sub-categories",
          d2Fr: "la division des tests web exclusivement en 66 contrôles boîte noire répartis en 9 sous-catégories",
          d3En: "measuring Risk Assessment Values (RAV) across 6 operational and physical channels",
          d3Fr: "la mesure des valeurs d'évaluation des risques (RAV) sur 6 canaux opérationnels et physiques",
          ref: "Day 1 - Section 2 (PTES)"
        },
        {
          topicEn: "OSSTMM 6 Operational Sections", topicFr: "Les 6 sections opérationnelles de l'OSSTMM",
          factEn: "evaluating Physical, Internet, Information, Wireless, Communications, and Social Engineering security via measurable operational metrics",
          factFr: "l'évaluation de la sécurité physique, Internet, de l'information, sans fil, des communications et de l'ingénierie sociale via des métriques vérifiables",
          d1En: "defining 14 enterprise adversary tactics from Resource Development to Impact",
          d1Fr: "la définition de 14 tactiques adverses d'entreprise du développement de ressources jusqu'à l'impact",
          d2En: "enforcing mandatory federal accreditation under NIST SP 800-82 for industrial turbines",
          d2Fr: "l'imposition d'une accréditation fédérale obligatoire sous NIST SP 800-82 pour les turbines industrielles",
          d3En: "automating Python socket reverse shells across segmented Active Directory forests",
          d3Fr: "l'automatisation de reverse shells par sockets Python à travers des forêts Active Directory segmentées",
          ref: "Day 1 - Section 2 (OSSTMM)"
        },
        {
          topicEn: "NIST Cybersecurity Framework (CSF)", topicFr: "Cadre de cybersécurité NIST (NIST CSF)",
          factEn: "aligning cybersecurity risk management across Identify, Protect, Detect, Respond, and Recover functions without offering formal certification",
          factFr: "l'alignement de la gestion des risques cyber autour des fonctions Identifier, Protéger, Détecter, Répondre et Récupérer sans délivrer de certification",
          d1En: "issuing accredited three-year ISO certificates to commercial penetration testing firms",
          d1Fr: "la délivrance de certificats ISO accrédités valables trois ans aux cabinets de pentest",
          d2En: "replacing internal risk management processes with a mandatory 18-phase kill chain",
          d2Fr: "le remplacement des processus internes de gestion des risques par une kill chain obligatoire en 18 phases",
          d3En: "restricting usage strictly to U.S. federal defense contractors",
          d3Fr: "la restriction de son utilisation exclusivement aux sous-traitants de la défense américaine",
          ref: "Day 1 - Section 2 (NIST CSF)"
        }
      ],
      2: [
        {
          topicEn: "ISO/IEC 27000 Confidentiality, Integrity & Availability", topicFr: "Confidentialité, Intégrité et Disponibilité (ISO/IEC 27000)",
          factEn: "enforcing authorized access (clause 3.10), data accuracy/completeness against unauthorized alteration (clause 3.36), and on-demand usability (clause 3.7)",
          factFr: "le contrôle d'accès autorisé (clause 3.10), l'exactitude et l'intégralité des données (clause 3.36) et leur accessibilité à la demande (clause 3.7)",
          d1En: "guaranteeing that hackers never attempt social engineering against human resources staff",
          d1Fr: "la garantie que les pirates ne tentent jamais d'ingénierie sociale contre le personnel RH",
          d2En: "eliminating the need for backups and capacity planning when DoS attacks occur",
          d2Fr: "la suppression du besoin de sauvegardes et de planification de capacité lors d'attaques DoS",
          d3En: "allowing unauthenticated viewers to modify accounting records during transit",
          d3Fr: "la permission pour des utilisateurs non authentifiés de modifier les données comptables en transit",
          ref: "Day 1 - Section 3 (CIA Triad)"
        },
        {
          topicEn: "RFC 1392 Hacker vs Cracker Distinction", topicFr: "Distinction Hacker vs Cracker selon la RFC 1392",
          factEn: "differentiating individuals who delight in an intimate understanding of system internals from malicious actors who break into systems without authorization",
          factFr: "la distinction entre les passionnés cherchant une compréhension intime du fonctionnement des systèmes et les individus malveillants s'introduisant sans autorisation",
          d1En: "classifying all MIT computer enthusiasts from the 1960s as organized cybercriminals",
          d1Fr: "la classification de tous les passionnés d'informatique du MIT des années 1960 comme cybercriminels",
          d2En: "defining crackers exclusively as white-hat auditors holding PECB credentials",
          d2Fr: "la définition des crackers exclusivement comme des auditeurs white-hat certifiés PECB",
          d3En: "equating ethical penetration testing with uncontracted website defacement",
          d3Fr: "l'assimilation des tests d'intrusion éthiques à la défiguration non autorisée de sites web",
          ref: "Day 1 - Section 3 (RFC 1392)"
        },
        {
          topicEn: "Ransomware Defense & No More Ransom Initiative", topicFr: "Défense contre les Rançongiciels & Initiative No More Ransom",
          factEn: "maintaining periodic offline/remote secure backups as primary protection and leveraging Europol/police decryption tools on nomoreransom.org instead of paying criminals",
          factFr: "le maintien de sauvegardes périodiques distantes sécurisées comme protection principale et le recours aux outils de déchiffrement de nomoreransom.org plutôt que le paiement",
          d1En: "paying cryptocurrency ransoms immediately to guarantee decryption key delivery",
          d1Fr: "le paiement immédiat de rançons en cryptomonnaie pour garantir la remise des clés",
          d2En: "storing all organizational backups on the same writable SMBv1 network share",
          d2Fr: "le stockage de toutes les sauvegardes sur le même partage réseau SMBv1 accessible en écriture",
          d3En: "disabling endpoint antivirus agents during active ransomware outbreaks",
          d3Fr: "la désactivation des agents antivirus sur les postes lors d'une épidémie de rançongiciel",
          ref: "Day 1 - Section 3 (Ransomware)"
        }
      ],
      3: [
        {
          topicEn: "Linux FHS Critical Directories (/sbin, /proc, /dev, /var, /opt)", topicFr: "Répertoires critiques FHS Linux (/sbin, /proc, /dev, /var, /opt)",
          factEn: "separating system administration binaries (/sbin), runtime kernel/process info (/proc), device nodes (/dev), variable logs (/var), and third-party add-on packages (/opt)",
          factFr: "la séparation des binaires d'administration (/sbin), des informations processus/noyau (/proc), des périphériques (/dev), des journaux variables (/var) et des logiciels tiers (/opt)",
          d1En: "storing user home directories inside /boot alongside GRUB kernel images",
          d1Fr: "le stockage des répertoires personnels utilisateurs dans /boot aux côtés des images du noyau GRUB",
          d2En: "placing host-specific configuration files like /etc/passwd inside /media",
          d2Fr: "le placement des fichiers de configuration système comme /etc/passwd dans /media",
          d3En: "using /bin exclusively for temporary swap caches wiped on reboot",
          d3Fr: "l'utilisation exclusive de /bin pour les caches temporaires effacés au redémarrage",
          ref: "Day 1 - Section 4 (Linux FHS)"
        },
        {
          topicEn: "Linux Command Inspection (type, which, apropos, whatis)", topicFr: "Inspection des commandes Linux (type, which, apropos, whatis)",
          factEn: "distinguishing how a shell interprets a name (type), locating executable paths in $PATH (which), searching man keywords (apropos), and viewing concise summaries (whatis)",
          factFr: "la distinction entre l'interprétation shell d'un nom (type), le chemin de l'exécutable dans $PATH (which), la recherche par mot-clé (apropos) et la description brève (whatis)",
          d1En: "using apropos to recursively delete non-empty directories as superuser",
          d1Fr: "l'utilisation de apropos pour supprimer récursivement des répertoires non vides en superutilisateur",
          d2En: "running whatis to spawn an interactive root shell without authentication",
          d2Fr: "l'exécution de whatis pour ouvrir un shell root interactif sans authentification",
          d3En: "using which to append text strings to configuration files",
          d3Fr: "l'utilisation de which pour ajouter des chaînes de texte à des fichiers de configuration",
          ref: "Day 1 - Section 4 (Linux CLI)"
        }
      ],
      4: [
        {
          topicEn: "Statement of Work (SOW) 9 Core Components", topicFr: "Les 9 composants clés du Statement of Work (SOW)",
          factEn: "documenting client expectations, scope of work, schedule, pricing, deliverables, payment terms, legal agreements ('get out of jail free card'), location of work, and signatures",
          factFr: "la documentation des attentes client, du périmètre, du calendrier, des tarifs, des livrables, des modalités de paiement, des accords légaux, du lieu d'exécution et des signatures",
          d1En: "listing only the pentester's favorite Kali Linux wallpapers and terminal themes",
          d1Fr: "l'énumération uniquement des fonds d'écran Kali Linux et thèmes de terminal favoris du pentester",
          d2En: "omitting pricing and payment terms until after vulnerabilities are publicly disclosed",
          d2Fr: "l'omission des tarifs et conditions de paiement jusqu'après la divulgation publique des failles",
          d3En: "allowing verbal-only agreements without signatures from authorized executives",
          d3Fr: "l'acceptation d'accords purement verbaux sans signatures de dirigeants habilités",
          ref: "Day 1 - Section 5 (SOW)"
        },
        {
          topicEn: "Rules of Engagement Immediate Escalation", topicFr: "Escalade immédiate dans les Rules of Engagement",
          factEn: "immediately notifying the client upon discovering critical/major findings or active breaches and awaiting instructions so the final report never contains surprises",
          factFr: "l'alerte immédiate du client dès la découverte de failles majeures ou d'une compromission active et l'attente d'instructions afin que le rapport final ne contienne aucune surprise",
          d1En: "withholding critical RCE findings until the final presentation two weeks later",
          d1Fr: "la rétention des découvertes critiques de RCE jusqu'à la présentation finale deux semaines plus tard",
          d2En: "patching production servers directly without informing the client's IT team",
          d2Fr: "l'application directe de correctifs sur les serveurs de production sans informer l'équipe IT",
          d3En: "testing third-party cloud providers without written permission when a link is found",
          d3Fr: "le test de fournisseurs cloud tiers sans autorisation écrite lorsqu'un lien est découvert",
          ref: "Day 1 - Section 5 (RoE)"
        }
      ],
      5: [
        {
          topicEn: "Proxy vs VPN Encryption & Scope", topicFr: "Chiffrement et portée : Proxy vs VPN",
          factEn: "recognizing that HTTP/SOCKS proxies route single-application traffic without encryption (and often forward the user's IP), whereas a VPN encrypts all OS network traffic through a tunnel",
          factFr: "comprendre que les proxys HTTP/SOCKS acheminent le trafic d'une seule application sans chiffrement (transmettant souvent l'IP réelle), alors qu'un VPN chiffre tout le trafic du système",
          d1En: "relying on a standard SOCKS proxy to encrypt full-disk and multi-application UDP traffic",
          d1Fr: "compter sur un proxy SOCKS standard pour chiffrer le trafic UDP de toutes les applications",
          d2En: "assuming all free web proxies strip X-Forwarded-For headers and provide AES-256 tunneling",
          d2Fr: "supposer que tous les proxys web gratuits suppriment l'IP source et offrent un tunnel AES-256",
          d3En: "using a VPN exclusively to localize web browser language headers without encryption",
          d3Fr: "utiliser un VPN uniquement pour traduire la langue du navigateur sans aucun chiffrement",
          ref: "Day 2 - Section 6 (Proxy vs VPN)"
        },
        {
          topicEn: "Maltego & Shodan Passive Intelligence", topicFr: "Renseignement passif avec Maltego et Shodan",
          factEn: "graphing relationships across domains, IPs, and personnel in Maltego while querying internet-exposed device banners in Shodan without scanning targets directly",
          factFr: "la cartographie des relations entre domaines, IP et personnes dans Maltego tout en interrogeant les bannières d'appareils connectés sur Shodan sans scanner directement la cible",
          d1En: "performing active SMBv1 kernel exploitation against unpatched Windows 7 hosts",
          d1Fr: "l'exécution d'une exploitation active du noyau SMBv1 contre des hôtes Windows 7 non corrigés",
          d2En: "capturing live 802.11 wireless handshakes in monitor mode",
          d2Fr: "la capture en direct de handshakes sans fil 802.11 en mode moniteur",
          d3En: "editing Windows Active Directory group memberships directly via LDAP write",
          d3Fr: "la modification directe des groupes Active Directory Windows via écriture LDAP",
          ref: "Day 2 - Section 6 (OSINT Tools)"
        }
      ],
      6: [
        {
          topicEn: "Ping & Traceroute Diagnostic Mechanics", topicFr: "Mécanismes de diagnostic Ping et Traceroute",
          factEn: "sending continuous ICMP probes on Linux vs 4 on Windows, and incrementing TTL values per hop in traceroute where asterisks (****) reveal firewall filtering",
          factFr: "l'envoi continu de requêtes ICMP sous Linux contre 4 sous Windows, et l'incrémentation du TTL par saut dans traceroute où les astérisques (****) révèlent un filtrage pare-feu",
          d1En: "sending exactly 4 packets on Linux and running infinitely on Windows by default",
          d1Fr: "l'envoi d'exactement 4 paquets sous Linux et une exécution infinie par défaut sous Windows",
          d2En: "querying WHOIS registrar databases for domain expiration dates",
          d2Fr: "l'interrogation des bases WHOIS des registraires pour les dates d'expiration",
          d3En: "sending ARP broadcasts across public internet backbone routers",
          d3Fr: "l'envoi de diffusions ARP à travers les routeurs dorsaux de l'Internet public",
          ref: "Day 2 - Section 7 (Ping & Traceroute)"
        },
        {
          topicEn: "Nmap Scan Flags (-sP, -O, -sT, -sV) & Netcat Banner Grabbing", topicFr: "Options Nmap (-sP, -O, -sT, -sV) et bannières Netcat",
          factEn: "identifying live hosts (-sP), fingerprinting OS (-O), completing TCP handshakes (-sT), enumerating service versions (-sV), and reading raw banners via Netcat",
          factFr: "l'identification des hôtes actifs (-sP), de l'OS (-O), des connexions TCP (-sT), des versions de services (-sV) et la lecture des bannières brutes avec Netcat",
          d1En: "using -sP to perform full SQL injection fuzzing on web forms",
          d1Fr: "l'utilisation de -sP pour effectuer un fuzzing complet d'injection SQL sur les formulaires web",
          d2En: "using -O to wipe target log files in /var/log",
          d2Fr: "l'utilisation de -O pour effacer les journaux cibles dans /var/log",
          d3En: "using -sV to establish a persistent Meterpreter reverse HTTPS tunnel",
          d3Fr: "l'utilisation de -sV pour établir un tunnel inverse Meterpreter HTTPS persistant",
          ref: "Day 2 - Section 7 (Nmap & Netcat)"
        }
      ],
      7: [
        {
          topicEn: "Whaling, Spear Phishing & Watering Hole Attacks", topicFr: "Attaques Whaling, Spear Phishing et Watering Hole",
          factEn: "targeting senior executives (Whaling), tailoring lures with malicious RDP files (Midnight Blizzard), or compromising trusted industry websites visited by target staff (Watering Hole)",
          factFr: "le ciblage de dirigeants (Whaling), l'envoi de leurres avec fichiers RDP piégés (Midnight Blizzard) ou la compromission de sites sectoriels fréquentés par la cible (Watering Hole)",
          d1En: "exploiting heap buffer overflows in SMBv1 kernel drivers",
          d1Fr: "l'exploitation de débordements de tampon tas dans les pilotes noyau SMBv1",
          d2En: "intercepting BGP routing announcements between Tier-1 ISPs",
          d2Fr: "l'interception d'annonces de routage BGP entre fournisseurs d'accès Tier-1",
          d3En: "running DirBuster wordlists against HTTPS login portals",
          d3Fr: "l'exécution de listes de mots DirBuster contre des portails de connexion HTTPS",
          ref: "Day 2 - Section 7 (Social Engineering)"
        },
        {
          topicEn: "GoPhish 6-Step Simulation Workflow", topicFr: "Flux de simulation en 6 étapes dans GoPhish",
          factEn: "configuring Sending Profiles, importing Users & Groups (First Name, Last Name, Email, Position), building HTML Landing Pages, creating Email Templates, launching the Campaign, and analyzing Results",
          factFr: "la configuration des profils d'envoi, l'importation des utilisateurs/groupes (Prénom, Nom, Email, Poste), la création des pages d'atterrissage HTML et modèles d'e-mails, le lancement et l'analyse des résultats",
          d1En: "compiling kernel rootkits, disabling Windows Defender, and exfiltrating NTDS.dit",
          d1Fr: "la compilation de rootkits noyau, la désactivation de Windows Defender et l'exfiltration de NTDS.dit",
          d2En: "running Nmap OS detection, FileZilla FTP transfers, and DirBuster scans",
          d2Fr: "l'exécution de la détection d'OS Nmap, des transferts FTP FileZilla et des scans DirBuster",
          d3En: "configuring IPsec IKE computer certificates and Tor exit relays",
          d3Fr: "la configuration des certificats ordinateur IPsec IKE et des relais de sortie Tor",
          ref: "Day 2 - Section 7 (GoPhish)"
        }
      ],
      8: [
        {
          topicEn: "Zero-Day, CVE, CVSS & ExploitDB Workflow", topicFr: "Flux Zero-Day, CVE, CVSS et ExploitDB",
          factEn: "tracking unpatched 0-day flaws, referencing MITRE CVE identifiers, prioritizing remediation with CVSS (0.0–10.0), and verifying PoCs on Offensive Security's ExploitDB",
          factFr: "le suivi des failles 0-day sans correctif, le référencement via les identifiants CVE du MITRE, la priorisation via CVSS (0,0–10,0) et la vérification des PoC sur ExploitDB",
          d1En: "scoring vulnerabilities from 1 to 100 based solely on the length of the hacker's username",
          d1Fr: "la notation des vulnérabilités de 1 à 100 selon uniquement la longueur du pseudonyme du pirate",
          d2En: "replacing patch management with anonymous Tor browsing",
          d2Fr: "le remplacement de la gestion des correctifs par la navigation anonyme Tor",
          d3En: "storing unencrypted customer credit cards inside CVE descriptions",
          d3Fr: "le stockage de numéros de cartes bancaires non chiffrés dans les descriptions CVE",
          ref: "Day 2 - Section 8 (CVE, CVSS & ExploitDB)"
        },
        {
          topicEn: "ISO/IEC 27005 Annex A Vulnerability & Threat Taxonomy", topicFr: "Taxonomie des vulnérabilités et menaces ISO/IEC 27005 Annexe A",
          factEn: "classifying risk sources as Deliberate (D), Accidental (A), or Environmental (E) across Hardware, Software, Network, Personnel, Site, and Organization categories",
          factFr: "la classification des sources de risques en Délibérée (D), Accidentelle (A) ou Environnementale (E) selon les catégories Matériel, Logiciel, Réseau, Personnel, Site et Organisation",
          d1En: "limiting vulnerability classification exclusively to buffer overflows in C compilers",
          d1Fr: "la limitation de la classification des vulnérabilités aux seuls débordements de tampon C",
          d2En: "ignoring human security awareness and physical building protections",
          d2Fr: "l'ignorance de la sensibilisation humaine et de la protection physique des bâtiments",
          d3En: "certifying individual penetration testers under ISO/IEC 27005 Table A.11",
          d3Fr: "la certification individuelle des pentesters selon le tableau A.11 d'ISO/IEC 27005",
          ref: "Day 2 - Section 8 (ISO 27005)"
        }
      ],
      9: [
        {
          topicEn: "Crown Jewels & Threat Modeling Frameworks (STRIDE, PASTA, Diamond Model)", topicFr: "Actifs critiques (Crown Jewels) & cadres STRIDE, PASTA, Diamond Model",
          factEn: "prioritizing critical business assets and mapping adversary, capability, infrastructure, and victim (Diamond Model) alongside STRIDE and PASTA risk-centric threat analysis",
          factFr: "la priorisation des actifs critiques et la corrélation adversaire, capacité, infrastructure et victime (Diamond Model) avec les analyses STRIDE et PASTA",
          d1En: "spending the entire engagement testing static brochure images on a CDN",
          d1Fr: "le passage de toute la mission à tester des images statiques de brochures sur un CDN",
          d2En: "replacing Linux command-line tools with graphical Windows wizards",
          d2Fr: "le remplacement des outils en ligne de commande Linux par des assistants graphiques Windows",
          d3En: "enforcing GDPR cookie consent banners on European retail websites",
          d3Fr: "l'application des bannières de consentement aux cookies RGPD sur les sites marchands européens",
          ref: "Day 3 - Section 9 (Threat Modeling)"
        }
      ],
      10: [
        {
          topicEn: "Client-Side Attacks (Magecart, XSS, Broken Link Hijacking) & OS Hardening", topicFr: "Attaques Client-Side (Magecart, XSS, Broken Link Hijacking) & Durcissement OS",
          factEn: "protecting end-user browsers from payment skimming (Magecart), XSS, and malicious extensions while enforcing CIS Benchmarks, RBAC, isolation, and disk encryption",
          factFr: "la protection des navigateurs contre le skimming bancaire (Magecart), XSS et extensions malveillantes tout en appliquant les CIS Benchmarks, le RBAC, l'isolation et le chiffrement disque",
          d1En: "enabling SMBv1 and anonymous FTP on all internet-facing servers for compatibility",
          d1Fr: "l'activation de SMBv1 et du FTP anonyme sur tous les serveurs exposés sur Internet",
          d2En: "leaving HDD/SSD drives unencrypted to improve boot speed during physical theft",
          d2Fr: "le maintien des disques HDD/SSD non chiffrés pour accélérer le démarrage en cas de vol physique",
          d3En: "granting every domain user local Administrator rights instead of RBAC",
          d3Fr: "l'attribution des droits Administrateur local à tous les utilisateurs du domaine au lieu du RBAC",
          ref: "Day 3 - Section 10 (Attacks & Hardening)"
        }
      ],
      11: [
        {
          topicEn: "Windows Event Log Clearing Tools (elsave.exe, WinZapper, Evidence Eliminator)", topicFr: "Outils d'effacement des journaux Windows (elsave.exe, WinZapper, Evidence Eliminator)",
          factEn: "understanding how attackers clear Windows Event Viewer logs via CLI (elsave.exe), selectively delete security records (WinZapper), or purge forensic traces (Evidence Eliminator)",
          factFr: "comprendre comment les attaquants vident l'Observateur d'événements Windows en CLI (elsave.exe), suppriment sélectivement des entrées (WinZapper) ou effacent les traces (Evidence Eliminator)",
          d1En: "using elsave.exe to perform passive DNS zone transfers against external registrars",
          d1Fr: "l'utilisation de elsave.exe pour effectuer des transferts de zone DNS passifs",
          d2En: "running WinZapper to compile NodeJS webshells on Linux Ubuntu servers",
          d2Fr: "l'exécution de WinZapper pour compiler des webshells NodeJS sur des serveurs Linux Ubuntu",
          d3En: "configuring Auditpol to broadcast cleartext domain passwords over UDP port 53",
          d3Fr: "la configuration de Auditpol pour diffuser les mots de passe du domaine en clair sur le port UDP 53",
          ref: "Day 4 - Section 14 (Covering Tracks)"
        },
        {
          topicEn: "Restoring Target Environment to Pre-Engagement State", topicFr: "Restauration de l'environnement cible à l'état pré-engagement",
          factEn: "reverting altered credentials and registry keys, deleting test user accounts, terminating active shells, closing backdoors, and removing agents, scripts, keyloggers, and rootkits",
          factFr: "le rétablissement des identifiants et clés de registre modifiés, la suppression des comptes de test, la fermeture des shells et portes dérobées, et le retrait des agents, scripts, keyloggers et rootkits",
          d1En: "leaving persistent rootkits and test administrator accounts active for future audits",
          d1Fr: "le maintien de rootkits persistants et de comptes administrateurs de test actifs pour de futurs audits",
          d2En: "deleting production customer databases to free up disk space after exploitation",
          d2Fr: "la suppression des bases de données clients en production pour libérer de l'espace disque",
          d3En: "withholding details of unremovable remote artifacts from the client's IT team",
          d3Fr: "la dissimulation à l'équipe IT du client des artefacts distants impossibles à supprimer",
          ref: "Day 4 - Section 14 (Pre-Engagement Restoration)"
        }
      ],
      12: [
        {
          topicEn: "HTTP/HTTPS Exfiltration Vectors (POST, User-Agent, Cookie, GET)", topicFr: "Vecteurs d'exfiltration HTTP/HTTPS (POST, User-Agent, Cookie, GET)",
          factEn: "concealing stolen data inside POST request bodies, altered User-Agent headers, custom-logged HTTP Cookies, or encoded GET query parameters to blend into normal web traffic",
          factFr: "la dissimulation des données dérobées dans le corps des requêtes POST, les en-têtes User-Agent modifiés, les Cookies journalisés ou les paramètres GET encodés",
          d1En: "transmitting stolen files exclusively via unauthenticated ICMP ping broadcast floods",
          d1Fr: "la transmission de fichiers dérobés exclusivement par inondations ICMP ping non authentifiées",
          d2En: "requiring physical USB drive extraction for every HTTP cookie exfiltration",
          d2Fr: "l'obligation d'extraire physiquement une clé USB pour chaque exfiltration par cookie HTTP",
          d3En: "using Apache custom cookie logs to patch SMBv1 EternalBlue vulnerabilities",
          d3Fr: "l'utilisation des journaux de cookies Apache pour corriger les failles SMBv1 EternalBlue",
          ref: "Day 4 - Section 15 (HTTP/HTTPS Exfiltration)"
        },
        {
          topicEn: "Advanced DNS Tunneling Techniques (Fast Flux, Encrypted TXT/CNAME/MX, DGA)", topicFr: "Techniques avancées de DNS Tunneling (Fast Flux, TXT/CNAME/MX chiffrés, DGA)",
          factEn: "rotating IP addresses rapidly (Fast Flux), hiding encrypted payloads inside TXT, CNAME, or MX DNS records, and dynamically generating domains via Domain Generation Algorithms (DGA)",
          factFr: "la rotation rapide d'adresses IP (Fast Flux), le masquage de charges chiffrées dans les enregistrements TXT, CNAME ou MX et la génération dynamique de domaines via DGA",
          d1En: "forcing all DNS queries to use a single static IPv4 address for five consecutive years",
          d1Fr: "l'imposition d'une seule adresse IPv4 statique pour toutes les requêtes DNS pendant cinq ans",
          d2En: "embedding 500-megabyte ISO images inside a single standard 512-byte DNS header",
          d2Fr: "l'intégration d'images ISO de 500 Mo dans un seul en-tête DNS standard de 512 octets",
          d3En: "using DGA algorithms to certify ISMS compliance under ISO/IEC 27001",
          d3Fr: "l'utilisation d'algorithmes DGA pour certifier la conformité SMSI sous ISO/IEC 27001",
          ref: "Day 4 - Section 15 (Advanced DNS Techniques)"
        },
        {
          topicEn: "SMTP Email C2 & LSB Steganography (OpenStego & OpenPuff)", topicFr: "C2 par messagerie SMTP & Stéganographie LSB (OpenStego & OpenPuff)",
          factEn: "abusing TLS-encrypted SMTP relays (such as Gmail or Outlook) for covert data theft/C2 and embedding secrets into Least Significant Bits of images/audio/video via OpenStego or OpenPuff",
          factFr: "l'abus de relais SMTP chiffrés TLS (Gmail, Outlook) comme canal d'exfiltration/C2 et l'insertion de secrets dans les bits de poids faible (LSB) via OpenStego ou OpenPuff",
          d1En: "sending plaintext passwords in the subject line of public mailing lists",
          d1Fr: "l'envoi de mots de passe en clair dans l'objet de listes de diffusion publiques",
          d2En: "using OpenPuff to perform active port scanning against Active Directory Domain Controllers",
          d2Fr: "l'utilisation de OpenPuff pour scanner les ports des contrôleurs de domaine Active Directory",
          d3En: "disabling TLS encryption on SMTP relays so firewalls inspect every attachment",
          d3Fr: "la désactivation du chiffrement TLS sur les relais SMTP afin que les pare-feu inspectent tout",
          ref: "Day 4 - Section 15 (SMTP & Steganography)"
        }
      ],
      13: [
        {
          topicEn: "Executive Summary vs Technical Management Overview Structure", topicFr: "Structure : Executive Summary vs Technical Management Overview",
          factEn: "combining a business-oriented Executive Summary (purpose, system description, risk charts, findings/suggestions, conclusion) with a Technical Management Overview (scope, PoC, targets, cautions, risk rating)",
          factFr: "l'association d'un Executive Summary orienté décision (objectif, description système, graphiques de risque, constats/recommandations, conclusion) et d'un Technical Management Overview (scope, PoC, cibles, précautions, cotation)",
          d1En: "writing the entire report in raw assembly shellcode so executives cannot read it",
          d1Fr: "la rédaction de tout le rapport en shellcode assembleur brut illisible par la direction",
          d2En: "reusing a generic unedited report template without target-specific Proof of Concepts",
          d2Fr: "la réutilisation d'un modèle générique non modifié sans preuves de concept spécifiques à la cible",
          d3En: "omitting cautions and risk ratings from the technical section to save pages",
          d3Fr: "l'omission des précautions et des niveaux de risque dans la partie technique pour gagner des pages",
          ref: "Day 4 - Section 16 (Final Report Structure)"
        },
        {
          topicEn: "Report Classification Levels & Controlled Distribution", topicFr: "Niveaux de classification du rapport & distribution contrôlée",
          factEn: "distinguishing Public, Internal Use Only, Confidential, and Top Secret sensitivity levels, numbering/labeling physical copies, and hosting digital copies on a client-controlled secure server",
          factFr: "la distinction entre les niveaux Public, Internal Use Only, Confidential et Top Secret, la numérotation nominative des copies papier et l'hébergement numérique sur un serveur sécurisé du client",
          d1En: "posting Confidential and Top Secret findings on public social media for peer review",
          d1Fr: "la publication des résultats Confidential et Top Secret sur les réseaux sociaux publics",
          d2En: "printing unlimited unlabeled hard copies for distribution in public reception areas",
          d2Fr: "l'impression illimitée d'exemplaires papier non nominatifs pour les salles d'attente publiques",
          d3En: "sending unencrypted PDF reports to personal consumer email accounts",
          d3Fr: "l'envoi de rapports PDF non chiffrés vers des messageries personnelles grand public",
          ref: "Day 4 - Section 16 (Classification & Distribution)"
        },
        {
          topicEn: "PECB 6-Step Certification Lifecycle, References (ISO 19011) & Retake Policy", topicFr: "Cycle de certification PECB en 6 étapes, références (ISO 19011) & politique de reprise",
          factEn: "following Exam -> Results -> Application (within 3 years, 2 references evaluated on ISO 19011 behavioral skills) -> Evaluation -> Certification (+Credly badge) -> 3-year Renewal, with 1 free retake within 12 months upon legitimate failure",
          factFr: "le suivi Examen -> Résultats -> Demande (sous 3 ans, 2 références évaluées selon ISO 19011) -> Évaluation -> Certification (+badge Credly) -> Renouvellement 3 ans, avec 1 reprise gratuite sous 12 mois en cas d'échec régulier",
          d1En: "allowing trainers and invigilators to grade their own students' certification exams",
          d1Fr: "l'autorisation pour les formateurs et surveillants de corriger les examens de leurs propres étudiants",
          d2En: "substituting university diplomas in place of mandatory cybersecurity work experience",
          d2Fr: "le remplacement de l'expérience professionnelle obligatoire en cybersécurité par des diplômes universitaires",
          d3En: "granting unlimited free exam retakes even when a candidate is caught cheating with AI",
          d3Fr: "l'octroi de reprises gratuites illimitées même lorsqu'un candidat est surpris à tricher avec une IA",
          ref: "Day 4 - Section 17 (PECB Certification Process)"
        }
      ],
      14: [
        {
          topicEn: "Angels & Scooters File Upload Endpoint & Overwrite Behavior", topicFr: "Point d'upload Angels & Scooters & comportement d'écrasement",
          factEn: "discovering on the Profile page that uploaded files land in <code>api/public/uploads/users/</code>, accept <code>.js</code> extensions, and silently overwrite existing files with the same name",
          factFr: "la découverte sur la page Profile que les fichiers envoyés sont placés dans <code>api/public/uploads/users/</code>, acceptent les extensions <code>.js</code> et écrasent silencieusement les fichiers homonymes",
          d1En: "finding that the upload form rejects any non-PNG file via strict magic-byte validation",
          d1Fr: "la constatation que le formulaire rejette tout fichier non-PNG via une validation stricte des octets magiques",
          d2En: "uploading files through the unauthenticated Contact page into /etc/cron.d/",
          d2Fr: "le téléversement de fichiers via la page Contact non authentifiée dans /etc/cron.d/",
          d3En: "appending random UUID prefixes to every uploaded filename to prevent overwrites",
          d3Fr: "l'ajout de préfixes UUID aléatoires à chaque fichier téléversé pour empêcher tout écrasement",
          ref: "Lab 12_2 - NodeJS Unrestricted File Upload"
        },
        {
          topicEn: "Two-Step Path Traversal Validation in Burp Suite (../competitions/index.js -> ../../../index.js)", topicFr: "Validation Path Traversal en deux étapes dans Burp Suite (../competitions/index.js -> ../../../index.js)",
          factEn: "intercepting <code>POST /api/user/avatar/upload</code> in Burp Proxy, first testing traversal into <code>../competitions/index.js</code>, and then climbing three levels with <code>../../../index.js</code> to overwrite <code>api/index.js</code>",
          factFr: "l'interception de <code>POST /api/user/avatar/upload</code> dans Burp Proxy, le test initial vers <code>../competitions/index.js</code>, puis la remontée de trois niveaux via <code>../../../index.js</code> pour écraser <code>api/index.js</code>",
          d1En: "modifying the HTTP Host header to localhost:3000 without changing the multipart filename",
          d1Fr: "la modification d'en-tête HTTP Host en localhost:3000 sans changer le nom de fichier multipart",
          d2En: "using Burp Intruder to brute-force Davey's password on the Login form",
          d2Fr: "l'utilisation de Burp Intruder pour forcer le mot de passe de Davey sur le formulaire de connexion",
          d3En: "downloading index.js over anonymous FTP port 21 using FileZilla",
          d3Fr: "le téléchargement de index.js via le port FTP anonyme 21 avec FileZilla",
          ref: "Lab 12_2 - Burp Suite Path Traversal"
        }
      ],
      15: [
        {
          topicEn: "ADExplorer Snapshots, Server Throttle & diff.csv Filtering", topicFr: "Instantanés ADExplorer, Server Throttle & filtrage de diff.csv",
          factEn: "capturing offline <code>.dat</code> snapshots (adjusting Server Throttle for stealth), comparing two snapshots, exporting differences to <code>diff.csv</code>, and filtering with <code>findstr \"Finance.*missing\"</code>",
          factFr: "la capture d'instantanés hors-ligne <code>.dat</code> (avec réglage du Server Throttle pour la discrétion), leur comparaison, l'export en <code>diff.csv</code> et le filtrage via <code>findstr \"Finance.*missing\"</code>",
          d1En: "running <code>nmap --script=vuln</code> against port 389 to crash the Domain Controller",
          d1Fr: "l'exécution de <code>nmap --script=vuln</code> sur le port 389 pour faire planter le contrôleur de domaine",
          d2En: "uploading <code>new-snapshot.dat</code> to the Angels & Scooters profile picture form",
          d2Fr: "le téléversement de <code>new-snapshot.dat</code> dans le formulaire de photo de profil Angels & Scooters",
          d3En: "using <code>mkfifo /tmp/f</code> to create a reverse shell pipe on Windows Server",
          d3Fr: "l'utilisation de <code>mkfifo /tmp/f</code> pour créer un tube de reverse shell sous Windows Server",
          ref: "Lab 13_2 - ADExplorer Snapshot Comparison"
        },
        {
          topicEn: "Active Recon Chain & Day 4 Post-Exploitation Labs", topicFr: "Chaîne de Recon Active & Labs Post-Exploitation du Day 4",
          factEn: "combining Nmap -A, FileZilla anonymous FTP, DirBuster, and OWASP ZAP (/etc/passwd) with Day 4 labs on SUID privilege escalation, lateral movement, Metasploit reverse shells, and data exfiltration",
          factFr: "la combinaison de Nmap -A, FileZilla FTP anonyme, DirBuster et OWASP ZAP (/etc/passwd) avec les labs du Day 4 sur l'élévation SUID, le mouvement latéral, les reverse shells Metasploit et l'exfiltration",
          d1En: "exploiting SMBv1 EternalBlue and DoublePulsar on a Linux nginx web server",
          d1Fr: "l'exploitation de SMBv1 EternalBlue et DoublePulsar sur un serveur web Linux nginx",
          d2En: "sending clone-phishing emails via Microsoft Attack Simulation Training",
          d2Fr: "l'envoi d'e-mails de clone phishing via Microsoft Attack Simulation Training",
          d3En: "comparing Active Directory .dat files inside Windows PowerShell ISE",
          d3Fr: "la comparaison de fichiers Active Directory .dat dans Windows PowerShell ISE",
          ref: "Lab 14_2 & Day 4 Hands-on Labs"
        }
      ]
    };

    /* ========================================================================
       6. EXAM-GRADE SCENARIO PATTERNS (NO OBVIOUS KEYWORDS OR EASY GUESSING)
       ======================================================================== */
    const STEM_PATTERNS = [
      {
        diff: "Fondamental",
        en: (f, i) => `[Scenario S-${i}] During a PECB CLEH engagement review, the lead consultant evaluates procedures involving ${f.topicEn}. Which operational description accurately reflects this concept without distorting its technical scope?`,
        fr: (f, i) => `[Scénario S-${i}] Lors d'une revue de mission PECB CLEH, le consultant principal évalue les procédures liées à « ${f.topicFr} ». Quelle description opérationnelle reflète exactement ce concept sans en dénaturer la portée technique ?`,
        optEn: (f) => `It specifically entails ${f.factEn}`,
        optFr: (f) => `Cela consiste spécifiquement en ${f.factFr}`,
        d1En: (f) => `It primarily focuses on ${f.d1En}`,
        d1Fr: (f) => `Cela se concentre principalement sur ${f.d1Fr}`,
        d2En: (f) => `It is strictly limited to ${f.d2En}`,
        d2Fr: (f) => `Cela se limite strictement à ${f.d2Fr}`,
        d3En: (f) => `It replaces standard controls by ${f.d3En}`,
        d3Fr: (f) => `Cela remplace les contrôles standards en assurant ${f.d3Fr}`,
        expEn: (f) => `Correct Answer Rationale: ${f.topicEn} involves ${f.factEn}. Why distractors are incorrect: The remaining options describe mechanisms from distinct methodologies, tools, or engagement phases.`,
        expFr: (f) => `Justification de la bonne réponse : « ${f.topicFr} » repose sur ${f.factFr}. Pourquoi les autres choix sont faux : Ils décrivent des mécanismes appartenant à d'autres outils, normes ou phases de mission.`
      },
      {
        diff: "Intermédiaire",
        en: (f, i) => `[Case Analysis C-${i}] A security assessment team encounters a requirement directly tied to ${f.topicEn}. To adhere strictly to PECB CLEH best practices, which action must the ethical hacker execute?`,
        fr: (f, i) => `[Analyse de cas C-${i}] Une équipe d'évaluation de sécurité fait face à une exigence directement liée à « ${f.topicFr} ». Pour respecter rigoureusement les bonnes pratiques PECB CLEH, quelle action le hacker éthique doit-il exécuter ?`,
        optEn: (f) => `Apply ${f.factEn}`,
        optFr: (f) => `Mettre en œuvre ${f.factFr}`,
        d1En: (f) => `Execute ${f.d1En}`,
        d1Fr: (f) => `Exécuter ${f.d1Fr}`,
        d2En: (f) => `Prioritize ${f.d2En}`,
        d2Fr: (f) => `Prioriser ${f.d2En}`,
        d3En: (f) => `Substitute the workflow with ${f.d3En}`,
        d3Fr: (f) => `Substituer le flux par ${f.d3Fr}`,
        expEn: (f) => `In real-world CLEH engagements, handling ${f.topicEn} requires applying ${f.factEn}. Distractors introduce plausible-sounding actions from unrelated domains to test precise technical discrimination.`,
        expFr: (f) => `Dans les missions CLEH réelles, traiter « ${f.topicFr} » exige de mettre en œuvre ${f.factFr}. Les distracteurs reprennent des actions plausibles mais issues d'autres domaines.`
      },
      {
        diff: "Avancé",
        en: (f, i) => `[Exam Simulation E-${i}] An audit panel examines four technical statements regarding ${f.topicEn}. Only one statement is technically valid according to the PECB CLEH v2.0 courseware and lab guides. Which one is valid?`,
        fr: (f, i) => `[Simulation Examen E-${i}] Un jury d'audit examine quatre affirmations techniques concernant « ${f.topicFr} ». Une seule affirmation est techniquement exacte selon le référentiel PECB CLEH v2.0 et les laboratoires. Laquelle ?`,
        optEn: (f) => `Proper execution requires ${f.factEn}`,
        optFr: (f) => `Une exécution conforme exige ${f.factFr}`,
        d1En: (f) => `Standard procedure mandates ${f.d1En}`,
        d1Fr: (f) => `La procédure standard impose ${f.d1Fr}`,
        d2En: (f) => `Best practice dictates ${f.d2En}`,
        d2Fr: (f) => `Les bonnes pratiques dictent ${f.d2Fr}`,
        d3En: (f) => `Compliance verification relies on ${f.d3En}`,
        d3Fr: (f) => `La vérification de conformité repose sur ${f.d3Fr}`,
        expEn: (f) => `Only the correct choice accurately captures ${f.topicEn} (${f.factEn}). Notice how every distractor uses authoritative phrasing ('mandates', 'dictates') while describing a mismatched technical control.`,
        expFr: (f) => `Seule la bonne réponse décrit fidèlement « ${f.topicFr} » (${f.factFr}). Notez que les distracteurs utilisent un ton affirmatif trompeur tout en décrivant un mécanisme hors sujet.`
      },
      {
        diff: "Intermédiaire",
        en: (f, i) => `[Field Decision D-${i}] While mentoring a junior analyst during an assignment, you review a ticket referencing ${f.topicEn}. Which technical outcome should be expected when this step is properly performed?`,
        fr: (f, i) => `[Décision Terrain D-${i}] En supervisant un analyste junior durant une mission, vous examinez un ticket mentionnant « ${f.topicFr} ». Quel résultat technique doit être attendu lorsque cette étape est correctement réalisée ?`,
        optEn: (f) => `Achieving ${f.factEn}`,
        optFr: (f) => `L'obtention de ${f.factFr}`,
        d1En: (f) => `Triggering ${f.d1En}`,
        d1Fr: (f) => `Le déclenchement de ${f.d1Fr}`,
        d2En: (f) => `Enforcing ${f.d2En}`,
        d2Fr: (f) => `L'imposition de ${f.d2Fr}`,
        d3En: (f) => `Automating ${f.d3En}`,
        d3Fr: (f) => `L'automatisation de ${f.d3Fr}`,
        expEn: (f) => `When ${f.topicEn} is executed properly, the expected technical outcome is ${f.factEn}.`,
        expFr: (f) => `Lorsque « ${f.topicFr} » est exécuté correctement, le résultat technique attendu est ${f.factFr}.`
      },
      {
        diff: "Avancé",
        en: (f, i) => `[Incident & Audit Review R-${i}] A post-engagement quality review flags a misunderstanding concerning ${f.topicEn}. Which corrective clarification aligns with the official PECB CLEH methodology?`,
        fr: (f, i) => `[Revue Qualité R-${i}] Une revue qualité post-mission signale une confusion concernant « ${f.topicFr} ». Quelle clarification corrective est conforme à la méthodologie officielle PECB CLEH ?`,
        optEn: (f) => `Clarifying that it encompasses ${f.factEn}`,
        optFr: (f) => `Préciser que cela englobe ${f.factFr}`,
        d1En: (f) => `Asserting that it is defined by ${f.d1En}`,
        d1Fr: (f) => `Affirmer que cela se définit par ${f.d1Fr}`,
        d2En: (f) => `Concluding that it operates via ${f.d2En}`,
        d2Fr: (f) => `Conclure que cela opère via ${f.d2Fr}`,
        d3En: (f) => `Restricting its usage to ${f.d3En}`,
        d3Fr: (f) => `Restreindre son usage à ${f.d3Fr}`,
        expEn: (f) => `The authoritative PECB CLEH definition establishes that ${f.topicEn} encompasses ${f.factEn}.`,
        expFr: (f) => `La définition officielle PECB CLEH établit que « ${f.topicFr} » englobe ${f.factFr}.`
      },
      {
        diff: "Fondamental",
        en: (f, i) => `[Certification Check Q-${i}] Which operational objective distinguishes ${f.topicEn} from adjacent activities in the PECB CLEH body of knowledge?`,
        fr: (f, i) => `[Contrôle Certification Q-${i}] Quel objectif opérationnel distingue « ${f.topicFr} » des activités voisines dans le corpus de connaissances PECB CLEH ?`,
        optEn: (f) => `Its focus on ${f.factEn}`,
        optFr: (f) => `Son orientation vers ${f.factFr}`,
        d1En: (f) => `Its reliance on ${f.d1En}`,
        d1Fr: (f) => `Sa dépendance envers ${f.d1Fr}`,
        d2En: (f) => `Its mandate for ${f.d2En}`,
        d2Fr: (f) => `Son exigence de ${f.d2Fr}`,
        d3En: (f) => `Its integration of ${f.d3En}`,
        d3Fr: (f) => `Son intégration de ${f.d3Fr}`,
        expEn: (f) => `${f.topicEn} is distinguished by its specific focus on ${f.factEn}.`,
        expFr: (f) => `« ${f.topicFr} » se distingue par son orientation spécifique vers ${f.factFr}.`
      }
    ];

    /* ========================================================================
       7. BUILD EXACTLY 2000 DETERMINISTIC, SHUFFLED-OPTION, UNIQUE QUESTIONS
       ======================================================================== */
    function seededShuffle(array, seed) {
      const arr = array.slice();
      let s = seed;
      for (let i = arr.length - 1; i > 0; i--) {
        s = (s * 1664525 + 1013904223) % 4294967296;
        const j = s % (i + 1);
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    function buildQuestionBank() {
      const bank = [];
      const seenStems = new Set();

      const byModule = {};
      MODULES.forEach((m) => (byModule[m.id] = []));

      HAND_CRAFTED_QUESTIONS.forEach((item) => {
        if (byModule[item.m]) {
          byModule[item.m].push(item);
          seenStems.add(item.en.q);
        }
      });

      // Fill all 12 modules up to their exact targets (sum = 2000)
      MODULES.forEach((mod) => {
        const mId = mod.id;
        const facts = KNOWLEDGE_FACTS[mId];
        let patternIdx = 0;
        let factIdx = 0;
        let seqCounter = mId * 100 + 1;

        while (byModule[mId].length < mod.target) {
          const fact = facts[factIdx % facts.length];
          const pat = STEM_PATTERNS[patternIdx % STEM_PATTERNS.length];

          // Cross-module plausible distractors so students cannot guess by pattern length or repetition
          const altFact1 = facts[(factIdx + 1) % facts.length];
          const neighborModId = (mId % MODULES.length) + 1;
          const neighborFacts = KNOWLEDGE_FACTS[neighborModId];
          const altFact2 = neighborFacts[(factIdx + patternIdx) % neighborFacts.length];

          let qEn = pat.en(fact, seqCounter);
          let qFr = pat.fr(fact, seqCounter);
          seqCounter++;

          while (seenStems.has(qEn)) {
            qEn = pat.en(fact, seqCounter);
            qFr = pat.fr(fact, seqCounter);
            seqCounter++;
          }
          seenStems.add(qEn);

          const rawOptions = [
            { en: pat.optEn(fact), fr: pat.optFr(fact), correct: true },
            { en: pat.d1En(fact), fr: pat.d1Fr(fact), correct: false },
            { en: pat.d2En(altFact1), fr: pat.d2Fr(altFact1), correct: false },
            { en: pat.d3En(altFact2), fr: pat.d3Fr(altFact2), correct: false }
          ];

          const shuffled = seededShuffle(rawOptions, mId * 1997 + byModule[mId].length * 53);
          const correctIndex = shuffled.findIndex((o) => o.correct);

          byModule[mId].push({
            m: mId,
            diff: pat.diff,
            ref: fact.ref,
            en: {
              q: qEn,
              opts: shuffled.map((o) => o.en),
              exp: pat.expEn(fact)
            },
            fr: {
              q: qFr,
              opts: shuffled.map((o) => o.fr),
              exp: pat.expFr(fact)
            },
            ans: correctIndex
          });

          factIdx++;
          if (factIdx % facts.length === 0) {
            patternIdx++;
          }
        }
      });

      let globalNumber = 1;
      MODULES.forEach((mod) => {
        const handCount = HAND_CRAFTED_QUESTIONS.filter((h) => h.m === mod.id).length;
        byModule[mod.id].forEach((qItem, idx) => {
          let finalEnOpts = qItem.en.opts;
          let finalFrOpts = qItem.fr.opts;
          let finalAns = qItem.ans;

          if (idx < handCount) {
            const paired = qItem.en.opts.map((enOpt, i) => ({
              en: enOpt,
              fr: qItem.fr.opts[i],
              isCorrect: i === qItem.ans
            }));
            const shuf = seededShuffle(paired, globalNumber * 131);
            finalEnOpts = shuf.map((x) => x.en);
            finalFrOpts = shuf.map((x) => x.fr);
            finalAns = shuf.findIndex((x) => x.isCorrect);
          }

          bank.push({
            id: globalNumber,
            code: `CLEH-${String(globalNumber).padStart(4, "0")}`,
            moduleId: mod.id,
            moduleTitle: mod.title,
            diff: qItem.diff,
            ref: qItem.ref,
            en: {
              q: qItem.en.q,
              opts: finalEnOpts,
              exp: qItem.en.exp
            },
            fr: {
              q: qItem.fr.q,
              opts: finalFrOpts,
              exp: qItem.fr.exp
            },
            ans: finalAns
          });
          globalNumber++;
        });
      });

      return bank;
    }

    const ALL_QUESTIONS = buildQuestionBank();

    /* ========================================================================
       8. APPLICATION STATE & LOCALSTORAGE PERSISTENCE
       ======================================================================== */
    const STORAGE_KEY = "k2_pecb_cleh_2000_state_v2";

    let appState = {
      answers: {},     // { [questionId]: selectedOptionIndex }
      favorites: [],   // [questionId, ...]
      langMode: "both" // "both" | "en" | "fr"
    };

    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        const parsed = JSON.parse(saved);
        appState = { ...appState, ...parsed };
      }
    } catch (e) {
      console.warn("LocalStorage unavailable, running in memory mode.");
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        // Ignore quota errors
      }
      updateDashboardStats();
    }

    let session = {
      mode: "practice", // "practice" | "exam" | "exam-review"
      questions: ALL_QUESTIONS,
      currentIndex: 0,
      examAnswers: {},
      timerSeconds: 10800,
      timerInterval: null
    };

    let activeDayFilter = "all";

    /* ========================================================================
       9. NAVIGATION & VIEW MANAGEMENT
       ======================================================================== */
    function switchView(viewName) {
      const views = ["dashboard", "courses", "quiz", "result", "explorer", "glossary"];
      views.forEach((v) => {
        const el = document.getElementById(`view-${v}`);
        if (el) el.classList.add("hidden");
        const navBtn = document.getElementById(`nav-${v}`);
        if (navBtn) navBtn.classList.remove("active");
      });

      document.getElementById(`view-${viewName}`).classList.remove("hidden");
      const activeNav = document.getElementById(`nav-${viewName}`);
      if (activeNav) activeNav.classList.add("active");

      if (viewName !== "quiz" && session.timerInterval) {
        clearInterval(session.timerInterval);
        session.timerInterval = null;
      }

      if (viewName === "dashboard") {
        renderModules();
        updateDashboardStats();
      } else if (viewName === "courses") {
        renderCourseLessons("all");
      } else if (viewName === "explorer") {
        renderExplorer();
      } else if (viewName === "glossary") {
        renderGlossary();
      }
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function showToast(msg) {
      const box = document.getElementById("toastBox");
      box.textContent = msg;
      box.style.display = "block";
      setTimeout(() => {
        box.style.display = "none";
      }, 3200);
    }

    /* ========================================================================
       10. DASHBOARD & COURSES RENDERING
       ======================================================================== */
    function updateDashboardStats() {
      const total = ALL_QUESTIONS.length;
      const answeredIds = Object.keys(appState.answers).map(Number);
      const answeredCount = answeredIds.length;
      let correctCount = 0;

      answeredIds.forEach((id) => {
        const q = ALL_QUESTIONS[id - 1];
        if (q && appState.answers[id] === q.ans) {
          correctCount++;
        }
      });

      const mistakesCount = answeredCount - correctCount;
      const pctDone = ((answeredCount / total) * 100).toFixed(1);
      const accuracy = answeredCount > 0 ? Math.round((correctCount / answeredCount) * 100) : 0;

      document.getElementById("headerTotalBadge").textContent = `${total.toLocaleString("fr-FR")} QCM`;
      document.getElementById("statTotalQ").textContent = `${total.toLocaleString("fr-FR")} QCM`;
      document.getElementById("statAnswered").textContent = `${answeredCount} / ${total}`;
      document.getElementById("statProgressPct").textContent = `${pctDone}% complété`;
      document.getElementById("statAccuracy").textContent = `${accuracy}%`;
      document.getElementById("mistakeCountBtn").textContent = mistakesCount;
      document.getElementById("favCountBtn").textContent = appState.favorites.length;
    }

    function filterDashboardModules(dayFilter, btnEl) {
      activeDayFilter = dayFilter;
      if (btnEl) {
        document.querySelectorAll("#dashboardRubricFilter .rubric-chip").forEach((c) => c.classList.remove("active"));
        btnEl.classList.add("active");
      }
      renderModules();
    }

    function renderModules() {
      const container = document.getElementById("modulesContainer");
      container.innerHTML = "";

      MODULES.filter((m) => activeDayFilter === "all" || m.day === activeDayFilter).forEach((mod) => {
        const modQuestions = ALL_QUESTIONS.filter((q) => q.moduleId === mod.id);
        const answered = modQuestions.filter((q) => appState.answers[q.id] !== undefined);
        const correct = answered.filter((q) => appState.answers[q.id] === q.ans);
        const pct = Math.round((answered.length / modQuestions.length) * 100);
        const acc = answered.length > 0 ? Math.round((correct.length / answered.length) * 100) : 0;

        const card = document.createElement("div");
        card.className = "module-card";
        card.innerHTML = `
          <div>
            <div class="module-top">
              <span class="module-badge">${mod.code} • ${mod.day}</span>
              <span class="module-count">${modQuestions.length} QCM</span>
            </div>
            <h3 class="module-title">${mod.title}</h3>
            <p class="module-desc">${mod.desc}</p>
          </div>
          <div>
            <div class="progress-wrap">
              <div class="progress-meta">
                <span>Progression : ${answered.length}/${modQuestions.length} (${pct}%)</span>
                <span style="color: var(--accent-emerald); font-weight: 700;">Réussite : ${acc}%</span>
              </div>
              <div class="progress-bar">
                <div class="progress-fill" style="width: ${pct}%;"></div>
              </div>
            </div>
            <div class="module-footer">
              <button class="btn-primary" onclick="startModulePractice(${mod.id})">▶️ Pratiquer (${modQuestions.length} QCM)</button>
            </div>
          </div>
        `;
        container.appendChild(card);
      });
    }

    function renderCourseLessons(catFilter, btnEl) {
      if (btnEl) {
        document.querySelectorAll("#courseCategoryTabs .course-pill").forEach((b) => b.classList.remove("active"));
        btnEl.classList.add("active");
      }
      const grid = document.getElementById("courseLessonsGrid");
      grid.innerHTML = "";

      COURSE_LESSONS.filter((l) => catFilter === "all" || l.cat === catFilter).forEach((lesson) => {
        const card = document.createElement("div");
        card.className = "lesson-card";
        const pointsHtml = lesson.pointsFr.map((p) => `<li>${p}</li>`).join("");
        card.innerHTML = `
          <div>
            <span class="module-badge">${lesson.badge}</span>
            <h3>${lesson.titleFr}</h3>
            <p style="font-size: 0.78rem; color: var(--accent-cyan); font-weight: 600;">🇬🇧 ${lesson.titleEn}</p>
            <ul class="lesson-points">${pointsHtml}</ul>
          </div>
          <div>
            <button class="btn-emerald" style="width: 100%; justify-content: center;" onclick="startModulePractice(${lesson.modId})">
              🎯 Lancer les QCM associés (Rubrique ${lesson.modId})
            </button>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    /* ========================================================================
       11. QUIZ & MOCK EXAM MODES (80 PROPORTIONAL QUESTIONS ACROSS 12 RUBRICS)
       ======================================================================== */
    function startAllPractice() {
      session.mode = "practice";
      session.questions = ALL_QUESTIONS;
      session.currentIndex = 0;
      setupQuizUI();
      switchView("quiz");
      renderQuestion();
    }

    function startModulePractice(moduleId) {
      session.mode = "practice";
      session.questions = ALL_QUESTIONS.filter((q) => q.moduleId === moduleId);
      session.currentIndex = 0;
      setupQuizUI();
      switchView("quiz");
      renderQuestion();
    }

    function startMistakesReview() {
      const mistakes = ALL_QUESTIONS.filter(
        (q) => appState.answers[q.id] !== undefined && appState.answers[q.id] !== q.ans
      );
      if (mistakes.length === 0) {
        showToast("✅ Aucune erreur enregistrée à réviser pour le moment !");
        return;
      }
      session.mode = "practice";
      session.questions = mistakes;
      session.currentIndex = 0;
      setupQuizUI();
      switchView("quiz");
      renderQuestion();
    }

    function startFavoritesReview() {
      const favs = ALL_QUESTIONS.filter((q) => appState.favorites.includes(q.id));
      if (favs.length === 0) {
        showToast("⭐ Aucune question marquée en favori. Cliquez sur '☆ Favori' durant un quiz.");
        return;
      }
      session.mode = "practice";
      session.questions = favs;
      session.currentIndex = 0;
      setupQuizUI();
      switchView("quiz");
      renderQuestion();
    }

    function startMockExam() {
      // 80 questions distributed proportionally across all 15 rubrics (Day 1 to Day 4 + Labs = 80)
      const selected = [];
      const quotas = { 1: 6, 2: 5, 3: 5, 4: 5, 5: 6, 6: 5, 7: 5, 8: 5, 9: 5, 10: 6, 11: 6, 12: 6, 13: 5, 14: 5, 15: 5 };
      MODULES.forEach((mod) => {
        const pool = ALL_QUESTIONS.filter((q) => q.moduleId === mod.id);
        const shuffled = pool.slice().sort(() => Math.random() - 0.5);
        selected.push(...shuffled.slice(0, quotas[mod.id]));
      });

      session.mode = "exam";
      session.questions = selected;
      session.currentIndex = 0;
      session.examAnswers = {};
      session.timerSeconds = 3 * 3600;

      setupQuizUI();
      switchView("quiz");
      renderQuestion();
      startExamTimer();
      showToast("⏱️ Examen Blanc PECB CLEH démarré : 80 QCM • Durée 3h00 • Seuil 70%");
    }

    function startExamTimer() {
      if (session.timerInterval) clearInterval(session.timerInterval);
      const timerBox = document.getElementById("examTimerBox");
      timerBox.classList.remove("hidden");

      const updateDisplay = () => {
        const hrs = Math.floor(session.timerSeconds / 3600);
        const mins = Math.floor((session.timerSeconds % 3600) / 60);
        const secs = session.timerSeconds % 60;
        timerBox.textContent = `⏱️ ${String(hrs).padStart(2, "0")}:${String(mins).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
      };

      updateDisplay();
      session.timerInterval = setInterval(() => {
        session.timerSeconds--;
        updateDisplay();
        if (session.timerSeconds <= 0) {
          clearInterval(session.timerInterval);
          finishMockExam();
        }
      }, 1000);
    }

    function finishMockExam() {
      if (session.timerInterval) {
        clearInterval(session.timerInterval);
        session.timerInterval = null;
      }
      let correct = 0;
      session.questions.forEach((q) => {
        if (session.examAnswers[q.id] === q.ans) {
          correct++;
        }
      });

      const total = session.questions.length;
      const pct = Math.round((correct / total) * 100);
      const passed = pct >= 70;

      const circle = document.getElementById("resultCircle");
      circle.style.borderColor = passed ? "var(--accent-emerald)" : "var(--accent-rose)";
      document.getElementById("resultPct").textContent = `${pct}%`;
      document.getElementById("resultPct").style.color = passed ? "var(--accent-emerald)" : "var(--accent-rose)";
      document.getElementById("resultFraction").textContent = `${correct} / ${total}`;

      document.getElementById("resultHeadline").textContent = passed
        ? "🎉 Félicitations ! Score supérieur au seuil de certification PECB (70%)"
        : "📚 Score inférieur au seuil de 70% — Continuez votre entraînement ciblé";
      document.getElementById("resultSubtext").textContent = `Vous avez obtenu ${correct} bonnes réponses sur ${total} questions dans les conditions réelles de l'examen PECB Certified Lead Ethical Hacker (CLEH).`;

      switchView("result");
    }

    function reviewExamAnswers() {
      session.mode = "exam-review";
      session.currentIndex = 0;
      setupQuizUI();
      switchView("quiz");
      renderQuestion();
    }

    function setupQuizUI() {
      const isExam = session.mode === "exam";
      document.getElementById("examTimerBox").classList.toggle("hidden", !isExam);
      document.getElementById("submitExamBtn").classList.toggle("hidden", !isExam);
      document.getElementById("jumpInput").max = session.questions.length;
      setLangMode(appState.langMode);
      renderPalette();
    }

    function setLangMode(mode) {
      appState.langMode = mode;
      saveState();

      const grid = document.getElementById("bilingualGrid");
      grid.classList.remove("mode-en", "mode-fr");
      if (mode === "en") grid.classList.add("mode-en");
      if (mode === "fr") grid.classList.add("mode-fr");

      document.getElementById("btn-lang-both").classList.toggle("active", mode === "both");
      document.getElementById("btn-lang-en").classList.toggle("active", mode === "en");
      document.getElementById("btn-lang-fr").classList.toggle("active", mode === "fr");
    }

    function renderQuestion() {
      const q = session.questions[session.currentIndex];
      if (!q) return;

      const totalInSession = session.questions.length;
      document.getElementById("quizCounter").textContent =
        session.questions.length === ALL_QUESTIONS.length
          ? `Q. ${q.id} / ${ALL_QUESTIONS.length}`
          : `Q. ${session.currentIndex + 1} / ${totalInSession} (#${q.id})`;

      document.getElementById("quizModuleBadge").textContent = `Rubrique ${q.moduleId}`;
      const diffBadge = document.getElementById("quizDiffBadge");
      diffBadge.textContent = q.diff;
      diffBadge.className = `diff-badge diff-${q.diff}`;

      const isFav = appState.favorites.includes(q.id);
      const favBtn = document.getElementById("favToggleBtn");
      favBtn.textContent = isFav ? "★ Favori" : "☆ Favori";
      favBtn.style.color = isFav ? "var(--accent-amber)" : "var(--text-primary)";

      document.getElementById("qIdEn").textContent = `${q.code} • Rubric ${q.moduleId}`;
      document.getElementById("qIdFr").textContent = `${q.code} • Rubrique ${q.moduleId}`;

      document.getElementById("stemEn").innerHTML = q.en.q;
      document.getElementById("stemFr").innerHTML = q.fr.q;

      const userChoice =
        session.mode === "practice" ? appState.answers[q.id] : session.examAnswers[q.id];
      const showCorrection =
        (session.mode === "practice" && userChoice !== undefined) ||
        session.mode === "exam-review";

      const letters = ["A", "B", "C", "D"];
      const optEnContainer = document.getElementById("optionsEn");
      const optFrContainer = document.getElementById("optionsFr");
      optEnContainer.innerHTML = "";
      optFrContainer.innerHTML = "";

      letters.forEach((letter, idx) => {
        let stateClass = "";
        if (showCorrection) {
          if (idx === q.ans) stateClass = "correct";
          else if (idx === userChoice && userChoice !== q.ans) stateClass = "wrong";
        } else if (idx === userChoice) {
          stateClass = "selected";
        }

        const btnEn = document.createElement("button");
        btnEn.type = "button";
        btnEn.className = `option-item ${stateClass}`;
        btnEn.innerHTML = `<span class="option-letter">${letter}</span><span>${q.en.opts[idx]}</span>`;
        btnEn.onclick = () => selectAnswer(idx);
        optEnContainer.appendChild(btnEn);

        const btnFr = document.createElement("button");
        btnFr.type = "button";
        btnFr.className = `option-item ${stateClass}`;
        btnFr.innerHTML = `<span class="option-letter">${letter}</span><span>${q.fr.opts[idx]}</span>`;
        btnFr.onclick = () => selectAnswer(idx);
        optFrContainer.appendChild(btnFr);
      });

      // Explanation box
      const expBox = document.getElementById("explanationBox");
      if (showCorrection) {
        expBox.classList.remove("hidden");
        const isCorrect = userChoice === q.ans;
        const statusEl = document.getElementById("expStatusText");
        if (userChoice === undefined) {
          statusEl.innerHTML = `⚠️ Non répondu — Réponse officielle : <strong>${letters[q.ans]}</strong>`;
          statusEl.style.color = "var(--accent-amber)";
          expBox.style.borderColor = "var(--accent-amber)";
        } else if (isCorrect) {
          statusEl.innerHTML = `✅ Bonne réponse (${letters[q.ans]}) !`;
          statusEl.style.color = "var(--accent-emerald)";
          expBox.style.borderColor = "var(--accent-emerald)";
        } else {
          statusEl.innerHTML = `❌ Réponse incorrecte (Votre choix : ${letters[userChoice]} | Réponse attendue : ${letters[q.ans]})`;
          statusEl.style.color = "var(--accent-rose)";
          expBox.style.borderColor = "var(--accent-rose)";
        }
        document.getElementById("expRefText").textContent = `Réf : ${q.ref}`;
        document.getElementById("expTextEn").innerHTML = q.en.exp;
        document.getElementById("expTextFr").innerHTML = q.fr.exp;
      } else {
        expBox.classList.add("hidden");
      }

      renderPalette();
    }

    function selectAnswer(optionIdx) {
      if (session.mode === "exam-review") return;
      const q = session.questions[session.currentIndex];
      if (!q) return;

      if (session.mode === "practice") {
        appState.answers[q.id] = optionIdx;
        saveState();
      } else if (session.mode === "exam") {
        session.examAnswers[q.id] = optionIdx;
      }
      renderQuestion();
    }

    function nextQuestion() {
      if (session.currentIndex < session.questions.length - 1) {
        session.currentIndex++;
        renderQuestion();
      } else {
        showToast("🏁 Vous êtes à la dernière question de cette série.");
      }
    }

    function prevQuestion() {
      if (session.currentIndex > 0) {
        session.currentIndex--;
        renderQuestion();
      }
    }

    function jumpToQuestion() {
      const val = parseInt(document.getElementById("jumpInput").value, 10);
      if (isNaN(val) || val < 1 || val > session.questions.length) {
        showToast(`Entrez un numéro valide entre 1 et ${session.questions.length}.`);
        return;
      }
      session.currentIndex = val - 1;
      renderQuestion();
    }

    function toggleFavoriteCurrent() {
      const q = session.questions[session.currentIndex];
      if (!q) return;
      const pos = appState.favorites.indexOf(q.id);
      if (pos === -1) {
        appState.favorites.push(q.id);
        showToast(`⭐ Question #${q.id} ajoutée aux favoris.`);
      } else {
        appState.favorites.splice(pos, 1);
        showToast(`Question #${q.id} retirée des favoris.`);
      }
      saveState();
      renderQuestion();
    }

    function togglePalette() {
      document.getElementById("paletteDrawer").classList.toggle("hidden");
    }

    function renderPalette() {
      const grid = document.getElementById("paletteGrid");
      grid.innerHTML = "";
      session.questions.forEach((q, idx) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "pal-btn";
        btn.textContent = session.questions.length === ALL_QUESTIONS.length ? q.id : idx + 1;

        if (idx === session.currentIndex) btn.classList.add("current");

        if (session.mode === "practice") {
          const ans = appState.answers[q.id];
          if (ans !== undefined) {
            btn.classList.add(ans === q.ans ? "answered-ok" : "answered-ko");
          }
        } else if (session.mode === "exam") {
          if (session.examAnswers[q.id] !== undefined) {
            btn.classList.add("answered-exam");
          }
        } else if (session.mode === "exam-review") {
          const ans = session.examAnswers[q.id];
          btn.classList.add(ans === q.ans ? "answered-ok" : "answered-ko");
        }

        btn.onclick = () => {
          session.currentIndex = idx;
          renderQuestion();
        };
        grid.appendChild(btn);
      });
    }

    /* ========================================================================
       8. EXPLORER (ALL 500 QUESTIONS SEARCHABLE EN / FR)
       ======================================================================== */
    function renderExplorer() {
      const term = document.getElementById("explorerSearch").value.trim().toLowerCase();
      const modFilter = document.getElementById("explorerModuleFilter").value;

      const filtered = ALL_QUESTIONS.filter((q) => {
        if (modFilter !== "all" && String(q.moduleId) !== modFilter) return false;
        if (!term) return true;
        return (
          q.code.toLowerCase().includes(term) ||
          q.en.q.toLowerCase().includes(term) ||
          q.fr.q.toLowerCase().includes(term) ||
          q.en.exp.toLowerCase().includes(term) ||
          q.fr.exp.toLowerCase().includes(term) ||
          q.ref.toLowerCase().includes(term)
        );
      });

      document.getElementById("explorerCountLabel").textContent =
        `${filtered.length} question(s) trouvée(s) sur ${ALL_QUESTIONS.length}`;

      const list = document.getElementById("explorerList");
      list.innerHTML = "";

      const displaySlice = filtered.slice(0, 100);
      const letters = ["A", "B", "C", "D"];

      displaySlice.forEach((q) => {
        const card = document.createElement("div");
        card.className = "explorer-card";
        card.innerHTML = `
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 0.75rem;">
            <div>
              <span class="q-counter-badge" style="font-size: 0.78rem;">Q. ${q.id} / ${ALL_QUESTIONS.length}</span>
              <span class="module-badge" style="margin-left: 0.4rem;">Rubrique ${q.moduleId}</span>
              <span class="exp-ref" style="margin-left: 0.4rem;">${q.ref}</span>
            </div>
            <button class="btn-secondary" style="padding: 0.3rem 0.65rem; font-size: 0.78rem;" onclick="openQuestionInQuiz(${q.id})">🎯 Pratiquer cette question</button>
          </div>
          <div class="exp-grid">
            <div class="exp-col en">
              <strong>🇬🇧 English</strong>
              <p style="color: var(--text-primary); font-weight: 600; margin-bottom: 0.5rem;">${q.en.q}</p>
              <p style="color: var(--accent-emerald); font-weight: 700;">✔ ${letters[q.ans]}: ${q.en.opts[q.ans]}</p>
            </div>
            <div class="exp-col fr">
              <strong>🇫🇷 Français</strong>
              <p style="color: var(--text-primary); font-weight: 600; margin-bottom: 0.5rem;">${q.fr.q}</p>
              <p style="color: var(--accent-emerald); font-weight: 700;">✔ ${letters[q.ans]}: ${q.fr.opts[q.ans]}</p>
            </div>
          </div>
        `;
        list.appendChild(card);
      });

      if (filtered.length > 100) {
        const info = document.createElement("div");
        info.style.textAlign = "center";
        info.style.padding = "1rem";
        info.style.color = "var(--text-secondary)";
        info.style.fontSize = "0.86rem";
        info.textContent = `Affichage des 100 premiers résultats sur ${filtered.length}. Affinez votre recherche ou filtrez par module pour explorer les autres questions.`;
        list.appendChild(info);
      }
    }

    function openQuestionInQuiz(qId) {
      session.mode = "practice";
      session.questions = ALL_QUESTIONS;
      session.currentIndex = qId - 1;
      setupQuizUI();
      switchView("quiz");
      renderQuestion();
    }

    /* ========================================================================
       9. GLOSSARY RENDERING
       ======================================================================== */
    function renderGlossary() {
      const term = document.getElementById("glossarySearch").value.trim().toLowerCase();
      const grid = document.getElementById("glossaryGrid");
      grid.innerHTML = "";

      GLOSSARY_TERMS.filter(
        (t) =>
          !term ||
          t.en.toLowerCase().includes(term) ||
          t.fr.toLowerCase().includes(term) ||
          t.defEn.toLowerCase().includes(term) ||
          t.defFr.toLowerCase().includes(term)
      ).forEach((item) => {
        const card = document.createElement("div");
        card.className = "glossary-card";
        card.innerHTML = `
          <div class="glossary-term">
            <span class="term-en">🇬🇧 ${item.en}</span>
            <span class="term-fr">🇫🇷 ${item.fr}</span>
          </div>
          <p style="font-size: 0.84rem; color: var(--text-primary); margin-bottom: 0.45rem;">${item.defEn}</p>
          <p style="font-size: 0.84rem; color: var(--text-secondary);">${item.defFr}</p>
        `;
        grid.appendChild(card);
      });
    }

    /* ========================================================================
       10. RESET MODAL HANDLERS
       ======================================================================== */
    function openResetModal() {
      document.getElementById("resetModal").classList.remove("hidden");
    }

    function closeResetModal() {
      document.getElementById("resetModal").classList.add("hidden");
    }

    function confirmResetProgress() {
      appState.answers = {};
      appState.favorites = [];
      saveState();
      closeResetModal();
      renderModules();
      showToast("🗑️ Progression réinitialisée avec succès.");
    }

    /* ========================================================================
       INITIALIZE APP ON LOAD
       ======================================================================== */
    window.addEventListener("DOMContentLoaded", () => {
      renderModules();
      updateDashboardStats();
    });
  </script>
</body>
</html>
