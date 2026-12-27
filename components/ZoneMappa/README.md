Tabella delle zone di un territorio con la mappa accanto. È uno dei due elementi che escono dalla colonna di lettura.

**Cosa fornisce chi lo usa:** per ogni zona nome, tre dati omogenei e coordinate. I numeri della tabella e quelli sulla mappa sono gli stessi, nello stesso ordine.

- **Disposizione:** due colonne uguali, tabella a sinistra e mappa a destra, `space-colonne`, `space-intro` sopra. Fino a 1024px una sotto l'altra, prima la tabella.

## Tabella

- Intestazioni in `etichetta-dato`; righe separate da una linea 1px `section-divider`, alte almeno 68px.
- **Nome:** `valore-dato`, a 10px dal numero (`numero-zona`, bianco su `ember`, in un cerchio da 24px). Se la zona ha una scheda nell'articolo il nome è un link: hover e focus `gold-deep`.
- **Dati:** `dato-giorno`, cifre tabellari.
- **Mobile:** le intestazioni spariscono e ogni zona diventa un blocco: nome sopra, sotto i tre dati in colonna, ognuno con la sua etichetta (12px Regular, `slate`).
- Sotto la tabella, larga uguale, la nota sul metodo (VociArticolo).

## Mappa

- Alta 600px (430px su mobile; su desktop mai più dello schermo meno 136px), `radius-box`, bordo 1px `mist`. Su desktop resta ferma a 104px dall'alto mentre scorre la tabella.
- **Fondo:** colori da mappa stradale con rilievo leggero, eccezione alla palette (README › Colore). Fonti sempre indicate.
- **Segnaposto:** goccia di 30 × 40px in `ember` con il numero bianco. Passando sulla riga della tabella o sul segnaposto si evidenziano entrambi: il segnaposto cresce del 25%, la riga prende il fondo `mist-25`.
- **Nome:** `nome-mappa` accanto al segnaposto, a sinistra, a destra o sotto. Se due nomi si coprono, il secondo non si vede: restano il numero e il popup.
- **Popup:** fondo `white`, `radius-photo`, ombra `shadow-photo`, padding 16px (40px a destra per la chiusura); `popup-titolo`, `popup-testo` e il link «Leggi la zona».
- **Comandi:** ingrandisci, riduci e chiudi da 44px. La mappa non si muove scorrendo la pagina: serve Ctrl o ⌘ con la rotella, due dita sul telefono.
- Si carica solo quando sta per entrare nello schermo.
