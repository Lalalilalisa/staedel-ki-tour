# Städel KI-Tour – Bereitstellung auf Vercel (v2 mit Vite)

Willkommen! Diese Anleitung führt Sie Schritt für Schritt durch die Bereitstellung.

## Schritt 1 – ZIP entpacken
Doppelklicken Sie auf staedel-ki-tour-v2.zip. Es entsteht ein Ordner staedel-ki-tour-v2.

## Schritt 2 – Ordner bei GitHub hochladen
1. github.com → + → New repository → Name: staedel-ki-tour → Create repository
2. "uploading an existing file" anklicken
3. Den gesamten INHALT des Ordners staedel-ki-tour-v2 hochladen
   (index.html, vite.config.js, package.json, vercel.json, README.md, und die Ordner src/, api/, public/)
4. Commit changes

## Schritt 3 – Projekt bei Vercel verbinden
1. vercel.com → Add New… → Project
2. Repository staedel-ki-tour auswählen → Import
3. Vercel erkennt Vite automatisch → Deploy (ca. 60 Sek.)

## Schritt 4 – Anthropic API-Key hinterlegen
1. Vercel → Settings → Environment Variables → Add New
   Key: ANTHROPIC_API_KEY
   Value: Ihr sk-ant-...-Key
   Alle drei Haken setzen → Save
2. Deployments → Redeploy

## Schritt 5 – Fertig!
Ihre App ist unter https://staedel-ki-tour.vercel.app erreichbar.
