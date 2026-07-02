<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Book Vidéos — Belin Éducation</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --ink:       #1a1a2e;
    --paper:     #f7f5f0;
    --accent:    #e05a2b;
    --muted:     #8a8a9a;
    --card-bg:   #ffffff;
    --border:    #e8e4dd;

    --niveau-primaire:  #4caf8a;
    --niveau-college:   #5b8fd4;
    --niveau-lycee:     #c45ba0;
    --niveau-multi:     #e09d2b;

    --mat-francais:  #e05a2b;
    --mat-maths:     #5b8fd4;
    --mat-anglais:   #4caf8a;
    --mat-espagnol:  #c45ba0;
    --mat-philo:     #9b59b6;
    --mat-multi:     #e09d2b;
    --mat-lecture:   #e05a2b;

    --yt:   #ff0000;
    --ig:   #c13584;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--paper);
    color: var(--ink);
    min-height: 100vh;
    display: flex;
  }

  /* ── SIDEBAR CV ───────────────────────────────────────────── */
  .cv-sidebar {
    width: 300px;
    flex-shrink: 0;
    background: var(--ink);
    color: #fff;
    padding: 2rem 1.5rem;
    position: sticky;
    top: 0;
    height: 100vh;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }
  .cv-sidebar::-webkit-scrollbar { width: 5px; }
  .cv-sidebar::-webkit-scrollbar-thumb { background: rgba(255,255,255,.15); border-radius: 4px; }

  .cv-logo {
    text-align: center;
    margin-bottom: -.5rem;
  }
  .cv-logo img {
    max-height: 32px;
    max-width: 160px;
    object-fit: contain;
    filter: brightness(0) invert(1);
    opacity: .85;
  }

  .cv-photo-wrap {
    text-align: center;
  }
  .cv-photo {
    width: 110px;
    height: 110px;
    border-radius: 50%;
    object-fit: cover;
    border: 3px solid var(--accent);
    margin: 0 auto .9rem;
    display: block;
    filter: grayscale(15%);
  }
  .cv-name {
    font-family: 'DM Serif Display', serif;
    font-size: 1.3rem;
    text-align: center;
    line-height: 1.25;
  }
  .cv-role {
    text-align: center;
    font-size: .72rem;
    text-transform: uppercase;
    letter-spacing: .1em;
    color: var(--accent);
    margin-top: .25rem;
    font-weight: 600;
  }
  .cv-tagline {
    font-size: .78rem;
    line-height: 1.5;
    color: rgba(255,255,255,.65);
    text-align: center;
    margin-top: .6rem;
  }

  .cv-section {
    border-top: 1px solid rgba(255,255,255,.1);
    padding-top: 1.1rem;
  }
  .cv-section-title {
    font-size: .68rem;
    text-transform: uppercase;
    letter-spacing: .12em;
    color: var(--accent);
    font-weight: 700;
    margin-bottom: .7rem;
  }

  .cv-job {
    margin-bottom: .9rem;
  }
  .cv-job:last-child { margin-bottom: 0; }
  .cv-job-title {
    font-size: .82rem;
    font-weight: 600;
    color: #fff;
    line-height: 1.3;
  }
  .cv-job-meta {
    font-size: .7rem;
    color: rgba(255,255,255,.45);
    margin-top: .15rem;
  }
  .cv-job-desc {
    font-size: .72rem;
    color: rgba(255,255,255,.6);
    margin-top: .35rem;
    line-height: 1.45;
  }

  .cv-skill-group {
    margin-bottom: .7rem;
  }
  .cv-skill-group:last-child { margin-bottom: 0; }
  .cv-skill-label {
    font-size: .68rem;
    color: rgba(255,255,255,.4);
    text-transform: uppercase;
    letter-spacing: .06em;
    margin-bottom: .3rem;
  }
  .cv-skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: .3rem;
  }
  .cv-skill-tag {
    font-size: .68rem;
    padding: .15rem .5rem;
    border-radius: 4px;
    background: rgba(255,255,255,.08);
    color: rgba(255,255,255,.8);
    border: 1px solid rgba(255,255,255,.1);
  }

  .cv-contact {
    font-size: .72rem;
    color: rgba(255,255,255,.55);
    line-height: 1.8;
  }
  .cv-contact a { color: rgba(255,255,255,.75); text-decoration: none; }
  .cv-contact a:hover { color: var(--accent); }

  .cv-edu {
    margin-bottom: .7rem;
  }
  .cv-edu:last-child { margin-bottom: 0; }
  .cv-edu-title {
    font-size: .76rem;
    font-weight: 600;
    color: #fff;
  }
  .cv-edu-meta {
    font-size: .68rem;
    color: rgba(255,255,255,.45);
    margin-top: .1rem;
  }

  /* ── MAIN CONTENT ─────────────────────────────────────────── */
  .main-content {
    flex: 1;
    min-width: 0;
  }

  @media (max-width: 900px) {
    body { flex-direction: column; }
    .cv-sidebar { width: 100%; height: auto; position: relative; }
  }

  /* ── HEADER ───────────────────────────────────────────────── */
  header {
    background: var(--ink);
    color: #fff;
    padding: 3rem 2rem 2.5rem;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  header::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 70% 50%, rgba(224,90,43,.25) 0%, transparent 65%);
    pointer-events: none;
  }
  header .eyebrow {
    font-size: .7rem;
    letter-spacing: .2em;
    text-transform: uppercase;
    color: var(--accent);
    font-weight: 600;
    margin-bottom: .75rem;
  }
  header h1 {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(2rem, 5vw, 3.5rem);
    line-height: 1.1;
    font-weight: 400;
  }
  header h1 em {
    font-style: italic;
    color: var(--accent);
  }
  header p {
    margin-top: .75rem;
    color: rgba(255,255,255,.55);
    font-size: .9rem;
  }
  .stats-row {
    display: flex;
    justify-content: center;
    gap: 2rem;
    margin-top: 2rem;
    flex-wrap: wrap;
  }
  .stat { text-align: center; }
  .stat .n {
    font-family: 'DM Serif Display', serif;
    font-size: 2rem;
    color: #fff;
  }
  .stat .l {
    font-size: .7rem;
    letter-spacing: .12em;
    text-transform: uppercase;
    color: rgba(255,255,255,.4);
  }

  /* ── CONTROLS ─────────────────────────────────────────────── */
  .controls {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(247,245,240,.95);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--border);
    padding: .75rem 1.5rem;
    display: flex;
    flex-wrap: wrap;
    gap: .5rem;
    align-items: center;
  }
  .controls .label {
    font-size: .7rem;
    text-transform: uppercase;
    letter-spacing: .12em;
    color: var(--muted);
    margin-right: .25rem;
    white-space: nowrap;
  }
  .filter-group {
    display: flex;
    flex-wrap: wrap;
    gap: .35rem;
    align-items: center;
  }
  .filter-group + .filter-group {
    padding-left: .75rem;
    border-left: 1px solid var(--border);
  }
  .chip {
    padding: .3rem .75rem;
    border-radius: 999px;
    border: 1.5px solid var(--border);
    background: transparent;
    font-size: .75rem;
    font-family: 'Inter', sans-serif;
    cursor: pointer;
    transition: all .15s;
    color: var(--ink);
    white-space: nowrap;
    font-weight: 500;
  }
  .chip:hover { border-color: var(--accent); color: var(--accent); }
  .chip.active { background: var(--ink); color: #fff; border-color: var(--ink); }

  .search-wrap {
    margin-left: auto;
  }
  #searchInput {
    border: 1.5px solid var(--border);
    border-radius: 999px;
    padding: .3rem 1rem;
    font-size: .8rem;
    font-family: 'Inter', sans-serif;
    background: transparent;
    color: var(--ink);
    outline: none;
    width: 180px;
    transition: border-color .15s;
  }
  #searchInput:focus { border-color: var(--accent); }

  /* ── GRID ─────────────────────────────────────────────────── */
  .grid-wrap {
    max-width: 1400px;
    margin: 0 auto;
    padding: 2rem 1.5rem;
  }
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.25rem;
  }

  /* ── CARD ─────────────────────────────────────────────────── */
  .card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: transform .2s, box-shadow .2s;
  }
  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 32px rgba(0,0,0,.08);
  }

  /* thumbnail zone */
  .thumb {
    position: relative;
    height: 180px;
    background: var(--ink);
    overflow: hidden;
  }
  .thumb img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
  /* Instagram styled placeholder (no public thumbnail API available) */
  .thumb-ig {
    width: 100%;
    height: 100%;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }
  .thumb-ig::before {
    content: '';
    position: absolute;
    inset: -20%;
    background: var(--ig-gradient);
    opacity: .35;
    filter: blur(20px);
  }
  .thumb-ig::after {
    content: '';
    position: absolute;
    inset: 0;
    background:
      repeating-linear-gradient(135deg, rgba(255,255,255,.04) 0 2px, transparent 2px 14px);
  }
  .thumb-ig .ig-icon {
    position: relative;
    z-index: 1;
    width: 52px;
    height: 52px;
    border-radius: 16px;
    background: var(--ig-gradient);
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 8px 24px rgba(0,0,0,.35);
  }
  .thumb-ig .ig-icon svg { width: 26px; height: 26px; }
  .thumb-ig .typo-emoji {
    position: absolute;
    z-index: 1;
    bottom: .65rem;
    right: .75rem;
    font-size: 1.4rem;
    opacity: .55;
  }
  .thumb-yt {
    width: 100%;
    height: 100%;
    position: relative;
  }
  .thumb-yt .play-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(180deg, rgba(0,0,0,0) 50%, rgba(0,0,0,.55) 100%);
  }
  .thumb-yt .play-circle {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: rgba(255,0,0,.92);
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 6px 18px rgba(0,0,0,.4);
    transition: transform .15s;
  }
  .card:hover .thumb-yt .play-circle { transform: scale(1.08); }
  .thumb-yt .play-circle svg { width: 18px; height: 18px; margin-left: 3px; }
  /* colored accent strip */
  .card-accent {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 4px;
  }
  /* platform badge */
  .platform-badge {
    position: absolute;
    top: .75rem; right: .75rem;
    padding: .2rem .6rem;
    border-radius: 999px;
    font-size: .65rem;
    font-weight: 700;
    letter-spacing: .08em;
    text-transform: uppercase;
    display: flex;
    align-items: center;
    gap: .3rem;
    color: #fff;
  }
  .platform-badge.yt  { background: var(--yt); }
  .platform-badge.ig  { background: linear-gradient(135deg,#f09433,#e6683c,#dc2743,#cc2366,#bc1888); }

  /* typology badge */
  .typo-badge {
    position: absolute;
    top: .75rem; left: .75rem;
    padding: .2rem .6rem;
    border-radius: 4px;
    font-size: .65rem;
    font-weight: 600;
    letter-spacing: .06em;
    background: rgba(255,255,255,.15);
    color: rgba(255,255,255,.9);
    backdrop-filter: blur(4px);
    border: 1px solid rgba(255,255,255,.2);
  }

  /* card body */
  .card-body {
    padding: 1rem 1.1rem 1.1rem;
    flex: 1;
    display: flex;
    flex-direction: column;
  }
  .meta-row {
    display: flex;
    gap: .5rem;
    flex-wrap: wrap;
    margin-bottom: .6rem;
  }
  .tag {
    font-size: .65rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: .08em;
    padding: .15rem .5rem;
    border-radius: 4px;
    color: #fff;
  }
  .tag-niveau  { background: var(--niveau-color, #888); }
  .tag-matiere { background: var(--mat-color, #888); }

  .card-title {
    font-size: .88rem;
    font-weight: 500;
    line-height: 1.4;
    color: var(--ink);
    flex: 1;
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .card-date {
    margin-top: .75rem;
    font-size: .7rem;
    color: var(--muted);
  }
  .card-link {
    display: inline-flex;
    align-items: center;
    gap: .4rem;
    margin-top: .75rem;
    padding: .45rem .9rem;
    border-radius: 6px;
    background: var(--ink);
    color: #fff;
    text-decoration: none;
    font-size: .75rem;
    font-weight: 600;
    transition: background .15s;
    align-self: flex-start;
  }
  .card-link:hover { background: var(--accent); }

  /* ── EMPTY STATE ──────────────────────────────────────────── */
  #emptyState {
    display: none;
    text-align: center;
    padding: 4rem 2rem;
    color: var(--muted);
    font-size: .9rem;
    grid-column: 1/-1;
  }
  #emptyState .big { font-size: 3rem; margin-bottom: 1rem; }

  /* ── COUNT ────────────────────────────────────────────────── */
  .result-count {
    font-size: .75rem;
    color: var(--muted);
    margin-bottom: 1rem;
  }

  /* ── FOOTER ───────────────────────────────────────────────── */
  footer {
    text-align: center;
    padding: 2rem;
    font-size: .7rem;
    color: var(--muted);
    border-top: 1px solid var(--border);
    margin-top: 2rem;
  }
</style>
</head>
<body>
<aside class="cv-sidebar">
  <div class="cv-logo" id="cvLogo" style="display:none">
    <img id="cvLogoImg" src="" alt="Logo">
  </div>

  <div class="cv-photo-wrap">
    <img class="cv-photo" id="cvPhoto" src="data:image/jpeg;base64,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" alt="Caroline Taillant">
    <div class="cv-name">Caroline Taillant</div>
    <div class="cv-role">Responsable éditoriale numérique</div>
    <p class="cv-tagline">Spécialiste de l'édition et de la stratégie éditoriale en ligne, au service de la diffusion des savoirs au plus grand nombre.</p>
  </div>

  <div class="cv-section">
    <div class="cv-section-title">Expérience</div>
    <div class="cv-job">
      <div class="cv-job-title">Chef de produit communication digitale</div>
      <div class="cv-job-meta">Belin Éducation · Mars 2022 — Aujourd'hui</div>
      <div class="cv-job-desc">Refonte éditoriale et graphique complète (site, newsletters, réseaux sociaux). Communauté Instagram x3, trafic organique +5 %.</div>
    </div>
  </div>

  <div class="cv-section">
    <div class="cv-section-title">Formation</div>
    <div class="cv-edu">
      <div class="cv-edu-title">Designer et développeur interactif (RNCP II)</div>
      <div class="cv-edu-meta">Gobelins, école de l'image · 2018-2019</div>
    </div>
    <div class="cv-edu">
      <div class="cv-edu-title">Master 2 métiers du livre, option édition</div>
      <div class="cv-edu-meta">Université Nanterre · 2010-2012</div>
    </div>
    <div class="cv-edu">
      <div class="cv-edu-title">Licence de Lettres Modernes</div>
      <div class="cv-edu-meta">Université Sorbonne Nouvelle · 2007-2010</div>
    </div>
  </div>

  <div class="cv-section">
    <div class="cv-section-title">Compétences</div>
    <div class="cv-skill-group">
      <div class="cv-skill-label">Création & code</div>
      <div class="cv-skill-tags">
        <span class="cv-skill-tag">Photoshop</span>
        <span class="cv-skill-tag">Premiere</span>
        <span class="cv-skill-tag">InDesign</span>
        <span class="cv-skill-tag">Canva</span>
        <span class="cv-skill-tag">HTML/CSS</span>
        <span class="cv-skill-tag">PHP</span>
      </div>
    </div>
    <div class="cv-skill-group">
      <div class="cv-skill-label">CMS & CRM</div>
      <div class="cv-skill-tags">
        <span class="cv-skill-tag">WordPress</span>
        <span class="cv-skill-tag">Drupal</span>
        <span class="cv-skill-tag">Brevo</span>
        <span class="cv-skill-tag">Sarbacane</span>
      </div>
    </div>
    <div class="cv-skill-group">
      <div class="cv-skill-label">Réseaux & reporting</div>
      <div class="cv-skill-tags">
        <span class="cv-skill-tag">Meta</span>
        <span class="cv-skill-tag">Hootsuite</span>
        <span class="cv-skill-tag">Agorapulse</span>
        <span class="cv-skill-tag">Looker Studio</span>
        <span class="cv-skill-tag">Trello</span>
      </div>
    </div>
  </div>

  <div class="cv-section">
    <div class="cv-section-title">Contact</div>
    <div class="cv-contact">
      📞 06 70 39 72 14<br>
      ✉️ <a href="mailto:caroline.taillant@zoho.com">caroline.taillant@zoho.com</a><br>
      🔗 <a href="https://www.linkedin.com/in/caroline-taillant/" target="_blank" rel="noopener">LinkedIn</a><br>
      📍 Vincennes (94)
    </div>
  </div>

  <div class="cv-section">
    <div class="cv-section-title">Centres d'intérêt</div>
    <div class="cv-contact">Escrime, théâtre d'impro, Yoga, photographie</div>
  </div>
</aside>

<div class="main-content">

<!-- HEADER -->
<header>
  <h1>Book <em>vidéos</em></h1>
  <p>Toutes les vidéos publiées sur nos réseaux sociaux</p>
  <div class="stats-row">
    <div class="stat"><div class="n" id="statTotal">48</div><div class="l">Vidéos</div></div>
    <div class="stat"><div class="n">39</div><div class="l">Instagram</div></div>
    <div class="stat"><div class="n">9</div><div class="l">YouTube</div></div>
    <div class="stat"><div class="n">7</div><div class="l">Matières</div></div>
  </div>
</header>

<!-- CONTROLS -->
<div class="controls">
  <span class="label">Niveau</span>
  <div class="filter-group" id="niveauFilters">
    <button class="chip active" data-group="niveau" data-val="">Tous</button>
    <button class="chip" data-group="niveau" data-val="Primaire">Primaire</button>
    <button class="chip" data-group="niveau" data-val="Collège">Collège</button>
    <button class="chip" data-group="niveau" data-val="Lycée">Lycée</button>
    <button class="chip" data-group="niveau" data-val="Collège & Lycée">Collège & Lycée</button>
  </div>
  <div class="filter-group" id="matiereFilters">
    <span class="label">Matière</span>
    <button class="chip active" data-group="matiere" data-val="">Toutes</button>
    <button class="chip" data-group="matiere" data-val="Français">Français</button>
    <button class="chip" data-group="matiere" data-val="Maths">Maths</button>
    <button class="chip" data-group="matiere" data-val="Anglais">Anglais</button>
    <button class="chip" data-group="matiere" data-val="Espagnol">Espagnol</button>
    <button class="chip" data-group="matiere" data-val="Philo">Philo</button>
    <button class="chip" data-group="matiere" data-val="Lecture">Lecture</button>
    <button class="chip" data-group="matiere" data-val="Multi">Multi</button>
  </div>
  <div class="filter-group" id="plateforme">
    <span class="label">Plateforme</span>
    <button class="chip active" data-group="platform" data-val="">Toutes</button>
    <button class="chip" data-group="platform" data-val="Instagram">Instagram</button>
    <button class="chip" data-group="platform" data-val="YouTube">YouTube</button>
  </div>
  <div class="search-wrap">
    <input type="text" id="searchInput" placeholder="Rechercher…">
  </div>
</div>

<!-- GRID -->
<div class="grid-wrap">
  <div class="result-count" id="resultCount"></div>
  <div class="grid" id="videoGrid"></div>
  <div id="emptyState">
    <div class="big">🎬</div>
    Aucune vidéo ne correspond à votre sélection.
  </div>
</div>

<footer>
  Belin Éducation · Book vidéos réseaux sociaux
</footer>

<script>
// ════════════════════════════════════════════════════════════════
// 🖼️  IMAGES À PERSONNALISER — modifiable facilement par url
// ════════════════════════════════════════════════════════════════
// Remplace les valeurs ci-dessous par tes propres liens d'images.
// Laisse vide ("") pour garder le visuel par défaut généré automatiquement.
const CUSTOM_IMAGES = {
  // Logo affiché en haut du bandeau CV (gauche)
  logo: "",

  // Photo de profil de Caroline Taillant (déjà extraite du CV par défaut)
  photo_profil: "", // si rempli, remplace la photo extraite du CV

  // Vignettes Instagram (39 vidéos) — Instagram bloque l'accès direct
  // aux miniatures (CORS), donc impossible de les récupérer automatiquement.
  // Ajoute ici une URL d'image hébergée par vidéo, avec le permalien
  // Instagram comme clé exacte (copié depuis la liste DATA ci-dessous).
  instagram_thumbnails: {
    // "https://www.instagram.com/reel/DTdVzyEgbgd/": "URL_IMAGE_ICI",
    // "https://www.instagram.com/reel/DTiY1lnAfOY/": "URL_IMAGE_ICI",
  },
};
// ════════════════════════════════════════════════════════════════

const DATA = [
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Dissert'Master : la méthode ludique pour réussir ton BAC de philo !", date:"2026-01-12", url:"https://www.instagram.com/reel/DTdVzyEgbgd/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Dissert'Master : @france3alsace en parle !", date:"2026-01-15", url:"https://www.instagram.com/reel/DTiY1lnAfOY/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Espagnol", typo:"Trailer",       titre:"Sin noticias de Gurb — Trailer VO", date:"2026-01-22", url:"https://www.instagram.com/reel/DZR8lrtmH6l/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Lev Fraenckel déballe le jeu Dissert'Master #2", date:"2026-01-28", url:"https://www.instagram.com/reel/DUDPPHaAbrR/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Espagnol", typo:"Trailer",       titre:"Entre sombras y sueños — Trailer VO", date:"2026-01-27", url:"https://www.instagram.com/reel/DZhZXpRl7HO/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Trailer",       titre:"The Turn of the Screw — Trailer VO", date:"2026-01-27", url:"https://youtu.be/VMXHMywJa4c?si=FbRoN0TUILAiez2t", platform:"YouTube" },
  { niveau:"Collège & Lycée",matiere:"Multi",    typo:"Webinaire",     titre:"Savoirs, opinions, croyances — par Guillaume Lecointre [Mercredi des Sciences]", date:"2026-01-29", url:"https://youtu.be/9QoSreuBQHo?si=H7DndHaNsofsUqxg", platform:"YouTube" },
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Dissert'Master #4 — Comment jouer ? Lev Fraenckel explique tout !", date:"2026-01-24", url:"https://www.instagram.com/reel/DUQJpXKAToh/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Dissert'Master #5 — Lev Fraenckel choisit une carte « Sujet »", date:"2026-01-28", url:"https://www.instagram.com/reel/DUp8iqGkQWZ/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Dissert'Master #6 — Lev Fraenckel choisit une carte « Citation »", date:"2026-02-16", url:"https://www.instagram.com/reel/DU0Pu53CML9/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Philo",    typo:"Face camera",   titre:"Dissert'Master #7 — Lev Fraenckel choisit une carte « Idée phare »", date:"2026-02-25", url:"https://www.instagram.com/reel/DVLaS23DIfj/", platform:"Instagram" },
  { niveau:"Primaire",       matiere:"Multi",    typo:"Coulisses",     titre:"[Coulisses] Spécimens Primaire en direct du distributeur", date:"2026-03-15", url:"https://www.instagram.com/reel/DV5wm4hgG_t/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 1 : Donner le goût des Maths aux élèves", date:"2026-03-18", url:"https://www.instagram.com/reel/DWTgk3hFVln/", platform:"Instagram" },
  { niveau:"Collège & Lycée",matiere:"Multi",    typo:"Coulisses",     titre:"[Coulisses] Spécimens secondaire en direct de l'imprimeur", date:"2026-03-20", url:"https://www.instagram.com/reel/DWGol8RFG1L/", platform:"Instagram" },
  { niveau:"Primaire",       matiere:"Lecture",  typo:"Face camera",   titre:"Marcel et l'extraordinaire découverte de la grotte de Lascaux : raconté par Pierre Gemme", date:"2026-03-23", url:"https://www.instagram.com/reel/DX6Zelqkbfz/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 2 : Travailler les automatismes", date:"2026-03-31", url:"https://www.instagram.com/reel/DWoTLdBgTLb/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Multi",    typo:"Webinaire",     titre:"Replay webinaire : Deux regards croisés sur l'EVARS", date:"2026-04-03", url:"https://youtu.be/5jmv39On-Cc?si=a55FrpBik0KBa569", platform:"YouTube" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 3 : Multiplus, l'outil clé en main", date:"2026-04-07", url:"https://www.instagram.com/reel/DW_LQhaDl-j/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Motion design", titre:"Manuel Anglais 1re On your marks! — Choix de parcours", date:"2026-05-10", url:"https://www.instagram.com/reel/DYJ2UTIEsfm/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Anglais",  typo:"Face camera",   titre:"Découvrez le manuel On your marks! Anglais 5e en vidéo", date:"2026-04-16", url:"https://www.instagram.com/reel/DXbf89xDJD8/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 4 : Travailler le calcul mental", date:"2026-04-17", url:"https://www.instagram.com/reel/DXWWX8NCaps/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Français", typo:"Face camera",   titre:"Découvrez le manuel Au bonheur des mots Français 5e !", date:"2026-04-17", url:"https://www.instagram.com/reel/DXcF41umg1P/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Français", typo:"Powtoon",       titre:"Extraits de pièces de théâtre avec Au bonheur des mots 5e et Cyrano Éducation", date:"2026-04-22", url:"https://www.instagram.com/reel/DXwGUFWFQYA/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 5 : Accompagner tous les élèves", date:"2026-04-24", url:"https://www.instagram.com/reel/DXoX7-JAnAg/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Anglais",  typo:"Face camera",   titre:"4 défis de rentrée, 4 solutions — autrice du manuel On Your Marks! 5e", date:"2026-04-24", url:"https://youtu.be/BrcbrNNaX30?si=LlUDAIwWm0nXoTEh", platform:"YouTube" },
  { niveau:"Collège",        matiere:"Anglais",  typo:"Motion design", titre:"Sommaire du manuel On your marks! Anglais 5e (motion design)", date:"2026-04-27", url:"https://www.instagram.com/reel/DX_jGjNitX_/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Face camera",   titre:"Manuels On your marks! 2de et 1re : de vrais repères culturels", date:"2026-04-28", url:"https://www.instagram.com/reel/DYWuO11DpQn/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Anglais",  typo:"Face camera",   titre:"[Coulisses] Éditrice des manuels Anglais chez l'imprimeur", date:"2026-04-28", url:"https://www.instagram.com/reel/DW9Pp8Lj__7/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Espagnol", typo:"Motion design", titre:"Découvrez en vidéo le manuel Maravíllate Espagnol 5e", date:"2026-05-05", url:"https://www.instagram.com/reel/DYMbFUplM6b/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Espagnol", typo:"Motion design", titre:"Explorez le manuel-cahier ¡A la aventura! 5e en vidéo", date:"2026-05-05", url:"https://www.instagram.com/reel/DX9lxmAlcM7/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Espagnol", typo:"Motion design", titre:"Maravíllate 5e, le manuel d'espagnol qui donne envie d'apprendre !", date:"2026-05-07", url:"https://www.instagram.com/reel/DYC1IqGBIPt/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Motion design", titre:"Manuel Anglais On your marks 2de — thématiques du manuel", date:"2026-05-07", url:"https://www.instagram.com/reel/DYHRdI8j35q/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 6 : Accompagner l'hétérogénéité", date:"2026-05-12", url:"https://www.instagram.com/reel/DYRkoqrDyIs/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Webinaire",     titre:"Comment appliquer le nouveau programme avec Multiples 5e ?", date:"2026-05-13", url:"https://youtu.be/kGdIBb3of6I?si=b-A4flVDsCeKVCWf", platform:"YouTube" },
  { niveau:"Collège",        matiere:"Maths",    typo:"Face camera",   titre:"Web-série Multiples Maths 5e — épisode 7 : Pourquoi Multiples ?", date:"2026-05-15", url:"https://www.instagram.com/reel/DYecoQukqxr/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Français", typo:"Powtoon",       titre:"Faites lire vos élèves grâce au livret Objectif lecture !", date:"2026-05-15", url:"https://www.instagram.com/reel/DYhBcMslZ3F/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Espagnol", typo:"Motion design", titre:"Thématiques du nouveau manuel Seguimos en contacto Terminale", date:"2026-05-19", url:"https://www.instagram.com/reel/DYxApdUgDm0/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Espagnol", typo:"Motion design", titre:"Thématiques du nouveau manuel Seguimos en contacto 1re", date:"2026-05-19", url:"https://www.instagram.com/reel/DYt5cI4jvSj/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Français", typo:"Tutoriel",      titre:"Tuto Canva avec @la_legerete_des_lettres — personnaliser les fiches pour vos élèves 5e", date:"2026-05-19", url:"https://youtu.be/Ycp05u8ucIk?si=AJJPnHthffqVCa3A", platform:"YouTube" },
  { niveau:"Collège",        matiere:"Français", typo:"Powtoon",       titre:"Pages étude de la langue du manuel Au bonheur des mots 5e", date:"2026-05-26", url:"https://www.instagram.com/reel/DY4Mj-yjDm9/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Espagnol", typo:"Motion design", titre:"Le Juego de escape du manuel Maravíllate Espagnol 5e", date:"2026-05-28", url:"https://www.instagram.com/reel/DZCPI0wDfur/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Trailer",       titre:"The Canterville Ghost — Trailer VO", date:"2026-05-29", url:"https://www.instagram.com/reel/DZw2DgKDvJL/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Anglais",  typo:"Tutoriel",      titre:"Fonctionnalités du workbook numérique enseignant On your marks! 5e", date:"2026-06-01", url:"https://youtu.be/xyRdQ_xdX5Q?si=kgr8xZDx8jnWrFvc", platform:"YouTube" },
  { niveau:"Primaire",       matiere:"Multi",    typo:"Face camera",   titre:"Mon cahier de bien-être — présenté par la co-autrice et l'illustratrice", date:"2026-06-01", url:"https://youtu.be/cEfPeYm-bqM?si=OSRs-J-esGnkmi6W", platform:"YouTube" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Trailer",       titre:"Mrs Dalloway — Trailer VO", date:"2026-06-03", url:"https://www.instagram.com/reel/DZsAkl_hr8A/", platform:"Instagram" },
  { niveau:"Lycée",          matiere:"Anglais",  typo:"Trailer",       titre:"Schachnovelle — Trailer VO", date:"2026-06-03", url:"https://youtu.be/Ooxu2He2B2I?si=_4Hv2SEtkz7R_Atc", platform:"YouTube" },
  { niveau:"Lycée",          matiere:"Espagnol", typo:"Face camera",   titre:"Structure de nos nouveaux manuels Seguimos en contacto !", date:"2026-06-05", url:"https://www.instagram.com/reel/DZXofx9DdyT/", platform:"Instagram" },
  { niveau:"Collège",        matiere:"Multi",    typo:"Coulisses",     titre:"[Coulisses] Spécimens collège en route : visite chez le prestataire", date:"2026-05-01", url:"https://www.instagram.com/reel/DW3_L2IDZvw/", platform:"Instagram" },
];

const NIVEAU_COLORS = {
  "Primaire":       "#4caf8a",
  "Collège":        "#5b8fd4",
  "Lycée":          "#c45ba0",
  "Collège & Lycée":"#e09d2b",
};
const MAT_COLORS = {
  "Français": "#e05a2b",
  "Maths":    "#5b8fd4",
  "Anglais":  "#4caf8a",
  "Espagnol": "#c45ba0",
  "Philo":    "#9b59b6",
  "Lecture":  "#e05a2b",
  "Multi":    "#e09d2b",
};
const TYPO_ICONS = {
  "Face camera":  "🎙️",
  "Motion design":"✨",
  "Webinaire":    "📡",
  "Trailer":      "🎬",
  "Tutoriel":     "🛠️",
  "Coulisses":    "🎥",
  "Powtoon":      "📽️",
};

function getYouTubeId(url) {
  const m = url.match(/(?:youtu\.be\/|v=)([A-Za-z0-9_-]{6,})/);
  return m ? m[1] : null;
}

function fmtDate(d) {
  const [y,m,day] = d.split('-');
  return new Date(y,m-1,day).toLocaleDateString('fr-FR',{day:'numeric',month:'long',year:'numeric'});
}

let activeFilters = { niveau: '', matiere: '', platform: '' };
let searchTerm = '';

function renderCards() {
  const grid = document.getElementById('videoGrid');
  grid.innerHTML = '';

  const filtered = DATA.filter(v => {
    const nOk = !activeFilters.niveau  || v.niveau  === activeFilters.niveau;
    const mOk = !activeFilters.matiere || v.matiere === activeFilters.matiere;
    const pOk = !activeFilters.platform|| v.platform === activeFilters.platform;
    const sOk = !searchTerm || v.titre.toLowerCase().includes(searchTerm) || v.matiere.toLowerCase().includes(searchTerm);
    return nOk && mOk && pOk && sOk;
  });

  document.getElementById('resultCount').textContent =
    filtered.length === DATA.length
      ? `${DATA.length} vidéos`
      : `${filtered.length} vidéo${filtered.length > 1 ? 's' : ''} sur ${DATA.length}`;

  document.getElementById('emptyState').style.display = filtered.length ? 'none' : 'block';

  filtered.forEach(v => {
    const nCol = NIVEAU_COLORS[v.niveau] || '#888';
    const mCol = MAT_COLORS[v.matiere]   || '#888';
    const icon = TYPO_ICONS[v.typo]      || '▶️';
    const isYT = v.platform === 'YouTube';

    const card = document.createElement('div');
    card.className = 'card';

    let thumbHtml;
    if (isYT) {
      const ytId = getYouTubeId(v.url);
      const thumbUrl = ytId ? `https://img.youtube.com/vi/${ytId}/hqdefault.jpg` : '';
      thumbHtml = `
        <div class="thumb-yt">
          ${thumbUrl ? `<img src="${thumbUrl}" alt="${v.titre}" loading="lazy" onerror="this.parentElement.innerHTML='<div class=\\'thumb-ig\\' style=\\'--ig-gradient:${mCol}\\'><div class=\\'ig-icon\\'>▶️</div></div>'">` : ''}
          <div class="play-overlay">
            <div class="play-circle">
              <svg viewBox="0 0 24 24" fill="white"><path d="M8 5v14l11-7z"/></svg>
            </div>
          </div>
        </div>`;
    } else {
      const customThumb = CUSTOM_IMAGES.instagram_thumbnails[v.url];
      if (customThumb) {
        thumbHtml = `
          <div class="thumb-yt">
            <img src="${customThumb}" alt="${v.titre}" loading="lazy">
          </div>`;
      } else {
      thumbHtml = `
        <div class="thumb-ig" style="--ig-gradient:linear-gradient(135deg, ${mCol}, ${nCol})">
          <div class="ig-icon">
            <svg viewBox="0 0 24 24" fill="white"><path d="M12 2.16c3.2 0 3.58.01 4.85.07 1.17.05 1.8.25 2.23.41.56.22.96.48 1.38.9.42.42.68.82.9 1.38.16.43.36 1.06.41 2.23.06 1.27.07 1.65.07 4.85s-.01 3.58-.07 4.85c-.05 1.17-.25 1.8-.41 2.23-.22.56-.48.96-.9 1.38-.42.42-.82.68-1.38.9-.43.16-1.06.36-2.23.41-1.27.06-1.65.07-4.85.07s-3.58-.01-4.85-.07c-1.17-.05-1.8-.25-2.23-.41a3.72 3.72 0 0 1-1.38-.9 3.72 3.72 0 0 1-.9-1.38c-.16-.43-.36-1.06-.41-2.23-.06-1.27-.07-1.65-.07-4.85s.01-3.58.07-4.85c.05-1.17.25-1.8.41-2.23.22-.56.48-.96.9-1.38.42-.42.82-.68 1.38-.9.43-.16 1.06-.36 2.23-.41 1.27-.06 1.65-.07 4.85-.07M12 0C8.74 0 8.33.01 7.05.07 5.78.13 4.9.33 4.14.63c-.79.31-1.46.72-2.13 1.39A5.83 5.83 0 0 0 .62 4.15C.32 4.9.12 5.78.06 7.05.01 8.33 0 8.74 0 12s.01 3.67.07 4.95c.06 1.27.26 2.15.56 2.91.31.79.72 1.46 1.39 2.13.67.67 1.34 1.08 2.13 1.39.76.3 1.64.5 2.91.56C8.33 23.99 8.74 24 12 24s3.67-.01 4.95-.07c1.27-.06 2.15-.26 2.91-.56.79-.31 1.46-.72 2.13-1.39.67-.67 1.08-1.34 1.39-2.13.3-.76.5-1.64.56-2.91.06-1.28.07-1.69.07-4.95s-.01-3.67-.07-4.95c-.06-1.27-.26-2.15-.56-2.91a5.83 5.83 0 0 0-1.39-2.13A5.83 5.83 0 0 0 19.86.63c-.76-.3-1.64-.5-2.91-.56C15.67.01 15.26 0 12 0z"/><path d="M12 5.84A6.16 6.16 0 1 0 18.16 12 6.16 6.16 0 0 0 12 5.84zm0 10.16A4 4 0 1 1 16 12a4 4 0 0 1-4 4zM19.85 5.6a1.44 1.44 0 1 1-1.44-1.44 1.44 1.44 0 0 1 1.44 1.44z"/></svg>
          </div>
          <span class="typo-emoji">${icon}</span>
        </div>`;
      }
    }

    card.innerHTML = `
      <div class="thumb">
        ${thumbHtml}
        <div class="card-accent" style="background:${mCol}"></div>
        <span class="typo-badge">${v.typo}</span>
        <span class="platform-badge ${isYT ? 'yt' : 'ig'}">
          ${isYT ? '▶ YouTube' : '📸 Instagram'}
        </span>
      </div>
      <div class="card-body">
        <div class="meta-row">
          <span class="tag tag-niveau" style="--niveau-color:${nCol}">${v.niveau}</span>
          <span class="tag tag-matiere" style="--mat-color:${mCol}">${v.matiere}</span>
        </div>
        <div class="card-title">${v.titre}</div>
        <div class="card-date">📅 ${fmtDate(v.date)}</div>
        <a href="${v.url}" target="_blank" rel="noopener" class="card-link">
          Voir la vidéo →
        </a>
      </div>
    `;
    grid.appendChild(card);
  });
}

// Filter chips
document.querySelectorAll('.chip').forEach(btn => {
  btn.addEventListener('click', () => {
    const group = btn.dataset.group;
    const val   = btn.dataset.val;
    document.querySelectorAll(`.chip[data-group="${group}"]`).forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    activeFilters[group] = val;
    renderCards();
  });
});

// Search
document.getElementById('searchInput').addEventListener('input', e => {
  searchTerm = e.target.value.toLowerCase().trim();
  renderCards();
});

renderCards();

// Apply CUSTOM_IMAGES overrides (logo + photo de profil)
if (CUSTOM_IMAGES.logo) {
  document.getElementById('cvLogoImg').src = CUSTOM_IMAGES.logo;
  document.getElementById('cvLogo').style.display = 'block';
}
if (CUSTOM_IMAGES.photo_profil) {
  document.getElementById('cvPhoto').src = CUSTOM_IMAGES.photo_profil;
}
</script>
</div> <!-- /.main-content -->
</body>
</html>
