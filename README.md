<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  
  <!-- =====================================================================
       PRIMARY SEO META TAGS & GOOGLE SEARCH OPTIMIZATION
  ====================================================================== -->
  <title>Galang Lindu Aji – Electrical Installation, Solar Energy (PLTS) &amp; IoT Engineer</title>
  <meta name="description" content="Portofolio resmi Galang Lindu Aji (NIM 25090520049), mahasiswa Teknik Elektro spesialis Instalasi Listrik & Sistem Proteksi standar PUIL, Energi Panel Surya (PLTS), IoT ESP32-S3, dan Power Electronics." />
  <meta name="keywords" content="Galang Lindu Aji, 25090520049, Teknik Elektro, Instalasi Listrik PUIL, Panel Surya PLTS, IoT Engineer, ESP32-S3, EMQX MQTT, Dual Coupled Inductors, Smart Livestock UGM 2026" />
  <meta name="author" content="Galang Lindu Aji" />
  <meta name="robots" content="index, follow" />
  <link rel="canonical" href="https://galanglinduaji.github.io/" />

  <!-- Open Graph / Social Media Card -->
  <meta property="og:type" content="website" />
  <meta property="og:title" content="Galang Lindu Aji – Electrical Installation, Solar Energy (PLTS) &amp; IoT Engineer" />
  <meta property="og:description" content="Portofolio interaktif & Live Engineering Lab oleh Galang Lindu Aji: Instalasi Listrik PUIL, Solar PV (PLTS), ESP32-S3 IoT Telemetry, dan Power Electronics." />
  <meta property="og:url" content="https://galanglinduaji.github.io/" />
  <meta property="og:site_name" content="Galang Lindu Aji Portfolio" />

  <!-- Structured Data (Schema.org JSON-LD Person) -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Galang Lindu Aji",
    "identifier": "25090520049",
    "jobTitle": "Electrical Installation Specialist, Solar Energy (PLTS) & IoT Systems Engineer",
    "description": "Mahasiswa Teknik Elektro (NIM 25090520049) yang menguasai perancangan Instalasi Listrik & Sistem Proteksi standar PUIL, pengembangan Energi Panel Surya (PLTS), Embedded IoT ESP32-S3, dan Power Electronics.",
    "url": "https://galanglinduaji.github.io/",
    "knowsAbout": [
      "Instalasi Listrik & Sistem Proteksi PUIL",
      "Single Line Diagram (SLD)",
      "MCB 3-Fasa & 1-Fasa",
      "Energi Panel Surya (PLTS)",
      "Internet of Things (ESP32-S3 & MQTT)",
      "Power Electronics & DC-DC Converters"
    ],
    "sameAs": [
      "https://github.com/galanglinduaji",
      "https://www.linkedin.com/in/galanglinduaji"
    ]
  }
  </script>

  <!-- =====================================================================
       SELF-CONTAINED MODERN CYBER-ENGINEERING CSS (NO EXTERNAL CDN NEEDED)
  ====================================================================== -->
  <style>
    :root {
      --bg-main: #060b14;
      --bg-panel: #0d1526;
      --bg-card: #111c33;
      --bg-input: #080f1e;
      --border-subtle: rgba(34, 211, 238, 0.16);
      --border-strong: rgba(34, 211, 238, 0.45);
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --accent-cyan: #22d3ee;
      --accent-emerald: #10b981;
      --accent-amber: #f59e0b;
      --accent-rose: #f43f5e;
      --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      --radius-md: 12px;
      --radius-lg: 18px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-main);
      color: var(--text-primary);
      font-family: var(--font-sans);
      line-height: 1.6;
    }

    body {
      overflow-x: hidden;
      min-height: 100vh;
    }

    svg {
      width: 20px;
      height: 20px;
      flex-shrink: 0;
      display: inline-block;
      vertical-align: middle;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button, input, textarea {
      font-family: inherit;
    }

    .container {
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 20px;
    }

    .mono {
      font-family: var(--font-mono);
    }

    /* =====================================================================
       HEADER & NAVIGATION
    ====================================================================== */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(6, 11, 20, 0.88);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 68px;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-logo {
      width: 40px;
      height: 40px;
      border-radius: 11px;
      background: linear-gradient(135deg, var(--accent-cyan), var(--accent-emerald));
      display: flex;
      align-items: center;
      justify-content: center;
      color: #040914;
      font-weight: 800;
      font-family: var(--font-mono);
      font-size: 14px;
      box-shadow: 0 0 18px rgba(34, 211, 238, 0.35);
    }

    .brand-info {
      display: flex;
      flex-direction: column;
    }

    .brand-name {
      font-weight: 700;
      font-size: 15px;
      color: #ffffff;
      line-height: 1.2;
    }

    .brand-sub {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--accent-cyan);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 24px;
      font-size: 14px;
      font-weight: 500;
      color: var(--text-secondary);
    }

    .nav-links a:hover {
      color: var(--accent-cyan);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .btn-pill {
      padding: 8px 14px;
      border-radius: 10px;
      border: 1px solid var(--border-strong);
      background: rgba(34, 211, 238, 0.1);
      color: var(--accent-cyan);
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn-pill:hover {
      background: var(--accent-cyan);
      color: #040914;
    }

    /* =====================================================================
       HERO SECTION WITH ANIMATED PCB CANVAS
    ====================================================================== */
    .hero {
      position: relative;
      padding: 64px 0 72px;
      border-bottom: 1px solid var(--border-subtle);
      overflow: hidden;
    }

    #pcb-canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      opacity: 0.65;
    }

    .hero-grid {
      position: relative;
      z-index: 2;
      display: grid;
      grid-template-columns: 1.25fr 0.95fr;
      gap: 40px;
      align-items: center;
    }

    .status-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(16, 185, 129, 0.35);
      color: #34d399;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      margin-bottom: 18px;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #10b981;
      box-shadow: 0 0 10px #10b981;
      animation: pulse 1.8s infinite;
    }

    @keyframes pulse {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.35); opacity: 0.55; }
    }

    .hero-kicker {
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 700;
      color: var(--accent-cyan);
      letter-spacing: 0.06em;
      text-transform: uppercase;
      margin-bottom: 8px;
    }

    .hero-title {
      font-size: clamp(32px, 5vw, 52px);
      font-weight: 800;
      line-height: 1.1;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .hero-subtitle {
      font-size: clamp(17px, 2.2vw, 21px);
      font-weight: 700;
      background: linear-gradient(90deg, var(--accent-cyan), var(--accent-emerald), var(--accent-amber));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 18px;
    }

    .hero-desc {
      font-size: 15px;
      color: var(--text-secondary);
      max-width: 620px;
      margin-bottom: 26px;
    }

    .hero-desc strong {
      color: #ffffff;
    }

    .hero-cta {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 30px;
    }

    .btn-primary {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 13px 22px;
      border-radius: var(--radius-md);
      background: linear-gradient(135deg, var(--accent-cyan), var(--accent-emerald));
      color: #040914;
      font-weight: 800;
      font-size: 14px;
      border: none;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(34, 211, 238, 0.25);
      transition: transform 0.2s ease;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
    }

    .btn-secondary {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 13px 22px;
      border-radius: var(--radius-md);
      background: var(--bg-card);
      color: var(--text-primary);
      font-weight: 700;
      font-size: 14px;
      border: 1px solid var(--border-subtle);
      cursor: pointer;
      transition: border-color 0.2s ease;
    }

    .btn-secondary:hover {
      border-color: var(--accent-cyan);
    }

    .stats-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      max-width: 560px;
    }

    .stat-box {
      padding: 14px;
      border-radius: var(--radius-md);
      background: rgba(13, 21, 38, 0.85);
      border: 1px solid var(--border-subtle);
    }

    .stat-val {
      font-family: var(--font-mono);
      font-size: 18px;
      font-weight: 800;
      color: var(--accent-cyan);
    }

    .stat-label {
      font-size: 11px;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    /* Terminal Profile Card */
    .terminal-card {
      background: var(--bg-panel);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }

    .terminal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: 14px;
      margin-bottom: 16px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .dots {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .dot { width: 10px; height: 10px; border-radius: 50%; }
    .dot-r { background: #f43f5e; }
    .dot-y { background: #f59e0b; }
    .dot-g { background: #10b981; }

    .code-block {
      font-family: var(--font-mono);
      font-size: 12.5px;
      line-height: 1.65;
      color: #cbd5e1;
      overflow-x: auto;
      white-space: pre;
    }

    .c-kw { color: #22d3ee; }
    .c-type { color: #10b981; }
    .c-str { color: #fbbf24; }
    .c-com { color: #64748b; }

    .terminal-footer {
      margin-top: 16px;
      padding-top: 12px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-secondary);
    }

    /* =====================================================================
       SECTION HEADERS & GENERAL LAYOUT
    ====================================================================== */
    section {
      padding: 68px 0;
    }

    .section-alt {
      background: rgba(13, 21, 38, 0.55);
      border-top: 1px solid var(--border-subtle);
      border-bottom: 1px solid var(--border-subtle);
    }

    .section-eyebrow {
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--accent-cyan);
      margin-bottom: 6px;
    }

    .section-title {
      font-size: clamp(24px, 3.5vw, 34px);
      font-weight: 800;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .section-desc {
      font-size: 14.5px;
      color: var(--text-secondary);
      max-width: 680px;
      margin-bottom: 32px;
    }

    /* =====================================================================
       CORE COMPETENCIES (HIGHLIGHTING PUIL INSTALLATION & SOLAR VISION)
    ====================================================================== */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .skill-card {
      background: var(--bg-panel);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 24px;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .skill-card:hover {
      transform: translateY(-3px);
      border-color: var(--border-strong);
    }

    .skill-card.featured {
      border-color: rgba(245, 158, 11, 0.45);
      background: linear-gradient(180deg, rgba(245, 158, 11, 0.07) 0%, var(--bg-panel) 100%);
    }

    .skill-icon {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 16px;
      background: rgba(34, 211, 238, 0.12);
      color: var(--accent-cyan);
      border: 1px solid rgba(34, 211, 238, 0.25);
    }

    .skill-card.featured .skill-icon {
      background: rgba(245, 158, 11, 0.15);
      color: var(--accent-amber);
      border-color: rgba(245, 158, 11, 0.35);
    }

    .skill-title {
      font-size: 17px;
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .skill-list {
      list-style: none;
      font-family: var(--font-mono);
      font-size: 12px;
      color: var(--text-secondary);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .skill-list li::before {
      content: "▸ ";
      color: var(--accent-cyan);
      font-weight: bold;
    }

    .skill-card.featured .skill-list li::before {
      color: var(--accent-amber);
    }

    /* =====================================================================
       LIVE ENGINEERING LAB (3 INTERACTIVE TABS)
    ====================================================================== */
    .lab-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 24px;
      background: var(--bg-panel);
      padding: 8px;
      border-radius: 14px;
      border: 1px solid var(--border-subtle);
      width: fit-content;
      max-width: 100%;
    }

    .lab-tab-btn {
      padding: 10px 16px;
      border-radius: 10px;
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .lab-tab-btn.active {
      background: var(--accent-cyan);
      color: #040914;
    }

    .lab-panel {
      display: none;
    }

    .lab-panel.active {
      display: block;
    }

    .lab-box {
      background: var(--bg-panel);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 24px;
    }

    .lab-grid-2 {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 24px;
    }

    .metric-cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 12px;
      margin-bottom: 20px;
    }

    .metric-card {
      background: var(--bg-input);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: var(--radius-md);
      padding: 14px;
    }

    .metric-label {
      font-family: var(--font-mono);
      font-size: 10.5px;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .metric-value {
      font-family: var(--font-mono);
      font-size: 20px;
      font-weight: 800;
      color: var(--accent-cyan);
      margin-top: 4px;
    }

    /* Breaker & Relay Switches */
    .breaker-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin-top: 14px;
    }

    .switch-btn {
      padding: 14px;
      border-radius: var(--radius-md);
      border: 1px solid rgba(255, 255, 255, 0.12);
      background: var(--bg-input);
      color: var(--text-primary);
      text-align: left;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .switch-btn.on {
      border-color: var(--accent-emerald);
      background: rgba(16, 185, 129, 0.12);
    }

    .switch-btn.tripped {
      border-color: var(--accent-rose);
      background: rgba(244, 63, 94, 0.12);
    }

    .relay-matrix {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      margin-top: 14px;
    }

    .relay-item {
      padding: 12px 10px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.1);
      background: var(--bg-input);
      color: var(--text-secondary);
      text-align: left;
      cursor: pointer;
      font-size: 12px;
    }

    .relay-item.on {
      border-color: var(--accent-cyan);
      background: rgba(34, 211, 238, 0.14);
      color: #ffffff;
    }

    .slider-group {
      margin-bottom: 16px;
    }

    .slider-header {
      display: flex;
      justify-content: space-between;
      font-family: var(--font-mono);
      font-size: 12px;
      margin-bottom: 6px;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent-cyan);
      cursor: pointer;
    }

    .canvas-frame {
      width: 100%;
      height: 210px;
      background: #040811;
      border: 1px solid rgba(34, 211, 238, 0.2);
      border-radius: var(--radius-md);
      overflow: hidden;
      position: relative;
    }

    .canvas-frame canvas {
      width: 100%;
      height: 100%;
      display: block;
    }

    .serial-log {
      margin-top: 14px;
      background: #040811;
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: var(--radius-md);
      padding: 12px;
      font-family: var(--font-mono);
      font-size: 11px;
      color: #34d399;
      height: 120px;
      overflow-y: auto;
    }

    /* =====================================================================
       PORTFOLIO PROJECTS (5 REAL PROJECTS + FILTERS)
    ====================================================================== */
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 28px;
    }

    .filter-btn {
      padding: 8px 16px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      background: var(--bg-panel);
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }

    .filter-btn.active {
      background: var(--accent-cyan);
      color: #040914;
      border-color: var(--accent-cyan);
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 22px;
    }

    .project-card {
      background: var(--bg-panel);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .project-card:hover {
      transform: translateY(-4px);
      border-color: var(--border-strong);
    }

    .project-card.hidden {
      display: none;
    }

    .project-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 14px;
    }

    .tag-badge {
      padding: 4px 10px;
      border-radius: 6px;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
      background: rgba(34, 211, 238, 0.12);
      color: var(--accent-cyan);
    }

    .tag-solar {
      background: rgba(245, 158, 11, 0.14);
      color: var(--accent-amber);
    }

    .project-title {
      font-size: 18px;
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .project-desc {
      font-size: 13.5px;
      color: var(--text-secondary);
      margin-bottom: 18px;
    }

    .tech-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 18px;
    }

    .chip {
      padding: 4px 9px;
      border-radius: 6px;
      background: var(--bg-input);
      border: 1px solid rgba(255, 255, 255, 0.08);
      font-family: var(--font-mono);
      font-size: 11px;
      color: #cbd5e1;
    }

    .btn-spec {
      width: 100%;
      padding: 11px;
      border-radius: 10px;
      border: 1px solid var(--border-strong);
      background: rgba(34, 211, 238, 0.08);
      color: var(--accent-cyan);
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn-spec:hover {
      background: var(--accent-cyan);
      color: #040914;
    }

    /* =====================================================================
       CONTACT & FOOTER
    ====================================================================== */
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      gap: 32px;
    }

    .contact-card {
      background: var(--bg-panel);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
    }

    .form-box {
      background: var(--bg-panel);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 24px;
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-secondary);
      margin-bottom: 6px;
    }

    .form-group input, .form-group textarea {
      width: 100%;
      padding: 11px 14px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.12);
      background: var(--bg-input);
      color: #ffffff;
      font-size: 14px;
    }

    .form-group input:focus, .form-group textarea:focus {
      outline: none;
      border-color: var(--accent-cyan);
    }

    footer {
      border-top: 1px solid var(--border-subtle);
      padding: 28px 0;
      font-size: 13px;
      color: var(--text-secondary);
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    /* =====================================================================
       MODALS & TOAST NOTIFICATION
    ====================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(2, 6, 14, 0.82);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-content {
      background: var(--bg-panel);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      max-width: 640px;
      width: 100%;
      max-height: 88vh;
      overflow-y: auto;
      padding: 24px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      padding-bottom: 14px;
      margin-bottom: 16px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .close-btn {
      background: transparent;
      border: none;
      color: var(--text-secondary);
      font-size: 22px;
      cursor: pointer;
      line-height: 1;
    }

    .modal-arch {
      background: var(--bg-input);
      border: 1px solid rgba(34, 211, 238, 0.25);
      border-radius: 10px;
      padding: 12px;
      font-family: var(--font-mono);
      font-size: 12px;
      color: var(--accent-emerald);
      margin-bottom: 16px;
    }

    .bom-list {
      list-style: none;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 8px;
      margin-bottom: 16px;
      font-family: var(--font-mono);
      font-size: 11.5px;
    }

    .bom-list li {
      background: var(--bg-input);
      padding: 8px 10px;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, 0.06);
    }

    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 120;
      background: #0f172a;
      color: #ffffff;
      border: 1px solid var(--accent-cyan);
      padding: 12px 18px;
      border-radius: 12px;
      font-family: var(--font-mono);
      font-size: 12px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
      transform: translateY(100px);
      opacity: 0;
      transition: all 0.3s ease;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    @media (max-width: 900px) {
      .hero-grid, .lab-grid-2, .contact-grid {
        grid-template-columns: 1fr;
      }
      .nav-links {
        display: none;
      }
      .relay-matrix {
        grid-template-columns: repeat(2, 1fr);
      }
    }
  </style>
</head>
<body>

  <!-- =====================================================================
       HEADER NAVIGATION
  ====================================================================== -->
  <header>
    <div class="container nav-bar">
      <a href="#beranda" class="brand">
        <div class="brand-logo">GLA</div>
        <div class="brand-info">
          <span class="brand-name">Galang Lindu Aji</span>
          <span class="brand-sub">Electrical &bull; Solar PV &bull; IoT</span>
        </div>
      </a>

      <nav class="nav-links">
        <a href="#beranda" data-i18n="nav_home">Beranda</a>
        <a href="#keahlian" data-i18n="nav_skills">Keahlian &amp; Visi PLTS</a>
        <a href="#lab" data-i18n="nav_lab">Live Engineering Lab</a>
        <a href="#proyek" data-i18n="nav_projects">Proyek (5)</a>
        <a href="#kontak" data-i18n="nav_contact">Kontak</a>
      </nav>

      <div class="nav-actions">
        <button type="button" class="btn-pill" onclick="toggleSeoModal(true)">SEO &amp; Deploy</button>
        <button type="button" id="lang-btn" class="btn-pill" onclick="toggleLanguage()">ID</button>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       HERO SECTION
  ====================================================================== -->
  <section id="beranda" class="hero">
    <canvas id="pcb-canvas"></canvas>
    <div class="container hero-grid">
      <div>
        <div class="status-badge">
          <span class="pulse-dot"></span>
          <span data-i18n="hero_badge">SYSTEM ONLINE &bull; READY FOR ENGINEERING COLLABORATION</span>
        </div>

        <p class="hero-kicker">Electrical Engineering &bull; NIM 25090520049</p>
        <h1 class="hero-title">Galang Lindu Aji</h1>
        <p class="hero-subtitle">Electrical Installation Specialist &bull; Solar Energy (PLTS) &amp; IoT Engineer</p>

        <p class="hero-desc" data-i18n="hero_desc">
          Menguasai perancangan dan eksekusi <strong>Instalasi Listrik &amp; Sistem Proteksi</strong> berstandar <strong>PUIL</strong> (SLD, MCB 3-Fasa/1-Fasa, kontaktor, dan grounding), dengan fokus visi teknologi masa depan pada pengembangan <strong>Energi Panel Surya (PLTS)</strong> terintegrasi telemetri cerdas <strong>ESP32-S3 &amp; Power Electronics</strong>.
        </p>

        <div class="hero-cta">
          <a href="#lab" class="btn-primary">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
            <span data-i18n="cta_lab">Uji Simulator PLTS &amp; IoT</span>
          </a>
          <a href="#proyek" class="btn-secondary" data-i18n="cta_projects">Lihat 5 Proyek Unggulan</a>
        </div>

        <div class="stats-row">
          <div class="stat-box">
            <div class="stat-val">PUIL</div>
            <div class="stat-label" data-i18n="stat_1">Instalasi &amp; Proteksi</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" style="color: var(--accent-amber);">PLTS</div>
            <div class="stat-label" data-i18n="stat_2">Fokus Energi Surya</div>
          </div>
          <div class="stat-box">
            <div class="stat-val" style="color: var(--accent-emerald);">5+</div>
            <div class="stat-label" data-i18n="stat_3">Purwarupa Teruji</div>
          </div>
        </div>
      </div>

      <!-- Firmware & Profile Object Card -->
      <div class="terminal-card">
        <div class="terminal-header">
          <div class="dots">
            <span class="dot dot-r"></span>
            <span class="dot dot-y"></span>
            <span class="dot dot-g"></span>
            <span class="mono" style="font-size: 11px; color: var(--text-secondary); margin-left: 8px;">galang_engineer_profile.cpp</span>
          </div>
          <span class="tag-badge">NIM: 25090520049</span>
        </div>

        <div class="code-block"><span class="c-kw">struct</span> <span class="c-type">ElectricalEngineer</span> {
  <span class="c-com">// Identitas &amp; Nomor Induk Mahasiswa</span>
  <span class="c-kw">const char*</span> name   = <span class="c-str">"Galang Lindu Aji"</span>;
  <span class="c-kw">const char*</span> nim    = <span class="c-str">"25090520049"</span>;

  <span class="c-com">// Keahlian Inti &amp; Visi Teknologi</span>
  <span class="c-kw">const char*</span> power  = <span class="c-str">"Instalasi Listrik PUIL &amp; Proteksi"</span>;
  <span class="c-kw">const char*</span> vision = <span class="c-str">"Solar Energy (PLTS) &amp; Smart Grid"</span>;
  <span class="c-kw">const char*</span> iot    = <span class="c-str">"ESP32-S3 + EMQX Cloud MQTT"</span>;
  <span class="c-kw">const char*</span> dcdc   = <span class="c-str">"Dual Coupled Inductors"</span>;
};</div>

        <div class="terminal-footer">
          <span>GRID STATUS: <strong style="color: var(--accent-emerald);">SYNCHRONIZED</strong></span>
          <span>UPTIME: <span id="uptime-clock" style="color: var(--accent-cyan);">00:00:00</span></span>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       CORE COMPETENCIES & SOLAR ENERGY VISION
  ====================================================================== -->
  <section id="keahlian">
    <div class="container">
      <p class="section-eyebrow">01 / Core Competencies &amp; Future Vision</p>
      <h2 class="section-title" data-i18n="skills_title">Keahlian Utama &amp; Visi Teknologi Energi Surya</h2>
      <p class="section-desc" data-i18n="skills_desc">
        Kombinasi kompetensi lapangan pada instalasi ketenagalistrikan berstandar keselamatan tinggi dengan inovasi sistem pembangkit tenaga surya cerdas berbasis IoT.
      </p>

      <div class="skills-grid">
        <!-- Card 1: Electrical Installation PUIL -->
        <div class="skill-card">
          <div class="skill-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
          </div>
          <h3 class="skill-title">Instalasi Listrik &amp; Proteksi PUIL</h3>
          <ul class="skill-list">
            <li>Perancangan Single Line Diagram (SLD)</li>
            <li>Panel Hubung Bagi (PHB) 1-Fasa &amp; 3-Fasa</li>
            <li>Koordinasi Proteksi MCB, MCCB &amp; ELCB</li>
            <li>Rangkaian Kontrol Kontaktor Magnetik</li>
            <li>Pengukuran &amp; Sistem Pembumian (Grounding)</li>
          </ul>
        </div>

        <!-- Card 2: Future Vision Solar PV (PLTS) -->
        <div class="skill-card featured">
          <div class="skill-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="4" />
              <path stroke-linecap="round" d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M4.93 19.07l1.41-1.41m11.32-11.32l1.41-1.41" />
            </svg>
          </div>
          <h3 class="skill-title">Visi Masa Depan: Energi Panel Surya (PLTS)</h3>
          <ul class="skill-list">
            <li>Desain PLTS Off-Grid &amp; Hybrid Smart Microgrid</li>
            <li>Optimasi MPPT &amp; Solar Charge Controller (SCC)</li>
            <li>Manajemen Baterai Li-Ion 18650 &amp; LiFePO4</li>
            <li>Proteksi Arus Searah (DC Breaker &amp; SPD)</li>
            <li>Audit Efisiensi &amp; Monitoring Daya PV Real-Time</li>
          </ul>
        </div>

        <!-- Card 3: Embedded IoT Systems -->
        <div class="skill-card">
          <div class="skill-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="4" y="4" width="16" height="16" rx="2" />
              <path d="M9 9h6v6H9zM9 1v3m6-3v3M9 20v3m6-3v3M20 9h3m-3 6h3M1 9h3m-3 6h3" />
            </svg>
          </div>
          <h3 class="skill-title">IoT &amp; Embedded Systems</h3>
          <ul class="skill-list">
            <li>Arsitektur ESP32-S3 &amp; Dual-ESP Node</li>
            <li>Protokol EMQX Cloud MQTT (TLS Security)</li>
            <li>Akuisisi Sensor DC 0-25V, DS18B20, BME280, MQ-135</li>
            <li>Integrasi Kendali Suara Web Speech API</li>
            <li>Dashboard Telemetri Web Responsif</li>
          </ul>
        </div>

        <!-- Card 4: Power Electronics -->
        <div class="skill-card">
          <div class="skill-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 12h4l3-9 4 18 3-9h4" />
            </svg>
          </div>
          <h3 class="skill-title">Power Electronics &amp; Analog</h3>
          <ul class="skill-list">
            <li>Simulasi PSIM &amp; Analisis Gelombang Switching</li>
            <li>Dual Coupled Inductors High Step-Up DC-DC</li>
            <li>Rangkaian Analog Zero-Firmware (NTC &amp; BJT)</li>
            <li>Perakitan PCB Matrix &amp; Proteksi Flyback</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       LIVE ENGINEERING LAB (3 INTERACTIVE TABS)
  ====================================================================== -->
  <section id="lab" class="section-alt">
    <div class="container">
      <p class="section-eyebrow">02 / Interactive Engineering Sandbox</p>
      <h2 class="section-title" data-i18n="lab_title">Live Engineering Lab</h2>
      <p class="section-desc" data-i18n="lab_desc">
        Uji langsung simulasi PLTS &amp; proteksi instalasi listrik standar PUIL, kendali relay IoT 8-channel dengan grafik daya, serta osiloskop konverter DC-DC.
      </p>

      <!-- Tab Navigation -->
      <div class="lab-tabs">
        <button type="button" class="lab-tab-btn active" onclick="switchLabTab(0)">Tab 1: Solar PV (PLTS) &amp; Instalasi PUIL</button>
        <button type="button" class="lab-tab-btn" onclick="switchLabTab(1)">Tab 2: Galtech IoT &amp; 8-Ch Relay</button>
        <button type="button" class="lab-tab-btn" onclick="switchLabTab(2)">Tab 3: Power Electronics Oscilloscope</button>
      </div>

      <!-- TAB 1: SOLAR PV (PLTS) & INSTALASI LISTRIK PUIL -->
      <div id="lab-tab-0" class="lab-panel active">
        <div class="lab-box">
          <div class="metric-cards">
            <div class="metric-card">
              <div class="metric-label">Daya Output PV (3x Panel)</div>
              <div id="pv-power-val" class="metric-value" style="color: var(--accent-amber);">240.0 W</div>
            </div>
            <div class="metric-card">
              <div class="metric-label">Tegangan Bus Baterai</div>
              <div id="pv-batt-val" class="metric-value" style="color: var(--accent-emerald);">12.6 V</div>
            </div>
            <div class="metric-card">
              <div class="metric-label">Total Beban Terpasang</div>
              <div id="pv-load-val" class="metric-value">145.0 W</div>
            </div>
            <div class="metric-card">
              <div class="metric-label">Status Keselamatan PUIL</div>
              <div id="puil-status-val" class="metric-value" style="font-size: 14px; color: var(--accent-emerald);">AMAN (R_g &lt; 5&Omega;)</div>
            </div>
          </div>

          <div class="lab-grid-2">
            <div>
              <div class="slider-group">
                <div class="slider-header">
                  <span>Iradiasi Matahari (Solar Irradiance)</span>
                  <span id="irradiance-label" style="color: var(--accent-amber); font-weight: 700;">800 W/m&sup2;</span>
                </div>
                <input type="range" id="irradiance-slider" min="100" max="1000" step="50" value="800" oninput="updateSolarSim()" />
              </div>

              <p class="mono" style="font-size: 12px; color: var(--text-secondary); margin-bottom: 8px;">
                KONTROL PANEL HUBUNG BAGI (PHB) &amp; PROTEKSI MCB:
              </p>
              <div class="breaker-grid">
                <button type="button" id="mcb-3p-btn" class="switch-btn on" onclick="toggleBreaker('3p')">
                  <div class="mono" style="font-size: 11px; color: var(--accent-emerald); font-weight: 700;">MCB 3-FASA (R-S-T)</div>
                  <div style="font-weight: 700; font-size: 14px; margin-top: 4px;">INCOMER UTAMA: ON</div>
                  <div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-top: 2px;">380V AC &bull; Beban 110W</div>
                </button>

                <button type="button" id="mcb-1p-btn" class="switch-btn on" onclick="toggleBreaker('1p')">
                  <div class="mono" style="font-size: 11px; color: var(--accent-emerald); font-weight: 700;">MCB 1-FASA (L-N)</div>
                  <div style="font-weight: 700; font-size: 14px; margin-top: 4px;">GRUP PENERANGAN: ON</div>
                  <div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-top: 2px;">220V AC &bull; Beban 35W</div>
                </button>
              </div>
            </div>

            <div style="background: var(--bg-input); border: 1px solid rgba(255,255,255,0.08); border-radius: 12px; padding: 18px;">
              <div class="mono" style="font-size: 12px; color: var(--accent-cyan); font-weight: 700; margin-bottom: 10px;">
                AUDIT DIAGRAM GARIS TUNGGAL (SLD) &amp; NERACA ENERGI
              </div>
              <p id="solar-audit-text" style="font-size: 13px; color: var(--text-secondary); line-height: 1.65;">
                Surplus daya panel surya sebesar <strong style="color: #34d399;">+95.0 W</strong> sedang mengisi paket baterai 18650 12V melalui 3x Solar Charge Controller (SCC). Seluruh penghantar fasa, netral, dan pembumian (PE) terproteksi sesuai standar PUIL.
              </p>
              <div class="mono" style="margin-top: 14px; padding-top: 12px; border-top: 1px solid rgba(255,255,255,0.08); font-size: 11px; color: var(--accent-amber);">
                ALUR: 3x Panel Surya &rarr; SCC &rarr; Baterai 12V &rarr; Inverter &rarr; MCB 3P/1P
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB 2: GALTECH IOT & 8-CHANNEL RELAY -->
      <div id="lab-tab-1" class="lab-panel">
        <div class="lab-box">
          <div class="metric-cards">
            <div class="metric-card">
              <div class="metric-label">CH1: Solar Input</div>
              <div id="iot-v1" class="metric-value">18.40 V</div>
            </div>
            <div class="metric-card">
              <div class="metric-label">CH2: Battery 12V</div>
              <div id="iot-v2" class="metric-value" style="color: var(--accent-emerald);">12.42 V</div>
            </div>
            <div class="metric-card">
              <div class="metric-label">Active Wattage</div>
              <div id="iot-watt" class="metric-value" style="color: var(--accent-amber);">24.0 W</div>
            </div>
            <div class="metric-card">
              <div class="metric-label">Water Leak Sensor</div>
              <div id="iot-leak-badge" class="metric-value" style="font-size: 14px; color: var(--accent-emerald);">KERING (AMAN)</div>
            </div>
          </div>

          <div class="lab-grid-2">
            <div>
              <div style="display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap;">
                <span class="mono" style="font-size: 12px; font-weight: 700;">8-CHANNEL RELAY LAMPU 12V (MQTT):</span>
                <div style="display: flex; gap: 6px;">
                  <button type="button" class="btn-pill" onclick="setAllRelays(true)">ALL ON</button>
                  <button type="button" class="btn-pill" onclick="setAllRelays(false)">ALL OFF</button>
                </div>
              </div>

              <div id="relay-matrix" class="relay-matrix"></div>

              <div style="display: flex; flex-wrap: wrap; gap: 10px; margin-top: 16px;">
                <button type="button" id="leak-sim-btn" class="btn-secondary" style="font-size: 12px; padding: 10px 14px;" onclick="toggleLeakAlarm()">
                  Simulasi Kebocoran Air &amp; Buzzer
                </button>
                <button type="button" class="btn-primary" style="font-size: 12px; padding: 10px 14px;" onclick="runVoiceCommand()">
                  Voice Command (Web Speech API)
                </button>
              </div>
            </div>

            <div>
              <div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-bottom: 6px;">
                REAL-TIME WATTAGE HISTORY (EMQX CLOUD MQTT)
              </div>
              <div class="canvas-frame" style="height: 140px;">
                <canvas id="watt-canvas"></canvas>
              </div>
              <div id="mqtt-log" class="serial-log">
                <div>[ESP32-S3] Connected to EMQX Cloud MQTT (TLS 8883)</div>
                <div>[TELEMETRY] 4x DC Voltage Sensors (0-25V) active.</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB 3: POWER ELECTRONICS OSCILLOSCOPE -->
      <div id="lab-tab-2" class="lab-panel">
        <div class="lab-box">
          <div class="lab-grid-2">
            <div>
              <h3 style="font-size: 17px; font-weight: 700; color: #ffffff; margin-bottom: 6px;">
                Dual Coupled Inductors Ultra-High Gain DC-DC Converter
              </h3>
              <p style="font-size: 13px; color: var(--text-secondary); margin-bottom: 18px;">
                Ubah Duty Cycle (D) dan frekuensi switching (1 kHz nominal) untuk mengamati penguatan tegangan step-up pada osiloskop.
              </p>

              <div class="slider-group">
                <div class="slider-header">
                  <span>Duty Cycle (D)</span>
                  <span id="duty-label" style="color: var(--accent-cyan); font-weight: 700;">0.60 (60%)</span>
                </div>
                <input type="range" id="duty-slider" min="0.2" max="0.8" step="0.02" value="0.6" oninput="updateScopeMetrics()" />
              </div>

              <div class="slider-group">
                <div class="slider-header">
                  <span>Frekuensi Switching (f_sw)</span>
                  <span id="freq-label" style="color: var(--accent-emerald); font-weight: 700;">1.0 kHz</span>
                </div>
                <input type="range" id="freq-slider" min="0.5" max="4.0" step="0.5" value="1.0" oninput="updateScopeMetrics()" />
              </div>

              <div class="metric-cards" style="margin-top: 16px; margin-bottom: 0;">
                <div class="metric-card">
                  <div class="metric-label">Vin (Solar Bus)</div>
                  <div class="metric-value" style="font-size: 17px;">12.0 V</div>
                </div>
                <div class="metric-card">
                  <div class="metric-label">Voltage Gain (M)</div>
                  <div id="scope-gain" class="metric-value" style="font-size: 17px; color: var(--accent-cyan);">11.9x</div>
                </div>
                <div class="metric-card">
                  <div class="metric-label">Vout Step-Up</div>
                  <div id="scope-vout" class="metric-value" style="font-size: 17px; color: var(--accent-emerald);">142.5 V</div>
                </div>
              </div>
            </div>

            <div>
              <div style="display: flex; justify-content: space-between; font-family: var(--font-mono); font-size: 11px; margin-bottom: 6px;">
                <span style="color: var(--accent-cyan);">&mdash; V_PWM Gate Signal</span>
                <span style="color: var(--accent-emerald);">&mdash; V_Out High Step-Up</span>
              </div>
              <div class="canvas-frame" style="height: 230px;">
                <canvas id="scope-canvas"></canvas>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       PORTFOLIO PROJECTS (5 FEATURED PROJECTS + CATEGORY FILTER)
  ====================================================================== -->
  <section id="proyek">
    <div class="container">
      <p class="section-eyebrow">03 / Engineering Portfolio</p>
      <h2 class="section-title" data-i18n="proj_title">5 Proyek &amp; Purwarupa Unggulan</h2>
      <p class="section-desc" data-i18n="proj_desc">
        Rekam jejak pengembangan perangkat keras kelistrikan, sistem tenaga surya (PLTS), otomasi IoT, dan elektronika daya.
      </p>

      <!-- Filter Pills -->
      <div class="filter-bar">
        <button type="button" class="filter-btn active" data-filter="all" onclick="filterProjects('all', this)">Semua (5)</button>
        <button type="button" class="filter-btn" data-filter="plts" onclick="filterProjects('plts', this)">Instalasi &amp; PLTS</button>
        <button type="button" class="filter-btn" data-filter="iot" onclick="filterProjects('iot', this)">IoT &amp; Embedded</button>
        <button type="button" class="filter-btn" data-filter="power" onclick="filterProjects('power', this)">Power Electronics</button>
      </div>

      <div class="projects-grid">
        <!-- Project 1: PLTS Off-Grid & Proteksi -->
        <article class="project-card" data-cat="plts">
          <div>
            <div class="project-top">
              <span class="tag-badge tag-solar">Instalasi &amp; PLTS</span>
              <span class="mono" style="font-size: 11px; color: var(--text-muted);">PUIL &bull; Off-Grid 12V</span>
            </div>
            <h3 class="project-title">Sistem PLTS Off-Grid &amp; Instalasi Proteksi Panel Surya</h3>
            <p class="project-desc">
              Perancangan dan instalasi sistem pembangkit listrik tenaga surya mandiri dengan 3x Panel Surya, panel distribusi proteksi MCB 3-Fasa &amp; 1-Fasa, 3x Solar Charge Controller (SCC), dan 3x paket baterai 18650 12V.
            </p>
            <div class="tech-chips">
              <span class="chip">3x Solar Panel</span>
              <span class="chip">MCB 3-Fasa &amp; 1-Fasa</span>
              <span class="chip">3x SCC</span>
              <span class="chip">3x Baterai 18650 12V</span>
              <span class="chip">Standar PUIL</span>
            </div>
          </div>
          <button type="button" class="btn-spec" onclick="openProjectModal('plts')">Lihat Arsitektur &amp; BOM &rarr;</button>
        </article>

        <!-- Project 2: Galtech IoT -->
        <article class="project-card" data-cat="iot plts">
          <div>
            <div class="project-top">
              <span class="tag-badge">IoT &amp; Embedded</span>
              <span class="mono" style="font-size: 11px; color: var(--text-muted);">ESP32-S3 &bull; MQTT</span>
            </div>
            <h3 class="project-title">Galtech IoT Smart Energy &amp; 8-Channel Relay Control</h3>
            <p class="project-desc">
              Sistem kendali lampu 8-channel 12V dan monitoring energi berbasis ESP32-S3, broker EMQX Cloud MQTT, 4 sensor tegangan DC (0-25V), layar LCD I2C, sensor kebocoran air, serta kontrol suara Web Speech API.
            </p>
            <div class="tech-chips">
              <span class="chip">ESP32-S3</span>
              <span class="chip">EMQX Cloud MQTT</span>
              <span class="chip">4x DC Sensor 0-25V</span>
              <span class="chip">LCD I2C</span>
              <span class="chip">Web Speech API</span>
            </div>
          </div>
          <button type="button" class="btn-spec" onclick="openProjectModal('galtech')">Lihat Arsitektur &amp; BOM &rarr;</button>
        </article>

        <!-- Project 3: Smart Livestock UGM 2026 -->
        <article class="project-card" data-cat="iot plts">
          <div>
            <div class="project-top">
              <span class="tag-badge">IoT &amp; Renewable</span>
              <span class="mono" style="font-size: 11px; color: var(--text-muted);">UGM 2026 Prototype</span>
            </div>
            <h3 class="project-title">Smart Livestock Production: IoT Renewable Energy System</h3>
            <p class="project-desc">
              Purwarupa Lomba Pekan Insinyur Peternakan UGM 2026 berbasis tenaga surya dan arsitektur Dual ESP dengan probe suhu waterproof stainless steel DS18B20, sensor DHT22, gas amonia MQ-135, BME280, dan relay ESP-01.
            </p>
            <div class="tech-chips">
              <span class="chip">Dual ESP</span>
              <span class="chip">Waterproof DS18B20</span>
              <span class="chip">DHT22 &amp; BME280</span>
              <span class="chip">MQ-135</span>
              <span class="chip">ESP-01 Relay</span>
            </div>
          </div>
          <button type="button" class="btn-spec" onclick="openProjectModal('livestock')">Lihat Arsitektur &amp; BOM &rarr;</button>
        </article>

        <!-- Project 4: Dual Coupled Inductors DC-DC -->
        <article class="project-card" data-cat="power">
          <div>
            <div class="project-top">
              <span class="tag-badge">Power Electronics</span>
              <span class="mono" style="font-size: 11px; color: var(--text-muted);">PSIM &bull; IEEE Study</span>
            </div>
            <h3 class="project-title">Dual Coupled Inductors Ultra-High Gain DC-DC Converter</h3>
            <p class="project-desc">
              Simulasi PSIM dan studi analisis makalah IEEE Elektronika Daya untuk konverter penaik tegangan rasio ultra-tinggi menggunakan induktor terkopel ganda guna mengintegrasikan sumber panel surya ke bus tegangan tinggi.
            </p>
            <div class="tech-chips">
              <span class="chip">PSIM Simulation</span>
              <span class="chip">IEEE Power Electronics</span>
              <span class="chip">Coupled Inductors</span>
              <span class="chip">High Step-Up</span>
            </div>
          </div>
          <button type="button" class="btn-spec" onclick="openProjectModal('dcdc')">Lihat Arsitektur &amp; BOM &rarr;</button>
        </article>

        <!-- Project 5: Analog Fire & Heat Alarm -->
        <article class="project-card" data-cat="power">
          <div>
            <div class="project-top">
              <span class="tag-badge">Analog &amp; Proteksi</span>
              <span class="mono" style="font-size: 11px; color: var(--text-muted);">PCB 5x7 cm</span>
            </div>
            <h3 class="project-title">Sistem Alarm Kebakaran &amp; Panas Analog Berbasis Thermistor NTC</h3>
            <p class="project-desc">
              Rangkaian deteksi suhu berlebih tanpa mikrokontroler pada PCB 5x7 cm menggunakan sensor NTC 10k, potensiometer 10k, transistor BC547, relay 5V DC, dan dioda proteksi flyback 1N4007.
            </p>
            <div class="tech-chips">
              <span class="chip">NTC 10k</span>
              <span class="chip">Potensiometer 10k</span>
              <span class="chip">BC547</span>
              <span class="chip">Relay 5V DC</span>
              <span class="chip">Dioda 1N4007</span>
            </div>
          </div>
          <button type="button" class="btn-spec" onclick="openProjectModal('firealarm')">Lihat Arsitektur &amp; BOM &rarr;</button>
        </article>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       CONTACT SECTION
  ====================================================================== -->
  <section id="kontak" class="section-alt">
    <div class="container contact-grid">
      <div>
        <p class="section-eyebrow">04 / Direct Collaboration</p>
        <h2 class="section-title" data-i18n="contact_title">Kontak &amp; Jejaring Profesional</h2>
        <p class="section-desc" style="margin-bottom: 22px;" data-i18n="contact_desc">
          Hubungi saya untuk proyek instalasi listrik, sistem energi surya (PLTS), pengembangan IoT, maupun kolaborasi riset Teknik Elektro.
        </p>

        <div class="contact-card">
          <div>
            <div class="mono" style="font-size: 11px; color: var(--text-muted);">EMAIL PROFESIONAL</div>
            <div style="font-weight: 700; font-size: 14px;">galanglinduaji@example.com</div>
          </div>
          <button type="button" class="btn-pill" onclick="copyText('galanglinduaji@example.com')">Salin Email</button>
        </div>

        <a href="https://github.com/galanglinduaji" target="_blank" rel="noopener noreferrer" class="contact-card">
          <div>
            <div class="mono" style="font-size: 11px; color: var(--text-muted);">GITHUB REPOSITORY</div>
            <div style="font-weight: 700; font-size: 14px;">github.com/galanglinduaji</div>
          </div>
          <span class="mono" style="font-size: 12px; color: var(--accent-cyan); font-weight: 700;">BUKA &rarr;</span>
        </a>

        <a href="https://www.linkedin.com/in/galanglinduaji" target="_blank" rel="noopener noreferrer" class="contact-card">
          <div>
            <div class="mono" style="font-size: 11px; color: var(--text-muted);">LINKEDIN PROFILE</div>
            <div style="font-weight: 700; font-size: 14px;">linkedin.com/in/galanglinduaji</div>
          </div>
          <span class="mono" style="font-size: 12px; color: var(--accent-cyan); font-weight: 700;">BUKA &rarr;</span>
        </a>
      </div>

      <form class="form-box" onsubmit="handleContactSubmit(event)">
        <h3 style="font-size: 18px; font-weight: 700; margin-bottom: 16px;">Kirim Pesan Langsung</h3>
        <div class="form-group">
          <label for="c-name">NAMA LENGKAP / INSTANSI</label>
          <input type="text" id="c-name" required placeholder="Masukkan nama Anda" />
        </div>
        <div class="form-group">
          <label for="c-email">ALAMAT EMAIL</label>
          <input type="email" id="c-email" required placeholder="nama@email.com" />
        </div>
        <div class="form-group">
          <label for="c-msg">PESAN / KEBUTUHAN PROYEK</label>
          <textarea id="c-msg" rows="4" required placeholder="Tuliskan pesan Anda..."></textarea>
        </div>
        <button type="submit" class="btn-primary" style="width: 100%; justify-content: center;">Kirim Pesan Sekarang</button>
      </form>
    </div>
  </section>

  <!-- =====================================================================
       FOOTER WITH GITHUB PAGES & GOOGLE SEARCH CONSOLE GUIDE
  ====================================================================== -->
  <footer>
    <div class="container footer-inner">
      <div>
        &copy; 2026 <strong style="color: #ffffff;">Galang Lindu Aji</strong> (NIM 25090520049) &bull; Electrical Installation, Solar Energy (PLTS) &amp; IoT Engineer.
      </div>
      <button type="button" class="btn-pill" onclick="toggleSeoModal(true)">
        Panduan Deploy GitHub Pages &amp; Google Search Console
      </button>
    </div>
  </footer>

  <!-- =====================================================================
       MODAL: PROJECT TECHNICAL ARCHITECTURE & BOM
  ====================================================================== -->
  <div id="project-modal" class="modal-backdrop" onclick="if(event.target===this) closeProjectModal()">
    <div class="modal-content">
      <div class="modal-header">
        <div>
          <span id="m-badge" class="mono" style="font-size: 11px; color: var(--accent-cyan); font-weight: 700;">ARCHITECTURE &amp; BOM</span>
          <h3 id="m-title" style="font-size: 19px; font-weight: 800; color: #ffffff; margin-top: 4px;">Judul Proyek</h3>
        </div>
        <button type="button" class="close-btn" onclick="closeProjectModal()">&times;</button>
      </div>

      <p class="mono" style="font-size: 11px; color: var(--accent-cyan); font-weight: 700; margin-bottom: 6px;">1. BLOK DIAGRAM ARSITEKTUR SISTEM</p>
      <div id="m-arch" class="modal-arch"></div>

      <p class="mono" style="font-size: 11px; color: var(--accent-cyan); font-weight: 700; margin-bottom: 6px;">2. BILL OF MATERIALS (BOM) &amp; KOMPONEN</p>
      <ul id="m-bom" class="bom-list"></ul>

      <p class="mono" style="font-size: 11px; color: var(--accent-cyan); font-weight: 700; margin-bottom: 6px;">3. IMPLEMENTASI TEKNIS &amp; SOLUSI REKAYASA</p>
      <p id="m-detail" style="font-size: 13.5px; color: var(--text-secondary); line-height: 1.65;"></p>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: GITHUB PAGES & GOOGLE SEARCH CONSOLE DEPLOYMENT GUIDE
  ====================================================================== -->
  <div id="seo-modal" class="modal-backdrop" onclick="if(event.target===this) toggleSeoModal(false)">
    <div class="modal-content">
      <div class="modal-header">
        <div>
          <span class="mono" style="font-size: 11px; color: var(--accent-emerald); font-weight: 700;">SEO &amp; HOSTING DEPLOYMENT GUIDE</span>
          <h3 style="font-size: 19px; font-weight: 800; color: #ffffff; margin-top: 4px;">Langkah Agar Nama Muncul di Halaman 1 Google</h3>
        </div>
        <button type="button" class="close-btn" onclick="toggleSeoModal(false)">&times;</button>
      </div>

      <div style="display: flex; flex-direction: column; gap: 12px; font-size: 13.5px; color: var(--text-secondary);">
        <div class="modal-arch" style="color: var(--text-primary); margin-bottom: 0;">
          <strong style="color: var(--accent-cyan); display: block; margin-bottom: 4px;">1. Deploy Gratis ke GitHub Pages</strong>
          Buat repositori publik di GitHub dengan nama persis <code style="color: var(--accent-amber);">galanglinduaji.github.io</code>, unggah file ini sebagai <code style="color: var(--accent-amber);">index.html</code>, lalu aktifkan GitHub Pages pada branch <code>main</code>. Situs akan live di <strong>https://galanglinduaji.github.io/</strong>.
        </div>

        <div class="modal-arch" style="color: var(--text-primary); margin-bottom: 0;">
          <strong style="color: var(--accent-cyan); display: block; margin-bottom: 4px;">2. Daftarkan di Google Search Console</strong>
          Masuk ke <strong>search.google.com/search-console</strong>, pilih tipe properti <em>URL Prefix</em>, masukkan <code>https://galanglinduaji.github.io/</code>, lalu verifikasi kepemilikan situs.
        </div>

        <div class="modal-arch" style="color: var(--text-primary); margin-bottom: 0;">
          <strong style="color: var(--accent-cyan); display: block; margin-bottom: 4px;">3. Minta Pengindeksan (Request Indexing)</strong>
          Tempelkan URL situs pada kolom <em>Inspeksi URL</em> di Google Search Console dan klik <strong>Minta Pengindeksan</strong>. Struktur <code>Schema.org Person</code> di halaman ini membantu Google menampilkan profil <strong>Galang Lindu Aji</strong> secara terstruktur.
        </div>

        <div class="modal-arch" style="color: var(--text-primary); margin-bottom: 0;">
          <strong style="color: var(--accent-cyan); display: block; margin-bottom: 4px;">4. Tautkan di LinkedIn &amp; GitHub Bio</strong>
          Pasang tautan <code>https://galanglinduaji.github.io/</code> di bagian Website pada profil <strong>LinkedIn</strong> dan <strong>GitHub</strong> Anda untuk memperkuat otoritas pencarian nama Anda.
        </div>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="toast">Notifikasi sistem</div>

  <!-- =====================================================================
       SELF-CONTAINED JAVASCRIPT (SIMULATORS, CANVASES, MODALS, I18N)
  ====================================================================== -->
  <script>
    // 1. BILINGUAL SWITCHER (ID / EN)
    const translations = {
      id: {
        nav_home: "Beranda",
        nav_skills: "Keahlian & Visi PLTS",
        nav_lab: "Live Engineering Lab",
        nav_projects: "Proyek (5)",
        nav_contact: "Kontak",
        hero_badge: "SYSTEM ONLINE • READY FOR ENGINEERING COLLABORATION",
        hero_desc: 'Menguasai perancangan dan eksekusi <strong>Instalasi Listrik &amp; Sistem Proteksi</strong> berstandar <strong>PUIL</strong> (SLD, MCB 3-Fasa/1-Fasa, kontaktor, dan grounding), dengan fokus visi teknologi masa depan pada pengembangan <strong>Energi Panel Surya (PLTS)</strong> terintegrasi telemetri cerdas <strong>ESP32-S3 &amp; Power Electronics</strong>.',
        cta_lab: "Uji Simulator PLTS & IoT",
        cta_projects: "Lihat 5 Proyek Unggulan",
        stat_1: "Instalasi & Proteksi",
        stat_2: "Fokus Energi Surya",
        stat_3: "Purwarupa Teruji",
        skills_title: "Keahlian Utama & Visi Teknologi Energi Surya",
        skills_desc: "Kombinasi kompetensi lapangan pada instalasi ketenagalistrikan berstandar keselamatan tinggi dengan inovasi sistem pembangkit tenaga surya cerdas berbasis IoT.",
        lab_title: "Live Engineering Lab",
        lab_desc: "Uji langsung simulasi PLTS & proteksi instalasi listrik standar PUIL, kendali relay IoT 8-channel dengan grafik daya, serta osiloskop konverter DC-DC.",
        proj_title: "5 Proyek & Purwarupa Unggulan",
        proj_desc: "Rekam jejak pengembangan perangkat keras kelistrikan, sistem tenaga surya (PLTS), otomasi IoT, dan elektronika daya.",
        contact_title: "Kontak & Jejaring Profesional",
        contact_desc: "Hubungi saya untuk proyek instalasi listrik, sistem energi surya (PLTS), pengembangan IoT, maupun kolaborasi riset Teknik Elektro."
      },
      en: {
        nav_home: "Home",
        nav_skills: "Skills & Solar Vision",
        nav_lab: "Live Engineering Lab",
        nav_projects: "Projects (5)",
        nav_contact: "Contact",
        hero_badge: "SYSTEM ONLINE • READY FOR ENGINEERING COLLABORATION",
        hero_desc: 'Skilled in designing and executing <strong>Electrical Installations &amp; Protection Systems</strong> under <strong>PUIL</strong> standards (SLD, 3-Phase/1-Phase MCB, contactors, grounding), with a future technology focus on <strong>Solar PV Energy (PLTS)</strong> integrated with <strong>ESP32-S3 IoT &amp; Power Electronics</strong>.',
        cta_lab: "Launch Solar & IoT Lab",
        cta_projects: "Explore 5 Projects",
        stat_1: "PUIL Installation",
        stat_2: "Solar Energy Focus",
        stat_3: "Verified Prototypes",
        skills_title: "Core Competencies & Solar Energy Vision",
        skills_desc: "Combining hands-on electrical power installation expertise under strict safety standards with smart IoT-enabled solar photovoltaic engineering.",
        lab_title: "Live Engineering Lab",
        lab_desc: "Interact directly with the Solar PV & PUIL electrical protection simulator, 8-channel IoT relay dashboard, and DC-DC converter oscilloscope.",
        proj_title: "5 Featured Engineering Projects",
        proj_desc: "Proven track record in electrical power installations, off-grid solar PV systems, IoT automation, and power electronics.",
        contact_title: "Contact & Professional Network",
        contact_desc: "Reach out for electrical installation projects, solar energy (PLTS) systems, IoT development, or Electrical Engineering research."
      }
    };

    let currentLang = 'id';
    function toggleLanguage() {
      currentLang = currentLang === 'id' ? 'en' : 'id';
      document.getElementById('lang-btn').textContent = currentLang.toUpperCase();
      document.documentElement.lang = currentLang;
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (translations[currentLang][key]) {
          el.innerHTML = translations[currentLang][key];
        }
      });
      showToast(currentLang === 'id' ? 'Bahasa: Indonesia' : 'Language: English');
    }

    // 2. LIVE UPTIME COUNTER
    let secElapsed = 0;
    setInterval(() => {
      secElapsed++;
      const h = String(Math.floor(secElapsed / 3600)).padStart(2, '0');
      const m = String(Math.floor((secElapsed % 3600) / 60)).padStart(2, '0');
      const s = String(secElapsed % 60).padStart(2, '0');
      document.getElementById('uptime-clock').textContent = `${h}:${m}:${s}`;
    }, 1000);

    // 3. PCB BACKGROUND ANIMATION
    const pcbCanvas = document.getElementById('pcb-canvas');
    const pcbCtx = pcbCanvas.getContext('2d');
    let traces = [];

    function initPcb() {
      pcbCanvas.width = pcbCanvas.offsetWidth;
      pcbCanvas.height = pcbCanvas.offsetHeight;
      traces = [];
      for (let i = 0; i < 20; i++) {
        traces.push({
          x: Math.random() * pcbCanvas.width,
          y: Math.random() * pcbCanvas.height,
          vx: (Math.random() > 0.5 ? 1 : -1) * (0.6 + Math.random() * 0.9),
          vy: 0,
          color: i % 2 === 0 ? '#22d3ee' : '#10b981'
        });
      }
    }

    function drawPcb() {
      pcbCtx.clearRect(0, 0, pcbCanvas.width, pcbCanvas.height);
      pcbCtx.fillStyle = 'rgba(34, 211, 238, 0.14)';
      for (let x = 0; x < pcbCanvas.width; x += 38) {
        for (let y = 0; y < pcbCanvas.height; y += 38) {
          pcbCtx.fillRect(x, y, 1.5, 1.5);
        }
      }

      traces.forEach(t => {
        t.x += t.vx;
        t.y += t.vy;
        if (Math.random() < 0.015) {
          if (t.vx !== 0) {
            t.vy = (Math.random() > 0.5 ? 1 : -1) * Math.abs(t.vx);
            t.vx = 0;
          } else {
            t.vx = (Math.random() > 0.5 ? 1 : -1) * Math.abs(t.vy);
            t.vy = 0;
          }
        }
        if (t.x < 0) t.x = pcbCanvas.width;
        if (t.x > pcbCanvas.width) t.x = 0;
        if (t.y < 0) t.y = pcbCanvas.height;
        if (t.y > pcbCanvas.height) t.y = 0;

        pcbCtx.strokeStyle = t.color;
        pcbCtx.lineWidth = 1.5;
        pcbCtx.beginPath();
        pcbCtx.moveTo(t.x, t.y);
        pcbCtx.lineTo(t.x - t.vx * 18, t.y - t.vy * 18);
        pcbCtx.stroke();

        pcbCtx.fillStyle = t.color;
        pcbCtx.beginPath();
        pcbCtx.arc(t.x, t.y, 2.5, 0, Math.PI * 2);
        pcbCtx.fill();
      });
      requestAnimationFrame(drawPcb);
    }

    // 4. LAB TAB SWITCHER
    function switchLabTab(index) {
      document.querySelectorAll('.lab-tab-btn').forEach((btn, idx) => {
        btn.classList.toggle('active', idx === index);
      });
      document.querySelectorAll('.lab-panel').forEach((panel, idx) => {
        panel.classList.toggle('active', idx === index);
      });
      if (index === 1) drawWattChart();
      if (index === 2) updateScopeMetrics();
    }

    // 5. TAB 1: SOLAR PV (PLTS) & PUIL INSTALLATION SIMULATOR
    let mcb3P = true;
    let mcb1P = true;

    function toggleBreaker(type) {
      if (type === '3p') {
        mcb3P = !mcb3P;
        const btn = document.getElementById('mcb-3p-btn');
        btn.className = mcb3P ? 'switch-btn on' : 'switch-btn tripped';
        btn.innerHTML = mcb3P
          ? `<div class="mono" style="font-size: 11px; color: var(--accent-emerald); font-weight: 700;">MCB 3-FASA (R-S-T)</div><div style="font-weight: 700; font-size: 14px; margin-top: 4px;">INCOMER UTAMA: ON</div><div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-top: 2px;">380V AC &bull; Beban 110W</div>`
          : `<div class="mono" style="font-size: 11px; color: var(--accent-rose); font-weight: 700;">MCB 3-FASA (R-S-T)</div><div style="font-weight: 700; font-size: 14px; margin-top: 4px;">ISOLATED / OFF</div><div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-top: 2px;">0V AC &bull; Beban 0W</div>`;
      } else {
        mcb1P = !mcb1P;
        const btn = document.getElementById('mcb-1p-btn');
        btn.className = mcb1P ? 'switch-btn on' : 'switch-btn tripped';
        btn.innerHTML = mcb1P
          ? `<div class="mono" style="font-size: 11px; color: var(--accent-emerald); font-weight: 700;">MCB 1-FASA (L-N)</div><div style="font-weight: 700; font-size: 14px; margin-top: 4px;">GRUP PENERANGAN: ON</div><div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-top: 2px;">220V AC &bull; Beban 35W</div>`
          : `<div class="mono" style="font-size: 11px; color: var(--accent-rose); font-weight: 700;">MCB 1-FASA (L-N)</div><div style="font-weight: 700; font-size: 14px; margin-top: 4px;">ISOLATED / OFF</div><div class="mono" style="font-size: 11px; color: var(--text-secondary); margin-top: 2px;">0V AC &bull; Beban 0W</div>`;
      }
      updateSolarSim();
    }

    function updateSolarSim() {
      const irr = parseInt(document.getElementById('irradiance-slider').value, 10);
      document.getElementById('irradiance-label').innerHTML = `${irr} W/m&sup2;`;

      // 3x 100Wp Solar Panel Array
      const pvPower = (irr / 1000) * 300;
      const loadPower = (mcb3P ? 110 : 0) + (mcb1P ? 35 : 0);
      const netPower = pvPower - loadPower;
      const battVolt = Math.min(13.2, Math.max(11.4, 12.2 + netPower * 0.003));

      document.getElementById('pv-power-val').textContent = `${pvPower.toFixed(1)} W`;
      document.getElementById('pv-batt-val').textContent = `${battVolt.toFixed(2)} V`;
      document.getElementById('pv-load-val').textContent = `${loadPower.toFixed(1)} W`;

      const auditEl = document.getElementById('solar-audit-text');
      if (netPower >= 0) {
        auditEl.innerHTML = `Surplus daya panel surya sebesar <strong style="color: #34d399;">+${netPower.toFixed(1)} W</strong> sedang mengisi paket baterai 18650 12V melalui 3x Solar Charge Controller (SCC). Seluruh penghantar fasa, netral, dan pembumian (PE) terproteksi sesuai standar PUIL.`;
      } else {
        auditEl.innerHTML = `Defisit daya <strong style="color: #fbbf24;">${netPower.toFixed(1)} W</strong> ditopang otomatis oleh paket baterai 18650 12V (Mode Backup). Proteksi MCB 3-Fasa dan 1-Fasa menjaga batas arus aman penghantar sesuai standar PUIL.`;
      }
    }

    // 6. TAB 2: GALTECH IOT & 8-CHANNEL RELAY SIMULATOR
    let relays = [true, true, false, false, false, false, false, false];
    const relayNames = ["Lampu 1", "Lampu 2", "Lampu 3", "Lampu 4", "Lampu 5", "Lampu 6", "Lampu 7", "Lampu 8"];
    let leakDetected = false;
    let wattSamples = Array(26).fill(24.0);

    function appendMqttLog(msg, alert = false) {
      const box = document.getElementById('mqtt-log');
      const div = document.createElement('div');
      div.style.color = alert ? '#f43f5e' : '#34d399';
      div.textContent = `[${new Date().toTimeString().split(' ')[0]}] ${msg}`;
      box.appendChild(div);
      if (box.children.length > 20) box.removeChild(box.firstChild);
      box.scrollTop = box.scrollHeight;
    }

    function renderRelays() {
      const grid = document.getElementById('relay-matrix');
      grid.innerHTML = '';
      relays.forEach((state, idx) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = state ? 'relay-item on' : 'relay-item';
        btn.onclick = () => {
          relays[idx] = !relays[idx];
          renderRelays();
          appendMqttLog(`PUB galtech/relay/ch${idx + 1} -> ${relays[idx] ? 'ON' : 'OFF'}`);
        };
        btn.innerHTML = `
          <div class="mono" style="font-size: 10px; color: ${state ? 'var(--accent-cyan)' : 'var(--text-muted)'}; font-weight: 700;">CH-0${idx + 1}</div>
          <div style="font-weight: 700; margin-top: 3px;">${relayNames[idx]}</div>
          <div class="mono" style="font-size: 10px; margin-top: 2px;">${state ? 'ON (12W)' : 'OFF'}</div>
        `;
        grid.appendChild(btn);
      });
      updateIotMetrics();
    }

    function setAllRelays(val) {
      relays = relays.map(() => val);
      renderRelays();
      appendMqttLog(`PUB galtech/relay/all -> ${val ? 'ALL_ON (96W)' : 'ALL_OFF (0W)'}`);
    }

    function toggleLeakAlarm() {
      leakDetected = !leakDetected;
      const badge = document.getElementById('iot-leak-badge');
      if (leakDetected) {
        badge.textContent = 'BOCOR! BUZZER ON';
        badge.style.color = 'var(--accent-rose)';
        appendMqttLog('ALARM: Kebocoran air terdeteksi! Buzzer aktif.', true);
      } else {
        badge.textContent = 'KERING (AMAN)';
        badge.style.color = 'var(--accent-emerald)';
        appendMqttLog('INFO: Sensor air kembali kering. Buzzer mati.');
      }
    }

    function updateIotMetrics() {
      const activeCount = relays.filter(Boolean).length;
      const watt = activeCount * 12.0;
      const v1 = (18.42 - activeCount * 0.05 + (Math.random() - 0.5) * 0.06).toFixed(2);
      const v2 = (12.48 - activeCount * 0.04 + (Math.random() - 0.5) * 0.05).toFixed(2);
      document.getElementById('iot-v1').textContent = `${v1} V`;
      document.getElementById('iot-v2').textContent = `${v2} V`;
      document.getElementById('iot-watt').textContent = `${watt.toFixed(1)} W`;
    }

    function drawWattChart() {
      const canvas = document.getElementById('watt-canvas');
      if (!canvas) return;
      canvas.width = canvas.offsetWidth;
      canvas.height = canvas.offsetHeight;
      const ctx = canvas.getContext('2d');

      const activeCount = relays.filter(Boolean).length;
      wattSamples.push(activeCount * 12);
      if (wattSamples.length > 28) wattSamples.shift();

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = 'rgba(255,255,255,0.08)';
      ctx.lineWidth = 1;
      for (let i = 1; i <= 3; i++) {
        const y = (canvas.height / 4) * i;
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(canvas.width, y); ctx.stroke();
      }

      const stepX = canvas.width / (wattSamples.length - 1);
      ctx.beginPath();
      wattSamples.forEach((w, idx) => {
        const x = idx * stepX;
        const y = canvas.height - (w / 105) * (canvas.height - 16) - 8;
        if (idx === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
      });
      ctx.strokeStyle = '#22d3ee';
      ctx.lineWidth = 2.5;
      ctx.stroke();
    }

    setInterval(() => {
      updateIotMetrics();
      drawWattChart();
    }, 1000);

    function runVoiceCommand() {
      const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SpeechRec) {
        setAllRelays(true);
        appendMqttLog('[VOICE SIM] Perintah suara simulasi: Nyalakan semua lampu');
        showToast('Simulasi Voice Command: Semua lampu ON');
        return;
      }
      try {
        const rec = new SpeechRec();
        rec.lang = 'id-ID';
        showToast('Mendengarkan perintah suara...');
        rec.onresult = (e) => {
          const text = e.results[0][0].transcript.toLowerCase();
          appendMqttLog(`[VOICE] "${text}"`);
          if (text.includes('matikan')) setAllRelays(false);
          else setAllRelays(true);
        };
        rec.onerror = () => {
          setAllRelays(true);
          appendMqttLog('[VOICE SIM] Fallback aktif -> Semua lampu ON');
        };
        rec.start();
      } catch (err) {
        setAllRelays(true);
      }
    }

    // 7. TAB 3: POWER ELECTRONICS OSCILLOSCOPE
    let scopePhase = 0;
    function updateScopeMetrics() {
      const D = parseFloat(document.getElementById('duty-slider').value);
      const freq = parseFloat(document.getElementById('freq-slider').value);
      const N = 1.5;
      const gain = (1 + N * D) / Math.pow(1 - D, 2);
      const vout = 12.0 * gain;

      document.getElementById('duty-label').textContent = `${D.toFixed(2)} (${Math.round(D * 100)}%)`;
      document.getElementById('freq-label').textContent = `${freq.toFixed(1)} kHz`;
      document.getElementById('scope-gain').textContent = `${gain.toFixed(1)}x`;
      document.getElementById('scope-vout').textContent = `${vout.toFixed(1)} V`;
    }

    function animateScope() {
      const canvas = document.getElementById('scope-canvas');
      if (canvas && document.getElementById('lab-tab-2').classList.contains('active')) {
        canvas.width = canvas.offsetWidth;
        canvas.height = canvas.offsetHeight;
        const ctx = canvas.getContext('2d');
        const D = parseFloat(document.getElementById('duty-slider').value);
        const freq = parseFloat(document.getElementById('freq-slider').value);
        scopePhase += 0.025 * freq;

        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.strokeStyle = 'rgba(34, 211, 238, 0.1)';
        ctx.lineWidth = 1;
        for (let i = 1; i < 10; i++) {
          const x = (canvas.width / 10) * i;
          ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, canvas.height); ctx.stroke();
        }
        for (let j = 1; j < 6; j++) {
          const y = (canvas.height / 6) * j;
          ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(canvas.width, y); ctx.stroke();
        }

        const cycles = 2.5 * freq;
        ctx.strokeStyle = '#22d3ee';
        ctx.lineWidth = 2;
        ctx.beginPath();
        for (let x = 0; x < canvas.width; x++) {
          const t = ((x / canvas.width) * cycles + scopePhase) % 1;
          const y = t < D ? canvas.height * 0.58 : canvas.height * 0.88;
          if (x === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
        }
        ctx.stroke();

        const level = Math.min(0.4, (D - 0.15) * 0.55);
        const baseY = canvas.height * (0.46 - level);
        ctx.strokeStyle = '#10b981';
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        for (let x = 0; x < canvas.width; x++) {
          const t = ((x / canvas.width) * cycles + scopePhase) % 1;
          const ripple = (t < D ? (t / D) : (1 - (t - D) / (1 - D))) * 7;
          const y = baseY - ripple;
          if (x === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
        }
        ctx.stroke();
      }
      requestAnimationFrame(animateScope);
    }

    // 8. PROJECT FILTER & TECHNICAL DETAILS MODAL
    function filterProjects(cat, btnEl) {
      document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      btnEl.classList.add('active');
      document.querySelectorAll('.project-card').forEach(card => {
        const categories = card.getAttribute('data-cat').split(' ');
        if (cat === 'all' || categories.includes(cat)) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    const projectDetails = {
      plts: {
        badge: "INSTALASI LISTRIK & ENERGI PANEL SURYA (PLTS)",
        title: "Sistem PLTS Off-Grid & Instalasi Proteksi Panel Surya",
        arch: "[3x Panel Surya] -> [Proteksi DC & 3x SCC] -> [3x Paket Baterai 18650 12V] -> [Inverter & PHB] -> [MCB 3-Fasa & MCB 1-Fasa + Grounding PUIL]",
        bom: [
          "3x Modul Panel Surya (PV Array)",
          "Panel Hubung Bagi (PHB) Standar PUIL",
          "MCB 3-Fasa & MCB 1-Fasa Proteksi",
          "3x Solar Charge Controller (SCC)",
          "3x Paket Baterai Li-Ion 18650 12V",
          "Busbar Tembaga & Sistem Grounding"
        ],
        detail: "Dirancang dengan memprioritaskan keselamatan instalasi listrik sesuai Persyaratan Umum Instalasi Listrik (PUIL), meliputi pembagian grup beban seimbang, pengamanan arus hubung singkat menggunakan MCB 3-Fasa dan 1-Fasa, serta manajemen pengisian mandiri dari tiga unit panel surya menuju bank baterai 18650."
      },
      galtech: {
        badge: "IOT SMART ENERGY & TELEMETRY",
        title: "Galtech IoT Smart Energy & 8-Channel Relay Control",
        arch: "[4x Sensor Tegangan DC 0-25V + Water Leak] -> [ESP32-S3 + LCD I2C] <==> [EMQX Cloud MQTT] <==> [Web Dashboard + Web Speech API]",
        bom: [
          "Mikrokontroler ESP32-S3 WiFi/BLE",
          "Broker EMQX Cloud MQTT (TLS)",
          "4x Modul Sensor Tegangan DC (0-25V)",
          "8-Channel Relay Module 12V + Lampu",
          "Layar LCD I2C 16x2 / 20x4",
          "Sensor Kebocoran Air + Active Buzzer"
        ],
        detail: "Mengintegrasikan pemantauan tegangan panel surya dan baterai secara real-time melalui 4 sensor DC (0-25V) dengan kendali 8 channel lampu 12V jarak jauh via EMQX Cloud MQTT maupun perintah suara langsung di browser melalui Web Speech API."
      },
      livestock: {
        badge: "PROTOTYPE LOMBA UGM 2026 • AGRI-IOT",
        title: "Smart Livestock Production: IoT Renewable Energy System",
        arch: "[Solar Power Unit] -> [Dual ESP Architecture: DS18B20 + DHT22 + MQ-135 + BME280] -> [ESP-01 Relay Actuator]",
        bom: [
          "Arsitektur Dual Mikrokontroler ESP",
          "Probe Suhu Waterproof Stainless Steel DS18B20",
          "Sensor Suhu & Kelembapan DHT22",
          "Sensor Gas Amonia & Kualitas Udara MQ-135",
          "Sensor Tekanan Barometrik & Suhu BME280",
          "Modul Relay Aktuator ESP-01 + Panel Surya"
        ],
        detail: "Dikembangkan untuk Lomba Prototype Pekan Insinyur Peternakan UGM 2026. Menggunakan suplai panel surya mandiri dan arsitektur Dual ESP untuk memantau suhu tubuh ternak (probe stainless steel DS18B20) sekaligus kadar amonia kandang (MQ-135) serta mengendalikan aktuator kandang secara otomatis via ESP-01 relay."
      },
      dcdc: {
        badge: "POWER ELECTRONICS • PSIM & IEEE STUDY",
        title: "Dual Coupled Inductors Ultra-High Gain DC-DC Converter",
        arch: "[Low-Voltage PV Source] -> [Dual Coupled Inductors L1/L2] -> [Switched Capacitor Clamp] -> [High-Voltage DC Output Bus]",
        bom: [
          "Topologi Dual Coupled Inductors",
          "Rangkaian Clamping Kapasitor Pasif",
          "Sakelar Daya MOSFET & Dioda Fast-Recovery",
          "Perangkat Lunak Simulasi PSIM",
          "Referensi Studi Makalah IEEE Elektronika Daya"
        ],
        detail: "Menganalisis karakteristik penguatan tegangan ultra-tinggi (ultra-high step-up gain) pada topologi konverter DC-DC dengan induktor terkopel ganda melalui simulasi PSIM, sehingga tegangan rendah dari panel surya dapat dinaikkan secara efisien tanpa duty cycle ekstrem."
      },
      firealarm: {
        badge: "ANALOG ELECTRONICS & PROTECTION",
        title: "Sistem Alarm Kebakaran & Panas Analog Berbasis Thermistor NTC",
        arch: "[5V DC Supply] -> [Thermistor NTC 10k + Potensiometer 10k] -> [Transistor BC547] -> [Relay 5V DC + Dioda 1N4007] -> [Alarm Load]",
        bom: [
          "Sensor Suhu Thermistor NTC 10k",
          "Potensiometer 10k (Kalibrasi Ambang Suhu)",
          "Transistor Switching NPN BC547",
          "Relay Elektromagnetik 5V DC",
          "Dioda Proteksi Flyback 1N4007",
          "Perakitan Rapi pada PCB Matrix 5x7 cm"
        ],
        detail: "Sistem proteksi kebakaran berbasis rangkaian analog murni tanpa mikrokontroler pada papan PCB 5x7 cm. Saat suhu meningkat, resistansi NTC 10k turun dan memicu saturasi transistor BC547 untuk mengaktifkan relay 5V DC, dilengkapi dioda 1N4007 untuk meredam tegangan balik induktif."
      }
    };

    function openProjectModal(key) {
      const data = projectDetails[key];
      if (!data) return;
      document.getElementById('m-badge').textContent = data.badge;
      document.getElementById('m-title').textContent = data.title;
      document.getElementById('m-arch').textContent = data.arch;
      document.getElementById('m-detail').textContent = data.detail;

      const bomEl = document.getElementById('m-bom');
      bomEl.innerHTML = '';
      data.bom.forEach(item => {
        const li = document.createElement('li');
        li.textContent = "• " + item;
        bomEl.appendChild(li);
      });

      document.getElementById('project-modal').classList.add('open');
    }

    function closeProjectModal() {
      document.getElementById('project-modal').classList.remove('open');
    }

    function toggleSeoModal(open) {
      const modal = document.getElementById('seo-modal');
      if (open) modal.classList.add('open');
      else modal.classList.remove('open');
    }

    // 9. TOAST, CLIPBOARD & CONTACT HANDLER
    let toastTimer;
    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => t.classList.remove('show'), 2800);
    }

    function copyText(text) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
      showToast('Email disalin: ' + text);
    }

    function handleContactSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('c-name').value.trim();
      showToast(`Terima kasih, ${name}! Pesan Anda telah diterima.`);
      e.target.reset();
    }

    // 10. INITIALIZE ON WINDOW LOAD
    window.addEventListener('resize', () => {
      initPcb();
      drawWattChart();
    });

    window.onload = function () {
      initPcb();
      drawPcb();
      updateSolarSim();
      renderRelays();
      drawWattChart();
      updateScopeMetrics();
      animateScope();
    };
  </script>
</body>
</html>
