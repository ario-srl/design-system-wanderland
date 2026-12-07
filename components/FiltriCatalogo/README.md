I filtri del catalogo di una linea (per esempio `/weekends/`), il conteggio dei risultati e il selettore della vista «Itinerari» / «Partenze». Su sezione chiara (`section-soft`).

**Cosa fornisce chi lo usa:** le opzioni dei filtri, ricavate dagli itinerari pubblicati (solo valori che esistono davvero nel catalogo).

## Filtri

- Una riga che va a capo, 10px tra gli elementi, 32px sotto la foto di apertura del catalogo.
- **Select a pillola** (Regione, Mese di partenza, Difficoltà, Prezzo): alti 44px, padding 0 40px 0 20px, `radius-pill`, testo `filtro`, senza freccia nativa; la freccia è `icona-freccia-giu` a 14px, tratto 2, a 18px dal bordo destro, centrata in verticale. La prima opzione è il nome del filtro e vuol dire «tutti».
  - **Spento:** fondo trasparente, bordo 1px `list-divider`, testo e freccia `navy`.
  - **Attivo** (un valore scelto): fondo `filtro-attivo-bg`, bordo dello stesso colore, testo e freccia `filtro-attivo-text`.
- **Pulsante «Solo con posti disponibili»:** stesso aspetto dei select (padding 0 20px), è un interruttore (`aria-pressed`): spento o attivo come sopra.
- **«Azzera filtri»:** compare solo con almeno un filtro attivo; senza fondo né bordo, testo `filtro` `navy` sottolineato, alto 44px, padding 0 12px. Riporta tutto allo stato iniziale.
- Ogni select ha un'etichetta per i lettori di schermo (nascosta alla vista).
- Hover e focus da tastiera (select e «Solo con posti disponibili» spenti): bordo `navy`, transizione 0.2s `ease`; da attivi restano come sono. Nessun contorno.

## Conteggio e «Vedi per»

- Sotto i filtri, a 24px: una riga con il conteggio a sinistra e il selettore della vista a destra (va a capo quando non c'è spazio, 16px), 20px di spazio e una linea 1px `section-divider` sotto.
- **Conteggio** in `valore-dato`: «2 itinerari» / «1 itinerario» nella vista «Itinerari», «2 partenze» / «1 partenza» nella vista «Partenze». Si aggiorna a ogni filtro (`aria-live="polite"`).
- **«Vedi per»** in `caption` `slate`, a 12px dal selettore. Il selettore è una pillola con bordo 1px `list-divider` e padding 4px che contiene due voci, «Itinerari» e «Partenze»: alte 36px, padding 0 18px, `radius-pill`, testo `filtro`; la voce scelta ha fondo `filtro-attivo-bg` e testo `filtro-attivo-text`, l'altra è trasparente con testo `navy` e al passaggio del mouse e al focus prende il fondo `mist`. Ogni voce è un bottone con `aria-pressed`, senza contorno al focus. L'area cliccabile di ogni voce è alta 44px (4px in più sopra e sotto, dentro il padding della pillola) e larga quanto la voce, senza sovrapporsi alla voce accanto; la grafica non cambia.
- **«Mostra come»** (solo nella vista «Partenze»): sopra l'elenco, a 32px dalla linea (`space-stacco`), una riga allineata a destra (va a capo quando non c'è spazio) con «Mostra come» in `caption` `slate` a 12px da un selettore uguale a «Vedi per» con due voci, «Lista» e «Calendario». Ogni voce ha la sua icona a 16px a 8px dal testo, nel colore del testo (`icona-lista`, `icona-calendario`); il gruppo ha l'etichetta «Mostra le partenze come». La lista è la voce iniziale; il calendario è descritto in CardCatalogo.
- **Nessun risultato:** «Nessun weekend con questi filtri, per ora.» in `body`, `text-body`, 48px sotto la linea.

## Percorso (breadcrumb)

Sopra il titolo del catalogo, a 32px dall'intestazione: «Home / Esperienze / Weekends» in `caption` `slate` (piena leggibilità: 8.7:1 su `section-soft`). «Home» è un link sottolineato nello stesso colore, l'ultima voce ha `aria-current="page"`, le barre sono nascoste ai lettori di schermo.

## Apertura del catalogo

- Titolo `h1` (`h1-mobile` su mobile) e testo in `body` `text-body`, larghi al massimo 820px, `space-titolo` (24px) tra titolo e testo, 24px sotto il percorso.
- Foto di apertura a 32px dal testo: a tutta la larghezza del contenuto, alta 300px (200px su mobile), raggio `radius-box`, ritagliata al centro, fondo `navy` mentre si carica, correzione standard.
- Contenuto largo al massimo 1200px, con 40px di margine laterale (24px fino a 900px, 20px fino a 420px; vedi README › Scala degli spazi); sotto l'ultimo elemento `space-sezione` (96px, 80px su mobile), poi il footer.
