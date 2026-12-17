La card di un itinerario nel catalogo di una linea (per esempio `/weekends/`), con la sua variante a riga e il calendario per la vista «Partenze». Ogni card porta a una pagina itinerario.

**Cosa fornisce chi lo usa:** foto, titolo e regioni dell'itinerario, prossima partenza, distanza, percentuale di fuoristrada, livello di difficoltà (1-5), pernotto e pasti inclusi, prezzo per pilota e veicolo, stato (posti disponibili o esauriti) e link alla pagina itinerario.

## Card (vista «Itinerari»)

- **Griglia:** colonne di almeno 360px che riempiono la riga (`repeat(auto-fill, minmax(min(100%, 360px), 1fr))`), 32px tra le card, 32px sopra la griglia (`space-stacco`).
- **Contenitore:** sfondo `card-bg`, bordo 1px `card-border`, raggio `radius-box` (25px), contenuto tagliato al raggio. Le card di una riga hanno la stessa altezza: il blocco del prezzo si appoggia sempre in fondo.
- **Foto:** in alto, a tutta larghezza, formato 16:10 ritagliata al centro, fondo `navy` mentre si carica, correzione standard (saturazione 0.95, contrasto 1.02). È un link alla pagina itinerario. È la stessa foto di apertura di quella pagina (vedi README › Immagini, «La copertina di un itinerario»).
  - In alto a sinistra (16px dai bordi) la chip di stato: fondo `chip-stato-bg`, testo `etichetta-dato` `navy`, padding 7px × 12px, `radius-pill`. Testo «Posti disponibili» o «Sold out».
  - In basso a sinistra (16px dai bordi) la chip della durata: fondo `chip-durata-bg`, testo `dato-giorno` in `sand-96`, padding 7px × 12px, `radius-pill`. Testo «2 giorni · 1 notte».
