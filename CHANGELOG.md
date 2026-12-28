# Changelog picturesofthefuture.de

## 28.12.2026 — Szenariorahmen: Herleitung mit konkreten Daten

- `/szenariorahmen/`: Herleitung in vier Schritten (162 Elemente → 101 relevante → 69 Faktoren → 9 Schlüssel-
  unsicherheiten → 2 Achsen → 4 Szenarien) mit allen 162 Elementen zum Aufklappen, Bewertungsmatrix 5 × 5 und
  Szenariokreuz. Quelle: `viseon-vom-element-zum-szenario.pdf`, `VISEON_162-Elemente_Ueberblick.pdf` (Entwurfsstand).
  Von Hand gesetzt (`<!-- herleitung -->`), nicht aus `grafiken.py`. Einflussmatrix vom November jetzt aufklappbar.
- Startseite, `/szenariorahmen/`, `/szenarien/`: Werkzeug-Verweis auf `https://foresight-agent.com/` statt auf
  picturesoftomorrow.com (Kennung `tool-foresight-agent` statt `tool-pot`). Quellenangaben der Läufe vom 17.11. bleiben.
- `weiterleitungen.py`: `lastmod` je Seite. Auftrag Prof, 28.12.2026.

## 28.12.2026 — Flyer „Foresight-Agent“: Ziel

- Startseite: Der Flyer verlinkt jetzt auf `https://foresight-agent.com/` statt auf
  `https://operation-zukunft.de/foresight-agent.html`. Auftrag Prof, 28.12.2026.

## 27.12.2026 — Flyer „Foresight-Agent“ nach oben

- Startseite: Flyer steht jetzt direkt unter dem Einstieg (nach dem Filmstreifen, vor „Das Vorgehen“) statt nach
  „Fragen und Antworten“. Inhalt unverändert. Auftrag Prof, 27.12.2026.

## 27.12.2026 — Flyer „Foresight-Agent“: Preis

- Startseite: Preis im Flyer „ab 295 €“ → „ab 495 €“, wie auf `https://operation-zukunft.de/foresight-agent.html`.
  Auftrag Prof, 27.12.2026.

## 25.12.2026 — Flyer „Foresight-Agent“

- Startseite: Flyer vor dem Aufruf, verlinkt auf `https://operation-zukunft.de/foresight-agent.html`
  (Kennung `cta-foresight-agent`). Preis und Texte dort zuerst ändern, dann hier. Auftrag Prof, 25.12.2026.

## 21.11.2026 — IndexNow-Schlüsseldatei

- `d21cc7535eb7c35b59bbe4409aab2510.txt` im Wurzelverzeichnis (Inhalt genau der Schlüssel, für Bing/IndexNow). Erstmeldung der Sitemap mit indexnow.sh (Ordner Meine Ablage).
  Die Datei nicht löschen oder umbenennen, sonst lehnt IndexNow künftige Meldungen ab (403).

## 18.11.2026 — Akzent Orange, volle Textbreite, Startseite neu gegliedert, Werksbild

- **Akzent** Magenta `#E04FD1` → Orange `#F4821F` (Token `--magenta` → `--akzent`), auch in `stats.html`,
  `favicon.svg` und der Wortmarke. Text auf Orange dunkel. Kontrast 7,36 : 1 auf `--grund`.
  Die Higgsfield-Bilder vom 17.11. behalten ihr magentafarbenes Licht (Liste in `bildstil.md`).
- **Textbreite:** Fließtext über die volle Inhaltsbreite (`--lese: 100%`) auf allen Seiten.
- **Startseite neu gegliedert:** Lage (Werksblock „VISEON AG auf einen Blick" mit Eckpunkten aus dem Briefing,
  Leitfrage „Was muss die VISEON AG tun, damit sie 2035 noch wettbewerbsfähig ist?" einzeilig ab 768 px) ·
  Vorgehen (Prozessgrafik als Oval mit Erklärungen) · Analyse der Frage und drei Schrittpaare mit Makroradar,
  Szenariokreuz und Windkanal-Ergebnis · Arbeitsteilung, Herkunft, Fragen, Aufruf. Keine „Bild NN"-Labels mehr.
- **Werksbild** `img/werk*` (GPT Image 2.6, Higgsfield) als Bild 00; `og:image` jetzt `img/og-werk.jpg`.
- **Gelöscht:** `img/start.avif`, `img/start.webp`, `img/start-560.avif`, `img/start-560.webp`,
  `img/start-760.avif`, `img/start-760.webp`, `img/og.jpg` (nicht mehr eingebunden).
- Cache-Buster `2026-11-18`.

## 17.11.2026 — Relaunch als Musterfall (vor Livegang)

**Vorher:** „VISEON Futures"-Dashboard (Stand 23.03.2026, nginx bei All-Inkl), gesichert in
`picturesofthefuture_de-quellen/archiv-2026-03/`. Entfallen: das zweite Szenario-Set mit
Eintrittswahrscheinlichkeiten, die Zeichnung „Paul · OpenClaw", der Tippfehler im Fuß.

**Fall:** VISEON AG, Jena (fiktiv), Profil nach Fallstudie Anhang A, Horizont 2035,
Fokusfrage und Strategie 2026 (8 Sprints) laut freigegebenem Briefing.

**Werkzeugläufe am 17.11.2026:**
- Squawk: Dossier Fokus „Optik und Elektronik", 140 Signale, 9 Faktoren, 45 Beurteilungen aus VISEON-Sicht, Radar; 0,03 $.
  Dabei das Squawk-Dossierschema um den Quelltyp `hinweis` erweitert (im Squawk-Repo, nicht committet).
- Pictures of Tomorrow: Fokuskarte v5/v6, zwei Läufe; gültig Lauf 2 mit Achsen KI-Durchdringung × Anbieterstruktur.
- Windkanal-Lab: Lauf L20261117-155128-7a70, Strategie 2026 gegen vier Welten; 0,21 $.

**Seiten:** Start, sechs Stationen, Über, Datenschutz, 404, stats.html; Weiterleitungen phase1–5.html;
`robots.txt`, `sitemap.xml` (9 Adressen), `llms.txt`.

**Gestaltung:** dunkler Grund, Magenta `#E04FD1` als einziger Akzent, Passepartout 16:9, Prozessleiste als
Filmstreifen; Space Grotesk, Inter, JetBrains Mono lokal. 12 Higgsfield-Bilder und 4 Szenariofilme
(Kling 3.0, 10 s, Loop), 94 Credits. Details: `designsystem.md`, `bildstil.md`.

**SEO/GEO nach Cluster-Standard:** ein JSON-LD-`@graph` je Seite (Person, Organisation, WebSite, WebPage/
AboutPage, LearningResource `#musterfall`, FAQPage auf der Startseite, VideoObject auf `/szenarien/`,
BreadcrumbList), erzeugt von `pflege/seo.py`; Werkzeugausgaben über `pflege/grafiken.py`.

**Offen:** Checkpoint 3 (Prüfbericht), Repo und Push, Zähler `api/potf/` auf pillkahn.de, Änderungen an
pillkahn.de/oekosystem und operation-zukunft.de, DNS-Umstellung.
