Il pulsante tondo di WhatsApp fisso in basso a destra, solo su mobile, nelle pagine itinerario.

**Cosa fornisce chi lo usa:** il link `wa.me` con il messaggio già scritto (lo stesso delle CTA «Richiedi informazioni» della pagina).

- **Quando:** solo su mobile (fino a 767px), sempre visibile dal caricamento della pagina. Su tablet e desktop non compare: lì il contatto resta nella fascia dei dati attaccata in alto (BarraDati).
- **Forma:** cerchio di 56px, `radius-pill`, sfondo `whatsapp-green` (#25D366), ombra `shadow-photo`.
- **Icona:** glifo ufficiale `assets/Icons/icona-whatsapp.svg`, 30px, bianco, centrato.
- **Posizione:** 16px dal bordo inferiore e da quello destro, sopra il contenuto della pagina e sotto il menu mobile aperto.
- **Accessibilità:** il link ha `aria-label` «Richiedi informazioni su WhatsApp»; focus da tastiera con contorno 2px `sand` a 4px, come i bottoni del menu.
- **Eccezioni approvate:** il verde di WhatsApp è l'unico colore fuori palette del sistema, e il pulsante può stare nello stesso schermo della CTA principale dell'apertura (deroga a «una sola CTA piena per schermata»), su richiesta del brand.