- **Corpo:** padding 24px (26px sotto), blocchi a 18px l'uno dall'altro.
  1. **Intestazione** su due colonne uguali (16px tra le colonne, 6px tra le righe): a sinistra le regioni in `etichetta-dato` («Lazio · Abruzzo») e sotto il titolo in `h4` (link alla pagina, senza sottolineatura); a destra «Prossima partenza» in `etichetta-dato` con `icona-calendario` a 16px (6px di distanza) e sotto la data breve in `valore-dato` («Sab 9 e Dom 10 Gennaio», mesi e giorni con l'iniziale maiuscola). Senza data: «Data in arrivo».
  2. **Dati** su tre colonne uguali (12px): icona a 30px (`icona-distanza`, `icona-fuoristrada`, scala della difficoltà), valore in `valore-dato` e etichetta in `etichetta-dato` («Distanza», «Fuoristrada», «Difficoltà»), a 6px l'uno dall'altro.
  - **Su mobile (fino a 767px):** l'intestazione va su una colonna (6px tra le righe) in quest'ordine: regioni, titolo, «Prossima partenza» con l'icona (6px sopra), data breve. I dati restano su tre colonne, ma a misura del testo: lo spazio libero va tra le colonne (almeno 12px) e valori ed etichette stanno su una riga sola.
  3. **Incluso:** linea 1px `card-border` sopra e 16px di spazio; etichetta «Incluso» in `etichetta-dato`; sotto, a 12px, l'elenco in `dato-giorno` con un'icona a 22px per voce (`icona-pernotto` per il pernotto, `icona-pasti` per i pasti), 10px tra icona e testo e tra le voci. Solo ciò che la pagina itinerario dichiara incluso.
  4. **Prezzo e CTA** in fondo: linea 1px `card-border` sopra e 16px di spazio, due colonne uguali (16px). A sinistra il prezzo in `prezzo-card` («€280», per pilota e veicolo); a destra la CTA di pagina a tutta la colonna (vedi Button, «CTA di pagina nelle card»). Su mobile (fino a 767px) la CTA non entra accanto al prezzo: prezzo sopra e CTA a tutta larghezza sotto, a 16px.
- **Piede:** linea 1px `card-border`, padding 16px × 24px (20px sotto), con il bottone secondario chiaro a tutta larghezza (vedi Button): «Vedi 1 partenza» / «Vedi N partenze» con `icona-calendario` se ci sono partenze (porta alla vista «Partenze»), «Guarda il percorso» con `icona-distanza` se il weekend è esaurito (porta alla pagina).

## Riga (vista «Partenze»)

Un elenco a 20px tra le righe, 20px sotto «Mostra come» (vedi FiltriCatalogo). Ogni riga: sfondo `card-bg`, bordo 1px `card-border`, raggio `radius-box`, padding 24px × 28px.

- **Desktop (oltre 1024px):** tre colonne, 230px · resto · 380px, 40px tra le colonne.
  1. «Prossima partenza» (`etichetta-dato` con `icona-calendario`), la data in `valore-dato` e, 14px sotto, lo stato: pallino 8px (`stato-disponibile` o `stato-esaurito`) a 8px dal testo in `dato-giorno` («Posti liberi», «Sold out»).
  2. Regioni in `etichetta-dato`, titolo `h4` a 6px; a 14px i dati in fila (`dato-giorno`, 24px tra i dati, icone a 20px a 8px dal testo): distanza, «85% fuoristrada», difficoltà con la scala piccola.
  3. Prezzo in `prezzo-card` (colonna di 110px) e CTA a tutta la colonna, centrati in verticale, 24px tra prezzo e CTA.
- **Fino a 1024px:** le tre colonne vanno una sotto l'altra, a 24px. Su mobile (fino a 767px) anche prezzo e CTA vanno uno sotto l'altro, a 12px.

## Calendario (vista «Partenze»)

La seconda forma della vista «Partenze», scelta con «Mostra come» (vedi FiltriCatalogo). Mostra le stesse partenze della lista, con gli stessi filtri, su una griglia mensile.

- **Contenitore:** 20px sotto «Mostra come», come la lista. Sfondo `card-bg`, bordo 1px `card-border`, raggio `radius-box`, padding 24px × 28px.
- **Testa:** mese e anno in `h4` («Gennaio 2027», `aria-live="polite"`) a sinistra; a destra, a 8px l'uno dall'altro, due bottoni tondi 44 × 44px come quello di chiusura (bordo 1px `list-divider`, fondo `button-light-bg`, hover del bordo `navy`, focus `focus-light`) con `icona-freccia-sinistra` e `icona-freccia-destra` a 18px; etichette «Mese precedente» e «Mese successivo». 16px sotto la testa.
- **Giorni della settimana:** sette colonne uguali, da lunedì a domenica («Lun» … «Dom»), in `etichetta-dato`, padding 0 10px 10px.
- **Settimane:** una riga per settimana, con una linea 1px `card-border` sopra. Ogni giorno è una cella con il numero in `giorno-calendario` in alto a sinistra (padding 8px 10px) e una linea 1px `card-border` a sinistra, tranne il lunedì; i giorni del mese precedente e successivo che completano la settimana sono in `calendario-giorno-fuori`. La riga ha 34px per i numeri e almeno 62px per le partenze.
- **Partenza:** un blocco che copre i giorni del weekend (sabato e domenica), sotto i numeri: margine 0 6px 8px, padding 10px 12px, raggio `radius-card`, 2px fra le due righe. Prima riga il nome in `evento-calendario`, seconda riga prezzo e stato in `evento-calendario-nota` («€280 · Posti liberi», «€250 · Sold out»); se non entrano finiscono con i puntini. Fondo `calendario-evento-bg` se ci sono posti, `calendario-evento-esaurito-bg` se è esaurita; testo `calendario-evento-text`. È un link alla pagina itinerario (opacità 0.9 al passaggio, transizione 0.2s `ease`; focus 2px `gold` a 2px) con un'etichetta completa per i lettori di schermo (nome, date, prezzo e stato). Una partenza che passa da una settimana all'altra si divide su due righe.
- **Mese iniziale:** quello della prima partenza fra quelle che passano i filtri; senza partenze datate, il mese corrente. Le frecce cambiano mese di uno alla volta.
- **Senza data in programma:** se uno o più weekend non hanno una data, sotto la griglia, a 20px e con una linea 1px `card-border` sopra e 20px di spazio, l'etichetta «Senza data in programma» in `etichetta-dato` e, a 12px, l'elenco (12px tra le voci). Ogni voce: il nome in `h4` a sinistra e la CTA di attesa «Avvisami» (vedi Button, padding 0 32px) a destra, sulla stessa riga quando c'è spazio (12px × 24px). «Avvisami» si comporta come nella riga: riporta alla vista «Itinerari» e apre il modulo della card.
- **Filtri e conteggio:** valgono come per la lista; il conteggio resta «N partenze».

## Scala della difficoltà

Cinque barre verticali arrotondate (`radius-pill`) che crescono da sinistra a destra; il livello accende le prime N barre nel colore del livello, le altre restano `difficolta-spenta`.

| Livello | Nome | Colore |
|---|---|---|
| 1 | Facile | `difficolta-1` |
| 2 | Medio-facile | `difficolta-2` |
| 3 | Media | `difficolta-3` |
| 4 | Impegnativa | `difficolta-4` |
| 5 | Esperti | `difficolta-5` |

- **Grande (card):** barre larghe 6px, alte 10, 14, 18, 22 e 26px, 3px di distanza, in un riquadro alto 30px allineato in basso (2px dal fondo).
- **Piccola (riga):** barre larghe 4px, alte 6, 8, 10, 12 e 14px, 2px di distanza, in un riquadro di 20 × 14px.
- La scala è un'immagine con testo alternativo («Difficoltà Medio-facile, livello 2 su 5»); il nome del livello è sempre scritto accanto. I colori servono solo alla grafica: non usarli per testo.
- Il livello viene dalla pagina itinerario («Anche principianti» → 1, «medio-facile» → 2): non si stima.

## Stati

- **Posti disponibili:** chip «Posti disponibili», CTA principale «Scopri il weekend» (porta alla pagina), piede «Vedi N partenze».
- **Esaurito:** chip «Sold out», data «Data in arrivo» se non ce n'è una nuova, CTA di attesa «Avvisami» (vedi Button). Al clic, sotto il prezzo si apre il modulo: etichetta «Ti scriviamo appena pubblichiamo la nuova data» in `valore-dato`, bottone di chiusura 44 × 44px (bordo 1px `list-divider`, `icona-chiudi` a 18px) a destra, campo email su sezione chiara (vedi FormField) e bottone «Avvisami» a tutta larghezza, 12px tra gli elementi. Dopo l'invio il modulo lascia il posto a «Fatto. Ti avvisiamo appena c'è la nuova data.» (`valore-dato`, `role="status"`) e la CTA diventa «Sold out» disabilitata. Nella vista «Partenze» il bottone «Avvisami» della riga riporta alla vista «Itinerari» e apre il modulo della card dello stesso weekend: un solo modulo per weekend. Gli indirizzi raccolti finiscono tra gli invii dei moduli di Elementor, con il nome del weekend.
- I testi della card ripetono i dati della pagina itinerario: date, prezzo, km, fuoristrada, inclusi e stato si aggiornano insieme alla pagina.
