La card di un itinerario nel catalogo di una linea (per esempio `/weekends/`), con la sua variante a riga per la vista «Partenze». Ogni card porta a una pagina itinerario.

**Cosa fornisce chi lo usa:** foto, titolo e regioni dell'itinerario, prossima partenza, distanza, percentuale di fuoristrada, livello di difficoltà (1-5), pernotto e pasti inclusi, prezzo per pilota e veicolo, stato (posti disponibili o esauriti) e link alla pagina itinerario.

## Card (vista «Itinerari»)

- **Griglia:** colonne di almeno 360px che riempiono la riga (`repeat(auto-fill, minmax(min(100%, 360px), 1fr))`), 32px tra le card, 36px sopra la griglia.
- **Contenitore:** sfondo `card-bg`, bordo 1px `card-border`, raggio `radius-box` (25px), contenuto tagliato al raggio. Le card di una riga hanno la stessa altezza: il blocco del prezzo si appoggia sempre in fondo.
- **Foto:** in alto, a tutta larghezza, formato 16:10 ritagliata al centro, fondo `navy` mentre si carica, correzione standard (saturazione 0.95, contrasto 1.02). È un link alla pagina itinerario.
  - In alto a sinistra (16px dai bordi) la chip di stato: fondo `chip-stato-bg`, testo `etichetta-dato` `navy`, padding 7px × 12px, `radius-pill`. Testo «Posti disponibili» o «Sold out».
  - In basso a sinistra (16px dai bordi) la chip della durata: fondo `chip-durata-bg`, testo `dato-giorno` in `sand-96`, padding 7px × 12px, `radius-pill`. Testo «2 giorni · 1 notte».
- **Corpo:** padding 24px (26px sotto), blocchi a 18px l'uno dall'altro.
  1. **Intestazione** su due colonne uguali (16px tra le colonne, 6px tra le righe): a sinistra le regioni in `etichetta-dato` («Lazio · Abruzzo») e sotto il titolo in `h4` (link alla pagina, senza sottolineatura); a destra «Prossima partenza» in `etichetta-dato` con `icona-calendario` a 16px (6px di distanza) e sotto la data breve in `valore-dato` («Sab 9 e Dom 10 Gennaio», mesi e giorni con l'iniziale maiuscola). Senza data: «Data in arrivo».
  2. **Dati** su tre colonne uguali (12px): icona a 30px (`icona-distanza`, `icona-fuoristrada`, scala della difficoltà), valore in `valore-dato` e etichetta in `etichetta-dato` («Distanza», «Fuoristrada», «Difficoltà»), a 6px l'uno dall'altro.
  3. **Incluso:** linea 1px `card-border` sopra e 16px di spazio; etichetta «Incluso» in `etichetta-dato`; sotto, a 12px, l'elenco in `dato-giorno` con un'icona a 22px per voce (`icona-pernotto` per il pernotto, `icona-pasti` per i pasti), 10px tra icona e testo e tra le voci. Solo ciò che la pagina itinerario dichiara incluso.
  4. **Prezzo e CTA** in fondo: linea 1px `card-border` sopra e 16px di spazio, due colonne uguali (16px). A sinistra il prezzo in `prezzo-card` («€280», per pilota e veicolo); a destra la CTA di pagina a tutta la colonna (vedi Button, «CTA di pagina nelle card»). Su mobile (fino a 767px) la CTA non entra accanto al prezzo: prezzo sopra e CTA a tutta larghezza sotto, a 16px.
- **Piede:** linea 1px `card-border`, padding 16px × 24px (20px sotto), con il bottone secondario chiaro a tutta larghezza (vedi Button): «Vedi 1 partenza» / «Vedi N partenze» con `icona-calendario` se ci sono partenze (porta alla vista «Partenze»), «Guarda il percorso» con `icona-distanza` se il weekend è esaurito (porta alla pagina).

## Riga (vista «Partenze»)

Un elenco a 20px tra le righe, 36px sopra. Ogni riga: sfondo `card-bg`, bordo 1px `card-border`, raggio `radius-box`, padding 24px × 28px.

- **Desktop (oltre 1024px):** tre colonne, 230px · resto · 380px, 40px tra le colonne.
  1. «Prossima partenza» (`etichetta-dato` con `icona-calendario`), la data in `valore-dato` e, 14px sotto, lo stato: pallino 8px (`stato-disponibile` o `stato-esaurito`) a 8px dal testo in `dato-giorno` («Posti liberi», «Sold out»).
  2. Regioni in `etichetta-dato`, titolo `h4` a 6px; a 14px i dati in fila (`dato-giorno`, 24px tra i dati, icone a 20px a 8px dal testo): distanza, «85% fuoristrada», difficoltà con la scala piccola.
  3. Prezzo in `prezzo-card` (colonna di 110px) e CTA a tutta la colonna, centrati in verticale, 24px tra prezzo e CTA.
- **Fino a 1024px:** le tre colonne vanno una sotto l'altra, a 24px. Su mobile (fino a 767px) anche prezzo e CTA vanno uno sotto l'altro, a 12px.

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
