<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nguyen Hoang Minh Thu | Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500;700&family=Fraunces:ital,wght@1,300&display=swap" rel="stylesheet">
<style>
:root {
  --pink: #F4A7B9;
  --pink-soft: #FDE8EE;
  --pink-deep: #E8758E;
  --teal: #7ECAC3;
  --teal-soft: #D6F0EE;
  --teal-deep: #4AABA2;
  --purple: #C3A5D4;
  --purple-soft: #EDE5F5;
  --purple-deep: #9B74B8;
  --gray: #9CA3AF;
  --gray-soft: #F3F4F6;
  --gray-deep: #4B5563;
  --white: #FEFEFE;
  --text: #3D3D3D;
  --text-light: #6B7280;
  --radius: 20px;
  --radius-sm: 12px;
}

* { margin:0; padding:0; box-sizing:border-box; }

html { scroll-behavior: smooth; }

body {
  font-family: 'DM Sans', sans-serif;
  color: var(--text);
  background: var(--white);
  overflow-x: hidden;
}

/* ─── NOISE TEXTURE OVERLAY ─── */
body::before {
  content: '';
  position: fixed; inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none; z-index: 9999; opacity: 0.35;
}

/* ─── NAV ─── */
nav {
  position: fixed; top: 0; width: 100%; z-index: 100;
  background: rgba(254,254,254,0.88);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid rgba(244,167,185,0.25);
  padding: 0 48px;
  display: flex; align-items: center; justify-content: space-between;
  height: 64px;
}
.nav-logo {
  font-family: 'Playfair Display', serif;
  font-size: 1.15rem;
  color: var(--pink-deep);
  letter-spacing: 0.02em;
}
.nav-links {
  display: flex; gap: 36px; list-style: none;
}
.nav-links a {
  font-size: 0.8rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--gray-deep);
  text-decoration: none;
  transition: color 0.2s;
  position: relative;
}
.nav-links a::after {
  content: '';
  position: absolute; bottom: -4px; left: 0; right: 0; height: 2px;
  background: var(--pink-deep);
  transform: scaleX(0); transform-origin: left;
  transition: transform 0.25s;
}
.nav-links a:hover { color: var(--pink-deep); }
.nav-links a:hover::after { transform: scaleX(1); }

/* ─── HERO ─── */
.hero {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  padding: 100px 80px 60px;
  background: linear-gradient(135deg, var(--pink-soft) 0%, var(--white) 50%, var(--teal-soft) 100%);
  position: relative;
  overflow: hidden;
}
.hero::before {
  content: '';
  position: absolute;
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(195,165,212,0.2) 0%, transparent 70%);
  top: -100px; right: -100px;
  border-radius: 50%;
}
.hero-text { position: relative; z-index: 1; }
.hero-eyebrow {
  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--teal-deep);
  font-weight: 500;
  margin-bottom: 16px;
  display: flex; align-items: center; gap: 10px;
}
.hero-eyebrow::before {
  content: '';
  display: inline-block;
  width: 24px; height: 2px;
  background: var(--teal-deep);
}
h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.2rem, 4vw, 3.8rem);
  line-height: 1.2;
  color: var(--text);
  margin-bottom: 12px;
}
h1 span { color: var(--pink-deep); font-style: italic; }
.hero-subtitle {
  font-family: 'Fraunces', serif;
  font-style: italic;
  font-size: 1.25rem;
  color: var(--purple-deep);
  margin-bottom: 24px;
}
.hero-desc {
  font-size: 0.95rem;
  line-height: 1.8;
  color: var(--text-light);
  max-width: 480px;
  margin-bottom: 36px;
}
.hero-chips {
  display: flex; flex-wrap: wrap; gap: 10px;
  margin-bottom: 40px;
}
.chip {
  padding: 6px 16px;
  border-radius: 100px;
  font-size: 0.78rem;
  font-weight: 500;
  letter-spacing: 0.04em;
}
.chip-pink { background: var(--pink-soft); color: var(--pink-deep); }
.chip-teal { background: var(--teal-soft); color: var(--teal-deep); }
.chip-purple { background: var(--purple-soft); color: var(--purple-deep); }
.hero-cta {
  display: inline-flex; align-items: center; gap: 10px;
  background: var(--pink-deep);
  color: white;
  padding: 14px 28px;
  border-radius: 100px;
  font-size: 0.85rem;
  font-weight: 500;
  text-decoration: none;
  letter-spacing: 0.04em;
  transition: all 0.25s;
  box-shadow: 0 8px 24px rgba(232,117,142,0.3);
}
.hero-cta:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgba(232,117,142,0.4);
}

