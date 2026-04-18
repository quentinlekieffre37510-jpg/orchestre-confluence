# orchestre-confluence
Site web de l'Orchestre de la Confluence

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Orchestre de la Confluence</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;1,400&family=Lato:wght@300;400&display=swap" rel="stylesheet" />
<style>
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --black: #0a0a0a;
    --white: #f5f5f0;
    --gray: #888;
    --light-gray: #e8e8e4;
    --border: 1px solid rgba(0,0,0,0.1);
    --border-light: 1px solid rgba(0,0,0,0.06);
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Lato', sans-serif;
    font-weight: 300;
    background: var(--white);
    color: var(--black);
    letter-spacing: 0.02em;
    overflow-x: hidden;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 200;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.2rem 3rem;
    background: rgba(245,245,240,0.94);
    backdrop-filter: blur(8px);
    border-bottom: var(--border-light);
    transition: box-shadow 0.3s;
  }

  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 0.95rem;
    font-weight: 400;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    text-decoration: none;
    color: var(--black);
  }

  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }

  .nav-links a {
    text-decoration: none;
    color: var(--black);
    font-size: 0.7rem;
    font-weight: 400;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    transition: opacity 0.2s;
  }

  .nav-links a:hover { opacity: 0.4; }

  section { scroll-margin-top: 70px; }

  /* ── HERO ── */
  #accueil {
    height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
    text-align: center;
    padding: 0 2rem;
  }

  .hero-lines { position: absolute; inset: 0; pointer-events: none; }

  .hero-line {
    position: absolute;
    left: 0; right: 0;
    height: 1px;
    background: rgba(0,0,0,0.055);
    animation: fadeInLine 1.2s ease forwards;
    opacity: 0;
  }

  @keyframes fadeInLine { to { opacity: 1; } }

  .hero-eyebrow {
    font-size: 0.65rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gray);
    margin-bottom: 1.8rem;
    animation: fadeUp 1s 0.2s ease forwards;
    opacity: 0;
  }

  .hero-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3.2rem, 8vw, 7rem);
    font-weight: 400;
    line-height: 1.05;
    letter-spacing: -0.01em;
    animation: fadeUp 1s 0.4s ease forwards;
    opacity: 0;
  }

  .hero-title em { font-style: italic; color: var(--gray); }

  .hero-subtitle {
    font-size: 0.8rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gray);
    margin-top: 2rem;
    animation: fadeUp 1s 0.7s ease forwards;
    opacity: 0;
  }

  .hero-cta {
    margin-top: 3.5rem;
    display: inline-block;
    padding: 0.75rem 2.2rem;
    border: 1px solid var(--black);
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    text-decoration: none;
    color: var(--black);
    transition: all 0.25s;
    animation: fadeUp 1s 0.9s ease forwards;
    opacity: 0;
    cursor: pointer;
    background: none;
    font-family: 'Lato', sans-serif;
    font-weight: 400;
  }

  .hero-cta:hover { background: var(--black); color: var(--white); }

  .hero-scroll {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    animation: fadeUp 1s 1.2s ease forwards;
    opacity: 0;
  }

  .hero-scroll span { font-size: 0.6rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--gray); }

  .scroll-line {
    width: 1px; height: 40px;
    background: var(--black);
    animation: scrollPulse 1.5s ease infinite;
  }

  @keyframes scrollPulse {
    0%,100% { transform: scaleY(1); opacity: 0.3; }
    50% { transform: scaleY(0.5); opacity: 1; }
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ── SERVICES ── */
  #services {
    padding: 8rem 4rem;
    background: var(--black);
    color: var(--white);
  }

  .section-label {
    font-size: 0.62rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.3);
    margin-bottom: 0.8rem;
  }

  .section-label.dark { color: rgba(0,0,0,0.35); }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 4vw, 3.2rem);
    font-weight: 400;
    line-height: 1.2;
    margin-bottom: 4rem;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 0;
    border-top: 1px solid rgba(255,255,255,0.1);
    margin-bottom: 5rem;
  }

  .service-item {
    padding: 2.5rem 2rem 2.5rem 0;
    border-right: 1px solid rgba(255,255,255,0.1);
    opacity: 0;
    transform: translateY(16px);
    transition: opacity 0.6s, transform 0.6s;
  }

  .service-item:last-child { border-right: none; }
  .service-item.visible { opacity: 1; transform: translateY(0); }

  .service-number {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    color: rgba(255,255,255,0.2);
    margin-bottom: 1.5rem;
  }

  .service-name {
    font-family: 'Playfair Display', serif;
    font-size: 1.3rem;
    font-weight: 400;
    margin-bottom: 1rem;
    color: var(--white);
  }

  .service-desc {
    font-size: 0.78rem;
    line-height: 1.8;
    color: rgba(255,255,255,0.45);
  }

  /* ── PLANNING ── */
  .planning-wrap {
    border-top: 1px solid rgba(255,255,255,0.1);
    padding-top: 4rem;
  }

  .planning-label {
    font-size: 0.62rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.3);
    margin-bottom: 0.8rem;
  }

  .planning-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.8rem, 3vw, 2.6rem);
    font-weight: 400;
    margin-bottom: 2rem;
    color: var(--white);
  }

  .admin-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 14px;
    background: rgba(255,255,255,0.06);
    border-radius: 6px;
    margin-bottom: 1.8rem;
    border: 1px solid rgba(255,255,255,0.1);
  }

  .admin-status {
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.4);
  }

  .admin-status.connected { color: #9fe1cb; }

  .admin-btn {
    background: none;
    border: 1px solid rgba(255,255,255,0.2);
    color: rgba(255,255,255,0.7);
    padding: 5px 14px;
    cursor: pointer;
    font-size: 0.65rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    border-radius: 5px;
    transition: all 0.2s;
    font-family: 'Lato', sans-serif;
  }

  .admin-btn:hover { background: rgba(255,255,255,0.08); color: var(--white); }

  .login-box {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px;
    padding: 1.8rem;
    margin-bottom: 2rem;
    max-width: 360px;
  }

  .login-title {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    font-weight: 400;
    margin-bottom: 1.2rem;
    color: var(--white);
  }

  .login-field { display: flex; flex-direction: column; gap: 4px; margin-bottom: 12px; }

  .login-field label {
    font-size: 0.58rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.35);
  }

  .login-field input {
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 5px;
    padding: 8px 10px;
    font-family: 'Lato', sans-serif;
    font-size: 0.85rem;
    font-weight: 300;
    color: var(--white);
    outline: none;
    transition: border-color 0.2s;
  }

  .login-field input:focus { border-color: rgba(255,255,255,0.5); }
  .login-field input::placeholder { color: rgba(255,255,255,0.2); }

  .login-btn {
    background: var(--white);
    color: var(--black);
    border: none;
    padding: 9px 22px;
    font-family: 'Lato', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    cursor: pointer;
    border-radius: 5px;
    transition: opacity 0.2s;
    margin-top: 4px;
  }

  .login-btn:hover { opacity: 0.8; }

  .login-error {
    font-size: 0.7rem;
    color: #f09595;
    margin-top: 8px;
    display: none;
  }

  .add-form {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px;
    padding: 1.5rem;
    margin-bottom: 2.5rem;
  }

  .add-form-title {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    font-weight: 400;
    margin-bottom: 1.2rem;
    color: var(--white);
  }

  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 12px; }

  .form-field { display: flex; flex-direction: column; gap: 4px; }
  .form-field.full { grid-column: 1 / -1; }

  .form-field label {
    font-size: 0.58rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.35);
  }

  .form-field input,
  .form-field textarea {
    background: rgba(255,255,255,0.07);
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 5px;
    padding: 8px 10px;
    font-family: 'Lato', sans-serif;
    font-size: 0.85rem;
    font-weight: 300;
    color: var(--white);
    outline: none;
    transition: border-color 0.2s;
    resize: none;
  }

  .form-field input:focus,
  .form-field textarea:focus { border-color: rgba(255,255,255,0.5); }
  .form-field input::placeholder,
  .form-field textarea::placeholder { color: rgba(255,255,255,0.2); }

  .add-event-btn {
    background: var(--white);
    color: var(--black);
    border: none;
    padding: 9px 24px;
    font-family: 'Lato', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    cursor: pointer;
    border-radius: 5px;
    transition: opacity 0.2s;
  }

  .add-event-btn:hover { opacity: 0.8; }

  .cal-nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 1rem;
  }

  .cal-nav-center {
    font-family: 'Playfair Display', serif;
    font-size: 1.3rem;
    font-weight: 400;
    color: var(--white);
  }

  .cal-nav-btn {
    background: none;
    border: 1px solid rgba(255,255,255,0.2);
    color: rgba(255,255,255,0.7);
    padding: 6px 14px;
    cursor: pointer;
    font-size: 0.72rem;
    letter-spacing: 0.08em;
    border-radius: 5px;
    transition: all 0.2s;
    font-family: 'Lato', sans-serif;
  }

  .cal-nav-btn:hover { background: rgba(255,255,255,0.08); color: var(--white); }

  .year-row { display: flex; gap: 8px; margin-bottom: 1rem; flex-wrap: wrap; }

  .year-btn {
    background: none;
    border: 1px solid rgba(255,255,255,0.15);
    color: rgba(255,255,255,0.4);
    padding: 4px 12px;
    cursor: pointer;
    font-size: 0.68rem;
    letter-spacing: 0.08em;
    border-radius: 5px;
    transition: all 0.2s;
    font-family: 'Lato', sans-serif;
  }

  .year-btn.active {
    background: var(--white);
    color: var(--black);
    border-color: var(--white);
  }

  .year-btn:hover:not(.active) { border-color: rgba(255,255,255,0.4); color: rgba(255,255,255,0.7); }

  .grid-header {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 2px;
    margin-bottom: 4px;
  }

  .grid-header span {
    text-align: center;
    font-size: 0.6rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.25);
    padding: 6px 0;
  }

  .cal-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 2px; }

  .day-cell {
    min-height: 62px;
    border: 1px solid rgba(255,255,255,0.07);
    padding: 6px;
    transition: background 0.15s;
    position: relative;
  }

  .day-cell.has-events { cursor: pointer; }
  .day-cell.has-events:hover { background: rgba(255,255,255,0.05); }
  .day-cell.empty { background: none; border-color: transparent; cursor: default; }
  .day-cell.today { border-color: rgba(255,255,255,0.4); }

  .day-num {
    font-size: 0.7rem;
    font-weight: 400;
    color: rgba(255,255,255,0.35);
    margin-bottom: 4px;
  }

  .day-cell.today .day-num { color: var(--white); font-weight: 400; }

  .event-dot {
    font-size: 0.58rem;
    line-height: 1.4;
    color: var(--black);
    background: rgba(245,245,240,0.9);
    padding: 1px 4px;
    margin-bottom: 2px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    border-radius: 2px;
  }

  .more-tag { font-size: 0.53rem; color: rgba(255,255,255,0.3); }

  .plan-divider { width: 40px; height: 1px; background: rgba(255,255,255,0.2); margin: 2.5rem 0; }

  .event-list-title {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    font-weight: 400;
    margin-bottom: 1rem;
    color: var(--white);
  }

  .event-list { display: flex; flex-direction: column; gap: 8px; }

  .event-card {
    display: flex;
    align-items: flex-start;
    gap: 14px;
    padding: 12px 14px;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 6px;
    background: rgba(255,255,255,0.03);
  }

  .event-date-badge {
    min-width: 44px;
    text-align: center;
    border-right: 1px solid rgba(255,255,255,0.1);
    padding-right: 14px;
  }

  .badge-day {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    font-weight: 400;
    line-height: 1;
    color: var(--white);
  }

  .badge-month { font-size: 0.58rem; letter-spacing: 0.15em; text-transform: uppercase; color: rgba(255,255,255,0.3); }
  .badge-year { font-size: 0.55rem; color: rgba(255,255,255,0.2); }

  .event-info { flex: 1; }
  .event-name { font-size: 0.87rem; font-weight: 400; margin-bottom: 2px; color: var(--white); }
  .event-meta { font-size: 0.7rem; color: rgba(255,255,255,0.4); }

  .del-btn {
    background: none;
    border: none;
    color: rgba(255,255,255,0.25);
    cursor: pointer;
    font-size: 0.65rem;
    letter-spacing: 0.08em;
    padding: 2px 8px;
    border-radius: 4px;
    transition: all 0.2s;
    font-family: 'Lato', sans-serif;
  }

  .del-btn:hover { color: #f09595; background: rgba(240,149,149,0.1); }

  .empty-state {
    text-align: center;
    padding: 2rem;
    color: rgba(255,255,255,0.2);
    font-size: 0.78rem;
    letter-spacing: 0.08em;
  }

  /* Modal */
  .modal-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.7);
    z-index: 300;
    align-items: center;
    justify-content: center;
  }

  .modal-overlay.open { display: flex; }

  .modal {
    background: #1a1a18;
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 10px;
    padding: 1.8rem;
    width: 340px;
    max-height: 420px;
    overflow-y: auto;
  }

  .modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
  }

  .modal-title {
    font-family: 'Playfair Display', serif;
    font-size: 1rem;
    font-weight: 400;
    color: var(--white);
  }

  .modal-close {
    background: none;
    border: none;
    cursor: pointer;
    color: rgba(255,255,255,0.4);
    font-size: 1.3rem;
    line-height: 1;
    transition: color 0.2s;
  }

  .modal-close:hover { color: var(--white); }

  .modal-ev { padding: 10px 0; border-bottom: 1px solid rgba(255,255,255,0.08); }
  .modal-ev:last-child { border-bottom: none; }
  .modal-ev-name { font-size: 0.87rem; font-weight: 400; color: var(--white); }
  .modal-ev-meta { font-size: 0.7rem; color: rgba(255,255,255,0.4); margin-top: 2px; }

  /* ── CONTACT ── */
  #contact { padding: 8rem 4rem; background: var(--white); }

  .contact-inner { max-width: 600px; margin: 0 auto; text-align: center; }

  .contact-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 400;
    margin-bottom: 1rem;
  }

  .contact-sub {
    font-size: 0.8rem;
    color: var(--gray);
    letter-spacing: 0.05em;
    margin-bottom: 3rem;
    line-height: 1.8;
  }

  .c-form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1rem; }

  .c-form-field { display: flex; flex-direction: column; text-align: left; }
  .c-form-field.full { grid-column: 1 / -1; }

  .c-form-field label {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gray);
    margin-bottom: 0.4rem;
  }

  .c-form-field input,
  .c-form-field textarea {
    background: transparent;
    border: none;
    border-bottom: 1px solid rgba(0,0,0,0.18);
    padding: 0.6rem 0;
    font-family: 'Lato', sans-serif;
    font-size: 0.9rem;
    font-weight: 300;
    color: var(--black);
    outline: none;
    transition: border-color 0.2s;
    resize: none;
  }

  .c-form-field input:focus,
  .c-form-field textarea:focus { border-bottom-color: var(--black); }

  .submit-btn {
    margin-top: 2rem;
    padding: 0.85rem 3rem;
    background: var(--black);
    color: var(--white);
    border: none;
    font-family: 'Lato', sans-serif;
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: pointer;
    transition: opacity 0.2s;
  }

  .submit-btn:hover { opacity: 0.7; }

  .contact-info {
    margin-top: 4rem;
    display: flex;
    justify-content: center;
    gap: 4rem;
    border-top: var(--border);
    padding-top: 2.5rem;
    flex-wrap: wrap;
  }

  .info-block { text-align: center; }

  .info-label {
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gray);
    margin-bottom: 0.4rem;
  }

  .info-value { font-family: 'Playfair Display', serif; font-size: 0.95rem; }

  /* ── FOOTER ── */
  footer {
    padding: 2rem 4rem;
    border-top: var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--white);
    flex-wrap: wrap;
    gap: 1rem;
  }

  footer p { font-size: 0.65rem; letter-spacing: 0.1em; color: var(--gray); }

  .footer-logo {
    font-family: 'Playfair Display', serif;
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 700px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { gap: 1.2rem; }
    #services { padding: 5rem 1.5rem; }
    #contact { padding: 5rem 1.5rem; }
    .c-form-row { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    footer { padding: 1.5rem; flex-direction: column; text-align: center; }
    .contact-info { gap: 2rem; }
  }
</style>
</head>
<body>

<nav>
  <a class="nav-logo" href="#accueil">Orchestre de la Confluence</a>
  <ul class="nav-links">
    <li><a href="#accueil">Accueil</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#planning">Planning</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="accueil">
  <div class="hero-lines">
    <div class="hero-line" style="top:20%;animation-delay:0.3s"></div>
    <div class="hero-line" style="top:40%;animation-delay:0.5s"></div>
    <div class="hero-line" style="top:60%;animation-delay:0.7s"></div>
    <div class="hero-line" style="top:80%;animation-delay:0.9s"></div>
  </div>
  <p class="hero-eyebrow">Tours · Musique classique &amp; contemporaine</p>
  <h1 class="hero-title">Orchestre<br><em>de la</em><br>Confluence</h1>
  <p class="hero-subtitle">Là où les sons se rencontrent</p>
  <button class="hero-cta" onclick="document.getElementById('services').scrollIntoView({behavior:'smooth'})">Découvrir</button>
  <div class="hero-scroll">
    <div class="scroll-line"></div>
    <span>Défiler</span>
  </div>
</section>

<!-- SERVICES + PLANNING -->
<section id="services">
  <p class="section-label">Ce que nous proposons</p>
  <h2 class="section-title">Nos services</h2>
  <div class="services-grid">
    <div class="service-item">
      <p class="service-number">01</p>
      <h3 class="service-name">Concerts publics</h3>
      <p class="service-desc">Des saisons musicales exigeantes, mêlant répertoire classique et œuvres contemporaines, pour tous les publics.</p>
    </div>
    <div class="service-item">
      <p class="service-number">02</p>
      <h3 class="service-name">Événements privés</h3>
      <p class="service-desc">Mariages, galas, cérémonies d'entreprise — nous adaptons notre programme à vos occasions les plus solennelles.</p>
    </div>
    <div class="service-item">
      <p class="service-number">03</p>
      <h3 class="service-name">Éducation musicale</h3>
      <p class="service-desc">Ateliers, répétitions ouvertes et interventions scolaires pour transmettre la passion de la musique orchestrale.</p>
    </div>
    <div class="service-item">
      <p class="service-number">04</p>
      <h3 class="service-name">Résidences artistiques</h3>
      <p class="service-desc">Accueil de compositeurs et solistes en résidence pour des collaborations inédites et des créations originales.</p>
    </div>
  </div>

  <!-- PLANNING -->
  <div class="planning-wrap" id="planning">
    <p class="planning-label">Programmation</p>
    <h2 class="planning-title">Planning des concerts</h2>

    <div class="admin-bar">
      <span class="admin-status" id="admin-status">Visiteur — consultation uniquement</span>
      <button class="admin-btn" id="admin-toggle-btn">Connexion admin</button>
    </div>

    <div id="login-section" style="display:none;">
      <div class="login-box">
        <p class="login-title">Espace administrateur</p>
        <div class="login-field">
          <label>Identifiant</label>
          <input type="text" id="login-id" placeholder="Identifiant" autocomplete="off" />
        </div>
        <div class="login-field">
          <label>Mot de passe</label>
          <input type="password" id="login-pw" placeholder="••••••••" />
        </div>
        <button class="login-btn" id="login-btn">Se connecter</button>
        <p class="login-error" id="login-error">Identifiant ou mot de passe incorrect.</p>
      </div>
    </div>

    <div id="add-section" style="display:none;">
      <div class="add-form">
        <p class="add-form-title">Ajouter un événement</p>
        <div class="form-row">
          <div class="form-field full">
            <label>Nom de l'événement</label>
            <input type="text" id="ev-name" placeholder="Concert de printemps" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-field">
            <label>Date</label>
            <input type="date" id="ev-date" />
          </div>
          <div class="form-field">
            <label>Lieu</label>
            <input type="text" id="ev-lieu" placeholder="Salle Thélème, Tours" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-field full">
            <label>Description (optionnel)</label>
            <textarea id="ev-desc" rows="2" placeholder="Programme, solistes..."></textarea>
          </div>
        </div>
        <button class="add-event-btn" id="btn-add">Ajouter au calendrier</button>
      </div>
    </div>

    <div class="cal-nav">
      <button class="cal-nav-btn" id="prev-month">&#8592; Préc.</button>
      <span class="cal-nav-center" id="cal-title"></span>
      <button class="cal-nav-btn" id="next-month">Suiv. &#8594;</button>
    </div>

    <div class="year-row" id="year-row"></div>

    <div class="grid-header">
      <span>Lun</span><span>Mar</span><span>Mer</span><span>Jeu</span><span>Ven</span><span>Sam</span><span>Dim</span>
    </div>
    <div class="cal-grid" id="cal-grid"></div>

    <div class="plan-divider"></div>
    <p class="event-list-title">Tous les événements</p>
    <div class="event-list" id="event-list"></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-inner">
    <p class="section-label dark">Nous écrire</p>
    <h2 class="contact-title">Entrons en contact</h2>
    <p class="contact-sub">Pour toute demande de collaboration, de réservation ou d'information, n'hésitez pas à nous laisser un message.</p>
    <div class="c-form-row">
      <div class="c-form-field">
        <label>Prénom &amp; Nom</label>
        <input type="text" placeholder="Marie Dupont" />
      </div>
      <div class="c-form-field">
        <label>Email</label>
        <input type="email" placeholder="marie@exemple.fr" />
      </div>
    </div>
    <div class="c-form-row">
      <div class="c-form-field full">
        <label>Sujet</label>
        <input type="text" placeholder="Demande de concert privé" />
      </div>
    </div>
    <div class="c-form-row">
      <div class="c-form-field full">
        <label>Message</label>
        <textarea rows="4" placeholder="Votre message..."></textarea>
      </div>
    </div>
    <button class="submit-btn">Envoyer le message</button>
    <div class="contact-info">
      <div class="info-block">
        <p class="info-label">Adresse</p>
        <p class="info-value">Tours, Indre-et-Loire</p>
      </div>
      <div class="info-block">
        <p class="info-label">Email</p>
        <p class="info-value">contact@confluence.fr</p>
      </div>
      <div class="info-block">
        <p class="info-label">Téléphone</p>
        <p class="info-value">+33 2 47 00 00 00</p>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="footer-logo">Orchestre de la Confluence</div>
  <p>© 2026 — Tous droits réservés</p>
</footer>

<!-- MODAL -->
<div class="modal-overlay" id="modal-overlay">
  <div class="modal">
    <div class="modal-header">
      <span class="modal-title" id="modal-title"></span>
      <button class="modal-close" id="modal-close">&#215;</button>
    </div>
    <div id="modal-body"></div>
  </div>
</div>

<script>
  const MONTHS_FR = ['Janvier','Février','Mars','Avril','Mai','Juin','Juillet','Août','Septembre','Octobre','Novembre','Décembre'];
  const ADMIN_ID = 'Orch.Confl.admin';
  const ADMIN_PW = 'OC37';
  const now = new Date();
  let curYear = now.getFullYear(), curMonth = now.getMonth();
  let isAdmin = false;
  let events = [];
  try { events = JSON.parse(localStorage.getItem('odc_events') || '[]'); } catch(e) {}

  function save() { try { localStorage.setItem('odc_events', JSON.stringify(events)); } catch(e) {} }

  function setAdminUI() {
    const status = document.getElementById('admin-status');
    const toggleBtn = document.getElementById('admin-toggle-btn');
    const loginSec = document.getElementById('login-section');
    const addSec = document.getElementById('add-section');
    if (isAdmin) {
      status.textContent = 'Administrateur connecté';
      status.className = 'admin-status connected';
      toggleBtn.textContent = 'Se déconnecter';
      loginSec.style.display = 'none';
      addSec.style.display = 'block';
    } else {
      status.textContent = 'Visiteur — consultation uniquement';
      status.className = 'admin-status';
      toggleBtn.textContent = 'Connexion admin';
      loginSec.style.display = 'none';
      addSec.style.display = 'none';
    }
    renderList();
  }

  document.getElementById('admin-toggle-btn').onclick = function() {
    if (isAdmin) { isAdmin = false; setAdminUI(); return; }
    const s = document.getElementById('login-section');
    s.style.display = s.style.display === 'none' ? 'block' : 'none';
    document.getElementById('login-error').style.display = 'none';
  };

  document.getElementById('login-btn').onclick = function() {
    const id = document.getElementById('login-id').value.trim();
    const pw = document.getElementById('login-pw').value;
    if (id === ADMIN_ID && pw === ADMIN_PW) {
      isAdmin = true;
      document.getElementById('login-id').value = '';
      document.getElementById('login-pw').value = '';
      setAdminUI();
    } else {
      document.getElementById('login-error').style.display = 'block';
    }
  };

  document.getElementById('login-pw').addEventListener('keydown', function(e) {
    if (e.key === 'Enter') document.getElementById('login-btn').click();
  });

  function getYears() {
    const yrs = new Set(events.map(e => new Date(e.date).getFullYear()));
    yrs.add(now.getFullYear()); yrs.add(now.getFullYear() + 1);
    return [...yrs].sort((a, b) => a - b);
  }

  function renderYears() {
    const row = document.getElementById('year-row'); row.innerHTML = '';
    getYears().forEach(y => {
      const b = document.createElement('button');
      b.className = 'year-btn' + (y === curYear ? ' active' : '');
      b.textContent = y;
      b.onclick = () => { curYear = y; renderAll(); };
      row.appendChild(b);
    });
  }

  function eventsOn(y, m, d) {
    return events.filter(e => {
      const dt = new Date(e.date);
      return dt.getFullYear() === y && dt.getMonth() === m && dt.getDate() === d;
    });
  }

  function renderCal() {
    document.getElementById('cal-title').textContent = MONTHS_FR[curMonth] + ' ' + curYear;
    const grid = document.getElementById('cal-grid'); grid.innerHTML = '';
    const first = new Date(curYear, curMonth, 1);
    let startDay = first.getDay(); startDay = startDay === 0 ? 6 : startDay - 1;
    const daysInMonth = new Date(curYear, curMonth + 1, 0).getDate();
    for (let i = 0; i < startDay; i++) {
      const c = document.createElement('div'); c.className = 'day-cell empty'; grid.appendChild(c);
    }
    for (let d = 1; d <= daysInMonth; d++) {
      const c = document.createElement('div'); c.className = 'day-cell';
      const isToday = d === now.getDate() && curMonth === now.getMonth() && curYear === now.getFullYear();
      if (isToday) c.classList.add('today');
      const num = document.createElement('div'); num.className = 'day-num'; num.textContent = d; c.appendChild(num);
      const evs = eventsOn(curYear, curMonth, d);
      evs.slice(0, 2).forEach(ev => {
        const dot = document.createElement('div'); dot.className = 'event-dot'; dot.textContent = ev.name; c.appendChild(dot);
      });
      if (evs.length > 2) {
        const more = document.createElement('div'); more.className = 'more-tag'; more.textContent = '+' + (evs.length - 2) + ' autres'; c.appendChild(more);
      }
      if (evs.length > 0) { c.classList.add('has-events'); c.onclick = () => openModal(curYear, curMonth, d, evs); }
      grid.appendChild(c);
    }
  }

  function openModal(y, m, d, evs) {
    document.getElementById('modal-title').textContent = d + ' ' + MONTHS_FR[m] + ' ' + y;
    const body = document.getElementById('modal-body'); body.innerHTML = '';
    evs.forEach(ev => {
      const div = document.createElement('div'); div.className = 'modal-ev';
      div.innerHTML = '<p class="modal-ev-name">' + ev.name + '</p>' + (ev.lieu ? '<p class="modal-ev-meta">' + ev.lieu + '</p>' : '') + (ev.desc ? '<p class="modal-ev-meta">' + ev.desc + '</p>' : '');
      body.appendChild(div);
    });
    document.getElementById('modal-overlay').classList.add('open');
  }

  document.getElementById('modal-close').onclick = () => document.getElementById('modal-overlay').classList.remove('open');
  document.getElementById('modal-overlay').onclick = function(e) { if (e.target === this) this.classList.remove('open'); };

  function renderList() {
    const list = document.getElementById('event-list'); list.innerHTML = '';
    const sorted = [...events].sort((a, b) => new Date(a.date) - new Date(b.date));
    if (!sorted.length) { list.innerHTML = '<div class="empty-state">Aucun événement pour le moment.</div>'; return; }
    sorted.forEach((ev, i) => {
      const dt = new Date(ev.date);
      const card = document.createElement('div'); card.className = 'event-card';
      const delBtn = isAdmin ? `<button class="del-btn" data-i="${i}">Suppr.</button>` : '';
      card.innerHTML = `<div class="event-date-badge"><div class="badge-day">${dt.getDate()}</div><div class="badge-month">${MONTHS_FR[dt.getMonth()].slice(0,3)}</div><div class="badge-year">${dt.getFullYear()}</div></div><div class="event-info"><div class="event-name">${ev.name}</div><div class="event-meta">${ev.lieu || ''}${ev.desc ? ' — ' + ev.desc : ''}</div></div>${delBtn}`;
      list.appendChild(card);
    });
    if (isAdmin) {
      list.querySelectorAll('.del-btn').forEach(b => b.onclick = function() {
        events.splice(parseInt(this.dataset.i), 1); save(); renderAll();
      });
    }
  }

  function renderAll() { renderYears(); renderCal(); renderList(); }

  document.getElementById('prev-month').onclick = () => { curMonth--; if (curMonth < 0) { curMonth = 11; curYear--; } renderAll(); };
  document.getElementById('next-month').onclick = () => { curMonth++; if (curMonth > 11) { curMonth = 0; curYear++; } renderAll(); };

  document.getElementById('btn-add').onclick = () => {
    const name = document.getElementById('ev-name').value.trim();
    const date = document.getElementById('ev-date').value;
    const lieu = document.getElementById('ev-lieu').value.trim();
    const desc = document.getElementById('ev-desc').value.trim();
    if (!name || !date) return;
    events.push({ name, date, lieu, desc, id: Date.now() });
    save();
    const dt = new Date(date); curYear = dt.getFullYear(); curMonth = dt.getMonth();
    document.getElementById('ev-name').value = '';
    document.getElementById('ev-date').value = '';
    document.getElementById('ev-lieu').value = '';
    document.getElementById('ev-desc').value = '';
    renderAll();
  };

  // Scroll animations for service items
  const items = document.querySelectorAll('.service-item');
  const obs = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if (e.isIntersecting) setTimeout(() => e.target.classList.add('visible'), i * 120);
    });
  }, { threshold: 0.15 });
  items.forEach(el => obs.observe(el));

  setAdminUI();
  renderAll();
</script>
</body>
</html>
