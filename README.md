# W-Link

Offline-first Desktop-ERP für Bauunternehmen und Handwerksbetriebe: Von **GAEB X83/X84**-Ausschreibungen, Angebot & Auftragsbestätigung über **REB 23.003 / DA11**-Aufmaß bis zu kumulierten **VOB/B**-Abschlags- und Schlussrechnungen, GoBD-konformen **E-Rechnungen (ZUGFeRD / XRechnung)** sowie OPOS- und Banking-Abgleich.

**Technologien:** Electron · Node.js · HTML / Tailwind CSS / Vanilla JS · SQLite (`better-sqlite3`, GoBD-Hashkette) · `@cantoo/pdf-lib` & `libxmljs2` (PDF/A-3, ZUGFeRD, XRechnung, GAEB XML)

```bash
npm install && npm start   # App starten
npm test                   # Testsuite ausführen
```

## Screenshots

![W-Link Dashboard](docs/screenshots/dashboard.png)
![W-Link Ausgangsrechnungen](docs/screenshots/rechnungen.png)