.hero-photo {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}
.photo-frame {
  width: 340px; height: 420px;
  border-radius: 200px 200px 160px 160px;
  overflow: hidden;
  border: 4px solid var(--pink);
  box-shadow: 16px 16px 0 var(--teal-soft), 
              -8px -8px 0 var(--purple-soft);
  position: relative;
}
.photo-frame img {
  width: 100%; height: 100%;
  object-fit: cover;
  object-position: top center;
}
.floating-tag {
  position: absolute;
  background: white;
  border-radius: var(--radius-sm);
  padding: 10px 14px;
  font-size: 0.78rem;
  font-weight: 500;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  display: flex; align-items: center; gap: 8px;
}
.tag-1 { bottom: 60px; left: -20px; color: var(--teal-deep); border-left: 3px solid var(--teal); }
.tag-2 { top: 80px; right: -20px; color: var(--purple-deep); border-left: 3px solid var(--purple); }

/* ─── SECTIONS ─── */
section { padding: 100px 80px; }
.section-eyebrow {
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--pink-deep);
  font-weight: 500;
  margin-bottom: 12px;
  display: flex; align-items: center; gap: 10px;
}
.section-eyebrow::before {
  content: '';
  display: inline-block;
  width: 20px; height: 2px;
  background: var(--pink-deep);
}
h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2rem, 3vw, 2.8rem);
  margin-bottom: 16px;
  color: var(--text);
}
h2 em {
  font-style: italic;
  color: var(--pink-deep);
}
.section-lead {
  font-size: 1rem;
  color: var(--text-light);
  line-height: 1.8;
  max-width: 600px;
  margin-bottom: 60px;
}

/* ─── ABOUT ─── */
#about { background: var(--white); }
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}
.about-facts { display: flex; flex-direction: column; gap: 20px; }
.fact-card {
  background: var(--gray-soft);
  border-radius: var(--radius);
  padding: 24px 28px;
  display: flex; align-items: flex-start; gap: 16px;
  transition: transform 0.2s;
}
.fact-card:hover { transform: translateX(6px); }
.fact-icon {
  width: 40px; height: 40px;
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
}
.fact-icon.pink { background: var(--pink-soft); }
.fact-icon.teal { background: var(--teal-soft); }
.fact-icon.purple { background: var(--purple-soft); }
.fact-label { font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--gray); font-weight: 500; }
.fact-value { font-size: 0.95rem; font-weight: 500; color: var(--text); margin-top: 2px; }

.philosophy-card {
  background: linear-gradient(135deg, var(--pink-soft), var(--purple-soft));
  border-radius: var(--radius);
  padding: 40px;
  position: relative;
  overflow: hidden;
}
.philosophy-card::before {
  content: '"';
  position: absolute;
  font-family: 'Playfair Display', serif;
  font-size: 12rem;
  color: rgba(232,117,142,0.1);
  top: -40px; left: 10px;
  line-height: 1;
}
.philosophy-text {
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: 1.1rem;
  line-height: 1.8;
  color: var(--text);
  position: relative;
  z-index: 1;
}
.philosophy-label {
  margin-top: 20px;
  font-size: 0.8rem;
  color: var(--pink-deep);
  font-weight: 500;
  letter-spacing: 0.08em;
}

/* ─── EXPERIENCES ─── */
#experiences { background: var(--gray-soft); }

.exp-tabs {
  display: flex; gap: 12px; margin-bottom: 48px; flex-wrap: wrap;
}
.exp-tab {
  padding: 10px 22px;
  border-radius: 100px;
  border: 2px solid transparent;
  font-size: 0.82rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  background: white;
  color: var(--gray-deep);
}
.exp-tab.active, .exp-tab:hover {
  background: var(--pink-deep);
  color: white;
  border-color: var(--pink-deep);
}

.exp-panel { display: none; }
.exp-panel.active { display: block; }

.exp-cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
  margin-bottom: 48px;
}
.exp-card {
  background: white;
  border-radius: var(--radius);
  padding: 28px;
  transition: transform 0.2s, box-shadow 0.2s;
}
.exp-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 40px rgba(0,0,0,0.08);
}
.exp-card-header {
  display: flex; align-items: flex-start; gap: 14px;
  margin-bottom: 14px;
}
.exp-dot {
  width: 10px; height: 10px;
  border-radius: 50%;
  margin-top: 6px;
  flex-shrink: 0;
}
.exp-dot.pink { background: var(--pink-deep); }
.exp-dot.teal { background: var(--teal-deep); }
.exp-dot.purple { background: var(--purple-deep); }
.exp-org { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--gray); margin-bottom: 2px; }
.exp-title { font-family: 'Playfair Display', serif; font-size: 1.05rem; color: var(--text); }
.exp-date { font-size: 0.78rem; color: var(--pink-deep); font-weight: 500; margin-bottom: 10px; }
.exp-desc { font-size: 0.88rem; line-height: 1.7; color: var(--text-light); }

