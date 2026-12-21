# ctramel14.github.io
Original Founding Timeline

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Founding-Split Timeline: Interactive Parallel Guide</title>
<style>
  :root {
    --bg: #F6F8FA;
    --card: #FFFFFF;
    --subtle: #F1F4F8;
    --drawer-bg: #F8FAFC;
    --text: #1B1C1D;
    --muted: #575B5F;
    --border: #D0D7DE;
    --border-soft: #E5E9EF;

    --primary: #174EA6;
    --primary-light: #E8F0FE;
    --arrival: #0B7A8A;
    --arrival-bg: #E6F6F8;
    --nonarrival: #5E35B1;
    --nonarrival-bg: #F1ECFA;
    --parallel: #37474F;
    --parallel-bg: #ECEFF1;

    --fact-bg: #E6F4EA;
    --fact-text: #137333;
    --fact-border: #A8DAB5;

    --theory-bg: #E8F0FE;
    --theory-text: #1558B0;
    --theory-border: #AECBFA;

    --tough-bg: #FCE8E6;
    --tough-text: #B3261E;
    --tough-border: #F6AEA9;
  }

  * {
    box-sizing: border-box;
  }

  @page {
    size: 11in 8.5in;
    margin: 0.45in;
  }

  body {
    margin: 0;
    padding: 20px 16px 48px;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Calibri, Arial, sans-serif;
    font-size: 14px;
    line-height: 1.48;
    color: var(--text);
    background: var(--bg);
  }

  .page {
    max-width: 1220px;
    margin: 0 auto;
  }

  /* Header Card */
  .hero {
    background: var(--card);
    border: 1px solid var(--border);
    border-top: 4px solid var(--primary);
    border-radius: 10px;
    padding: 20px 24px 16px;
    margin-bottom: 18px;
  }

  .hero-top {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    justify-content: space-between;
    gap: 12px 20px;
    margin-bottom: 10px;
  }

  h1 {
    margin: 0 0 4px;
    font-size: 24px;
    line-height: 1.2;
    color: #111111;
    letter-spacing: -0.015em;
  }

  .subtitle {
    margin: 0;
    font-size: 14px;
    color: var(--muted);
    font-weight: 500;
  }

  .purpose {
    margin: 8px 0 12px;
    font-size: 13.5px;
    color: var(--text);
    background: var(--subtle);
    border-left: 3px solid var(--primary);
    padding: 9px 12px;
    border-radius: 0 6px 6px 0;
  }

  /* Toolbar & Legend */
  .toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px 16px;
    padding-top: 10px;
    border-top: 1px solid var(--border-soft);
  }

  .legend {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px 14px;
    font-size: 12px;
    color: var(--muted);
  }

  .actions {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }

  .btn {
    appearance: none;
    border: 1px solid var(--border);
    background: var(--card);
    color: var(--text);
    font-family: inherit;
    font-size: 12px;
    font-weight: 600;
    padding: 6px 11px;
    border-radius: 999px;
    cursor: pointer;
  }

  .btn:hover {
    background: var(--subtle);
    border-color: #9AA0A6;
  }

  .btn.active {
    background: var(--text);
    color: #FFFFFF;
    border-color: var(--text);
  }

  .btn.primary {
    background: var(--primary);
    color: #FFFFFF;
    border-color: var(--primary);
  }

  .btn.primary:hover {
    opacity: 0.92;
  }

  /* Badges */
  .tag {
    display: inline-block;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.03em;
    padding: 1px 6px;
    border-radius: 4px;
    vertical-align: middle;
    white-space: nowrap;
    border: 1px solid transparent;
  }

  .tag-fact {
    background: var(--fact-bg);
    color: var(--fact-text);
    border-color: var(--fact-border);
  }

  .tag-theory {
    background: var(--theory-bg);
    color: var(--theory-text);
    border-color: var(--theory-border);
  }

  .tag-tough {
    background: var(--tough-bg);
    color: var(--tough-text);
    border-color: var(--tough-border);
  }

  /* Section Headings */
  .section-bar {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: space-between;
    gap: 6px 14px;
    margin: 22px 0 10px;
  }

  .section-bar h2 {
    margin: 0;
    font-size: 17px;
    color: var(--primary);
  }

  .section-hint {
    font-size: 12px;
    color: var(--muted);
  }

  /* Era Cards / Interactive Rows */
  .grid-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    margin-bottom: 14px;
  }

  .col-head-3 {
    display: grid;
    grid-template-columns: 140px 1fr 1fr 1fr;
    background: var(--primary);
    color: #FFFFFF;
    font-size: 11.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
  }

  .col-head-3 > div,
  .col-head-4 > div {
    padding: 10px 12px;
    border-right: 1px solid rgba(255, 255, 255, 0.18);
  }

  .col-head-3 > div:last-child,
  .col-head-4 > div:last-child {
    border-right: none;
  }

  .col-head-4 {
    display: grid;
    grid-template-columns: 130px 1.25fr 1.25fr 0.95fr;
    background: #1B1C1D;
    color: #FFFFFF;
    font-size: 11.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
  }

  .head-arrival { background: var(--arrival); }
  .head-nonarrival { background: var(--nonarrival); }
  .head-parallel { background: var(--parallel); }

  .era-block {
    border-bottom: 1px solid var(--border);
  }

  .era-block:last-child {
    border-bottom: none;
  }

  .era-row {
    cursor: pointer;
    background: var(--card);
    transition: background 0.12s ease;
  }

  .era-row:hover {
    background: #F4F7FB;
  }

  .era-row-3 {
    display: grid;
    grid-template-columns: 140px 1fr 1fr 1fr;
  }

  .era-row-4 {
    display: grid;
    grid-template-columns: 130px 1.25fr 1.25fr 0.95fr;
  }

  .cell {
    padding: 12px;
    border-right: 1px solid var(--border-soft);
    vertical-align: top;
  }

  .cell:last-child {
    border-right: none;
  }

  .era-meta {
    background: var(--subtle);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 8px;
  }

  .era-title {
    font-weight: 700;
    font-size: 13.5px;
    color: #111111;
    line-height: 1.25;
  }

  .era-clock {
    font-size: 11.5px;
    color: var(--muted);
    margin-top: 2px;
  }

  .expand-pill {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    font-size: 11px;
    font-weight: 700;
    color: var(--primary);
    background: var(--primary-light);
    padding: 3px 8px;
    border-radius: 999px;
    width: fit-content;
  }

  .cell ul {
    margin: 0;
    padding-left: 16px;
  }

  .cell li {
    margin-bottom: 5px;
    font-size: 13px;
  }

  .cell li:last-child {
    margin-bottom: 0;
  }

  .cell-mobile-label {
    display: none;
    font-size: 10.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    color: var(--muted);
    margin-bottom: 5px;
  }

  .branch-subgrid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .mini-branch {
    background: var(--subtle);
    border: 1px solid var(--border-soft);
    border-radius: 6px;
    padding: 8px 9px;
  }

  .mini-branch-title {
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    color: var(--nonarrival);
    margin-bottom: 4px;
  }

  /* Expandable Drawer */
  .drawer {
    display: none;
    background: var(--drawer-bg);
    border-top: 1px dashed var(--border);
    padding: 13px 16px 14px 18px;
    font-size: 13px;
  }

  .era-block.open .drawer,
  .hinge-card.open .drawer,
  .ref-card.open .drawer {
    display: block;
  }

  .drawer-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 12px;
  }

  .drawer-box {
    background: var(--card);
    border: 1px solid var(--border-soft);
    border-left: 3px solid var(--primary);
    border-radius: 6px;
    padding: 10px 12px;
  }

  .drawer-box.tough-box {
    border-left-color: var(--tough-text);
  }

  .drawer-box h4 {
    margin: 0 0 6px;
    font-size: 12.5px;
    color: #111111;
  }

  .drawer-box p {
    margin: 0 0 6px;
    font-size: 12.5px;
    color: var(--text);
  }

  .drawer-box p:last-child {
    margin-bottom: 0;
  }

  .drawer-refs {
    margin-top: 8px;
    padding-top: 7px;
    border-top: 1px solid var(--border-soft);
    font-size: 11.5px;
    color: var(--muted);
  }

  /* Split Hinge Banner */
  .hinge-card {
    background: var(--card);
    border: 2px solid var(--primary);
    border-radius: 10px;
    overflow: hidden;
    margin: 18px 0;
  }

  .hinge-head {
    padding: 14px 18px;
    background: linear-gradient(90deg, #E8F0FE 0%, #FFFFFF 60%, #F1ECFA 100%);
    cursor: pointer;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px 16px;
  }

  .hinge-title {
    font-size: 15.5px;
    font-weight: 700;
    color: #111111;
    margin: 0 0 3px;
  }

  .hinge-sub {
    font-size: 13px;
    color: var(--muted);
    margin: 0;
  }

  .candidate-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 10px 18px 12px;
    border-top: 1px solid var(--border-soft);
    background: var(--card);
    cursor: pointer;
  }

  .cand-chip {
    font-size: 12px;
    background: var(--subtle);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 5px 9px;
  }

  /* Reference Footer Accordion */
  .ref-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    margin-top: 20px;
  }

  .ref-head {
    padding: 12px 16px;
    background: var(--subtle);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-weight: 700;
    font-size: 14px;
  }

  .ref-columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px 20px;
    margin: 0;
    padding: 0;
    list-style: none;
    font-size: 12px;
  }

  .ref-columns li {
    margin-bottom: 6px;
    line-height: 1.42;
  }

  .hidden-by-filter {
    display: none !important;
  }

  /* Responsive Mobile Stack (Zero Horizontal Scrolling) */
  @media (max-width: 860px) {
    body {
      padding: 10px 8px 32px;
    }
    .col-head-3,
    .col-head-4 {
      display: none;
    }
    .era-row-3,
    .era-row-4 {
      grid-template-columns: 1fr;
    }
    .cell {
      border-right: none;
      border-bottom: 1px solid var(--border-soft);
      padding: 10px 12px;
    }
    .cell:last-child {
      border-bottom: none;
    }
    .cell-mobile-label {
      display: block;
    }
    .branch-subgrid,
    .ref-columns {
      grid-template-columns: 1fr;
    }
  }

  /* Clean Landscape Print / PDF Export */
  @media print {
    body {
      background: #FFFFFF;
      padding: 0;
      font-size: 10.5px;
    }
    .actions,
    .section-hint,
    .expand-pill {
      display: none !important;
    }
    .grid-card,
    .hinge-card,
    .ref-card,
    .hero {
      box-shadow: none;
      border-color: #BDBDBD;
    }
    .era-block {
      break-inside: avoid;
    }
  }
