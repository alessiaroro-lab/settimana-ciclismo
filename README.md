# La Settimana del Ciclismo — Cesiomaggiore

Sito ufficiale dell'evento ciclistico di Cesiomaggiore (BL).

## Struttura

- `index.html` — Home con countdown e anteprima eventi
- `calendario.html` — Programma completo con filtri per tipo
- `archivio.html` — Edizioni passate e articoli
- `mappa.html` — Mappa interattiva percorsi
- `chi-siamo.html` — Organizzatori, storia, contatti
- `links.html` — Albero dei link social
- `_data/eventi.json` — **Tutti i dati del sito** (modificabile dal CMS)
- `admin/` — Pannello CMS (Netlify CMS)

## Come aggiornare i contenuti

1. Vai su `tuosito.netlify.app/admin`
2. Accedi con GitHub
3. Modifica eventi, articoli, partner
4. Clicca "Pubblica" — il sito si aggiorna in 30 secondi

## Deploy su Netlify

1. Carica questa cartella su GitHub (repo pubblico)
2. Vai su app.netlify.com → "Add new site" → "Import from Git"
3. Collega il repo → Deploy site
4. In Netlify: Site configuration → Identity → Enable
5. In Identity: Services → Git Gateway → Enable
6. Vai su /admin e accedi