/* ─── EXHIBIT (Teaching Gallery) ─── */
.exhibit-section {
  margin-top: 60px;
  background: white;
  border-radius: var(--radius);
  padding: 40px;
}
.exhibit-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.6rem;
  color: var(--text);
  margin-bottom: 8px;
}
.exhibit-subtitle {
  font-size: 0.88rem;
  color: var(--text-light);
  margin-bottom: 32px;
}
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-bottom: 40px;
}
.gallery-item {
  border-radius: var(--radius-sm);
  overflow: hidden;
  aspect-ratio: 4/3;
  position: relative;
  cursor: pointer;
}
.gallery-item img {
  width: 100%; height: 100%;
  object-fit: cover;
  transition: transform 0.4s;
}
.gallery-item:hover img { transform: scale(1.06); }
.gallery-item .overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to top, rgba(232,117,142,0.6), transparent);
  opacity: 0;
  transition: opacity 0.3s;
  display: flex; align-items: flex-end;
  padding: 16px;
  color: white;
  font-size: 0.82rem;
  font-weight: 500;
}
.gallery-item:hover .overlay { opacity: 1; }

.gallery-wide {
  grid-column: span 2;
}

/* ─── MATERIALS / LESSON PLANS ─── */
.materials-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
  margin-top: 32px;
}
.material-card {
  background: var(--gray-soft);
  border-radius: var(--radius-sm);
  padding: 24px;
  text-align: center;
  transition: all 0.2s;
  cursor: pointer;
  border: 2px solid transparent;
  height: 100%;
}
.material-card:hover {
  border-color: var(--pink);
  background: var(--pink-soft);
}
.material-icon { font-size: 2rem; margin-bottom: 12px; }
.material-label { font-size: 0.8rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--gray); margin-bottom: 4px; }
.material-title { font-family: 'Playfair Display', serif; font-size: 1rem; color: var(--text); }

/* ─── Q&A ─── */
#teaching-qa { background: var(--white); }
.qa-section { margin-top: 40px; }
.qa-item {
  border-bottom: 1px solid var(--pink-soft);
  padding: 20px 0;
  cursor: pointer;
}
.qa-question {
  display: flex; justify-content: space-between; align-items: center;
  font-weight: 500;
  font-size: 0.95rem;
  color: var(--text);
}
.qa-toggle {
  width: 28px; height: 28px;
  border-radius: 50%;
  background: var(--pink-soft);
  color: var(--pink-deep);
  display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem;
  transition: all 0.2s;
  flex-shrink: 0;
}
.qa-answer {
  display: none;
  margin-top: 14px;
  font-size: 0.9rem;
  line-height: 1.8;
  color: var(--text-light);
  padding-right: 40px;
}
.qa-item.open .qa-answer { display: block; }
.qa-item.open .qa-toggle {
  background: var(--pink-deep); color: white;
  transform: rotate(45deg);
}

/* ─── RESEARCH ─── */
#research { background: var(--gray-soft); }
.research-hero {
  background: linear-gradient(135deg, var(--purple-soft), var(--teal-soft));
  border-radius: var(--radius);
  padding: 48px;
  margin-bottom: 40px;
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 40px;
  align-items: center;
}
.research-label {
  font-size: 0.72rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--purple-deep);
  font-weight: 500;
  margin-bottom: 12px;
}
.research-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  line-height: 1.4;
  color: var(--text);
  margin-bottom: 16px;
}
.research-uni {
  font-size: 0.82rem;
  color: var(--teal-deep);
  font-weight: 500;
}

.research-photos {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
.research-photo {
  border-radius: var(--radius-sm);
  overflow: hidden;
  aspect-ratio: 4/3;
}
.research-photo img { width: 100%; height: 100%; object-fit: cover; }

/* ─── EXTRACURRICULAR ─── */
#extracurricular { background: white; }
.extra-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}
.extra-card {
  background: white;
  border-radius: var(--radius);
  padding: 32px;
  position: relative;
  overflow: hidden;
  transition: transform 0.2s;
  box-shadow: 0 4px 12px rgba(0,0,0,0.03);
}
.extra-card:hover { transform: translateY(-4px); }
.extra-card-accent {
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 4px;
}
.accent-pink { background: linear-gradient(90deg, var(--pink-deep), var(--purple-deep)); }
.accent-teal { background: linear-gradient(90deg, var(--teal-deep), var(--purple-deep)); }
.accent-purple { background: linear-gradient(90deg, var(--purple-deep), var(--pink-deep)); }
.extra-type { font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.15em; color: var(--gray); margin-bottom: 8px; font-weight: 500; }
.extra-title { font-family: 'Playfair Display', serif; font-size: 1.15rem; margin-bottom: 6px; }
.extra-role { font-size: 0.82rem; color: var(--pink-deep); font-weight: 500; margin-bottom: 14px; }
.extra-desc { font-size: 0.88rem; line-height: 1.75; color: var(--text-light); }

.extra-photo {
  border-radius: var(--radius-sm);
  overflow: hidden;
  margin-top: 20px;
  aspect-ratio: 16/9;
}
.extra-photo img { width: 100%; height: 100%; object-fit: cover; }

