/* =========================================
   VICKY GONZÁLEZ ORSI — Psicóloga Cognitiva
   style.css
   ========================================= */

/* --- Variables --- */
:root {
  --sage:        #7a9e7e;
  --sage-light:  #e8f0e9;
  --sage-dark:   #4a6b4e;
  --warm:        #f5f0eb;
  --white:       #ffffff;
  --text:        #2c2c2a;
  --muted:       #6b6b68;
  --border:      #e5e0da;
  --accent:      #c8956c;
  --radius-sm:   8px;
  --radius-md:   16px;
  --radius-lg:   24px;
  --transition:  0.2s ease;
}

/* --- Reset --- */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--warm);
  color: var(--text);
  font-size: 16px;
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
}
img { display: block; max-width: 100%; }
a { text-decoration: none; }

/* =========================================
   NAV
   ========================================= */
#navbar {
  position: sticky;
  top: 0;
  z-index: 200;
  background: var(--white);
  border-bottom: 1px solid var(--border);
  height: 64px;
  padding: 0 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
}
.nav-logo {
  font-family: 'Playfair Display', serif;
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--sage-dark);
  white-space: nowrap;
}
.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
}
.nav-links a {
  color: var(--muted);
  font-size: 0.875rem;
  font-weight: 400;
  transition: color var(--transition);
}
.nav-links a:hover { color: var(--sage-dark); }
.nav-cta {
  background: var(--sage-dark);
  color: var(--white);
  padding: 0.5rem 1.25rem;
  border-radius: 100px;
  font-size: 0.8rem;
  font-weight: 500;
  white-space: nowrap;
  transition: background var(--transition);
}
.nav-cta:hover { background: var(--sage); }

/* Hamburger (mobile) */
.nav-hamburger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}
.nav-hamburger span {
  display: block;
  width: 22px;
  height: 2px;
  background: var(--text);
  border-radius: 2px;
  transition: all 0.3s;
}

/* Mobile menu */
.mobile-menu {
  display: none;
  position: fixed;
  top: 64px;
  left: 0; right: 0;
  background: var(--white);
  border-bottom: 1px solid var(--border);
  z-index: 199;
  padding: 1.5rem 2rem;
}
.mobile-menu.open { display: block; }
.mobile-menu ul { list-style: none; display: flex; flex-direction: column; gap: 1.25rem; }
.mobile-menu a { font-size: 1rem; color: var(--text); font-weight: 400; }

/* =========================================
   HERO
   ========================================= */
.hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  max-width: 1100px;
  margin: 0 auto;
  padding: 5rem 2rem 4rem;
  align-items: center;
}
.hero-tag {
  display: inline-block;
  background: var(--sage-light);
  color: var(--sage-dark);
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 0.35rem 0.9rem;
  border-radius: 100px;
  margin-bottom: 1.25rem;
}
.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: 2.8rem;
  line-height: 1.15;
  color: var(--text);
  margin-bottom: 1.25rem;
  font-weight: 600;
}
.hero h1 span { color: var(--sage-dark); }
.hero p {
  font-size: 1.05rem;
  color: var(--muted);
  line-height: 1.75;
  margin-bottom: 2rem;
  font-weight: 300;
}
.hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; }

.btn-primary {
  background: var(--sage-dark);
  color: var(--white);
  padding: 0.75rem 1.75rem;
  border-radius: 100px;
  font-size: 0.9rem;
  font-weight: 500;
  transition: background var(--transition);
}
.btn-primary:hover { background: var(--sage); }

.btn-outline {
  background: transparent;
  color: var(--sage-dark);
  border: 1.5px solid var(--sage);
  padding: 0.75rem 1.75rem;
  border-radius: 100px;
  font-size: 0.9rem;
  font-weight: 500;
  transition: background var(--transition), color var(--transition);
}
.btn-outline:hover { background: var(--sage-light); }

/* Hero visual */
.hero-visual { position: relative; }
.hero-avatar {
  width: 100%;
  aspect-ratio: 4 / 5;
  background: var(--sage-light);
  border-radius: var(--radius-lg);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
/* Cuando agregues tu foto, el SVG se oculta automáticamente */
.hero-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  border-radius: var(--radius-lg);
}
.hero-avatar svg { width: 65%; opacity: 0.3; }

.hero-badge {
  position: absolute;
  bottom: 1.5rem;
  left: -1.5rem;
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 0.75rem 1.25rem;
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text);
}
.hero-badge span {
  display: block;
  color: var(--muted);
  font-weight: 300;
  font-size: 0.72rem;
  margin-top: 2px;
}

/* =========================================
   SECTIONS — base
   ========================================= */
.section { padding: 5rem 2rem; }
.section-inner { max-width: 1100px; margin: 0 auto; }
.section-white { background: var(--white); }
.section-sage  { background: var(--sage-light); }

.section-label {
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--sage-dark);
  margin-bottom: 0.5rem;
}
.section-title {
  font-family: 'Playfair Display', serif;
  font-size: 2.1rem;
  color: var(--text);
  margin-bottom: 1rem;
  font-weight: 600;
}
.section-sub {
  color: var(--muted);
  font-size: 1rem;
  line-height: 1.7;
  max-width: 520px;
  margin-bottom: 3rem;
  font-weight: 300;
}

/* =========================================
   CURSOS
   ========================================= */
