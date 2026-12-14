# itstracker

Tv Series & Film Tracker App — app web (single-page, PWA installabile) per tenere traccia delle serie TV e dei film che guardi, con dati aggiornati in tempo reale da TMDB.

## Funzionalità

L'app ha cinque sezioni: **Serie**, **Film**, **Ricerca**, **Profilo** e **Social**. Il menu è in basso sul telefono e in alto su computer, e sul telefono si cambia scheda anche scorrendo col dito.

### Serie e film

- **Serie** divise in Continua, In Pari e In Lista. In Continua ci sono le serie che stai guardando, poi le prossime uscite e in fondo quelle ferme da tempo.
- **Film** divisi in Visti e Da Vedere, con le saghe che stai seguendo.
- **Tracciamento episodi**: tocca l'anello o scorri la riga per segnare il prossimo; nella scheda li segni per stagione, anche tutti insieme.
- **Schede di dettaglio**: episodi, informazioni, cast e commenti, dove guardare il titolo, trailer, filmografia degli attori.
- **Voti** a mezze stelle e una frase sui film visti.
- **Ticker** in alto con prossime uscite, episodi nuovi, rinnovi, tempo che ti manca e altre notizie, a scelta.

### Ricerca

- Serie e film insieme; a ricerca vuota Top 10 della settimana, consigli per te e novità sulle piattaforme.
- **Cosa guardo stasera?**: scegli serie o film e un genere, e l'app pesca un titolo.

### Profilo

- **Panoramica** con giorni di fila, record, calendario delle visioni e classifica; **Statistiche** e **Trofei**.
- Livello in base alle ore viste, attori che vedi di più, confronto con un amico.
- **Figurina** del profilo e **Anno in rassegna** in formato storie, da condividere.
- **Condividi l'app**: in fondo alla pagina, manda il link a un amico.
- Sezioni di Home e Profilo da riordinare o nascondere.

### Social

Per la parte social serve l'accesso con Google.

- Ricerca persone per nickname, follower e seguiti, classifica tra amici.
- **Feed** delle attività con reazioni, **Avvisi** e **Chat** 1:1.
- Consiglia una serie o un film a un amico dalla sua scheda.
- **Commenti sugli episodi** con risposte, menzioni @ e like.

### Dati e aspetto

- **Accesso con Google** facoltativo, per sincronizzare libreria e profilo tra dispositivi.
- **Importa ed esporta** la libreria in formato JSON.
- **Personalizzazione**: temi pronti, sfondo e colore principale, carattere dei titoli, angoli, densità, grandezza del testo, lista o griglia.
- **Installabile** come PWA dalla schermata Home.

I dati di serie e film provengono da [TMDb](https://www.themoviedb.org/). This product uses the TMDb API but is not endorsed or certified by TMDb.

## Deploy

L'app è statica (un unico `index.html`) e viene pubblicata su GitHub Pages ad ogni push su `main` tramite GitHub Actions.

Le funzionalità social/cloud usano Firebase Authentication e Firestore. Le regole di sicurezza sono documentate in [`firestore.rules`](firestore.rules), ma **non vengono deployate automaticamente**: dopo ogni modifica a quel file va copiato manualmente il contenuto in Firebase Console → Firestore Database → Regole → Pubblica.
