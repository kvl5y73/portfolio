<script lang="ts">
  import { onMount } from "svelte";

  let menuOpen = false;

  const photos = [
    ["7032F5A4-2B4A-4DA3-8232-A9DE785B9CD9", "Urban study"],
    ["vsco_031225.jpg", "Light & texture"],
    ["vsco_031225(1).jpg", "On the road"],
    ["vsco_031225(2).jpg", "Everyday frames"],
    ["DSC08439.JPG", "A quiet moment"],
    ["DSC08453.JPG", "Open air"],
    ["Z_HS5611.JPG", "Between places"],
  ];

  const designWork = [
    ["DSC08439.JPG", "Editorial direction"],
    ["DSC08453.JPG", "Visual composition"],
    ["Z_HS5611.JPG", "Event poster · Camping trip"],
  ];

  const experience = [
    ["08.2026", "Mitsu Digital", "Stagiaire — Développement web", "Développement d'une application de gestion des ressources humaines avec Laravel, découverte du framework et mise en pratique des bases de données."],
    ["2025 — 2026", "Radio ISITCom", "Vice-président & acteur", "Organisation d'activités et création de contenus pour les étudiants. Présentation de vidéos sur les actualités et événements de l'université."],
    ["2024 — 2025", "SOS Tunisie", "Responsable Communication Régional", "Accompagnement des clubs universitaires, formation en design graphique, montage vidéo et communication visuelle."],
    ["2024 — 2025", "Decathlon", "Leader Sport Co · Temps partiel", "Développement des compétences en relation client, gestion du temps et organisation."],
    ["2022 — 2024", "WebCop", "Développeur & Automaticien", "Analyse de données, gestion de tâches et scripts d'automatisation et de crawl pour améliorer la détection des violations de droits d'auteur."],
  ];

  const skills = ["Laravel", "Développement web", "Bases de données", "Automatisation", "Excel", "Design graphique", "Montage vidéo"];

  const projects = [
    {
      title: "HR Portal · Gestion des demandes de congé",
      context: "Summer Internship Project · Mitsu Digital · Août 2026",
      description: "Un portail qui centralise les demandes de congé des employés et leur traitement par les ressources humaines.",
      features: [
        "Demandes de congé et suivi du statut côté employé",
        "Tableau de bord RH pour approuver ou refuser les demandes",
        "Accès par rôle et enregistrement des décisions",
      ],
      technologies: ["PHP", "Laravel", "Blade", "Livewire", "Tailwind CSS", "SQLite"],
      repository: "https://github.com/kvl5y73/hr-portal",
    },
  ];

  onMount(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("is-visible");
            observer.unobserve(entry.target);
          }
        });
      },
      { threshold: 0.12 },
    );
    document.querySelectorAll(".reveal").forEach((element) => observer.observe(element));
    return () => observer.disconnect();
  });
</script>

<svelte:head>
  <title>Ahmed Moutii Kalkhi — Portfolio</title>
  <meta name="description" content="Portfolio d'Ahmed Moutii Kalkhi, étudiant en informatique à l'ISITCOM." />
  <meta name="theme-color" content="#0d0d0b" />
</svelte:head>

<nav class:open={menuOpen} aria-label="Navigation principale">
  <a class="brand" href="#hero" aria-label="Retour en haut">AMK</a>
  <button class="menu-toggle" type="button" aria-label="Ouvrir le menu" aria-expanded={menuOpen} onclick={() => (menuOpen = !menuOpen)}>
    <span></span><span></span>
  </button>
  <ul class="nav-links">
    <li><a href="#about" onclick={() => (menuOpen = false)}>À propos</a></li>
    <li><a href="#experience" onclick={() => (menuOpen = false)}>Parcours</a></li>
    <li><a href="#projects" onclick={() => (menuOpen = false)}>Projets</a></li>
    <li><a href="#certs" onclick={() => (menuOpen = false)}>Expertise</a></li>
    <li><a href="#hobbies" onclick={() => (menuOpen = false)}>Créations</a></li>
    <li><a href="#contact" onclick={() => (menuOpen = false)}>Contact</a></li>
  </ul>
</nav>