/* ─── CERTIFICATES ─── */
#certificates { background: var(--gray-soft); }
.cert-cats {
  display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 40px;
}
.cert-cat {
  padding: 6px 18px;
  border-radius: 100px;
  background: var(--gray-soft);
  font-size: 0.78rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  color: var(--gray-deep);
}
.cert-cat.active { background: var(--teal-deep); color: white; }
.cert-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 20px;
}
.cert-card {
  background: white;
  border-radius: var(--radius-sm);
  padding: 24px;
  border-left: 4px solid var(--teal-deep);
  transition: all 0.2s;
}
.cert-card:hover {
  background: var(--teal-soft);
  transform: translateX(4px);
}
.cert-card.pink { border-color: var(--pink-deep); }
.cert-card.pink:hover { background: var(--pink-soft); }
.cert-card.purple { border-color: var(--purple-deep); }
.cert-card.purple:hover { background: var(--purple-soft); }
.cert-issuer { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--gray); margin-bottom: 6px; }
.cert-name { font-family: 'Playfair Display', serif; font-size: 0.95rem; color: var(--text); margin-bottom: 6px; line-height: 1.4; }
.cert-date { font-size: 0.78rem; color: var(--pink-deep); font-weight: 500; }

/* ─── CONTACT ─── */
#contact {
  background: linear-gradient(135deg, var(--pink-soft) 0%, var(--purple-soft) 50%, var(--teal-soft) 100%);
  text-align: center;
}
.contact-inner { max-width: 560px; margin: 0 auto; }
.contact-form {
  background: white;
  border-radius: var(--radius);
  padding: 48px;
  margin-top: 48px;
  text-align: left;
}
.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
.form-group {
  margin-bottom: 20px;
}
.form-group.full { grid-column: span 2; }
label {
  display: block;
  font-size: 0.78rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--gray-deep);
  margin-bottom: 8px;
}
input, textarea {
  width: 100%;
  padding: 12px 16px;
  border: 2px solid var(--gray-soft);
  border-radius: var(--radius-sm);
  font-family: 'DM Sans', sans-serif;
  font-size: 0.92rem;
  color: var(--text);
  background: var(--gray-soft);
  outline: none;
  transition: border-color 0.2s, background 0.2s;
}
input:focus, textarea:focus {
  border-color: var(--pink);
  background: white;
}
textarea { resize: vertical; min-height: 120px; }
.btn-submit {
  width: 100%;
  padding: 16px;
  background: var(--pink-deep);
  color: white;
  border: none;
  border-radius: 100px;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  letter-spacing: 0.06em;
  transition: all 0.25s;
  box-shadow: 0 8px 24px rgba(232,117,142,0.3);
  margin-top: 8px;
}
.btn-submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgba(232,117,142,0.4);
}

/* ─── LIGHTBOX ─── */
.lightbox {
  display: none;
  position: fixed; inset: 0;
  background: rgba(0,0,0,0.9);
  z-index: 1000;
  align-items: center; justify-content: center;
}
.lightbox.open { display: flex; }
.lightbox img {
  max-width: 90vw; max-height: 90vh;
  border-radius: var(--radius-sm);
  object-fit: contain;
}
.lightbox-close {
  position: absolute; top: 24px; right: 24px;
  color: white; font-size: 2rem;
  cursor: pointer; background: none; border: none;
  line-height: 1;
}

/* ─── FOOTER ─── */
footer {
  background: var(--text);
  color: rgba(255,255,255,0.5);
  text-align: center;
  padding: 32px;
  font-size: 0.82rem;
}
footer span { color: var(--pink); }

/* ─── ANIMATIONS ─── */
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}
.float { animation: float 3s ease-in-out infinite; }

