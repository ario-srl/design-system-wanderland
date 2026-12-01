La voce «Esperienze» dell'intestazione, con il sottomenu delle tre linee: Wanderland **Labs**, Wanderland **Weekends** e Wanderland **Expeditions**. Lo stato di ogni linea è lo stesso della home: le chip si aggiornano insieme.

**Cosa fornisce chi lo usa:** l'indirizzo della pagina di ogni linea disponibile e lo stato delle altre.

## Intestazione (desktop, oltre 1024px)

- «Esperienze» è una voce come le altre (`nav-link`, colore `nav-link`, hover `nav-link-hover`; sull'intestazione a vetro `nav-link-vetro` e `nav-link-vetro-hover`, vedi Header), in terza posizione: Manifesto, Come viaggiamo, Esperienze, Chi siamo. Accanto al testo, a 6px, `icona-freccia-giu` a 14px nel colore del testo.
- È un bottone (`aria-expanded`, `aria-controls`): il sottomenu si apre al passaggio del mouse, al clic e con Invio o Spazio; si chiude uscendo con il mouse, con Esc (il focus torna su «Esperienze») o cliccando fuori.
- Nella pagina di una linea, «Esperienze» è la voce corrente: colore `nav-link-hover` in cima, `nav-link-vetro-hover` a vetro, e `aria-current="page"` sul link della linea nel sottomenu, che resta in `nav-link-vetro-hover`.
- **Sottomenu in vetro chiaro:** pannello sotto la voce, a 12px, allineato a sinistra, largo 280px; fondo `band-soft-vetro` con `backdrop-filter: saturate(180%) blur(20px)` (la stessa ricetta dell'intestazione a vetro e della fascia dei dati), filo di luce 1px `vetro-bordo-luce` all'interno del bordo, ombra `shadow-photo`, raggio `radius-card` (14px), padding 8px. È in vetro chiaro sempre, anche in cima sopra la foto o il video. Senza supporto alla sfocatura, fondo `band-soft` pieno.
- Una voce per linea, alta almeno 44px, padding 10px × 14px, testo `nav-link-vetro`. Al passaggio del mouse e al focus cambia solo il colore del testo, in `nav-link-vetro-hover` (`navy`): nessun fondo e nessun bordo. Il focus da tastiera aggiunge il contorno 2px `navy` (`focus-light`) a 2px di distanza.
- Ogni voce mostra il nome della linea («Labs», «Weekends», «Expeditions») e, a 10px, la chip di stato della home (`chip-linea`):
  - **In arrivo** (Labs): fondo `chip-in-arrivo-bg`, testo `white`.
  - **Prossimamente** (Expeditions): bordo 1px tratteggiato e testo `navy`, la versione chiara della chip (nel menu mobile, sulla sezione scura, resta `sand-96`).
  - **Linea disponibile** (Weekends): nessuna chip; la voce è un link alla pagina della linea (`/weekends/`).
- Le linee senza pagina non sono link: sono testo, non ricevono il focus e non cambiano al passaggio del mouse.
- Tra la voce e il pannello c'è una fascia invisibile di 12px, così il pannello non si chiude mentre il mouse ci arriva.
- **Movimento:** il pannello scende: compare in dissolvenza spostandosi di 10px verso il basso e passando dal 98% al 100% della grandezza, a partire dall'angolo in alto a sinistra, in 320ms con la curva `cubic-bezier(.2,.8,.2,1)` (la stessa delle card a ventaglio). Con `prefers-reduced-motion` compare senza animazione.

## Menu mobile (fino a 1024px)

- Nel pannello a tutto schermo, «Esperienze» è un titoletto (`menu-link`, `nav-link`) con le tre linee sotto, sempre visibili, rientrate di 20px: nome in `nav-link` (DM Sans Medium 16px) con la stessa chip a 10px, 10px sopra e sotto ciascuna. Il separatore `menu-divider` resta solo tra le voci principali.
- Toccando «Weekends» il menu si chiude e si apre la pagina.