<main>
  <section class="hero" id="hero">
    <div class="hero-copy">
      <p class="eyebrow">— Portfolio · 2026</p>
      <h1>Ahmed<br /><em>Moutii</em><br />Kalkhi</h1>
      <p class="hero-description">Étudiant en science informatique et multimédia à l'ISITCom, motivé et curieux, avec de bonnes bases en programmation, développement web et technologies numériques.</p>
      <div class="actions">
        <a class="button button-primary" href="#contact">Me contacter <span>↗</span></a>
        <a class="button button-ghost" href="#certs">Découvrir mon expertise</a>
      </div>
      <div class="scroll-cue"><span></span> Défiler pour explorer</div>
    </div>
    <div class="hero-image">
      <img src="/portfolio/portrait_professional.jpg" alt="Portrait professionnel d'Ahmed Moutii Kalkhi" fetchpriority="high" />
      <div class="image-caption">Ahmed Moutii Kalkhi<br /><small>Informatique · Création</small></div>
    </div>
  </section>

  <div class="ticker" aria-hidden="true">
    <div class="ticker-track">
      <span>Ahmed Moutii Kalkhi</span><b>✦</b><span>Computer Science</span><b>✦</b><span>ISITCOM</span><b>✦</b><span>Cybersecurity</span><b>✦</b><span>Graphic Design</span><b>✦</b><span>Photography</span><b>✦</b><span>Beatmaking</span><b>✦</b>
      <span>Ahmed Moutii Kalkhi</span><b>✦</b><span>Computer Science</span><b>✦</b><span>ISITCOM</span><b>✦</b><span>Cybersecurity</span><b>✦</b><span>Graphic Design</span><b>✦</b><span>Photography</span><b>✦</b><span>Beatmaking</span><b>✦</b>
    </div>
  </div>

  <section class="section about" id="about">
    <div class="section-heading reveal"><span>01</span><h2>À propos</h2><i></i></div>
    <div class="about-grid">
      <p class="display reveal">Curieux par nature,<br /><em>créatif</em> par passion,<br />rigoureux par formation.</p>
      <div class="about-content reveal delay-1">
        <p>Étudiant en science informatique et multimédia à l'ISITCom, je construis une base technique en programmation, développement web et technologies numériques. Sérieux, autonome et curieux, je cherche constamment à apprendre et à progresser.</p>
        <p>En dehors du code, je m'exprime à travers le design graphique, la photographie et la création musicale. Ces disciplines m'apportent une perspective unique dans la résolution de problèmes complexes.</p>
        <div class="stats">
          <div><strong>01</strong><small>ISITCOM · Tunis</small></div>
          <div><strong>∞</strong><small>Projets créatifs</small></div>
          <div><strong>03</strong><small>Domaines d'expertise</small></div>
          <div><strong>26</strong><small>Avril 2026 · EPI</small></div>
        </div>
      </div>
    </div>
  </section>

  <section class="section experience" id="experience">
    <div class="section-heading reveal"><span>02</span><h2>Parcours</h2><i></i></div>
    <div class="experience-layout">
      <div class="timeline">
        {#each experience as role, index}
          <article class="timeline-item reveal" style={`--delay: ${index * 0.08}s`}>
            <span class="timeline-date">{role[0]}</span>
            <div><h3>{role[1]}</h3><h4>{role[2]}</h4><p>{role[3]}</p></div>
          </article>
        {/each}
      </div>
      <aside class="education-card reveal delay-1">
        <span class="card-index">Formation</span>
        <h3>Licence en Sciences de l'Informatique et Multimédia</h3>
        <p>Institut Supérieur d'Informatique et des Technologies de Communication</p>
        <small>2023 — Présent · Sousse, Tunisie</small>
        <div class="education-divider"></div>
        <h4>Baccalauréat tunisien</h4><small>2018 — 2022 · Lycée Ahmed Nour Eddine</small>
      </aside>
    </div>
  </section>

  <section class="section projects" id="projects" aria-labelledby="projects-heading">
    <div class="section-heading reveal"><h2 id="projects-heading">Projets</h2><i></i></div>
    {#each projects as project (project.title)}
      <article class="project-card reveal">
        <div>
          <p class="card-index project-context">{project.context}</p>
          <h3>{project.title}</h3>
          <p class="project-description">{project.description}</p>
          <a class="button button-ghost project-link" href={project.repository}>
            Voir le dépôt GitHub <span aria-hidden="true">↗</span>
          </a>
        </div>
        <div class="project-details">
          <ul class="project-features">
            {#each project.features as feature (feature)}<li>{feature}</li>{/each}
          </ul>
          <ul class="project-stack" aria-label="Technologies">
            {#each project.technologies as technology (technology)}<li>{technology}</li>{/each}
          </ul>
        </div>
      </article>
    {/each}
  </section>

  <section class="section expertise" id="certs">
    <div class="section-heading reveal"><span>03</span><h2>Expertise</h2><i></i></div>
    <div class="expertise-grid">
      <article class="expertise-card reveal"><span class="card-index">01</span><h3>Cybersécurité</h3><p>Une approche rigoureuse des systèmes, des réseaux et des enjeux de sécurité numérique.</p><div class="card-line"></div></article>
      <article class="expertise-card reveal delay-1"><span class="card-index">02</span><h3>Intelligence<br />artificielle</h3><p>Curiosité pour les méthodes qui transforment les données en solutions utiles.</p><div class="card-line"></div></article>
      <article class="expertise-card reveal delay-2"><span class="card-index">03</span><h3>Développement<br />logiciel</h3><p>Concevoir des expériences claires, fonctionnelles et pensées pour durer.</p><div class="card-line"></div></article>
    </div>
    <div class="event-note reveal"><span>Événement récent</span><div></div><p><strong>EPI Discovery Days — Atelier en Cybersécurité</strong><small>18 Avril 2026 · Groupe EPI</small></p></div>
    <div class="skills-strip reveal"><span>Compétences techniques</span><div>{#each skills as skill}<b>{skill}</b>{/each}</div></div>
  </section>

  <section class="section creations" id="hobbies">
    <div class="section-heading reveal"><span>04</span><h2>Créations</h2><i></i></div>
    <p class="section-intro reveal">La technique sans créativité est aveugle. La créativité sans technique est vaine.</p>

    <div class="creation-block">
      <div class="subheading reveal">Graphic design <i></i></div>
      <div class="design-grid">
        {#each designWork as item, index}
          <figure class:wide={index === 0} class="art-card reveal" style={`--delay: ${index * 0.1}s`}>
            <img src={`/portfolio/${item[0]}`} alt={item[1]} loading="lazy" />
            <figcaption>{item[1]}</figcaption>
          </figure>
        {/each}
      </div>
    </div>

    <div class="creation-block">
      <div class="subheading reveal">Photography <i></i></div>
      <div class="photo-grid">
        {#each photos as photo, index}
          <figure class="photo-card reveal" style={`--delay: ${index * 0.06}s`}><img src={`/portfolio/${photo[0]}`} alt={photo[1]} loading="lazy" /></figure>
        {/each}
      </div>
      <a class="text-link reveal" href="https://kal5y.vsco.site/" target="_blank" rel="noreferrer">Voir tout sur VSCO <span>↗</span></a>
    </div>

    <div class="creation-block beatmaking">
      <div class="subheading reveal">Beatmaking <i></i></div>
      <a class="music-card reveal" href="https://www.youtube.com/watch?v=XvM5ccYNdkE&list=PL5VTn13LueXYfplbcdTFk4Gv1juEUoY_B" target="_blank" rel="noreferrer">
        <span class="play">▶</span><span><small>Playlist</small><strong>Beats by Ahmed Moutii Kalkhi</strong></span><span class="arrow">↗</span>
      </a>
    </div>
  </section>

  <section class="contact" id="contact">
    <p class="eyebrow reveal">05 — Contact</p>
    <h2 class="reveal">Travaillons<br /><em>ensemble</em></h2>
    <p class="contact-copy reveal delay-1">Ouvert aux opportunités de stage, collaboration et projets créatifs.</p>
    <div class="contact-links reveal delay-2">
      <a href="mailto:ahmedmoutiikalkhi@gmail.com">Email <span>↗</span></a>
      <a href="tel:+21620525215">+216 20 525 215 <span>↗</span></a>
      <a href="https://linkedin.com/" target="_blank" rel="noreferrer">LinkedIn <span>↗</span></a>
      <a href="https://kal5y.vsco.site/" target="_blank" rel="noreferrer">VSCO <span>↗</span></a>
      <a href="https://www.youtube.com/watch?v=XvM5ccYNdkE&list=PL5VTn13LueXYfplbcdTFk4Gv1juEUoY_B" target="_blank" rel="noreferrer">YouTube <span>↗</span></a>
    </div>
  </section>
</main>

<footer><p>Ahmed Moutii Kalkhi · <span>ISITCOM</span> · Tunis, Tunisie</p><p>© 2026 — Tous droits réservés</p></footer>


<style>
  .projects {
    background: var(--dark2);
    scroll-margin-top: 64px;
  }

  .project-card {
    display: grid;
    grid-template-columns: 1.15fr 1fr;
    gap: clamp(28px, 5vw, 72px);
    border: 1px solid var(--line);
    border-top-color: var(--gold);
    background: var(--dark);
    padding: clamp(24px, 4vw, 52px);
  }

  .project-context {
    margin: 0 0 16px;
    line-height: 1.65;
    letter-spacing: .08em;
    text-transform: uppercase;
  }

  .project-card h3 {
    margin: 0 0 18px;
    font: 400 clamp(26px, 3.6vw, 46px)/1.12 "Playfair Display", Georgia, serif;
    letter-spacing: -.025em;
  }

  .project-description,
  .project-features {
    margin: 0;
    color: var(--muted);
    font: 14px/1.75 "Playfair Display", Georgia, serif;
  }

  .project-link {
    display: inline-block;
    margin-top: 24px;
  }

  .project-details {
    align-self: center;
  }

  .project-features {
    padding-inline-start: 1.2em;
  }

  .project-features li + li {
    margin-top: 6px;
  }

  .project-features li::marker {
    color: var(--gold);
  }

  .project-stack {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 20px 0 0;
    padding: 0;
    list-style: none;
  }

  .project-stack li {
    border: 1px solid var(--line);
    padding: 6px 9px;
    color: var(--cream);
    font: 10px "DM Mono", monospace;
  }

  @media (max-width: 760px) {
    .project-card {
      grid-template-columns: 1fr;
    }
  }
</style>