/* ─── RESPONSIVE ─── */
@media (max-width: 768px) {
  .hero { grid-template-columns: 1fr; padding: 120px 24px 60px; }
  .hero-photo { display: none; }
  section { padding: 80px 24px; }
  nav { padding: 0 24px; }
  .nav-links { display: none; }
  .about-grid, .research-hero, .extra-grid, .form-row { grid-template-columns: 1fr; }
  .gallery-wide { grid-column: span 1; }
  .gallery-grid { grid-template-columns: 1fr 1fr; }
  .materials-grid { grid-template-columns: 1fr; }
}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Hoang Minh Thu ✦</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#experiences">Experiences</a></li>
    <li><a href="#teaching-qa">Q&A</a></li>
    <li><a href="#lesson-plans">Lesson Plans</a></li>
    <li><a href="#research">Research</a></li>
    <li><a href="#extracurricular">Extracurricular</a></li>
    <li><a href="#certificates">Certificates</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero" id="top">
  <div class="hero-text">
    <div class="hero-eyebrow">Teaching & Linguistics Portfolio</div>
    <h1>Nguyen Hoang<br><span>Minh Thu</span></h1>
    <div class="hero-subtitle">English Language Educator & Editor</div>
    <p class="hero-desc">
      An English Linguistics and Literature specialist at USSH – VNUHCM, 
      dedicated to language structure, curriculum design, and cross-cultural communication. 
      Bridging theory and interactive practice for levels A2 to B2.
    </p>
    <div class="hero-chips">
      <span class="chip chip-pink">✦ ESL Education</span>
      <span class="chip chip-teal">✦ TED Translation</span>
      <span class="chip chip-purple">✦ Linguistics</span>
      <span class="chip chip-pink">✦ Content Design</span>
    </div>
    <a href="#experiences" class="hero-cta">Explore My Work →</a>
  </div>
  <div class="hero-photo">
    <div class="photo-frame float">
      <img src="image_a7a424.jpg" alt="Nguyen Hoang Minh Thu">
    </div>
    <div class="floating-tag tag-1">Linguist</div>
    <div class="floating-tag tag-2">Educator</div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-eyebrow">Introduction</div>
  <h2>About <em>Me</em></h2>
  <div class="about-grid">
    <div class="about-facts">
      <div class="fact-card">
        <div class="fact-icon pink">🎓</div>
        <div>
          <div class="fact-label">Education</div>
          <div class="fact-value">English Linguistics & Literature<br><small style="color:var(--text-light)">USSH - VNUHCM</small></div>
        </div>
      </div>
      <div class="fact-card">
        <div class="fact-icon teal">🎯</div>
        <div>
          <div class="fact-label">Specialization</div>
          <div class="fact-value">A2 - B2 Framework, Phonetics & Syntax</div>
        </div>
      </div>
      <div class="fact-card">
        <div class="fact-icon purple">✨</div>
        <div>
          <div class="fact-label">Core Themes</div>
          <div class="fact-value">Regenerative Tourism & Media Adaptation</div>
        </div>
      </div>
    </div>
    <div class="philosophy-card">
      <div class="philosophy-text">
        "Language education isn’t just about teaching rigid rulebooks; it’s about constructing a reliable bridge that enables learners to systematically explore, understand, and confidently step into a much broader world."
      </div>
      <div class="philosophy-label">— Teaching Philosophy</div>
    </div>
  </div>
</section>

<!-- EXPERIENCES -->
<section id="experiences">
  <div class="section-eyebrow">Journey</div>
  <h2>Professional <em>Experiences</em></h2>
  <p class="section-lead">A comprehensive view of my milestones across educational environments, language institutions, and communication internships.</p>
  
  <div class="exp-tabs">
    <button class="exp-tab active" onclick="switchTab('teaching', this)">Teaching & Education</button>
    <button class="exp-tab" onclick="switchTab('media', this)">Content & Translation</button>
  </div>

  <!-- Teaching Tab Panel -->
  <div id="panel-teaching" class="exp-panel active">
    <div class="exp-cards">
      <!-- Dong Do Language School -->
      <div class="exp-card">
        <div class="exp-card-header">
          <div class="exp-dot pink"></div>
          <div>
            <div class="exp-org">Dong Do Language School</div>
            <div class="exp-title">English Teacher / Teaching Assistant</div>
          </div>
        </div>
        <div class="exp-date">Ongoing</div>
        <div class="exp-desc">Delivering dynamic communication and core language lessons. Designing contextual grammar activities and structural handouts to maintain a high level of engagement among adolescent and young adult classes.</div>
      </div>

      <!-- Kyna English -->
      <div class="exp-card">
        <div class="exp-card-header">
          <div class="exp-dot teal"></div>
          <div>
            <div class="exp-org">Kyna English</div>
            <div class="exp-title">Online ESL Instructor</div>
          </div>
        </div>
        <div class="exp-date">Past Experience</div>
        <div class="exp-desc">Instructed primary and early secondary students in interactive online classrooms. Specialized in applying visual tools, scaffolding speech, and game-oriented learning loops to develop early verbal confidence.</div>
      </div>

      <!-- Private Tutor -->
      <div class="exp-card">
        <div class="exp-card-header">
          <div class="exp-dot purple"></div>
          <div>
            <div class="exp-org">Independent</div>
            <div class="exp-title">Private English Tutor</div>
          </div>
        </div>
        <div class="exp-date">Freelance</div>
        <div class="exp-desc">Providing highly tailored curriculum design for individuals targeting the A2-B2 scope. Successfully helping students systematically overcome language blocks using targeted communicative practice.</div>
      </div>
    </div>
  </div>

  <!-- Content & Translation Tab Panel -->
  <div id="panel-media" class="exp-panel">
    <div class="exp-cards">
      <div class="exp-card">
        <div class="exp-card-header">
          <div class="exp-dot pink"></div>
          <div>
            <div class="exp-org">iae GLOBAL Vietnam</div>
            <div class="exp-title">Communications & Content Creation Intern</div>
          </div>
        </div>
        <div class="exp-date">Past Experience</div>
        <div class="exp-desc">Designed strategic social media content focused on elevating student engagement. Developed creative writing strategies and analyzed community interaction metrics to scale organic reach.</div>
      </div>
      <div class="exp-card">
        <div class="exp-card-header">
          <div class="exp-dot teal"></div>
          <div>
            <div class="exp-org">TED Talks Open Translation</div>
            <div class="exp-title">Language Editor & Translator</div>
          </div>
        </div>
        <div class="exp-date">Freelance</div>
        <div class="exp-desc">Translating and editing educational global subtitles. Specializing in localization accuracy, semantic clarity, and cross-cultural subtitle adaptation for media materials.</div>
      </div>
    </div>
  </div>

  <!-- EXHIBIT (Teaching Gallery) -->
  <div class="exhibit-section">
    <div class="exhibit-title">Teaching Gallery</div>
    <div class="exhibit-subtitle">A glimpse into my classroom environment and interactive activities.</div>
    
    <div class="gallery-grid">
      <div class="gallery-item" onclick="openLightbox('image (6).jpg')">
        <img src="image (6).jpg" alt="Classroom Activity">
        <div class="overlay">Group Discussion</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (8).jpg')">
        <img src="image (8).jpg" alt="Classroom Activity">
        <div class="overlay">Student Engagement</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (9).jpg')">
        <img src="image (9).jpg" alt="Classroom Activity">
        <div class="overlay">Interactive Learning</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image - Copy.jpg')">
        <img src="image - Copy.jpg" alt="Classroom Activity">
        <div class="overlay">Collaborative Task</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (11).jpg')">
        <img src="image (11).jpg" alt="Classroom Activity">
        <div class="overlay">Grammar Workshop</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (12).jpg')">
        <img src="image (12).jpg" alt="Classroom Activity">
        <div class="overlay">Peer Review</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (14).jpg')">
        <img src="image (14).jpg" alt="Classroom Activity">
        <div class="overlay">Presentation Skills</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (15).jpg')">
        <img src="image (15).jpg" alt="Classroom Activity">
        <div class="overlay">Active Listening</div>
      </div>
      <div class="gallery-item gallery-wide" onclick="openLightbox('image (18).jpg')">
        <img src="image (18).jpg" alt="Classroom Activity">
        <div class="overlay">Project Based Learning</div>
      </div>
      <div class="gallery-item" onclick="openLightbox('image (20).jpg')">
        <img src="image (20).jpg" alt="Classroom Activity">
        <div class="overlay">Classroom Dynamics</div>
      </div>
    </div>
  </div>
