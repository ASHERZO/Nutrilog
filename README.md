# NutriLog 🥗

Persönliche Ernährungs-App mit KI-Rezeptgenerator, Makroanalyse und Einkaufslisten.
Inspiriert von Innerlog — gleiche Architektur, anderer Fokus.

---

## Features

- **Rezept-Generator** via GPT-4o mini — personalisiert auf dein Profil
- **Makro- & Nährstoffanalyse** (Protein, Carbs, Fett, Ballaststoffe, Zucker, gesättigte Fette)
- **Tagesbedarfs-Balken** zeigen % des Tagesziels pro Nährstoff
- **Kostenschätzung** in EUR/Portion
- **Einkaufslisten** — für einzelne oder mehrere Rezepte kombiniert
- **Sternebewertung** + KI lernt aus den letzten 5 Rezepten
- **Stammdaten** mit TDEE-Berechnung (Mifflin-St-Jeor)
- **12 Ernährungsstile** mit wissenschaftlichen Makroverteilungen
- **Mag ich / Mag ich nicht** — Sprach- oder Texteingabe
- **Tagesziel-Tracking** — opt-in bei der Rezepterstellung
- **IndexedDB** — alle Daten bleiben auf dem Gerät
- **JSON Backup/Import**

---

## Deployment

### Schritt 1 — Cloudflare Worker

1. Gehe auf [workers.cloudflare.com](https://workers.cloudflare.com)
2. Neuen Worker erstellen
3. Inhalt von `cloudflare-worker.js` einfügen
4. In Zeile 3 deine GitHub Pages URL eintragen:
   ```js
   const ALLOWED_ORIGIN = 'https://DEIN_USERNAME.github.io';
   ```
5. Worker deployen — die URL notieren (z.B. `https://nutrilog.DEIN_NAME.workers.dev`)

### Schritt 2 — App konfigurieren

In `index.html` Zeile ~300:
```js
const PROXY = 'https://DEIN_WORKER.workers.dev';
```

### Schritt 3 — GitHub Pages

1. Neues Repository anlegen: z.B. `NutriLog`
2. `index.html` in den `main` Branch pushen
3. Unter Settings → Pages → Source: `main` / `root`
4. App ist erreichbar unter: `https://DEIN_USERNAME.github.io/NutriLog`

---

## Architektur

```
Browser (IndexedDB + localStorage)
    ↓ fetch POST
Cloudflare Worker (CORS-Proxy)
    ↓ forward
OpenAI API
  ├── whisper-1        → Spracheingabe transkribieren
  └── gpt-4o-mini      → Rezeptgenerierung + Lebensmittel-Extraktion
```

**Kein eigener Server nötig.** Alles läuft im Browser + Cloudflare Free Tier.

---

## Datenschutz

- Alle Rezepte, Profildaten, Likes/Dislikes: **lokal in IndexedDB**
- API Key: **lokal in localStorage** — verlässt das Gerät nicht
- Beim Generieren: nur Profil-Parameter + Mahlzeitdaten an GPT-4o mini
- Kein Account, kein Tracking, kein Profil bei OpenAI

---

## Kosten (Schätzung)

| Dienst | Kosten |
|---|---|
| GitHub Pages | kostenlos |
| Cloudflare Workers | kostenlos (100k req/Tag) |
| OpenAI gpt-4o-mini | ~$0.002 pro Rezept |
| OpenAI whisper-1 | ~$0.006/min Audio |

---

## Lokale Entwicklung

Einfach `index.html` im Browser öffnen. Für CORS-freie lokale Tests:
```bash
python3 -m http.server 8080
# → http://localhost:8080
```
Den Cloudflare Worker musst du für localhost-Tests mit `ALLOWED_ORIGIN = '*'` konfigurieren.
