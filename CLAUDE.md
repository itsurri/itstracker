# itstracker: contesto del progetto

PWA per tenere traccia di serie TV e film, con parte social. Fatta con un socio: il repository è **pubblico**, sotto l'organizzazione GitHub `itsurri`.
Interfaccia e commenti in italiano. Nicolò preferisce risposte brevi e dirette. L'elenco delle funzioni è nel `README.md`.

## Stack

Tutto in un solo `index.html` (HTML, CSS e JavaScript, circa 12.000 righe): nessuna build, nessun package.json, nessun test. Dati di serie e film da TMDB; accesso Google e sincronizzazione con Firebase Authentication e Firestore.

```
python3 -m http.server 8000   # poi http://localhost:8000
```

Il file è grande: cercare con grep (i blocchi sono separati da commenti `// ---------- nome ----------` e, nel CSS, `/* ===== nome ===== */`) invece di leggerlo tutto.

## Pubblicazione

Ogni push su `main` pubblica su GitHub Pages l'intera cartella (`.github/workflows/deploy.yml`): tutto ciò che è committato va online.

`firestore.rules` **non** viene pubblicato da solo: va copiato a mano in Firebase Console → Firestore Database → Regole → Pubblica.

## Novità

Il popup dopo un aggiornamento usa `APP_VERSION` e `APP_NEWS` in `index.html`: aggiornarli insieme quando si vuole annunciare qualcosa.

## Attenzione

- Il progetto Firebase è quello vero: le prove con l'accesso Google toccano dati reali.
- La libreria è salvata in localStorage (chiavi `serietracker_*`): non rinominarle, si perderebbero i dati degli utenti.
- Il socio lavora sullo stesso repository: `git pull` prima di iniziare.