</section>

<!-- TEACHING Q&A -->
<section id="teaching-qa">
  <div class="section-eyebrow">Insights</div>
  <h2>Teaching <em>Q&A</em></h2>
  <p class="section-lead">Curious about my classroom approach and methodology? Here are a few common questions regarding how I design and deliver my English lessons.</p>

  <div class="qa-section">
    <div class="qa-item" onclick="toggleQA(this)">
      <div class="qa-question">What is your general approach to teaching English? <span class="qa-toggle">+</span></div>
      <div class="qa-answer">I specialize in guiding learners specifically between the A2 and B2 proficiency levels. My instructional methodology blends the PPP (Presentation, Practice, Production) framework with Task-Based Learning. This balance ensures students not only grasp the mechanical rules of the language but are also empowered to confidently apply them in real-world communicative scenarios.</div>
    </div>
    <div class="qa-item" onclick="toggleQA(this)">
      <div class="qa-question">How do you maintain high student engagement? <span class="qa-toggle">+</span></div>
      <div class="qa-answer">I am a strong advocate for interactive, game-based learning. To make grammar and vocabulary practice dynamic, I regularly design customized activities such as "Main Idea Race," "Secret Box," and "Noughts and Crosses." These turn standard exercises into collaborative challenges that encourage peer interaction and keep the classroom energy high.</div>
    </div>
    <div class="qa-item" onclick="toggleQA(this)">
      <div class="qa-question">How do you develop and design your teaching materials? <span class="qa-toggle">+</span></div>
      <div class="qa-answer">Accessibility and clarity are my top priorities. I frequently utilize tools like WPS Office to create structured, easy-to-follow handouts, ensuring that my materials are clear and well-organized. When designing visual teaching aids, I intentionally simplify the graphics—removing extraneous details like decorative icons or arbitrary percentages—so the students' attention remains strictly focused on the target learning objectives.</div>
    </div>
    <div class="qa-item" onclick="toggleQA(this)">
      <div class="qa-question">How do you structure the introduction of new grammar concepts? <span class="qa-toggle">+</span></div>
      <div class="qa-answer">Careful scaffolding is absolutely crucial to my lesson planning. I rigorously sequence my materials to align perfectly with the students' current knowledge base. For instance, I carefully edit my presentation scripts to remove any vocabulary or concepts that haven't been formally taught yet (such as unintroduced frequencies or complex tenses). This strict pedagogical sequencing prevents learners from feeling overwhelmed and builds their confidence step-by-step.</div>
    </div>
  </div>
