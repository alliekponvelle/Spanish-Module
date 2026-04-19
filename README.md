<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 36 - Digital Marketing en Espanol | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero { background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92)); color: #fff; border-radius: 8px; padding: 34px; box-shadow: var(--shadow); position: relative; overflow: hidden; }
    .hero:after { content: ""; position: absolute; right: -78px; top: -82px; width: 260px; height: 260px; border: 2px solid rgba(217, 164, 65, 0.36); transform: rotate(20deg); }
    .eyebrow { display: inline-flex; background: rgba(217, 164, 65, 0.18); border: 1px solid rgba(217, 164, 65, 0.45); color: #ffe3a0; border-radius: 8px; padding: 7px 11px; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 920px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 900px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .copy-button { appearance: none; border: 0; border-radius: 8px; background: var(--gold); color: #241332; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-family: inherit; font-size: 14px; font-weight: 900; line-height: 1; min-height: 42px; padding: 12px 14px; text-decoration: none; }
    .quick-links a:hover, .copy-button:hover { background: #f1c761; }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card { background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.18); border-radius: 8px; padding: 18px; min-height: 126px; }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section { margin-top: 24px; background: rgba(255, 255, 255, 0.88); border: 1px solid var(--line); border-radius: 8px; padding: 28px; box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08); }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 900px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number { width: 64px; height: 64px; border-radius: 8px; background: linear-gradient(135deg, var(--violet), var(--rose)); color: #fff; display: grid; place-items: center; font-size: 24px; font-weight: 900; box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22); }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    .warning { border-left-color: var(--rose); background: #fff0f5; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); margin-top: 14px; }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
    }
  </style>
</head>
<body>
  <main class="page">
    <section class="hero">
      <span class="eyebrow">Module 36</span>
      <h1>Digital Marketing en Español</h1>
      <p class="subtitle">Build, grow, and monetize for Spanish-speaking audiences with cultural fluency, trust, and Spanish-first offers.</p>
      <nav class="quick-links" aria-label="Quick links">
        <a href="#lessons">Lessons</a>
        <a href="#launch-plan">30-Day Plan</a>
        <a href="#copy-tools">Copy Tools</a>
        <a href="#resources">Resource Links</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>Market Size</strong>Spanish now reaches 635M+ total speakers worldwide, including about 520M native speakers.</div>
        <div class="hero-card"><strong>Opportunity</strong>Business, finance, faith, beauty, health, immigration, and creator education in Spanish remain underserved.</div>
        <div class="hero-card"><strong>Rule</strong>Translation is not enough. Win with confianza, culture, community, and a Spanish-first product path.</div>
      </div>
    </section>

    <section class="section" id="overview">
      <h2>Module Overview</h2>
      <p class="section-intro">The Spanish-speaking digital market is huge, loyal, and still underbuilt in many profitable niches. This module shows you how to choose a Spanish-language niche, create culturally fluent content, build an email list, monetize through products and courses, run ads, collaborate, and scale.</p>
      <div class="callout warning">Important correction: the United States has 62M+ Hispanic/Latino residents according to Census profile data, but not every Hispanic resident is a Spanish speaker. Build for language, culture, and audience behavior, not assumptions.</div>
    </section>

    <section class="section" id="lessons">
      <h2>Lessons</h2>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. Market opportunity</a>
        <a class="lesson-link" href="#lesson-2">2. Platform strategy</a>
        <a class="lesson-link" href="#lesson-3">3. Choosing your niche</a>
        <a class="lesson-link" href="#lesson-4">4. Cultural content strategy</a>
        <a class="lesson-link" href="#lesson-5">5. Email list in Spanish</a>
        <a class="lesson-link" href="#lesson-6">6. Monetization strategies</a>
        <a class="lesson-link" href="#lesson-7">7. Spanish SEO</a>
        <a class="lesson-link" href="#lesson-8">8. Spanish-language ads</a>
        <a class="lesson-link" href="#lesson-9">9. Community and trust</a>
        <a class="lesson-link" href="#lesson-10">10. Products that sell</a>
        <a class="lesson-link" href="#lesson-11">11. Collaborations</a>
        <a class="lesson-link" href="#lesson-12">12. Scaling</a>
        <a class="lesson-link" href="#lesson-13">13. Legal and tax basics</a>
        <a class="lesson-link" href="#launch-plan">14. 30-Day launch plan</a>
      </div>

      <article class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lessons">1</a></div>
        <div>
          <h3>The Spanish-Language Market Opportunity</h3>
          <p>Spanish is not a small niche. It is a global market with enormous cultural, economic, and digital influence. The opportunity is strongest where demand is high and Spanish-first education is still thin.</p>
          <ul>
            <li>Instituto Cervantes' 2025 report places Spanish at 635M+ total speakers worldwide and about 520M native speakers.</li>
            <li>U.S. Census profile data shows 62M+ Hispanic/Latino residents in the United States.</li>
            <li>UGA Selig Center reported Hispanic buying power at $1.9T in 2020, with long-term growth continuing.</li>
            <li>Spanish-first business, finance, creator education, health, faith, and immigration content remains less saturated than English.</li>
          </ul>
          <div class="callout">The gap: many Spanish-speaking audiences are not looking for translated English content. They want trusted creators who understand the language, culture, region, family context, and lived experience.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lessons">2</a></div>
        <div>
          <h3>Platform Strategy for Spanish-Language Content</h3>
          <p>Spanish content can work on every major platform, but each platform rewards a different type of trust-building.</p>
          <table>
            <thead><tr><th>Platform</th><th>Spanish-Language Opportunity</th><th>Best Formats</th></tr></thead>
            <tbody>
              <tr><td>TikTok en Español</td><td>Discovery engine for finance, business, comedy, beauty, faith, and lifestyle.</td><td>Talking-head education, storytime, before/after, day-in-the-life.</td></tr>
              <tr><td>YouTube en Español</td><td>Strong for long-form trust, search, tutorials, health, cooking, faith, and business.</td><td>Guides, series, interviews, tutorials, webinars.</td></tr>
              <tr><td>Instagram para Latinos</td><td>Reels plus carousels for saves and community building.</td><td>Reels, carousels, Stories, polls, Q&A, Lives.</td></tr>
              <tr><td>Facebook Groups</td><td>Deep community for finance, immigration, parenting, religion, and local business.</td><td>Lives, group posts, challenges, discussion threads.</td></tr>
              <tr><td>Pinterest en Español</td><td>Lower Spanish keyword competition for beauty, recipes, home, printables, and faith.</td><td>Infographics, templates, pins, step-by-step visuals.</td></tr>
              <tr><td>Podcasts en Español</td><td>Growing loyalty channel for entrepreneurship, faith, relationships, and mental health.</td><td>Solo teaching, interviews, devotional/audio series.</td></tr>
            </tbody>
          </table>
          <div class="callout warning">Do not split your language strategy casually. Separate accounts create cleaner algorithm signals. Spanglish can work beautifully for U.S. Latino audiences, but it should be intentional.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lessons">3</a></div>
        <div>
          <h3>Choosing Your Niche in the Spanish Market</h3>
          <p>The best niches solve urgent problems in Spanish with cultural understanding. A great Spanish-language niche has need, trust potential, and a monetization path.</p>
          <table>
            <thead><tr><th>Niche</th><th>Why It Works</th><th>Content Type</th></tr></thead>
            <tbody>
              <tr><td>Finanzas Personales</td><td>Huge need for budgeting, credit, investing, and debt education.</td><td>Education, templates, coaching, courses.</td></tr>
              <tr><td>Negocios en Línea</td><td>Entrepreneurship is culturally valued and highly searched.</td><td>Business models, side hustles, digital products.</td></tr>
              <tr><td>Fe y Espiritualidad</td><td>Faith creates daily content habits and loyal community.</td><td>Devotionals, Bible study, prayer, testimony.</td></tr>
              <tr><td>Salud y Bienestar</td><td>Physical and mental health content is underserved in Spanish.</td><td>Workouts, nutrition, healing, therapy-friendly content.</td></tr>
              <tr><td>Belleza y Moda</td><td>Latina beauty buyers are active, loyal, and product-aware.</td><td>Tutorials, reviews, routines, affiliate content.</td></tr>
              <tr><td>Inmigración y Leyes</td><td>High need, high trust, high responsibility.</td><td>Non-legal education, resources, Q&A, referrals.</td></tr>
              <tr><td>Bienes Raíces</td><td>Spanish real estate education is still scarce.</td><td>Buying guides, credit prep, investing explainers.</td></tr>
            </tbody>
          </table>
          <div class="callout">Niche filter: Can you serve this audience authentically? Can you explain the problem clearly in Spanish? Is there a product, affiliate, course, coaching, or community path?</div>
        </div>
      </article>

      <article class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lessons">4</a></div>
        <div>
          <h3>Content Creation Strategy - Speaking to the Culture</h3>
          <p>Language is the entry point. Culture is the conversion engine. Spanish-language marketing works when it reflects trust, family, pride, respect, community, and heart language.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Cultural Values</span>
              <ul>
                <li>Familismo: connect outcomes to family, legacy, and stability.</li>
                <li>Confianza: show your face, your story, and your consistency.</li>
                <li>Respeto: teach clearly without talking down to people.</li>
                <li>Comunidad: build together, celebrate wins, answer comments.</li>
                <li>Orgullo: honor identity, heritage, and lived experience.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Formats That Win</span>
              <ul>
                <li>Cuentame tu historia: personal transformation stories.</li>
                <li>Paso a paso: tutorials with numbered steps.</li>
                <li>Mitos y realidades: debunking community myths.</li>
                <li>Preguntas y respuestas: trust-building Q&A.</li>
                <li>Historias de exito: community wins and testimonials.</li>
              </ul>
            </div>
          </div>
          <div class="callout">Regional vocabulary matters. Mexican Spanish, Caribbean Spanish, Spain Spanish, and Spanglish communities do not always use the same words or tone.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lessons">5</a></div>
        <div>
          <h3>Building an Email List in Spanish</h3>
          <p>Your email list is your owned relationship. In Spanish markets, loyalty compounds when your emails feel warm, useful, and personal.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Lead Magnet Ideas</span>
              <ul>
                <li>Las 5 formas de ganar dinero online sin inversión.</li>
                <li>Guía gratis: cómo crear tu primer negocio digital en 30 días.</li>
                <li>El presupuesto que cambió mi vida.</li>
                <li>Vocabulario de inversión: 50 términos que debes saber.</li>
                <li>Devotional PDF, recipe ebook, parenting checklist, or planner.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Welcome Sequence</span>
              <ol>
                <li>Deliver the lead magnet and introduce yourself.</li>
                <li>Share your origin story.</li>
                <li>Send your best free resource.</li>
                <li>Share a community win or testimonial.</li>
                <li>Introduce the paid offer or next step.</li>
              </ol>
            </div>
          </div>
          <div class="callout">Write with warmth: "Hola [nombre]," "Querida comunidad," "Haz clic aquí," "Descarga tu guía gratis." Match formality to your niche.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lessons">6</a></div>
        <div>
          <h3>Monetization Strategies for Spanish-Language Creators</h3>
          <p>Spanish-speaking audiences buy digital products, courses, coaching, memberships, books, and affiliate offers when the creator has earned trust and the product solves a real problem.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Offer Types</span>
              <ul>
                <li>Digital products: ebooks, guides, planners, templates, devotionals.</li>
                <li>Cursos en línea: business, cooking, fitness, faith, marketing, beauty.</li>
                <li>Afiliados: Amazon, Hotmart, banking, insurance, creator tools.</li>
                <li>Patrocinios: Spanish-language brand deals and sponsored content.</li>
                <li>Membresías: Skool, Patreon, private groups, paid communities.</li>
                <li>Coaching: personal finance, business, health, relationships, faith.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Hotmart Fit</span>
              <p>Hotmart is a major digital-product platform in Latin America, with product hosting, payments, affiliate infrastructure, and global sales support. It is especially useful for Spanish and Portuguese course sellers.</p>
            </div>
          </div>
          <div class="callout warning">Do not underprice just because the product is in Spanish. Price based on transformation, audience economics, support level, and comparable outcomes.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lessons">7</a></div>
        <div>
          <h3>SEO and Discoverability in Spanish</h3>
          <p>Spanish SEO often has lower competition than English, but you need to research how the audience actually searches by country and dialect.</p>
          <ul>
            <li><strong>YouTube:</strong> use Spanish autocomplete, VidIQ, TubeBuddy, and bilingual tags when relevant.</li>
            <li><strong>Blog:</strong> target long-tail keywords like "cómo invertir con poco dinero" instead of only broad terms.</li>
            <li><strong>TikTok/Instagram:</strong> combine niche hashtags with broader cultural and language hashtags.</li>
            <li><strong>Pinterest:</strong> use Spanish titles plus bilingual keywords when your buyer may search both ways.</li>
          </ul>
          <table>
            <thead><tr><th>Niche</th><th>Spanish Hashtag Ideas</th></tr></thead>
            <tbody>
              <tr><td>Finance</td><td>#finanzaspersonales #dinero #libertadfinanciera #presupuesto</td></tr>
              <tr><td>Faith</td><td>#fe #dios #biblia #vidacristiana #oracion</td></tr>
              <tr><td>Beauty</td><td>#belleza #maquillaje #latinas #rutina</td></tr>
              <tr><td>Business</td><td>#emprendimiento #negociosonline #trabajodesdecasa #ingresoextra</td></tr>
              <tr><td>Community</td><td>#latinos #hispanos #comunidadlatina #habloespanol</td></tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lessons">8</a></div>
        <div>
          <h3>Running Spanish-Language Ads</h3>
          <p>Paid ads in Spanish work best when the creative is written for the audience from the beginning. Direct translation usually feels flat.</p>
          <ol>
            <li>Choose Spanish as the language target where the ad platform supports it.</li>
            <li>Segment by geography: U.S. Latino audiences, Mexico, Colombia, Argentina, Spain, Central America, or Caribbean markets.</li>
            <li>Use Spanish video creative and Spanish landing pages.</li>
            <li>Retarget people who visited your Spanish page or watched Spanish videos.</li>
            <li>Use proof in Spanish: testimonials, screenshots, community wins.</li>
          </ol>
          <div class="callout">CTA examples: "Descarga GRATIS," "Regístrate ahora," "Empieza hoy," "Reserva tu llamada," "Únete a la comunidad."</div>
        </div>
      </article>

      <article class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lessons">9</a></div>
        <div>
          <h3>Building Community and Trust With Latino Audiences</h3>
          <p>Community is not a bonus strategy. In Spanish-speaking markets, trust often comes before the sale and stays after the sale.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">Confianza Framework</span>
              <ul>
                <li>Presencia consistente: show up every week.</li>
                <li>Vulnerabilidad real: share the struggle and the lesson.</li>
                <li>Servicio primero: give value before asking for the sale.</li>
                <li>Celebrar a la comunidad: spotlight wins and stories.</li>
                <li>Lenguaje de corazón: speak like home, not like a textbook.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Community Tactics</span>
              <ul>
                <li>Start a Spanish Facebook Group or Skool community.</li>
                <li>Host weekly Spanish lives and Q&As.</li>
                <li>Create a 7-day or 21-day challenge.</li>
                <li>Celebrate cultural holidays thoughtfully.</li>
                <li>Collaborate with other Spanish-language creators.</li>
              </ul>
            </div>
          </div>
        </div>
      </article>

      <article class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lessons">10</a></div>
        <div>
          <h3>Digital Products That Sell Best in Spanish</h3>
          <p>The strongest Spanish digital products solve practical problems: money, family, business, faith, paperwork, confidence, cooking, fitness, and content creation.</p>
          <table>
            <thead><tr><th>Product</th><th>Platform</th><th>Why It Works</th></tr></thead>
            <tbody>
              <tr><td>Presupuesto familiar template</td><td>Etsy, Gumroad</td><td>Budgeting tools in Spanish are still underbuilt.</td></tr>
              <tr><td>Curso de finanzas personales</td><td>Hotmart, Skool</td><td>High trust and high transformation.</td></tr>
              <tr><td>Guía de inmigración no legal</td><td>Gumroad, website</td><td>High demand; must be careful and ethical.</td></tr>
              <tr><td>Devocional / libro de oración</td><td>KDP, Gumroad</td><td>Faith audiences are loyal and repeat buyers.</td></tr>
              <tr><td>Planificador de negocios</td><td>Etsy, Gumroad</td><td>Latina entrepreneurs need practical tools.</td></tr>
              <tr><td>Curso de cocina</td><td>Hotmart, Teachable</td><td>Food is cultural, emotional, and evergreen.</td></tr>
              <tr><td>Templates de Canva en Español</td><td>Etsy, Creative Market</td><td>Small businesses and creators need done-for-you assets.</td></tr>
            </tbody>
          </table>
          <div class="callout">Etsy tip: include Spanish and English keywords when appropriate, such as "planificador en español," "presupuesto familiar," and "Spanish planner."</div>
        </div>
      </article>

      <article class="lesson" id="lesson-11">
        <div class="lesson-number"><a href="#lessons">11</a></div>
        <div>
          <h3>Collaborations and Partnerships in the Spanish Creator Space</h3>
          <p>Spanish creator growth often accelerates through warm collaboration. Partner with creators whose audience overlaps but whose offer does not directly compete.</p>
          <ul>
            <li><strong>Entrevistas:</strong> guest interviews on YouTube, podcasts, Lives, and newsletters.</li>
            <li><strong>Desafíos conjuntos:</strong> 7-day or 21-day challenges with complementary creators.</li>
            <li><strong>Lanzamientos conjuntos:</strong> co-created products, webinars, or bundles.</li>
            <li><strong>Lives en colaboración:</strong> Instagram/TikTok Lives for real-time trust transfer.</li>
            <li><strong>Affiliate partnerships:</strong> promote each other's Spanish products with clear revenue share.</li>
          </ul>
          <div class="callout">Outreach rule: engage with a creator's content for 2-4 weeks before asking. Then send a warm, specific DM with clear mutual value.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-12">
        <div class="lesson-number"><a href="#lessons">12</a></div>
        <div>
          <h3>Scaling Your Spanish-Language Business</h3>
          <p>Scale comes from more traffic, stronger conversion, and more revenue per customer. Do not simply post more; improve the system behind the content.</p>
          <div class="three-col">
            <div class="card">
              <span class="tag">More Traffic</span>
              <ul>
                <li>Increase posting on your winning platform.</li>
                <li>Add a second platform after traction.</li>
                <li>Collaborate with larger Spanish creators.</li>
                <li>Boost proven organic content with ads.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Higher Conversion</span>
              <ul>
                <li>Improve the lead magnet and landing page.</li>
                <li>Add testimonials in Spanish.</li>
                <li>Strengthen welcome email sequence.</li>
                <li>Host a webinar or masterclass.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">More Revenue</span>
              <ul>
                <li>Add upsells and order bumps.</li>
                <li>Launch coaching or mastermind tiers.</li>
                <li>Create a monthly membership.</li>
                <li>Add affiliate offers that complement your product.</li>
              </ul>
            </div>
          </div>
          <div class="callout">Translation business model: adapt your best English products into culturally reviewed Spanish versions and sell through Spanish-first channels like Hotmart.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-13">
        <div class="lesson-number"><a href="#lessons">13</a></div>
        <div>
          <h3>Legal, Tax, and Business Structure for Spanish-Language Creators</h3>
          <p>Your legal setup depends on where you live, where your business is registered, and where your buyers are. Use platforms to simplify payments, but do not outsource your responsibility to understand the rules.</p>
          <div class="two-col">
            <div class="card">
              <span class="tag">US-Based Creators</span>
              <ul>
                <li>Use the same business basics: LLC if appropriate, business bank account, bookkeeping, tax records.</li>
                <li>Platforms like Hotmart, Gumroad, Stripe, PayPal, and Etsy may handle parts of tax collection and payment processing.</li>
                <li>Spanish audience does not remove US income tax obligations.</li>
              </ul>
            </div>
            <div class="card">
              <span class="tag">Latin America-Based Creators</span>
              <ul>
                <li>Register according to your country: SAT in Mexico, DIAN in Colombia, AFIP/ARCA in Argentina, SII in Chile, etc.</li>
                <li>Use Wise, Payoneer, PayPal, Stripe where available, or Hotmart's payment rails.</li>
                <li>Have terms, refund policies, and customer support in Spanish.</li>
              </ul>
            </div>
          </div>
          <div class="callout warning">Always consult a qualified accountant or attorney in your jurisdiction. Tax and consumer protection rules vary by country and product type.</div>
        </div>
      </article>
    </section>

    <section class="section" id="launch-plan">
      <h2>Your 30-Day Spanish-Language Market Launch Plan</h2>
      <div class="two-col">
        <div class="card">
          <h3>Week 1 - Research and Setup</h3>
          <ul>
            <li>Day 1: Choose your Spanish-language niche.</li>
            <li>Day 2: Research 10 Spanish-language creators in the niche.</li>
            <li>Day 3: Set up or optimize your Spanish social profile.</li>
            <li>Day 4: Create your first lead magnet in Spanish.</li>
            <li>Day 5: Set up a Spanish welcome email sequence.</li>
            <li>Day 6-7: Create your first 3 Spanish content pieces.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Week 2 - Launch and Engage</h3>
          <ul>
            <li>Day 8: Publish your first Spanish post or video.</li>
            <li>Day 9-10: Engage with 20 Spanish accounts daily.</li>
            <li>Day 11: Join 2-3 Spanish Facebook Groups and add value.</li>
            <li>Day 12: Publish your lead magnet landing page.</li>
            <li>Day 13-14: Publish 2 more pieces and answer every comment.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Week 3 - First Monetization Move</h3>
          <ul>
            <li>Day 15: Create your first Spanish digital product.</li>
            <li>Day 16: List it on Gumroad, Etsy, Hotmart, or your site.</li>
            <li>Day 17-18: Promote through content and email.</li>
            <li>Day 19: Reach out to 3 Spanish creators for collaboration.</li>
            <li>Day 20-21: Host your first Spanish Live.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Week 4 - Community and Scale</h3>
          <ul>
            <li>Day 22-23: Start a free Spanish Facebook Group or Skool community.</li>
            <li>Day 24: Record your first long-form Spanish YouTube video.</li>
            <li>Day 25: Research one Spanish affiliate program.</li>
            <li>Day 26-27: Draft 3 more Spanish email newsletters.</li>
            <li>Day 28-30: Review performance and set 90-day revenue and audience goals.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="copy-tools">
      <h2>Copy Tools</h2>
      <p class="section-intro">Use these Spanish-first copy blocks to launch faster while keeping the tone warm and culturally aware.</p>
      <div class="card">
        <div class="copy-row">
          <h3>Spanish Translation Review Prompt</h3>
          <button class="copy-button" data-copy="translation">Copy</button>
        </div>
        <div class="script-box" id="translation">Translate this into natural, conversational [Mexican / Caribbean / Colombian / Spain / neutral Latin American] Spanish for a [niche] audience.

Do not translate word-for-word.
Make it sound like a real creator speaking to the community.
Keep the CTA clear.
Flag any phrase that may not work culturally or regionally.</div>
      </div>
      <div class="card">
        <div class="copy-row">
          <h3>Spanish Lead Magnet Formula</h3>
          <button class="copy-button" data-copy="leadmagnet">Copy</button>
        </div>
        <div class="script-box" id="leadmagnet">Title:
"Guía Gratis: Cómo [resultado deseado] sin [dolor/fricción]"

Examples:
Guía Gratis: Cómo Crear tu Primer Negocio Digital en 30 Días
El Presupuesto Familiar que Cambió mi Vida
50 Términos de Inversión que Todo Latino Debe Saber

Landing CTA:
Descarga tu guía gratis
Únete a la comunidad
Empieza hoy</div>
      </div>
      <div class="card">
        <div class="copy-row">
          <h3>Collaboration DM</h3>
          <button class="copy-button" data-copy="collab">Copy</button>
        </div>
        <div class="script-box" id="collab">Hola [nombre], me encanta cómo hablas de [tema específico]. Estoy construyendo contenido para [audiencia] y creo que nuestras comunidades podrían beneficiarse mucho de una conversación juntos.

Idea: hacer un Live/entrevista sobre [tema] donde tú compartas [su fortaleza] y yo aporte [tu fortaleza].

¿Te gustaría que te mande una idea más concreta?</div>
      </div>
    </section>

    <section class="section" id="checklist">
      <h2>Quick Reference: Spanish Market Checklist</h2>
      <div class="two-col">
        <div class="card">
          <h3>Positioning</h3>
          <ul class="checklist">
            <li>Niche chosen with a real Spanish-language need.</li>
            <li>Target audience geography and dialect defined.</li>
            <li>Separate Spanish or bilingual account decision made.</li>
            <li>First 10 Spanish creators researched.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Content</h3>
          <ul class="checklist">
            <li>First 3 Spanish content pieces created.</li>
            <li>Hashtag and keyword list built.</li>
            <li>Native speaker review process defined if needed.</li>
            <li>Weekly live or Q&A rhythm planned.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Monetization</h3>
          <ul class="checklist">
            <li>Spanish lead magnet created.</li>
            <li>Email welcome sequence drafted.</li>
            <li>First Spanish digital product selected.</li>
            <li>Hotmart, Gumroad, Etsy, or site checkout chosen.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Trust and Scale</h3>
          <ul class="checklist">
            <li>Community space planned.</li>
            <li>3 collaboration targets identified.</li>
            <li>Testimonials and proof collection planned.</li>
            <li>90-day audience and revenue goal set.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="resources">
      <h2>Resource Links</h2>
      <div class="link-grid">
        <a class="lesson-link" href="https://cervantes.org/es/sobre-nosotros/publicaciones/spanish-language-world-2025-report-espanol-lengua-mundo-informe-2025" target="_blank" rel="noreferrer">Instituto Cervantes 2025 Report</a>
        <a class="lesson-link" href="https://data.census.gov/all?q=Spanish+Speakers+in+U.S.+" target="_blank" rel="noreferrer">U.S. Census Data Search</a>
        <a class="lesson-link" href="https://news.uga.edu/selig-multicultural-economy-report-2021/" target="_blank" rel="noreferrer">UGA Selig Buying Power Report</a>
        <a class="lesson-link" href="https://hotmart.com/" target="_blank" rel="noreferrer">Hotmart</a>
        <a class="lesson-link" href="https://help.hotmart.com/en/article/115006507308/what-is-hotmart-and-how-does-it-work-" target="_blank" rel="noreferrer">What Is Hotmart?</a>
        <a class="lesson-link" href="https://gumroad.com/" target="_blank" rel="noreferrer">Gumroad</a>
        <a class="lesson-link" href="https://kdp.amazon.com/" target="_blank" rel="noreferrer">Amazon KDP</a>
        <a class="lesson-link" href="https://www.capcut.com/" target="_blank" rel="noreferrer">CapCut</a>
        <a class="lesson-link" href="https://flodesk.com/" target="_blank" rel="noreferrer">Flodesk</a>
        <a class="lesson-link" href="https://wise.com/" target="_blank" rel="noreferrer">Wise</a>
        <a class="lesson-link" href="https://www.payoneer.com/" target="_blank" rel="noreferrer">Payoneer</a>
        <a class="lesson-link" href="https://www.fiverr.com/" target="_blank" rel="noreferrer">Fiverr</a>
        <a class="lesson-link" href="https://www.upwork.com/" target="_blank" rel="noreferrer">Upwork</a>
      </div>
      <div class="callout warning">Use AI for drafts, but use native-speaker review for high-stakes sales pages, legal resources, medical topics, immigration content, and paid ads.</div>
    </section>

    <footer class="footer">
      <p>Module 36 - The Creator Plug Academy</p>
    </footer>
  </main>
  <script>
    document.querySelectorAll(".copy-button").forEach((button) => {
      button.addEventListener("click", async () => {
        const target = document.getElementById(button.dataset.copy);
        if (!target) return;
        await navigator.clipboard.writeText(target.innerText);
        const original = button.innerText;
        button.innerText = "Copied";
        setTimeout(() => { button.innerText = original; }, 1200);
      });
    });
  </script>
</body>
</html>
