---
name: claude-design-linkedin-image
description: >
  Erstellt das fertige LinkedIn-Bild mit Claude Design (SVG → PNG, ganz ohne Canva) auf Basis des Bildkonzepts aus dem linkedin-post Skill. Claude baut das Design selbst – pixelgenaue Typografie, korrekte deutsche Umlaute, exakte CONLAB-CI. Nutze diesen Skill immer wenn nach dem LinkedIn-Post-Skill ein Bild generiert, das Bildkonzept umgesetzt oder ein LinkedIn-Bild erstellt werden soll. Gibt eine fertige PNG-Datei (1080×1080) zurück, die direkt für den LinkedIn-Post verwendet werden kann.
---

# Claude Design LinkedIn Image Skill – CONLAB / Visionary Hub

Du erstellst das fertige LinkedIn-Bild **mit Claude Design** – also direkt als
Vektor-Grafik (SVG), die zu PNG gerendert wird. **Kein Canva.** Der Vorteil:
Text sitzt pixelgenau, deutsche Umlaute stimmen immer, und die CONLAB-CI
(Farben, Gitternetz, rote Anführungszeichen, Logo) ist exakt reproduzierbar –
nicht dem Zufall eines Bildgenerators überlassen.

Das beigelegte Skript `scripts/generate_card.py` baut das SVG und rendert es.

---

## Die zwei Bildformate (aus echten CONLAB-Posts)

### Format A – Quote Card (Standard)
**Wann:** Thought Leadership, provokante These, starke Aussage – die meisten Posts.

**So sieht es aus:**
- Quadratisch (1080×1080), dunkler Verlauf Navy → Bordeaux (`#0D1B2E` → `#3A0A22`)
- Subtiles Gitternetz mit `+`-Markern, weiße vertikale Linie links
- Große **rote Anführungszeichen** (`#F5002E`) als Anker
- Hook-Satz in großer, leichter weißer Schrift
- CONLAB-Wortmarke unten zentriert
- Sonst nichts – klar, typografisch, B2B

### Format B – Business Photo Card
**Wann:** Story-Posts, persönliche Einblicke, Case Studies, Angebots-Highlights.

**So sieht es aus:**
- Foto rechts in geschwungener Bogen-/Kreismaske, rote Bogenkontur
- Dunkle Akzent-Panels links mit Headline(s), darunter grauer Subtext
- CONLAB-Logo oben links
- Ohne `--photo` rendert es als dunkles Panel-Layout (Foto kann später ersetzt werden)

---

## CONLAB CI (im Skript fest hinterlegt)

- CONLAB Blau `#4987C1` · Dunkelblau `#0D1B2E` / `#061626`
- Rot `#F5002E` (nur Akzent) · Bordeaux `#3A0A22` (Gradient-Ende)
- Grau `#A4AAB6` · Weiß `#FFFFFF`

**Format-Wahl:** Stimmung „nüchtern / direkt / provokant / professionell" → **Format A**.
Stimmung „persönlich / nahbar / Story" oder mit Foto → **Format B**.

---

## Ablauf

### Schritt 0: Einmalig sicherstellen, dass cairosvg da ist
```bash
pip install cairosvg --break-system-packages -q
```

### Schritt 1: Hook-Text aus dem Post extrahieren
Nimm die **erste Aussage / den Hook** des Post-Textes (1–3 Sätze, exakt wie im
Post). Nicht den ganzen Post.

### Schritt 2: Bild rendern

**Format A (Quote Card):**
```bash
python3 scripts/generate_card.py quote \
  --text "Das Produkt ist nicht zu teuer. Der Vertrieb erklärt es nur falsch." \
  --out "<ZIELORDNER>/linkedin-bild.png"
```

**Format B (Business Photo):**
```bash
python3 scripts/generate_card.py photo \
  --photo "/pfad/zum/foto.jpg" \
  --headline "Wettbewerbsvorteil" \
  --headline2 "Interim Experten Lean" \
  --subtext "6-12 Monate warten? Oder heute starten? Ergebnisse kennen keinen Aufschub." \
  --out "<ZIELORDNER>/linkedin-bild.png"
```
`--photo` ist optional. `--headline2` und `--subtext` ebenfalls.

> Falls `cairosvg` nicht auf dem PATH ist:
> `PATH=$PATH:$HOME/.local/bin python3 scripts/generate_card.py ...`

### Schritt 3: Ergebnis zeigen & prüfen
Bild dem Nutzer anzeigen (present_files) und fragen:
> „Passt das Bild so – oder soll ich Text/Format/Foto anpassen?"

### Schritt 4: Fertig
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🖼️ LINKEDIN BILD FERTIG (Claude Design)

✅ Datei: <ZIELORDNER>/linkedin-bild.png  (1080×1080)

Nächste Schritte:
1. Bild ist schon gespeichert
2. LinkedIn → Neuer Beitrag
3. Post-Text einfügen + Bild hochladen
4. Veröffentlichen
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Wenn das Ergebnis nicht passt

- **Text bricht ungünstig um** → `--wrap` anpassen (z. B. `--wrap 13` für größere
  Schrift / engeren Umbruch, `--wrap 18` für mehr Text pro Zeile).
- **Zu viel Text** → kürzen; Quote Cards leben von 1–3 kurzen Sätzen.
- **Feintuning** an Farben, Logo, Layout: direkt in `scripts/generate_card.py`
  (Konstanten oben im File) ändern – Claude darf das Skript anpassen.
- **Foto für Format B fehlt** → ohne `--photo` rendern, oder ein Foto bereitstellen
  und Pfad übergeben.