</section>

<!-- LESSON PLANS -->
<section id="lesson-plans" style="background: var(--white);">
  <div class="section-eyebrow">Curriculum Design</div>
  <h2>Lesson <em>Plans</em></h2>
  <p class="section-lead">A collection of my customized lesson plans tailored for various age groups and proficiency levels, from young learners to adults. Click on any card to view the full document.</p>
  
  <div class="materials-grid">
    <!-- Lesson Plan 1 -->
    <a href="24 - 2521NVA101.1L01 - NGUYỄN HOÀNG MINH THƯ - 2357011121 (1).pdf" target="_blank" style="text-decoration: none;">
      <div class="material-card">
        <div class="material-icon">📱</div>
        <div class="material-label">B1 • Adults (Ages 20-25)</div>
        <div class="material-title">The Art of Technology</div>
        <p style="font-size: 0.85rem; color: var(--text-light); margin-top: 12px; line-height: 1.6;">
          A reading and vocabulary lesson focusing on identifying paraphrases, drawing conclusions, and discussing technology upcycling.
        </p>
      </div>
    </a>

    <!-- Lesson Plan 2 -->
    <a href="REVISED TEYL - FINAL LESSON PLAN - GROUP 4 (1).pdf" target="_blank" style="text-decoration: none;">
      <div class="material-card">
        <div class="material-icon">🧹</div>
        <div class="material-label">Pre-Int • Kids (Ages 8-10)</div>
        <div class="material-title">Chores & Helping Out</div>
        <p style="font-size: 0.85rem; color: var(--text-light); margin-top: 12px; line-height: 1.6;">
          An interactive, TPR-based lesson teaching young learners household chores and adverbs of frequency using gamified activities.
        </p>
      </div>
    </a>

    <!-- Lesson Plan 3 -->
    <a href="[GROUP 6] LESSON PLAN (MID).pdf" target="_blank" style="text-decoration: none;">
      <div class="material-card">
        <div class="material-icon">✈️</div>
        <div class="material-label">A2 • Teens (Ages 12-14)</div>
        <div class="material-title">Tourism: Holiday Blog</div>
        <p style="font-size: 0.85rem; color: var(--text-light); margin-top: 12px; line-height: 1.6;">
          Guides secondary students through using travel vocabulary and varying tenses to write an informal, engaging blog post.
        </p>
      </div>
    </a>
  </div>
</section>

<!-- RESEARCH -->
<section id="research">
  <div class="section-eyebrow">Academic Focus</div>
  <h2>Research <em>Experience</em></h2>
  <p class="section-lead">As an English Linguistics and Literature student at USSH – VNUHCM, my academic journey involves deep exploration into language structures, cultural impacts, and evidence-based teaching methodologies.</p>

  <div class="research-hero">
    <div>
      <div class="research-label">Thesis Defense</div>
      <div class="research-title">Undergraduate Research</div>
      <div class="research-uni">USSH – VNUHCM</div>
      <p style="font-size: 0.9rem; color: var(--text); margin-top: 16px; line-height: 1.6; max-width: 400px;">
        Successfully presenting and defending my academic research. This process strengthened my analytical skills, theoretical foundation in linguistics, and shaped my pedagogical approach to language education.
      </p>
    </div>
  </div>

  <div class="research-photos">
    <!-- Defense Day Photo -->
    <div class="research-photo">
      <img src="image_9daea3.jpg" alt="Research Defense Day">
    </div>
    
    <!-- Aesthetic Placement Placeholder -->
    <div class="research-photo" style="background: white; border: 2px dashed var(--purple-soft); display: flex; align-items: center; justify-content: center; text-align: center; padding: 20px;">
      <span style="color: var(--purple-deep); font-size: 0.85rem; font-weight: 500; letter-spacing: 0.05em;">
        More research highlights<br>coming soon ✦
      </span>
    </div>
  </div>
</section>

<!-- EXTRACURRICULAR -->
<section id="extracurricular">
  <div class="section-eyebrow">Engagement</div>
  <h2>Extracurricular <em>Involvement</em></h2>
  <p class="section-lead">Actively exploring global dynamics, cultural leadership networks, and social impact projects.</p>
  <div class="extra-grid">
    <div class="extra-card">
      <div class="extra-card-accent accent-pink"></div>
      <div class="extra-type">Cultural Coordinator</div>
      <div class="extra-title">International Exchange Delegation</div>
      <div class="extra-role">Hong Kong Delegation Liaison</div>
      <div class="extra-desc">Coordinated airport logistics, facilitated intercultural exchange workshops, and guided international delegates through historical and cultural landmark tours across Ho Chi Minh City.</div>
    </div>
    <div class="extra-card">
      <div class="extra-card-accent accent-teal"></div>
      <div class="extra-type">Social Project</div>
      <div class="extra-title">High School Exam Support Network</div>
      <div class="extra-role">Community Volunteer</div>
      <div class="extra-desc">Participated in regional volunteer support operations, distributing supplies and cultivating motivational environments for high school students sitting for graduation milestones.</div>
    </div>
  </div>
