La voce «Esperienze» dell'intestazione, con il sottomenu delle tre linee: Wanderland **Labs**, Wanderland **Weekends** e Wanderland **Expeditions**. Lo stato di ogni linea è lo stesso della home: le chip si aggiornano insieme.

**Cosa fornisce chi lo usa:** l'indirizzo della pagina di ogni linea disponibile e lo stato delle altre.

## Intestazione (desktop, oltre 1024px)

- «Esperienze» è una voce come le altre (`nav-link`, colore `nav-link`, hover `nav-link-hover`), in terza posizione: Manifesto, Come viaggiamo, Esperienze, Chi siamo. Accanto al testo, a 6px, `icona-freccia-giu` a 14px nel colore del testo.
- È un bottone (`aria-expanded`, `aria-controls`): il sottomenu si apre al passaggio del mouse, al clic e con Invio o Spazio; si chiude uscendo con il mouse, con Esc (il focus torna su «Esperienze») o cliccando fuori.
- Nella pagina di una linea, «Esperienze» è la voce corrente: colore `white` e `aria-current="page"` sul link della linea nel sottomenu.
- **Sottomenu:** pannello sotto la voce, a 12px, allineato a sinistra, largo 280px; fondo `menu-bg`, raggio `radius-card` (14px), ombra `shadow-photo`, padding 8px. Una voce per linea, alta almeno 44px, padding 10px × 14px, raggio `radius-photo` (10px), testo `nav-link` in `nav-link`; al passaggio del mouse e al focus fondo `button-secondary-bg` e testo `nav-link-hover`.
- Ogni voce mostra il nome della linea («Labs», «Weekends», «Expeditions») e, a 10px, la chip di stato della home (`chip-linea`):
  - **In arrivo** (Labs): fondo `chip-in-arrivo-bg`, testo `white`.
  - **Prossimamente** (Expeditions): bordo 1px tratteggiato e testo `sand-96` (sulla sezione scura).
  - **Linea disponibile** (Weekends): nessuna chip; la voce è un link alla pagina della linea (`/weekends/`).
- Le linee senza pagina non sono link: sono testo, non ricevono il focus e non cambiano al passaggio del mouse.
- Tra la voce e il pannello c'è una fascia invisibile di 12px, così il pannello non si chiude mentre il mouse ci arriva.
- Movimento: il pannello compare in dissolvenza con 4px di spostamento verso il basso, 0.2s `ease`; con `prefers-reduced-motion` compare senza animazione.

## Menu mobile (fino a 1024px)

- Nel pannello a tutto schermo, «Esperienze» è un titoletto (`menu-link`, `nav-link`) con le tre linee sotto, sempre visibili, rientrate di 20px: nome in `nav-link` (DM Sans Medium 16px) con la stessa chip a 10px, 10px sopra e sotto ciascuna. Il separatore `menu-divider` resta solo tra le voci principali.
- Toccando «Weekends» il menu si chiude e si apre la pagina.
