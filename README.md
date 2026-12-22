# Now Playing — player fullscreen per Spotify

Player web personale per tablet Android in orizzontale. La schermata mostra copertina, titolo, artista, album, avanzamento e tre controlli (precedente, play/pausa, successivo). Il colore dominante viene campionato dalla singola copertina e usato per una sfumatura da sinistra a destra, che termina in grigio antracite.

## Requisiti
- Account Spotify Premium.
- App personale Spotify Developer con Web API.
- Hosting HTTPS statico (GitHub Pages).
- Chrome sul tablet Samsung.

L'audio continua a essere riprodotto dall'app o dal dispositivo Spotify Connect attivo; questa pagina mostra le informazioni e invia i comandi al player Spotify.

## Pubblicazione
1. Carica nella root i file `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js` e la cartella `icons/`.
2. In GitHub apri **Settings → Pages**, seleziona **Deploy from a branch**, branch `main`, cartella `/(root)`, e salva.
3. L'indirizzo pubblicato sarà `https://tantiniluca-alt.github.io/now-playing/`.

## Collegamento a Spotify
1. Apri il player e tocca l'ingranaggio in alto a destra.
2. Copia il Redirect URI mostrato.
3. Apri [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), crea un'app personale con Web API e registra quel Redirect URI esattamente in **Redirect URIs**.
4. Copia il **Client ID** (non serve il Client Secret), incollalo nelle impostazioni del player e salva.
5. Premi **Accedi a Spotify** e autorizza l'accesso.
6. Avvia un brano nell'app Spotify sul dispositivo che vuoi controllare; il player si sincronizzerà.

Il flusso OAuth usa Authorization Code con PKCE. Non inserire mai password o Client Secret nel player o in chat. Il Client ID è un identificativo pubblico dell'app. Il token OAuth resta nel local storage del browser sul dispositivo.

## Installazione fullscreen sul Galaxy Tab S10 FE
1. Apri l'indirizzo del player con Chrome sul tablet.
2. Dal menu ⋮ scegli **Installa app** oppure **Aggiungi a schermata Home**.
3. Avvia l'icona **Now Playing** dalla schermata Home e ruota il tablet in orizzontale.

## Colore dinamico della copertina
Il player usa un'immagine di prova con CORS per campionare i pixel su un canvas ridotto. Una quantizzazione dei colori seleziona il gruppo cromatico più rappresentativo; il colore viene lievemente scurito e usato nello sfondo, sfumato da sinistra a destra fino a `#292D34` (grigio antracite, non nero). La copertina visualizzata non viene ritagliata, sfocata, coperta o alterata.

Il campionamento richiede che il CDN della copertina consenta CORS. Se un'immagine non lo consente, la copertina e i controlli continuano a funzionare, ma per quel brano lo sfondo resta sul colore neutro predefinito.

## Attribuzione Spotify
La schermata mantiene un piccolo logo Spotify e collega sia il titolo sia la copertina al contenuto su Spotify.

## Permessi OAuth
- `user-read-playback-state`: legge brano, stato e dispositivo attivo.
- `user-modify-playback-state`: consente pausa/riproduzione, salto brano e ricerca nella traccia.