</section>

<!-- CERTIFICATES -->
<section id="certificates">
  <div class="section-eyebrow">Credentials</div>
  <h2>Honors & <em>Certificates</em></h2>
  <p class="section-lead">A record of validation metrics across pedagogical skillsets, language capabilities, and specialized academic pursuits.</p>
  
  <div class="cert-cats">
    <span class="cert-cat active" onclick="filterCerts('all', this)">All Credentials</span>
    <span class="cert-cat" onclick="filterCerts('pedagogy', this)">Teaching Skills</span>
    <span class="cert-cat" onclick="filterCerts('academic', this)">Academic & Language</span>
  </div>

  <div class="cert-grid">
    <div class="cert-card teal" data-cat="pedagogy">
      <div class="cert-issuer">Cambridge English</div>
      <div class="cert-name">TKT (Teaching Knowledge Test) Modules</div>
      <div class="cert-date">Verified</div>
    </div>
    <div class="cert-card pink" data-cat="academic">
      <div class="cert-issuer">IELTS Academic</div>
      <div class="cert-name">C1 Level Band Score Validation</div>
      <div class="cert-date">Verified</div>
    </div>
    <div class="cert-card purple" data-cat="academic">
      <div class="cert-issuer">USSH Faculty</div>
      <div class="cert-name">Academic Excellence Merit Scholarship</div>
      <div class="cert-date">Awarded</div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-inner">
    <div class="section-eyebrow" style="justify-content: center;">Connection</div>
    <h2>Let's <em>Connect</em></h2>
    <p style="font-size: 0.95rem; color: var(--text-light); line-height: 1.8;">
      Open to collaboration opportunities in ESL education, curricular planning, structural editing, and research initiatives.
    </p>
    
    <div class="contact-form">
      <form onsubmit="event.preventDefault(); handleSubmit();">
        <div class="form-row">
          <div class="form-group">
            <label>Name</label>
            <input type="text" required placeholder="Your name">
          </div>
          <div class="form-group">
            <label>Email</label>
            <input type="email" required placeholder="hello@email.com">
          </div>
        </div>
        <div class="form-group full">
          <label>Message</label>
          <textarea required placeholder="How can we collaborate?"></textarea>
        </div>
        <button type="submit" class="btn-submit">Send Message ✦</button>
      </form>
    </div>

    <div class="contact-links" style="margin-top: 32px; display: flex; justify-content: center; gap: 24px;">
      <a href="mailto:nhmthu.work@gmail.com" style="color: var(--pink-deep); text-decoration: none; font-size: 0.9rem; font-weight: 500;">✉ nhmthu.work@gmail.com</a>
      <a href="https://linkedin.com" target="_blank" style="color: var(--pink-deep); text-decoration: none; font-size: 0.9rem; font-weight: 500;">🗂 LinkedIn Profile</a>
    </div>
  </div>
</section>

<!-- LIGHTBOX -->
<div id="lightbox" class="lightbox" onclick="closeLightbox()">
  <button class="lightbox-close" onclick="closeLightbox()">&times;</button>
  <img id="lightbox-img" src="" alt="Enlarged gallery capture" onclick="event.stopPropagation()">
</div>

<!-- FOOTER -->
<footer>
  <p>&copy; 2026 Nguyen Hoang Minh Thu. Built with <span>✦</span> for meaningful education.</p>
</footer>

<!-- INTERACTIVE SCRIPTS -->
<script>
// Experience Tab Panel Switcher
function switchTab(tabId, btn) {
  document.querySelectorAll('.exp-panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.exp-tab').forEach(b => b.classList.remove('active'));
  
  document.getElementById('panel-' + tabId).classList.add('active');
  btn.classList.add('active');
}

// Q&A accordion
function toggleQA(el) {
  el.classList.toggle('open');
}

// Certificate filter
function filterCerts(cat, btn) {
  document.querySelectorAll('.cert-cat').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.cert-card').forEach(card => {
    if (cat === 'all' || card.dataset.cat === cat) {
      card.style.display = 'block';
    } else {
      card.style.display = 'none';
    }
  });
}

// Gallery Lightbox
function openLightbox(src) {
  document.getElementById('lightbox-img').src = src;
  document.getElementById('lightbox').classList.add('open');
}
function closeLightbox() {
  document.getElementById('lightbox').classList.remove('open');
}
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') closeLightbox();
});

// Form submission script
function handleSubmit() {
  alert('Thank you for your message! I will get back to you soon. ✦');
}
</script>

</body>
</html>