.cursos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 1.25rem;
}
.curso-card {
  background: var(--warm);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 1.75rem;
  transition: transform var(--transition), box-shadow var(--transition);
  cursor: pointer;
}
.curso-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0,0,0,0.07);
}
.curso-icon {
  width: 44px;
  height: 44px;
  border-radius: var(--radius-sm);
  background: var(--sage-light);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.25rem;
  color: var(--sage-dark);
}
.curso-icon svg { width: 22px; height: 22px; }
.curso-tag {
  font-size: 0.7rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--sage-dark);
  margin-bottom: 0.5rem;
}
.curso-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.15rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 0.6rem;
}
.curso-desc {
  font-size: 0.875rem;
  color: var(--muted);
  line-height: 1.65;
  margin-bottom: 1.25rem;
  font-weight: 300;
}
.curso-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.curso-price {
  font-size: 1.05rem;
  font-weight: 500;
  color: var(--sage-dark);
}
.curso-btn {
  background: var(--sage-dark);
  color: var(--white);
  border: none;
  padding: 0.45rem 1.1rem;
  border-radius: 100px;
  font-size: 0.78rem;
  font-family: 'DM Sans', sans-serif;
  cursor: pointer;
  font-weight: 500;
  transition: background var(--transition);
}
.curso-btn:hover { background: var(--sage); }

/* =========================================
   FAQ
   ========================================= */
.faq-list { max-width: 720px; }
.faq-item {
  border-bottom: 1px solid rgba(74,107,78,0.2);
  padding: 1.25rem 0;
}
.faq-q {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  cursor: pointer;
  user-select: none;
}
.faq-q span {
  font-size: 1rem;
  font-weight: 500;
  color: var(--text);
}
.faq-icon {
  width: 26px;
  height: 26px;
  min-width: 26px;
  border-radius: 50%;
  background: var(--sage);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s ease;
}
.faq-icon svg { width: 12px; height: 12px; }
.faq-a {
  font-size: 0.9rem;
  color: var(--muted);
  line-height: 1.75;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s ease, padding-top 0.3s ease;
  font-weight: 300;
}
.faq-item.open .faq-a {
  max-height: 300px;
  padding-top: 0.75rem;
}
.faq-item.open .faq-icon { transform: rotate(45deg); }

/* =========================================
   NEWSLETTER
   ========================================= */
.newsletter-outer {
  max-width: 640px;
  margin: 0 auto;
}
.newsletter-box {
  background: var(--sage-dark);
  border-radius: var(--radius-lg);
  padding: 3.5rem 3rem;
  color: var(--white);
  text-align: center;
}
.newsletter-box p {
  color: rgba(255,255,255,0.75);
  font-size: 0.95rem;
  line-height: 1.7;
  margin-bottom: 2rem;
  font-weight: 300;
}
.newsletter-form {
  display: flex;
  gap: 0.75rem;
  max-width: 420px;
  margin: 0 auto;
}
.newsletter-form input {
  flex: 1;
  padding: 0.75rem 1.25rem;
  border-radius: 100px;
  border: 1px solid rgba(255,255,255,0.25);
  background: rgba(255,255,255,0.12);
  color: var(--white);
  font-size: 0.875rem;
  font-family: 'DM Sans', sans-serif;
  outline: none;
  transition: border-color var(--transition);
}
.newsletter-form input::placeholder { color: rgba(255,255,255,0.45); }
.newsletter-form input:focus { border-color: rgba(255,255,255,0.5); }
.newsletter-form button {
  background: var(--white);
  color: var(--sage-dark);
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 100px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
  font-family: 'DM Sans', sans-serif;
  transition: opacity var(--transition);
}
.newsletter-form button:hover { opacity: 0.88; }
.newsletter-ok {
  display: none;
  margin-top: 1rem;
  font-size: 0.9rem;
  color: rgba(255,255,255,0.85);
}

/* =========================================
   FOOTER
   ========================================= */
footer {
  background: var(--text);
  color: rgba(255,255,255,0.55);
  text-align: center;
  padding: 2.5rem 2rem;
  font-size: 0.82rem;
}
.footer-links {
  display: flex;
  justify-content: center;
  gap: 2rem;
  list-style: none;
  margin-bottom: 1rem;
  flex-wrap: wrap;
}
.footer-links a {
  color: rgba(255,255,255,0.45);
  font-size: 0.8rem;
  transition: color var(--transition);
}
.footer-links a:hover { color: var(--white); }
footer strong { color: var(--white); font-weight: 500; }

/* =========================================
   RESPONSIVE
   ========================================= */
@media (max-width: 768px) {
  .nav-links, .nav-cta { display: none; }
  .nav-hamburger { display: flex; }

  .hero {
    grid-template-columns: 1fr;
    gap: 2.5rem;
    padding: 3rem 1.5rem;
    text-align: center;
  }
  .hero-visual { order: -1; max-width: 260px; margin: 0 auto; }
  .hero-btns { justify-content: center; }
  .hero h1 { font-size: 2rem; }
  .hero-badge { left: 0; bottom: -1rem; }

  .section { padding: 3.5rem 1.5rem; }
  .section-title { font-size: 1.7rem; }

  .newsletter-box { padding: 2.5rem 1.5rem; }
  .newsletter-form { flex-direction: column; }
  .newsletter-form button { width: 100%; }
}

@media (max-width: 480px) {
  .hero h1 { font-size: 1.7rem; }
  .cursos-grid { grid-template-columns: 1fr; }
}