</style>
</head>
<body>
<div class="page">

  <!-- HERO HEADER -->
  <header class="hero">
    <div class="hero-top">
      <div>
        <h1>Founding-Split Timeline: Quick-Read Parallel Guide</h1>
        <p class="subtitle">A Parallel-History Synthesis of Classic Hyrule and the Wilds Era (Click any era row to expand deep-dive notes &amp; citations)</p>
      </div>
    </div>

    <p class="purpose">
      <strong>Core Premise:</strong> Rather than treating <em>Breath of the Wild</em>, <em>Tears of the Kingdom</em>, and <em>Age of Imprisonment</em> as an unrelated far-future "Refounding," this model reads them as recontextualized archaeology of Hyrule's original founding. It replaces <em>Hyrule Historia</em>'s off-screen "Hero of Time is Defeated" branch with an on-screen Founding divergence: the <strong>Arrival Branch</strong> (Imprisoning War, Downfall, Wilds Era) running in parallel with the <strong>Non-Arrival Branch</strong> (<em>Minish Cap</em> through <em>Ocarina of Time</em>'s Child and Adult splits) along matching ~100-year and ~400-year intervals. <span class="tag tag-theory">[THEORY]</span>
    </p>

    <div class="toolbar">
      <div class="legend">
        <span><span class="tag tag-fact">[FACT]</span> Primary game, book, or interview</span>
        <span><span class="tag tag-theory">[THEORY]</span> Synthesis built on canon clues</span>
        <span><span class="tag tag-tough">[TOUGH SELL]</span> Openly tracked canon friction</span>
      </div>
      <div class="actions">
        <button type="button" class="btn active" id="btnFilterAll">Show All Eras</button>
        <button type="button" class="btn" id="btnFilterTough">Highlight [TOUGH SELL]</button>
        <button type="button" class="btn" id="btnToggleAll">Expand All Notes</button>
        <button type="button" class="btn primary" id="btnPrint">Print / Save Landscape PDF</button>
      </div>
    </div>
  </header>

  <!-- PART 1: UNIFIED TRUNK -->
  <div class="section-bar">
    <h2>Part 1. The Unified Pre-Split Trunk (Origin Era Through the Founding of Hyrule)</h2>
    <span class="section-hint">Classic pre-TotK lore placed beside Wilds/AoI lore, with blended synthesis in Column 3</span>
  </div>

  <section class="grid-card" aria-label="Unified Pre-Split Timeline">
    <div class="col-head-3">
      <div>Era</div>
      <div>Classic / Pre-TotK Lore</div>
      <div>Post-TotK / AoI / Master Works Lore</div>
      <div>Blended Parallel &amp; Synthesis</div>
    </div>

    <!-- ERA 1: ORIGIN & GODLY ERA -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-3" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">Origin &amp; Pre-Demise Antiquity</div>
            <div class="era-clock">Dawn of the World</div>
          </div>
          <span class="expand-pill">&#9656; Notes N1, N2, N4</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Classic / Pre-TotK Lore</div>
          <ul>
            <li>Null exists in the void; Golden Goddesses create Hyrule, Tris, and the mortal-only <strong>Triforce</strong>; Goddess Hylia guards the land <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Pre-Demise Lanayru thrives: <strong>Ancient Robots</strong> mine Sheikah-crested <strong>Timeshift Stones</strong> under Thunder Dragon Lanayru <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Wind Tribe dwells at the Wind Ruins before ascending to the sky <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Post-TotK / AoI / Master Works Lore</div>
          <ul>
            <li>Creator goddesses leave <strong>Secret Stones</strong> entrusted to Hylia and the <strong>Zonai</strong> <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>Origin Period:</strong> Zonai thrive on the surface and mine green Zonaite in the Depths with magic-driven Constructs <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>Heavenly Period:</strong> Zonai ascend to Sky Islands and build 4 Environmental Temples (Wind, Water, Fire, Lightning) for surface tribes <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Sapient <strong>Forbidden Constructs</strong> go berserk and decimate the Zonai before being sealed beneath Tobio's Hollow <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Blended Parallel &amp; Synthesis</div>
          <ul>
            <li><em>Master Works</em> speculates the Sheikah crest copied the <strong>Zonai third eye</strong> and Zonai tech influenced Sheikah tech (resolving why the Sheikah crest already glows on pre-Demise Timeshift Stones) <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Lanayru's robots may be an early mechanical/Sheikah adaptation of Zonai Constructs <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Hylians and <em>Twilight Princess</em>'s <strong>Oocca</strong> (Japanese: <em>Tenkūjin</em>, "Sky People") share a common ancient Zonai ancestry <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>[N1] Sky Civilizations: Oocca, Skyloft, and the Wind Tribe</h4>
            <p><strong>Oocca Localization Fix <span class="tag tag-fact">[FACT]</span>:</strong> In Japanese <em>Twilight Princess</em>, Shad does not say the Oocca created the Hylians; he calls them <em>Tenkūjin</em> ("Sky People") and says they created <strong>Hyrule itself</strong>, while Rusl and <em>Encyclopedia</em> record the theory that they are ancient Hylian ancestors linked to the Temple of Time and Dominion Rod. Paired with <em>Master Works</em> p. 381 (Hylians evolving from surface Zonai), Hylians and Oocca cleanly share a common Zonai ancestor <span class="tag tag-theory">[THEORY]</span>.</p>
            <p><strong>Wind Tribe &amp; Groose <span class="tag tag-theory">[THEORY]</span>:</strong> The Wind Tribe's red hair, southwestern Wind Ruins, and voluntary migration to the Cloud Tops pair cleanly with a post-<em>Skyward Sword</em> Groose lineage (and the Groosenator gives Sky Folk a solid pedigree in launching/siege machinery).</p>
          </div>
          <div class="drawer-box">
            <h4>[N2 &amp; N4] Forbidden Constructs vs. Interlopers &amp; Sheikah Tech</h4>
            <p><strong>Ancestral Darkness <span class="tag tag-fact">[FACT]</span>:</strong> In <em>Age of Imprisonment</em>, Mineru reveals Constructs are magic-driven vessels mirroring the core placed inside them, leading Rauru to deduce: <em>"perhaps our ancestors had more to do with their own downfall than we previously thought."</em> That ancestral hubris serves as a thematic precursor or parallel to the Dark Interlopers' Fused Shadow (note: the Interlopers were banished to the Twilight Realm and survived as Twili, whereas the Zonai nearly went extinct; Zant's helmet also visually echoes owl/dragon/boar faces via 2006 Shang-bronze motifs) <span class="tag tag-theory">[THEORY]</span>.</p>
            <p><strong>Sheikah Eye Bridge <span class="tag tag-fact">[FACT]</span>:</strong> <em>Master Works</em> p. 380 notes Zonai green-ore magic influenced Sheikah blue-flame tech rather than the reverse, connecting cleanly to Sheikah-marked Timeshift Stones in <em>Skyward Sword</em>.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Master Works</em> Pt. 1 pp. 379, 434; Pt. 2 pp. 370, 380, 381 (R5, R6); <em>Skyward Sword</em> script (R7); <em>Age of Imprisonment</em> transcript 02:10:49–02:11:51 (R9); <em>Encyclopedia</em> pp. 30, 52–53, 113 (R10).</div>
      </div>
    </div>

    <!-- ERA 2: SKYWARD SWORD & PRE-FOUNDING GAP -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-3" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title"><em>Skyward Sword</em> &amp; Pre-Founding Gap</div>
            <div class="era-clock">Thousands of Years Before Founding</div>
          </div>
          <span class="expand-pill">&#9656; Gap &amp; Interloper Notes</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Classic / Pre-TotK Lore</div>
          <ul>
            <li>Demise attacks; Hylia lifts Skyloft and the Triforce behind a Cloud Barrier, seals Demise, creates Fi, and reincarnates as mortal Zelda <span class="tag tag-fact">[FACT]</span>.</li>
            <li><em>Skyward Sword</em>: Link forges the <strong>Master Sword</strong>, destroys The Imprisoned with the Triforce, seals Demise in the past, and rests the blade in the Sealed Temple; Skyloftians settle the surface <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>Era of Chaos:</strong> Magic-wielding Interlopers seek the Triforce; Spirits of Light seal the Fused Shadow and banish them to the Twilight Realm <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Post-TotK / AoI / Master Works Lore</div>
          <ul>
            <li>Substantial historical gap separates the Zonai Heavenly Period from Rauru's reign; Rauru and Mineru study their own ancestors <em>"from what few records managed to survive"</em> <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Surface Hylians develop ancient sacred-beast worship (Sonia's Envoy Masks in <em>AoI</em>) <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Surviving Zonai descend to the surface and intermarry with Hylians until only <strong>Rauru</strong> and <strong>Mineru</strong> remain <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Blended Parallel &amp; Synthesis</div>
          <ul>
            <li>Skyloftians repopulate the surface as Hylians (concurrent with or after Zonai sky habitation), while <em>Skyward Sword</em>'s events, the Triforce, and the Master Sword fade out of public memory <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Gerudo form an independent desert nation (composed of multiple desert tribes per Sonia) with pointed ears thanks to earlier Zonai contact at the Lightning Temple <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>Why the Pre-Founding Gap Matters</h4>
            <p>Rauru and Sonia do <strong>not</strong> appear right after <em>Skyward Sword</em>. In <em>Age of Imprisonment</em>, Rauru speaks of the Stormwind Ark as an ancient myth and Mineru notes <em>"it's still rather old, remember,"</em> while Sonia confirms Hylians worshiped sacred beasts <em>"since long ago"</em> (00:17:59, 02:25:02) <span class="tag tag-fact">[FACT]</span>.</p>
            <p>Leaving generous centuries here gives Skyloftians time to settle Hyrule, the Era of Chaos and Interloper banishment to pass, and the Master Sword to sit forgotten in the sacred forest (just as it is completely absent during <em>The Minish Cap</em>) <span class="tag tag-theory">[THEORY]</span>.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Hyrule Historia</em> pp. 70–77 (R4); <em>Skyward Sword</em> script (R7); <em>Age of Imprisonment</em> transcript 00:17:59, 02:11:22, 02:25:02 (R9).</div>
      </div>
    </div>

    <!-- ERA 3: THE TRUE FOUNDING -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-3" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">Founding of Hyrule</div>
            <div class="era-clock">~400–500 Years Before <em>OoT</em></div>
          </div>
          <span class="expand-pill">&#9656; Notes N3, N5</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Classic / Pre-TotK Lore</div>
          <ul>
            <li>Descendants of Hylia establish the Kingdom of Hyrule; the Royal Family guards the secret of the Triforce <span class="tag tag-fact">[FACT]</span>.</li>
            <li><em>ALBW</em> already showed the Royal Family existed before the Seven Sages sealed the Sacred Realm (softening <em>HH</em> p. 77's rigid sequence) <span class="tag tag-fact">[FACT]</span>.</li>
            <li>In neighboring Labrynna, <strong>Jabu-Jabu</strong> is still a baby (400 years before <em>Oracle of Ages</em>) <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Post-TotK / AoI / Master Works Lore</div>
          <ul>
            <li><strong>King Rauru</strong> (Light) marries Hylian shrine maiden <strong>Queen Sonia</strong> (Time, wearing a Triforce arm tattoo and designed as <em>"progenitor to every Zelda"</em>) <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Pilgrimage of Light seals shades in shrines; Hyrule is founded on the <strong>Great Plateau</strong> with a modest castle and the Zonai Temple of Time <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Rauru knows ancient legends of time travel at the Altar (<em>Zelda Notes</em>), but knows nothing of the Master Sword <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Early pacts forged with Rito, Zora, and Gorons; <strong>Ganondorf</strong> (round-eared 100-year male) rules the Gerudo with pointed-eared aides <strong>Kotake &amp; Koume</strong> <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Blended Parallel &amp; Synthesis</div>
          <ul>
            <li>Rauru's Temple of Time legend cleanly echoes <em>Skyward Sword</em>'s Gates of Time, while the Master Sword rests hidden in Great Hyrule Forest (which Calamo says is <em>"bursting with sacred power"</em>) <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Early Hyrule is bilingual (Zonai Letters + Old-Hyrulean); across eras, <strong>Kakariko Village</strong> becomes Hyrule's recurring hub for deciphering ancient scripts (Book of Mudora, Ancient Sky Book, Zonai Letters, Old-Hyrulean) <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>[N3] Ancient Scripts &amp; The Kakariko Epigraphic Hub</h4>
            <p>Across four games, Kakariko Village (ancestral Sheikah home) is always where ancient scripts are kept or translated: <strong>Book of Mudora</strong> (House of Books south of Kakariko in <em>ALttP</em>), <strong>Ancient Sky Book</strong> (Impaz in Old Kakariko / Shad in Kakariko basement in <em>TP</em>), <strong>Zonai Letters</strong> (Tauro at Kakariko's Ring Ruins), and <strong>Ancient Hyrulean</strong> (Wortsworth's lab in Kakariko) <span class="tag tag-fact">[FACT]</span>.</p>
            <p><em>Master Works</em> p. 434 separates everyday <strong>Zonai Letters</strong> from rare magical <strong>Ancient Zonai Letters</strong> (mirroring Oocca Sky Writing's spell-activation role), while Old-Hyrulean runs right alongside them.</p>
          </div>
          <div class="drawer-box">
            <h4>[N5] Gerudo Ear-Shape Mechanics (Pointed &rarr; Rounded &rarr; Pointed)</h4>
            <p>In original <em>OoT</em>, Ganondorf shifts from rounded ears (Child) to pointed ears (Adult) after gaining the Triforce of Power, proving divine influence can alter ear shape within one lifetime <span class="tag tag-fact">[FACT]</span> (backed visually by <em>WW</em>'s Helmaroc King hunting long-eared girls and Outset Island's Abe vs. sons Joel and Zill). Pre-Founding Gerudo cooperated with the Zonai (Lightning Temple), giving Founding Gerudo pointed ears; turning away from the gods under Ganondorf and dark-magic-prolonged Kotake &amp; Koume over ~400 years (plus Sonia's plural <em>"desert tribes"</em> and round-eared human intermarriage) plausibly shifts Non-Arrival Gerudo ears to rounded by <em>OoT</em> <span class="tag tag-theory">[THEORY]</span>.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Master Works</em> Pt. 1 pp. 422, 434; Pt. 2 pp. 374, 383, 413 (R5, R6); <em>Zelda Notes</em> "The Altar" (R12); <em>Age of Imprisonment</em> 00:18:40, 01:28:15, 01:48:34 (R9).</div>
      </div>
    </div>
  </section>

  <!-- THE SPLIT HINGE -->
  <section class="hinge-card" id="hingeCard" data-has-tough="true">
    <div class="hinge-head" role="button" tabindex="0" aria-expanded="false">
      <div>
        <div class="hinge-title">&#9889; THE SPLIT HINGE (Year 0): Princess Zelda's Arrival vs. Non-Arrival <span class="tag tag-theory">[THEORY]</span> <span class="tag tag-tough">[TOUGH SELL]</span></div>
        <p class="hinge-sub">Multiple on-screen anomalies concentrate at the exact moment of the Upheaval, offering stronger mechanical leverage than <em>Hyrule Historia</em>'s off-screen Hero of Time death (click to expand full audit &amp; closed-loop caveat).</p>
      </div>
      <span class="expand-pill">&#9656; Note N9 &amp; Candidates</span>
    </div>
    <div class="candidate-pills" role="button" tabindex="0">
      <div class="cand-chip"><strong>A.</strong> Sage of Time + Triforce Collision &amp; Light Dragon Exclusion <span class="tag tag-theory">[THEORY]</span></div>
      <div class="cand-chip"><strong>B.</strong> Simultaneous Master Sword Shard Displacement <span class="tag tag-theory">[THEORY]</span></div>
      <div class="cand-chip"><strong>C.</strong> Secret Stone Duplication (7&rarr;8&rarr;7&rarr;6) <span class="tag tag-fact">[FACT]</span></div>
      <div class="cand-chip"><strong>D.</strong> Fallback: <em>Skyward Sword</em> Demise Paradox <span class="tag tag-tough">[TOUGH SELL]</span></div>
    </div>
    <div class="drawer">
      <div class="drawer-grid">
        <div class="drawer-box">
          <h4>[N9] Candidate Breakdown (Option 1 + Option 2a Combo)</h4>
          <p><strong>Verified Benchmark (<em>OoT</em>) <span class="tag tag-fact">[FACT]</span>:</strong> The only mechanically verified split happens when a Sage of Time executes a severed one-way jump causing a Triforce conservation collision (shattering Adult Courage into 8 shards; splitting untouched Child Triforce in a "divine prank").</p>
          <p><strong>Candidate A (Arrival Split + Draconification Reset) <span class="tag tag-theory">[THEORY]</span>:</strong> Zelda makes an identical one-way Sage of Time jump. If her glowing Triforce hand crest in <em>BotW</em>/<em>TotK</em> denotes physical custody (unconfirmed in <em>Master Works</em>, which calls it "sealing power"), then <strong>(1)</strong> arriving creates an immediate split because two Triforces cannot coexist in one timeline, and <strong>(2a)</strong> when Zelda later draconifies into an immortal, mindless dragon (failing <em>Skyward Sword</em>'s mortal-only wielding law), the full Triforce returns intact to the Sacred Realm where it awaits <em>ALttP</em>.</p>
          <p><strong>Candidates B &amp; C <span class="tag tag-theory">[THEORY]</span>:</strong> <em>AoI</em> confirms a <strong>Master Sword shard</strong> arrived simultaneously with Zelda (compounding the hinge shock, unlike the full Decayed Sword which crosses too late via the Altar), alongside Rauru's duplicated Secret Stone (7&rarr;8&rarr;7&rarr;6). <em>(Oracle of Ages is disqualified because Ralph's erasure proves single-timeline mutable causality.)</em></p>
        </div>
        <div class="drawer-box tough-box">
          <h4>Honest Friction Check <span class="tag tag-tough">[TOUGH SELL]</span></h4>
          <p><strong>Closed-Loop Locks <span class="tag tag-fact">[FACT]</span>:</strong> Before Zelda falls in <em>TotK</em>, Ganondorf already knows Link's name, the 7th castle mural already depicts the Light Dragon, and pre-Upheaval <em>BotW</em> Voice Memories already mention Calamo's Ancient Tree Stump. A split therefore relies on cosmic artifact rejection shedding a Non-Arrival track rather than Zelda averting her own future.</p>
          <p><strong>Nintendo's 2026 Website Chart <span class="tag tag-fact">[FACT]</span>:</strong> Nintendo Japan's Sept 2026 Chronicle lists Hyrule's founding twice (placing Rauru in the Calamity era), though it draws no connecting line from the classic branches and omits the "New/Reborn" (<em>Shinsei</em>) label used for <em>Spirit Tracks</em>.</p>
        </div>
      </div>
      <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Master Works</em> Pt. 1 pp. 387, 408; Pt. 2 pp. 383, 407 (R5, R6); <em>Skyward Sword</em> mortal-only rule (R7); <em>OoT</em>/<em>WW</em>/<em>TP</em> scripts (R13); <em>TotK</em>/<em>Zelda Notes</em> (R12, R14); <em>Oracle of Ages</em> script (R16); Sept 2026 Chronicle (R3).</div>
    </div>
  </section>

  <!-- PART 2: PARALLEL SPLIT TIMELINE -->
  <div class="section-bar">
    <h2>Part 2. Parallel History Through Time (Arrival vs. Non-Arrival)</h2>
    <span class="section-hint">Both branches progress in parallel along ~100-year and ~400-year benchmarks; click any row for receipts</span>
  </div>

  <section class="grid-card" aria-label="Parallel Split Timeline">
    <div class="col-head-4">
      <div>Approx. Clock</div>
      <div class="head-arrival">Arrival Branch (Imprisoning War / Downfall / Wilds)</div>
      <div class="head-nonarrival">Non-Arrival Branch (Classic Pre-Split / Child / Adult)</div>
      <div class="head-parallel">Key Parallel &amp; Note</div>
    </div>

    <!-- ROW 1: YEAR 0 -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-4" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">Year 0</div>
            <div class="era-clock">Zelda Arrives vs. Does Not Arrive</div>
          </div>
          <span class="expand-pill">&#9656; Note N6 &amp; Blueprint</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Arrival Branch</div>
          <ul>
            <li><strong>Zelda Arrives:</strong> Enhanced light beam during Molduga attack alerts Ganondorf to the Secret Stones' true power <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Puppet Zelda murders Sonia; Ganondorf steals her stone; <strong>Imprisoning War</strong> (<em>TotK</em> / <em>AoI</em>) <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>Knight Construct &amp; Calamo</strong> hold off Ganondorf's surface army and Forbidden Construct; Rauru seals Ganondorf beneath Hyrule Field <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Hyrule Castle built over seal; Temple of Time raised; Lenalia carves murals &amp; 13 tablets; Mineru erases Construct; Zelda becomes Light Dragon <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Non-Arrival Branch</div>
          <ul>
            <li><strong>No Zelda Arrives:</strong> No enhanced Molduga beam and no Puppet Zelda decoy; Rauru &amp; Sonia likely survive; no subterranean seal beneath Hyrule Castle <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Early Shades/evil spirits crisis (potentially unleashed by Non-Arrival Ganondorf and/or Kotake &amp; Koume without a Secret Stone) sparks the <strong>War of the Bound Chest</strong> <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Picori descend from the sky with the Picori Blade &amp; Light Force for the Hero of Men (unknown identity) <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Key Parallel &amp; Note</div>
          <ul>
            <li><strong>Same era, different outcome:</strong> No Master Sword is known in either branch yet <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Early <strong>King Gustaf</strong> can already be alive or soon born on both lines (explaining Mount Gustaf in <em>BotW</em>/<em>TotK</em>) <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Without Demon King Ganondorf uniting all tribes permanently, the Non-Arrival branch stays open for later civil war <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>Molduga Attack Caveat &amp; Kotake/Koume's Playbook</h4>
            <p><strong>Honest Note on <em>Master Works</em> p. 382:</strong> <em>Master Works</em> speculates from an in-universe historian's view that Hyrule might have met its "Demise" without Zelda (assuming Ganondorf still became Demon King). This model notes that removing Zelda also removes both the boosted light beam and the Puppet Zelda decoy used to ambush Sonia <span class="tag tag-theory">[THEORY]</span>.</p>
            <p><strong>False Fealty Blueprint:</strong> Non-Arrival Ganondorf dies unremarkably without godly power, while Kotake &amp; Koume (whose names literally appear in <em>Wind Waker</em> Hylian on <em>TotK</em> Ganondorf's Gloom Sword alongside an inverted castle crest) save their false-fealty playbook for <em>OoT</em> <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</p>
          </div>
          <div class="drawer-box">
            <h4>[N6] Checking the Minish Cap 100-Year Clock</h4>
            <p>The Minish Door opens once every <strong>100 years</strong>. Because Minister Potho's grandmother saw a peaceful opening a century before <em>The Minish Cap</em>, at least <strong>two 100-year cycles (~200 yrs)</strong> separate the War of the Bound Chest from <em>The Minish Cap</em> <span class="tag tag-fact">[FACT]</span>.</p>
            <p><strong>Full Non-Arrival Sum:</strong> Founding &rarr; Bound Chest (~10-50) &rarr; <em>MC</em> (~200) &rarr; unseen Four Sword Hero (~20-50) &rarr; <em>FS</em> ("generations later", ~100-150) &rarr; Civil War &rarr; <em>OoT</em> (~30-50) = <strong>~360 to 500 years</strong>, fitting <em>Hyrule Historia</em> p. 90 ("over four hundred years") <span class="tag tag-theory">[THEORY]</span>.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Hyrule Historia</em> pp. 77, 90 (R4); <em>Master Works</em> Pt. 1 p. 393; Pt. 2 p. 413 (R5, R6); <em>Age of Imprisonment</em> transcript (R9).</div>
      </div>
    </div>

    <!-- ROW 2: ~YEAR 50-250 -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-4" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">~Year 50–250</div>
            <div class="era-clock">Early Seal Leak vs. Force Era</div>
          </div>
          <span class="expand-pill">&#9656; Note N7 (Bunshin)</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Arrival Branch</div>
          <ul>
            <li><strong>Early <em>Bunshin</em> Leak &amp; Seal Reinforcement:</strong> Before the post-war subterranean purification retrofit is completed (<em>Master Works</em> p. 393), sealed Ganondorf's malice projects an autonomous <em>bunshin</em> (alter ego) <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>That offshoot breaches the Sacred Realm and claims the full Triforce, prompting the Seven Sages &amp; surviving Knights of Hyrule to seal the Sacred Realm and reinforce the castle seal <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Non-Arrival Branch</div>
          <ul>
            <li><strong>Peaceful Consolidation &amp; Force Era:</strong> At least two 100-year Minish Door cycles pass (Potho's grandmother witnesses the first; <strong><em>The Minish Cap</em></strong> occurs around Year ~200–250) <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>King Gustaf befriends the Wind Tribe; Vaati shatters the Picori Blade; Four Sword is forged; <strong><em>Four Swords</em></strong> follows <em>"generations later"</em> <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Key Parallel &amp; Note</div>
          <ul>
            <li>Two 100-year cycles keep the Non-Arrival clock tight inside ~400–500 years <span class="tag tag-theory">[THEORY]</span>.</li>
            <li><em>ALttP</em>'s Japanese manual uses explicit hearsay grammar (<em>sō desu</em>), explaining how oral folklore compressed Rauru's war and the early <em>bunshin</em> sealing into one Imprisoning War <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>[N7] Japanese Script Receipts: <em>Bunshin</em>, <em>Matōzoku</em> &amp; Seal Retrofit</h4>
            <p><strong>Exact Shared Term <span class="tag tag-fact">[FACT]</span>:</strong> Both <em>ALttP</em> (for Agahnim) and <em>TotK Master Works</em> (for Phantom Ganon) use the exact same Japanese word: <strong>分身 (<em>bunshin</em>, "split body / alter ego")</strong>. <em>Hyrule Historia</em> p. 119 also confirms Ganondorf's evil thoughts spawn Shadow Links across space and time.</p>
            <p><strong>Hearsay &amp; Knights <span class="tag tag-fact">[FACT]</span>:</strong> <em>ALttP</em>'s Japanese manual calls Ganondorf <em>Matōzoku</em> ("Demon/Magic Thief Clan") and ends his blood-stained laugh with hearsay grammar (<em>warai-tsuzuketa sō desu</em>, "reportedly kept laughing loudly"). In <em>AoI</em>, the Knight Construct, Calamo, and Hyrule's surface soldiers holding back Ganondorf's army directly supply the "Knights defending the Sages" beat.</p>
            <p><strong>Open Retrofit Window <span class="tag tag-fact">[FACT]</span>:</strong> <em>Master Works</em> p. 393 confirms a newer subterranean structure was added beneath Hyrule Castle <em>after</em> the Sealing War specifically to strengthen the seal and purification (with no fixed date given).</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>ALttP</em> Japanese manual &amp; script; <em>Master Works</em> Pt. 1 p. 393 (R5); <em>Hyrule Historia</em> pp. 92–93, 119 (R4); <em>Age of Imprisonment</em> transcript 02:34:57–02:36:43 (R9).</div>
      </div>
    </div>

    <!-- ROW 3: ~YEAR 350-450 -->
    <div class="era-block" data-has-tough="true">
      <div class="era-row era-row-4" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">~Year 350–450</div>
            <div class="era-clock">Parallel <em>ALttP</em>/<em>OoX</em> &amp; <em>OoT</em> Nexus</div>
          </div>
          <span class="expand-pill">&#9656; Notes N7, N10</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Arrival Branch</div>
          <ul>
            <li><strong><em>A Link to the Past</em>:</strong> Centuries post-war, Ganon sends Agahnim (<em>bunshin</em>); Link slays Ganon's <em>bunshin</em> at the Pyramid of Power (same footprint as Hyrule Castle / rumored "Temple of Light") and wishes for his peaceful world back, leaving Mummydorf untouched below <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</li>
            <li><strong><em>Oracle of Seasons &amp; Ages</em></strong> (before <em>LA</em>, per <em>HH</em> pp. 97–102): ~400-year-old <strong>Kotake &amp; Koume (Twinrova)</strong> sacrifice themselves to imperfectly revive a mindless Ganon; 400 yrs prior in Labrynna aligns near Founding when Jabu-Jabu was young <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</li>
            <li><strong><em>Link's Awakening</em>:</strong> Link meets Malon &amp; Talon in Holodrum first, giving personal memory roots for Marin &amp; Tarin in the Wind Fish's dream <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Non-Arrival Branch</div>
          <ul>
            <li><strong>Hyrulean Civil War &amp; <em>Ocarina of Time</em>:</strong> Early pacts fracture into civil war before a king reunifies Hyrule; the hidden Master Sword is rediscovered and placed in the Temple of Time (by an older Rauru or later Hylian Sage Rauru) <span class="tag tag-theory">[THEORY]</span>.</li>
            <li><strong>Kotake &amp; Koume</strong> (~400+ yrs old) recycle their <em>"false fealty"</em> blueprint with a new 100-year Gerudo male (<em>OoT</em> Ganondorf) targeting the Triforce (poisoning the forest, disrupting Goron food and Zora waters) <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Adult Zelda uses the Ocarina of Time to send Link back 7 years, triggering the <strong>Verified Child / Adult Split</strong> <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Key Parallel &amp; Note</div>
          <ul>
            <li><strong>THE PARALLEL NPC NEXUS:</strong> Because both branches hit ~Year 400 simultaneously, <em>OoT</em> NPCs (<strong>Malon, Talon, Ingo, Guru-Guru, Biggoron, Happy Mask Salesman, Tingle, King Zora, Jabu-Jabu</strong>) live in Holodrum &amp; Labrynna during <em>Oracles</em> due to the Imprisoning War's fallout <span class="tag tag-theory">[THEORY]</span>.</li>
            <li>Best window for Arrival-branch counterparts of <strong>Ruto &amp; Nabooru</strong> <span class="tag tag-tough">[TOUGH SELL]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>[N7] Why <em>ALttP</em> Link's Wish Leaves Mummydorf Intact</h4>
            <p>Neither the Japanese nor English <em>ALttP</em> script says Link wished to erase all evil across history <span class="tag tag-fact">[FACT]</span>. The Dark World fades automatically once <em>"Ganon, who touched the Triforce, has fallen,"</em> and <em>Hyrule Historia</em> confirms Link simply wished <em>"for peace to return to the world"</em> (reviving his uncle, the King, and recent victims), giving him zero reason to disturb an unknown sealed body far below Hyrule Castle.</p>
          </div>
          <div class="drawer-box tough-box">
            <h4>[N10] The Ruto, Nabooru &amp; <em>Zelda II</em> Towns Dilemma <span class="tag tag-tough">[TOUGH SELL]</span></h4>
            <p><strong>The Friction <span class="tag tag-fact">[FACT]</span>:</strong> <em>BotW</em> (<em>History of the Zora, Part Five</em>; <em>Mipha's Diary</em>) and <em>Creating a Champion</em> p. 401 tie Ruto and Nabooru to <em>OoT</em>-style Sage deeds, and <em>Zelda II</em> features Ruto, Nabooru, Rauru, Saria, and Darunia Towns right on the Arrival/Downfall branch.</p>
            <p><strong>The Best Wiggle Room <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>:</strong> (1) <em>TotK</em> (<em>Learnings of the Zora, Part Two</em>) strips out Jabu-Jabu, Vah Ruta, and Ruto's Sagehood, rewriting her story into a hazy waterfall climb (and <em>Master Works</em> omits Ruto and Nabooru completely). (2) <em>ALttP</em> GBA reframed Wise Men as Sages, and <em>ALBW</em> confirmed multi-race Downfall Sages (including Zora <strong>Queen Oren</strong>, honored by <strong>Oren Bridge</strong> in <em>BotW</em>/<em>TotK</em>). (3) <em>Zelda II</em>'s <strong>Mido</strong> (not a Sage in <em>OoT</em>) and <strong>Kasuto</strong> (an unseen Sage absent from <em>OoT</em>) already show its town roster does not map 1-to-1 to <em>OoT</em>! Parallel Arrival-branch counterparts of Ruto &amp; Nabooru around ~Year 400 (or an early Calamity) remain the cleanest fix.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Hyrule Historia</em> pp. 97–102 (R4); <em>Oracles</em> &amp; <em>LA</em> rosters (R18, R19); <em>Creating a Champion</em> p. 401 &amp; <em>BotW</em>/<em>TotK</em> Zora monuments (R11, R21).</div>
      </div>
    </div>

    <!-- ROW 4: CENTURIES LATER (3-WAY VIEW) -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-4" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">Centuries Later</div>
            <div class="era-clock">Three Active Branches</div>
          </div>
          <span class="expand-pill">&#9656; Mindless Ganons &amp; 3 Branches</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Arrival Branch</div>
          <ul>
            <li><strong><em>A Link Between Worlds</em>:</strong> Yuga fuses his body/mind with mindless Ganon; Zora <strong>Queen Oren</strong> awakens as a Sage (later honored by <strong>Oren Bridge</strong> in <em>BotW</em>/<em>TotK</em>); Lorule's Triforce restored <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong><em>Tri Force Heroes</em></strong> &rarr; <strong><em>Echoes of Wisdom</em></strong> (placed here Nov 2024): Gerudo, Gorons, Sea &amp; River Zora, and Jabu-Jabu thrive; Hyrule Castle briefly pulled into Still World then restored intact; Golden Era begins <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Non-Arrival Branch (Child &amp; Adult)</div>
          <div class="branch-subgrid">
            <div class="mini-branch">
              <div class="mini-branch-title">Child Branch <span class="tag tag-fact">[FACT]</span></div>
              <ul>
                <li><em>Majora's Mask</em> (Link searches for Navi in Termina).</li>
                <li>Ganondorf's failed execution ("divine prank") &amp; Twilight Realm exile.</li>
                <li><em>Twilight Princess</em> (hundreds of yrs post-<em>OoT</em>; Snowpeak Ruins, Oocca, Ganondorf slain).</li>
                <li><em>Four Swords Adventures</em> (Shadow Links, Vaati, reincarnated Ganondorf sealed).</li>
              </ul>
            </div>
            <div class="mini-branch">
              <div class="mini-branch-title">Adult Branch <span class="tag tag-fact">[FACT]</span></div>
              <ul>
                <li>No Hero present; gods flood Hyrule.</li>
                <li><em>The Wind Waker</em> (centuries post-<em>OoT</em>; Kokiri in Korok form, Zora transformed into Rito via Valoo, Old Hyrule drowned with Master Sword in Ganondorf's skull).</li>
                <li><em>Phantom Hourglass</em> &rarr; <em>Spirit Tracks</em> (Tetra founds <strong>New Hyrule</strong> / <em>Shinsei Hairaru</em>).</li>
              </ul>
            </div>
          </div>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Key Parallel &amp; Note</div>
          <ul>
            <li><strong>Demographic Proof:</strong> <em>Echoes of Wisdom</em> confirms Gerudo, Gorons, Sea Zoras, and Jabu-Jabu never vanished on the Arrival branch <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>Castle Safety:</strong> Unlike <em>OoT</em>, <em>TP</em>, and <em>WW</em>, Hyrule Castle survives intact here <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>Why Mindless Post-<em>ALttP</em> Ganons Fit Mummydorf</h4>
            <p>Across the Arrival branch after <em>ALttP</em>, every revival is either feral or needs a host body: Twinrova's botched rite yields a <em>"mindless, raging"</em> beast (<em>Oracles</em>), Yuga must fuse his own mind/body with Ganon (<em>ALBW</em>), 1986 <em>LoZ</em> Ganon is feral, and <em>BotW</em> Calamity Ganon desperately builds a cocoon body <span class="tag tag-fact">[FACT]</span>. That degradation matches Ganondorf's true cunning mind staying pinned beneath Hyrule Castle by Rauru's arm <span class="tag tag-theory">[THEORY]</span>.</p>
          </div>
          <div class="drawer-box">
            <h4>Snowpeak Ruins &amp; Late Child/Adult Branches</h4>
            <p>In <em>Twilight Princess</em>, Snowpeak Ruins sits in the frozen northwest with cannons, an armory, and portraits of the City in the Sky, Arbiter's Grounds, and a Rauru-like wise man (consistent with an old frontier royal military outpost) <span class="tag tag-fact">[FACT]</span>. Because Rauru's subterranean seal never existed on the Non-Arrival branch, destroying or flooding Hyrule Castle in <em>OoT</em>, <em>TP</em>, or <em>WW</em> creates zero continuity clash.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Hyrule Historia</em> pp. 110–134 (R4); Nintendo Nov 2024 <em>Echoes of Wisdom</em> placement (R3); <em>Twilight Princess</em> script (R20).</div>
      </div>
    </div>

    <!-- ROW 5: ERA OF DECLINE -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-4" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">Era of Decline</div>
            <div class="era-clock"><em>LoZ</em> &amp; <em>AoL</em></div>
          </div>
          <span class="expand-pill">&#9656; Note N8 (Castle Seal)</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Arrival Branch</div>
          <ul>
            <li><strong>Tragedy of Zelda I &rarr; <em>The Legend of Zelda</em> &rarr; <em>The Adventure of Link</em>:</strong> Without the full Triforce, Hyrule's borders recede into regional "Lesser Hyrule" with the court at <strong>North Castle</strong> <span class="tag tag-fact">[FACT]</span>.</li>
            <li>Central Hyrule Castle remains safely off-map and intact under Royal Taboo; a feral Ganon is destroyed and Link reunites the Triforce to wake Zelda I <span class="tag tag-fact">[FACT]</span> <span class="tag tag-theory">[THEORY]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Non-Arrival Branch</div>
          <ul>
            <li><em>(Child and Adult branches continue independently per official chronology; no Hyrule Castle seal constrains them.)</em></li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Key Parallel &amp; Note</div>
          <ul>
            <li><strong>Zero Hyrule Castle Destructions</strong> occur anywhere on the Arrival branch between Rauru's seal and the Great Calamity, keeping the purification cornerstone intact <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>[N8] Lesser Hyrule, North Castle &amp; The Royal Taboo</h4>
            <p><strong>Off-Map Safety <span class="tag tag-fact">[FACT]</span>:</strong> <em>Encyclopedia</em> places <em>LoZ</em>'s Lesser Hyrule in the northeast corner of the <em>ALttP</em>/<em>ALBW</em> map, with <em>AoL</em>'s North Castle far north of Death Mountain. Central Hyrule Castle sits outside the Era of Decline's conflict zone.</p>
            <p><strong>Royal Taboo <span class="tag tag-fact">[FACT]</span>:</strong> <em>Master Works</em> pp. 393–394 confirms the passages beneath Hyrule Castle were barricaded and declared forbidden ground as Zonai blood thinned and true history faded into vague myth.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Hyrule Historia</em> pp. 106, 109 (R4); <em>Master Works</em> Pt. 1 pp. 393–394 (R5).</div>
      </div>
    </div>

    <!-- ROW 6: >10,000 YEARS LATER -->
    <div class="era-block" data-has-tough="false">
      <div class="era-row era-row-4" role="button" tabindex="0" aria-expanded="false">
        <div class="cell era-meta">
          <div>
            <div class="era-title">&gt;10,000 Years Later</div>
            <div class="era-clock">The Wilds Era</div>
          </div>
          <span class="expand-pill">&#9656; Note N8 &amp; JP Dark Beast</span>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Arrival Branch</div>
          <ul>
            <li><strong>Age of Recurring Calamities (&gt;10,000 yrs ago):</strong> Mindless, vessel-hungry Malice/Calamity Ganons leak repeatedly from Mummydorf (Japanese <em>BotW</em> confirms he <em>obsessively refuses to give up on revival</em>) <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>10,000 yrs ago:</strong> Ancient Sheikah Divine Beasts &amp; Guardians seal Calamity Ganon <span class="tag tag-fact">[FACT]</span>.</li>
            <li><strong>100 yrs ago &rarr; <em>BotW</em> &rarr; <em>TotK</em>:</strong> Great Calamity damages Hyrule Castle; purification fails; Upheaval wakes Mummydorf; Zelda jumps back (closing the loop); Ganondorf destroyed; 6 Secret Stones remain <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Non-Arrival Branch</div>
          <ul>
            <li><em>(Classic Child and Adult branches remain independent.)</em></li>
          </ul>
        </div>
        <div class="cell">
          <div class="cell-mobile-label">Key Parallel &amp; Note</div>
          <ul>
            <li><em>Master Works</em> p. 368 confirms Depths mine names (e.g., Tarrey Abandoned Mine) are modern labels over geologically safe mirrored terrain, not ancient prophecies <span class="tag tag-fact">[FACT]</span>.</li>
          </ul>
        </div>
      </div>
      <div class="drawer">
        <div class="drawer-grid">
          <div class="drawer-box">
            <h4>Japanese <em>BotW</em> Dark Beast Fix &amp; Depths Mines</h4>
            <p><strong>Dark Beast Translation Fix <span class="tag tag-fact">[FACT]</span>:</strong> English <em>BotW</em> mistranslated Zelda as saying Dark Beast Ganon <em>"gave up on reincarnation."</em> The Japanese text actually says <em>"a form gone berserk from his obsessive refusal to give up on revival"</em>, confirming Calamity Ganon was actively trying to rebuild a physical body inside his cocoon.</p>
            <p><strong>Depths Mines Naming <span class="tag tag-fact">[FACT]</span>:</strong> <em>Master Works</em> p. 368 states ruin names include present-day labels and explains their alignment under modern towns via mirrored safe topography between Surface and Depths.</p>
          </div>
        </div>
        <div class="drawer-refs"><strong>Primary Sources:</strong> <em>Master Works</em> Pt. 1 pp. 393–394, 424; Pt. 2 pp. 368, 407 (R5, R6); Japanese <em>BotW</em> Dark Beast dialogue.</div>
      </div>
    </div>
  </section>

  <!-- PRIMARY SOURCES ACCORDION -->
  <section class="ref-card" id="refCard">
    <div class="ref-head" role="button" tabindex="0" aria-expanded="false">
      <span>Primary Sources &amp; Book References (R1–R21, With Page Numbers)</span>
      <span class="expand-pill">&#9656; Click to View Full List</span>
    </div>
    <div class="drawer">
      <ul class="ref-columns">
        <li><strong>[R1]</strong> Eiji Aonuma &amp; Hidemaro Fujibayashi interview, <em>IGN</em> (Dec 11, 2023): Avoiding strict timeline constraints and favoring player interpretation.</li>
        <li><strong>[R2]</strong> Eiji Aonuma interview, <em>Zelda Universe</em> archive (Dec 29, 2017): <em>"history is always kind of imaginative. It's left to the person who writes the book."</em></li>
        <li><strong>[R3]</strong> Nintendo Japan 40th-Anniversary Chronicle (Sept 2026) &amp; Nintendo official history page (<em>Echoes of Wisdom</em> added Nov 26, 2024).</li>
        <li><strong>[R4]</strong> <em>Hyrule Historia</em> (Dark Horse, 2013): p. 17 (Demise); pp. 70–77 (Creation, <em>SS</em>, Era of Chaos, Prosperity); pp. 84–93 (<em>OoT</em>, Twinrova p. 90, Downfall &amp; IW); pp. 97–102 (<em>Oracles</em> before <em>LA</em>); pp. 106–109 (Decline/<em>AoL</em>); pp. 110–134 (Child &amp; Adult branches; Shadow Links p. 119).</li>
        <li><strong>[R5]</strong> <em>Tears of the Kingdom Master Works</em> (JP, Aug 2024), Pt. 1 (Ch. 3 History): p. 379 (Environmental Temples); p. 382 (Zelda counterfactual); p. 387 (Draconification); pp. 393–394 (Castle seal, post-war reinforcement, Royal Taboo); p. 408 (Stone duplication); pp. 422–426 (Pilgrimage, Calamities); p. 434 (Zonai Letters vs. Ancient Zonai Letters &amp; Old-Hyrulean).</li>
        <li><strong>[R6]</strong> <em>Tears of the Kingdom Master Works</em> (JP, 2024), Pt. 2: p. 368 (Abandoned Mines naming &amp; mirrored geology); p. 370 (Type 1/Type 2 ruins); p. 374 (Gerudo 100-yr rule); p. 380 (Zonai third eye &amp; Sheikah crest); p. 381 (Zonai-to-Hylian theory); pp. 383, 407 (Secret Stone 7-8-7-6 ledger, Sonia progenitor); p. 413 (Kotake &amp; Koume).</li>
        <li><strong>[R7]</strong> <em>Skyward Sword</em> (2011) script: Triforce mortal-only law, Fi on Demise, Life Tree, Sealed Temple, Lanayru Timeshift Stones &amp; Ancient Robots.</li>
        <li><strong>[R8]</strong> Nintendo press site &amp; <em>Hyrule Warriors: Age of Imprisonment</em> (Nov 6, 2025) official character/boss docs (Knight Construct, Forbidden Construct, Calamo).</li>
        <li><strong>[R9]</strong> <em>Age of Imprisonment</em> verbatim cutscene transcript: Sonia's Envoy Masks (00:17:59), plural desert tribes (00:18:40), Rauru's ancestral downfall deduction (02:11:51), Master Sword shard core (01:48:21), Calamo's Korok lifecycle (02:18:49), Lenalia's murals &amp; Mineru's erasure order (02:52:28–02:52:55).</li>
        <li><strong>[R10]</strong> <em>The Legend of Zelda: Encyclopedia</em> (Dark Horse, 2018): pp. 10, 174 (Demise); pp. 13, 19 (timeline swap); pp. 30, 113 (Interlopers/Twili); pp. 45, 52–53 (Oocca, Wind Tribe); p. 65 (Great Sea); p. 115 (Ancient Sky Book); p. 118 (Book of Mudora).</li>
        <li><strong>[R11]</strong> <em>Breath of the Wild</em> (2017) &amp; <em>Creating a Champion</em> (2018): p. 362 (Zora history); p. 379 (Sacred Springs); p. 401 (Ruto, Nabooru, Gerudo ears); <em>Zelda's Awakening</em> &amp; <em>TotK</em> <em>Zelda's Wish</em> / Sonia's tattoo.</li>
        <li><strong>[R12]</strong> <em>Zelda Notes</em> Voice Memories (Switch 2 Editions, 2025): <em>"Ancient Tree Stump"</em>, <em>"The Altar"</em>, and <em>"Piercing Evil"</em>.</li>
        <li><strong>[R13]</strong> <em>OoT</em> (1998), <em>WW</em> (2002), <em>TP</em> (2006) scripts &amp; Aonuma interviews (<em>GamePro</em> 2002; <em>Nintendo Dream</em> 2007): Severed road between times, 8 Courage shards, "divine prank", Child/Adult split.</li>
        <li><strong>[R14]</strong> <em>Tears of the Kingdom</em> (2023) script: Ganondorf's opening dialogue, Light Dragon, Dragon's Tears, Wortsworth's 13 Tablet translations, Gloom Sword Koume/Kotake texture.</li>
        <li><strong>[R15]</strong> <em>Ocarina of Time</em> Master Sword item description (<em>"has the power to transcend time itself"</em>).</li>
        <li><strong>[R16]</strong> <em>Oracle of Ages</em> &amp; <em>Oracle of Seasons</em> (2001) scripts: Triforce summons, Harp of Ages 400-year gap, Impa/Veran Ralph-Ambi paradox warnings.</li>
        <li><strong>[R17]</strong> <em>History of the Zelda Timeline</em> documentation: <em>Hyrule Historia</em> vs. <em>Encyclopedia</em> placement of <em>Link's Awakening</em> and <em>Oracles</em>.</li>
        <li><strong>[R18]</strong> <em>Oracle of Seasons</em> &amp; <em>Oracle of Ages</em> character rosters: Malon, Talon, Ingo, Guru-Guru, Biggoron, Twinrova, Happy Mask Salesman, King Zora, Jabu-Jabu, Tingle.</li>
        <li><strong>[R19]</strong> <em>Link's Awakening</em> (1993 / 2019) instruction booklet &amp; lore: Marin (resembling Zelda; counterpart to Malon) and Tarin (counterpart to Talon).</li>
        <li><strong>[R20]</strong> <em>Twilight Princess</em> (2006) script: Japanese <em>Tenkūjin</em> (Shad), Dominion Rod, Owl Statues, Snowpeak Ruins, Temple of Time.</li>
        <li><strong>[R21]</strong> <em>BotW</em> / <em>TotK</em> / <em>ALBW</em> / <em>AoL</em> records: <em>History of the Zora, Part Five</em>, <em>Learnings of the Zora, Part Two</em>, Queen Oren &amp; Oren Bridge, and <em>Zelda II</em> town roster (Mido &amp; Kasuto).</li>
      </ul>
    </div>
  </section>

</div>

<script>
(function() {
  // Toggle individual era blocks
  function bindToggle(trigger, container) {
    function toggle() {
      var isOpen = container.classList.toggle('open');
      trigger.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
    }
    trigger.addEventListener('click', toggle);
    trigger.addEventListener('keydown', function(e) {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        toggle();
      }
    });
  }

  var eraBlocks = document.querySelectorAll('.era-block');
  eraBlocks.forEach(function(block) {
    var row = block.querySelector('.era-row');
    bindToggle(row, block);
  });

  var hingeCard = document.getElementById('hingeCard');
  bindToggle(hingeCard.querySelector('.hinge-head'), hingeCard);
  bindToggle(hingeCard.querySelector('.candidate-pills'), hingeCard);

  var refCard = document.getElementById('refCard');
  bindToggle(refCard.querySelector('.ref-head'), refCard);

  // Expand All / Collapse All
  var allExpanded = false;
  var btnToggleAll = document.getElementById('btnToggleAll');
  btnToggleAll.addEventListener('click', function() {
    allExpanded = !allExpanded;
    var allContainers = document.querySelectorAll('.era-block, #hingeCard, #refCard');
    allContainers.forEach(function(c) {
      c.classList.toggle('open', allExpanded);
    });
    btnToggleAll.textContent = allExpanded ? 'Collapse All Notes' : 'Expand All Notes';
  });

  // Filter: All vs Tough Sell
  var btnAll = document.getElementById('btnFilterAll');
  var btnTough = document.getElementById('btnFilterTough');

  btnAll.addEventListener('click', function() {
    btnAll.classList.add('active');
    btnTough.classList.remove('active');
    document.querySelectorAll('[data-has-tough]').forEach(function(el) {
      el.classList.remove('hidden-by-filter');
    });
  });

  btnTough.addEventListener('click', function() {
    btnTough.classList.add('active');
    btnAll.classList.remove('active');
    document.querySelectorAll('[data-has-tough]').forEach(function(el) {
      var isTough = el.getAttribute('data-has-tough') === 'true';
      el.classList.toggle('hidden-by-filter', !isTough);
      if (isTough) el.classList.add('open');
    });
  });

  // Print / Landscape PDF
  document.getElementById('btnPrint').addEventListener('click', function() {
    window.print();
  });
})();
</script>
</body>
</html>

