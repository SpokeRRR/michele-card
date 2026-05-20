# Michele Ferraro — Digital Business Card

Biglietto da visita digitale per eventi. Mostra il QR, lascia che lo scannerizzino, salvano il contatto in un tap.

## File

- `index.html` — il biglietto pubblico (foto, info, pulsanti, QR code)
- `edit.html` — pannello modifica (cambia i tuoi dati, salva su localStorage)
- `michele.jpg` — foto profilo
- `SPEC.md` — specifica tecnica

## Deploy in 30 secondi (Netlify Drop)

1. Apri https://app.netlify.com/drop nel browser
2. Trascina **l'intera cartella** `digital-business-card` nel rettangolo grande
3. Netlify ti dà un URL tipo `https://random-name-12345.netlify.app`
4. (Opzionale) Clicca "Site settings" → "Change site name" per scegliere un nome più bello, tipo `michele-ferraro.netlify.app`

L'URL è pubblico e gratuito per sempre. Il QR code sul biglietto si aggiorna automaticamente per puntare a questo URL una volta deployato.

## Come usarlo all'evento

1. Apri l'URL Netlify sul tuo telefono — bookmarkalo nella home screen
2. Quando incontri qualcuno: apri la pagina, mostragli lo schermo
3. Loro scansionano il QR con la fotocamera del loro telefono
4. Si apre la stessa pagina sul loro telefono
5. Tappano **"Save to Contacts"** → vCard si scarica → contatto salvato

## Modificare i dati (pannello edit)

- Vai a `tuo-url.netlify.app/edit.html`
- Cambia nome, titolo, telefono, email, link, foto
- Clicca "Save changes" — i dati vengono salvati nel browser (localStorage)
- Torna a `index.html` per vedere le modifiche

**Nota:** Le modifiche da `edit.html` sono salvate solo nel tuo browser/device. Se vuoi che i cambiamenti siano visibili a chi scannerizza il QR, devi:
1. Aprire `index.html` con un editor di testo
2. Modificare l'oggetto `DEFAULT_DATA` nel `<script>`
3. Ri-trascinare la cartella su Netlify (sostituisce l'esistente)

## Note tecniche

- Zero dipendenze esterne tranne QRCode.js da CDN (~10KB)
- vCard 3.0 standard con foto base64 embeddata
- Mobile-first, funziona su iOS e Android
- Dark theme con accent arancione Web Summit
