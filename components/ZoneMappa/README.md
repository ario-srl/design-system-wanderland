Tabella delle zone di un territorio con la mappa accanto. È uno dei due elementi che escono dalla colonna di lettura.

**Cosa fornisce chi lo usa:** per ogni zona nome, tre dati omogenei e coordinate. I numeri della tabella e quelli sulla mappa sono gli stessi, nello stesso ordine.

- **Disposizione:** due colonne uguali, tabella a sinistra e mappa a destra, `space-colonne`, `space-intro` sopra. Fino a 1024px una sotto l'altra, prima la tabella.

## Tabella

- **Colonne:** Zona, Distanza da Roma (o dalla città di partenza), Altitudine, Pendenza oltre 15%. I nomi stanno solo nelle intestazioni, mai ripetuti nelle righe. Il dato della pendenza è la parte dei tratti che supera il 15%.
- Intestazioni in `etichetta-dato`, allineate in basso quando una va a capo; righe separate da una linea 1px `section-divider`, alte almeno 68px.
- **Nome:** `valore-dato`, a 10px dal numero (`numero-zona`, bianco su `ember`, in un cerchio da 24px). Se la zona ha una scheda nell'articolo il nome è un link: hover e focus `gold-deep`.
- **Dati:** `dato-giorno`, cifre tabellari.
- **Mobile:** resta una tabella a quattro colonne, con le intestazioni una volta sola in cima (Regular, `slate`, minuscolo, senza tracking). Le unità passano nelle intestazioni («Altitudine (m)») e spariscono dalle righe, alte almeno 56px.

| Schermo | Intestazioni | Nomi (Semi Bold) | Dati (Medium) | Colonne dei dati | Spazio tra le colonne |
|---|---|---|---|---|---|
| da 375 a 767px | 12px | 14px | 13px | 50, 67 e 55px | 11px |
| sotto 375px | 11px | 13px | 12px | 46, 61 e 50px | 9px |

- Gli 11px valgono solo per queste intestazioni sugli schermi stretti: altrove le etichette piccole restano a 12px.
- Sotto la tabella, larga uguale, la nota sul metodo (VociArticolo, variante «nota tecnica»).

## Mappa

- Alta 600px (430px su mobile; su desktop mai più dello schermo meno 136px), `radius-box`, bordo 1px `mist`. Su desktop resta ferma a 104px dall'alto mentre scorre la tabella.
- **Fondo:** colori da mappa stradale con rilievo leggero, eccezione alla palette (README › Colore). Fonti sempre indicate.
- **Segnaposto:** goccia di 30 × 40px in `ember` con il numero bianco. Passando sulla riga della tabella o sul segnaposto si evidenziano entrambi: il segnaposto cresce del 25%, la riga prende il fondo `mist-25`.
- **Nome:** `nome-mappa` accanto al segnaposto, a sinistra, a destra o sotto. Se due nomi si coprono, il secondo non si vede: restano il numero e il popup.
- **Popup:** fondo `white`, `radius-photo`, ombra `shadow-photo`, padding 16px (40px a destra per la chiusura); `popup-titolo`, `popup-testo` e il link «Leggi la zona».
- **Comandi:** ingrandisci, riduci e chiudi da 44px. La mappa non si muove scorrendo la pagina: serve Ctrl o ⌘ con la rotella, due dita sul telefono.
- Si carica solo quando sta per entrare nello schermo.

## Grafico delle altitudini

Facoltativo, più in basso nell'articolo (per esempio dove si parla di stagioni). Usa gli stessi nomi e le stesse altitudini della tabella.

- Una riga da 40px per zona: nome a sinistra (`dato-giorno`, colonna da 160px, a 16px dalla barra) e barra a destra, da 14px, in `gold-deep`, con altitudine minima e massima ai lati (12px Semi Bold).
- La parte sopra la quota della neve ha il fondo `mist` con i fiocchi; sotto il grafico una `caption` dice cosa significa.
- **Mobile:** nome e barra restano affiancati, mai uno sopra l'altro. Colonna dei nomi da 112px, a 10px dalla barra; sotto 375px nomi da 13px, colonna da 84px, a 8px, e riquadro con 12px ai lati. Il fondo della neve si allarga a destra (12px, 6px sotto 375px) per contenere i numeri.
