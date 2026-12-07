Bottone (i) accanto al nome di una voce della lista dei requisiti (ListaRequisiti) e pannello che si apre con la spiegazione e le foto. Serve a chi non conosce il proprio mezzo: spiega cosa significa il requisito e come riconoscerlo, senza riempire la lista.

**Cosa fornisce chi lo usa:** titolo del pannello, uno o tre paragrafi brevi, da zero a due foto con didascalia (con i crediti nel footer della pagina).

### Bottone
- Icona `assets/Icons/icona-info.svg`, 22px, colore `navy`, in un bottone di 26 × 26px, a 8px dal nome. Senza sfondo. L'area cliccabile è di 44 × 44px, centrata sul bottone: uno pseudo-elemento trasparente di 9px per lato, che non occupa spazio e non ha sfondo né contorno, quindi l'aspetto non cambia. L'hover vale anche nei 9px intorno.
- Hover e focus da tastiera: l'icona diventa `gold-deep`, transizione 0.2s `ease`. Nessun contorno.
- `aria-label` «Cosa significa: <nome della voce>».

### Pannello
- Si apre sopra la pagina (elemento HTML nativo `popover`, senza JavaScript); si chiude con il bottone di chiusura, con Esc o toccando fuori.
- Velo sulla pagina: `overlay`.
- **Desktop e tablet:** al centro dello schermo, largo al massimo 600px (24px di margine dai bordi), alto al massimo lo schermo meno 80px, con scorrimento interno. Sfondo `white`, raggio `radius-box` (25px), ombra `shadow-polaroid-active`, padding 35px.
- **Mobile:** appoggiato al bordo inferiore, a tutta larghezza, alto al massimo l'88% dello schermo, raggio 25px solo in alto, padding 25px.
- **Chiudi:** icona `assets/Icons/icona-chiudi.svg`, 20px, `navy`, in un bottone di 44 × 44px in alto a destra (16px dai bordi), `aria-label` «Chiudi».
- **Contenuto:** eyebrow «Prima di partire»; titolo `h4` `navy`, che lascia 48px a destra per il bottone di chiusura; paragrafi in `body`, colore `text-body`, a `space-12` l'uno dall'altro.
- **Foto:** griglia di una o due colonne (minimo 200px per colonna), distanza `space-14`, 20px sopra. Foto in 4:3 ritagliate al centro, raggio `radius-photo`, correzione standard (saturazione 0.95, contrasto 1.02). Didascalia in `caption`, colore `text-caption`, `space-10` sotto la foto. Le foto mostrano l'oggetto del requisito; i crediti vanno nel footer della pagina.
- **Testi:** pochi e concreti. L'obiettivo è rassicurare chi è alle prime armi: meglio una cosa in meno che un pannello che spaventa.
