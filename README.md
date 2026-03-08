# Earth Cycles & Cultural Memory

**An interactive research tool exploring 4 million years of Earth's grand cycles — geomagnetic reversals, axial precession, climate catastrophes, and the cultural memory encoded in mythology.**

🌐 **[Live Demo →](https://yourusername.github.io/earth-cycles/)** *(update after deploying)*

---

## The Question

Did an earlier, precession-aware civilisation encode astronomical and geological knowledge into the myths, monuments, and sacred numbers that survived into recorded history?

This tool maps **177 historical events** across **14 data layers** and **8 independent cultural traditions** onto a unified temporal framework, revealing patterns that resist conventional explanation.

## What the Data Shows

- **The 25,772-year precession cycle** is encoded in Hindu Yugas (432×60=25,920), Babylonian king lists, Norse mythology, and Mesoamerican calendrics
- **Catastrophes cluster at specific precessional positions** — Laschamp AND Blake excursions both fall in Scorpius despite being 79,000 years apart
- **Agriculture appeared independently in 7+ regions** within 500 years of the Younger Dryas ending — wheat, rice, maize, potato, sorghum, taro, sunflower
- **The number 432** encodes both precession AND orbital mechanics across three unconnected continents
- **Neolithic chambers resonate at 110Hz** across sites separated by 3,000km — a frequency that shifts human brain activity
- **The dragon/serpent is the most universal myth** — present in every culture, with the Aboriginal Rainbow Serpent dating to 65,000 BP
- **Vedic cosmology matches modern science** — Day of Brahma = Earth's age with 95.2% accuracy

## The App

A single deployable HTML file with 11 interactive tabs:

| Tab | Description |
|-----|-------------|
| ✦ Celestial Sky | Real-time precession simulator with star field across 4 million years |
| ◎ Cosmic Wheel | Interactive SVG zodiacal wheel with event plotting |
| ◉ Nested Cycles | Animated visualisation of 7 orbital cycles nesting inside each other |
| 🗺 World Map | Leaflet-powered interactive map + 3D NASA Blue Marble globe with 45+ sites |
| ⦿ Resonance Web | Force graph of thematic connections across events |
| ≡ Echo Matrix | 17-motif cross-cultural comparison across 8 traditions |
| Timeline | 177 events with 14 filterable layers, zoom presets, and search |
| Patterns | 12 statistical findings |
| ★ Big Takeaways | Dashboard with gauges and the 10 most important findings |
| Forecast | 15 projections with field decay chart |
| About | Methodology, sources, and hypothesis |

## Data Layers

### Timeline (177 events across 14 layers)

Geomagnetic Reversals · Axial Precession · Climate & Catastrophe · Hominin Evolution · Cultural Memory & Myth · Structural Mysteries & Megaliths · Hindu/Vedic · Christianity/Bible · Chinese Tradition · Islam · Aztec/Mesoamerican · Norse/Germanic · Dark Cults/Occult · Atlantis/Thoth/Hermetica

### World Map (45+ sites across 8 categories)

Pyramids & Megaliths (every continent) · Underwater Structures · Ancient Observatories · Great Circle Alignment · Acoustic Resonance Sites · Antarctica (sub-ice terrain) · Aboriginal/Deep Memory Sites · Ancient Mining

### Echo Matrix (17 motifs × 8 traditions)

Global Flood · Gods Descend from Sky · Gods Teach Civilization · Gods Mate with Humans · Creation from Clay · Forbidden Knowledge · Multiple World Ages · Cosmic Serpent/Dragon · Dragon Guards Knowledge · Reptilian Rulers · Hero Slays Dragon · World Tree · The Number 432 · Death & Rebirth God · Celestial Catastrophe · Seven Sages · Primordial Ocean

## Quick Start

### Option 1: Open locally
```
git clone https://github.com/yourusername/earth-cycles.git
open index.html
```

### Option 2: GitHub Pages
1. Fork this repo
2. Go to Settings → Pages → Source: Deploy from branch → `main` / `/ (root)`
3. Your site will be live at `https://yourusername.github.io/earth-cycles/`

### Option 3: Any static host
Upload `index.html` to Netlify, Vercel, Cloudflare Pages, or any static hosting. Zero build step, zero dependencies beyond CDN-loaded libraries.

## Tech Stack

- **React 18** (CDN) — UI framework
- **Babel Standalone** (CDN) — JSX transpilation
- **Leaflet 1.9** (CDN) + **CartoDB Dark tiles** — Interactive world map
- **Three.js r128** (CDN) + **NASA Blue Marble** — 3D globe
- **Google Fonts** — Cormorant Garamond, Crimson Pro, JetBrains Mono
- **Zero build step** — Single HTML file, no npm, no bundler

## Project Files

```
earth-cycles/
├── index.html                              # The complete app (270KB)
├── data/
│   └── earth-cycles-data.json              # Structured database export (100KB)
├── film/
│   ├── the-great-year-screenplay.md        # 15-minute short film screenplay
│   └── the-great-year-sora-production-bible.md  # 49 shot-by-shot Sora prompts
├── README.md
└── LICENSE
```

## The Database

`data/earth-cycles-data.json` contains the complete structured dataset:

- **177 historical events** with layer, date, name, description, significance
- **11 forecast events** with category, urgency, data source, implication
- **9 cross-layer correlations** linking related events
- **7 orbital super-cycles** with periods and descriptions
- **5 Vedic cosmic cycles** with modern science matches and accuracy percentages
- **12 pattern findings** with titles and summaries
- **10 big takeaways** with stats
- **45+ georeferenced map sites** across 8 categories
- **Dashboard gauge data** for the Big Takeaways visualisation

Import it into Supabase, Firebase, MongoDB, or any database system.

## The Film

**"The Great Year"** — a 15-minute short film designed for AI-assisted production:

- `film/the-great-year-screenplay.md` — 4-act screenplay
- `film/the-great-year-sora-production-bible.md` — 49 individual Sora prompts, voiceover script, music cues for Suno AI, ElevenLabs voice settings, CapCut/DaVinci editing assembly guide

## Data Sources

**Geomagnetic:** ESA Swarm, NOAA WMM, GEOMAGIA50  
**Climate:** EPICA ice cores, marine isotope stages  
**Orbital:** NASA JPL  
**Archaeological:** Radiocarbon dating, OSL, LIDAR, GPR  
**Archaeoacoustics:** OTSF/PEAR Princeton, UCLA Dr. Ian Cook (110Hz study), University of Trieste  
**Mythological:** Enuma Elish, Atra-Hasis, Pyramid Texts, Edfu Texts, Rigveda, Vishnu Purana, Popol Vuh, Book of Enoch, Emerald Tablets, Plato's Timaeus/Critias, Norse Eddas, Quran  
**Cartographic:** Piri Reis (1513), Oronteus Finaeus (1531)  
**Stellar:** J2000 ecliptic coordinates with precession correction

## Contributing

This is a research tool, not a finished product. If you have:
- Additional archaeological sites to add to the world map
- Corrections to dates, descriptions, or cultural references
- New cross-cultural motifs or pattern findings
- Data sources that strengthen or challenge the hypothesis

Open an issue or submit a pull request.

## License

MIT License — see [LICENSE](LICENSE)

---

*"The probability of 8 independent civilizations developing 10+ identical narrative motifs by chance is astronomically low. Either these traditions were in contact, or they inherited a shared source predating all of them."*
