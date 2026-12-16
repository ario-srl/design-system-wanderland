Il bottone di Wanderland in due varianti: il **bottone dei form** multistep (principale oro per avanzare o iscriversi, secondario trasparente per tornare indietro) e la **CTA di pagina**, i bottoni delle pagine del sito (in fondo a questo file).

**Cosa fornisce chi lo usa:** l'etichetta (verbo breve in italiano: "Procedi", "Iscriviti", "Indietro") e il contenitore.

- Il principale usa `button-bg` con testo `button-text`. È l'unico bottone pieno di una schermata.
- Il secondario ("Indietro") usa `button-secondary-bg`, bordo 2px `button-secondary-border` e testo `button-secondary-text`; vive solo su sezioni scure.
- Padding `space-14` in verticale e `space-26` in orizzontale (`space-18` sotto i 420px); gap `space-12`; font DM Sans 13px (12px sotto i 420px), line-height 1.1, testo su una riga.
- Su due bottoni affiancati dividono lo spazio in parti uguali; sotto i 340px si impilano.
- Raggio sempre `radius-pill` (9999px, il massimo): tutti i bottoni, principale e secondario, sono a pillola, anche a larghezza piena.
- Il testo bianco su oro ha contrasto 2.3:1: valore della sorgente, da migliorare solo se lo decidi tu. Stati del bottone principale:
- **Hover e focus da tastiera** (`:hover`, `:focus-visible`): sfondo `button-hover-bg` (`gold-deep`), testo invariato (3.9:1); transizione dello sfondo 0.2s `ease`.
- **Disabilitato** (posti esauriti): sfondo `button-disabled-bg` (#BDBAB5), testo `button-text`, nessun hover. È l'unico caso in cui l'etichetta non è un verbo all'imperativo: si scrive «Sold out». Contrasto 1.9:1, ammesso perché il bottone non è utilizzabile.
- Gli stati del bottone secondario non sono ancora definiti.

## CTA di pagina

I bottoni delle pagine del sito (apertura, «Prima di partire», offerta), fuori dai form. Hanno valori propri, più grandi e marcati del bottone dei form.

- Etichetta stile `button-cta`: DM Sans Black 900, 14px, interlinea 14px, tracking 1.5px, sempre in maiuscolo via CSS (scrivi il testo normalmente: «Scrivi a Roberto»). Verbi brevi all'imperativo; l'unica eccezione è «Sold out».
- Alta 50px su tutti i dispositivi: padding verticale 18px, orizzontale `space-42` (42px) nell'apertura e `space-51` (51px) nelle altre sezioni. Nell'apertura la CTA principale è larga almeno 249px. Raggio `radius-pill`.
- **Principale:** sfondo `button-bg` (`gold`), testo `button-text` bianco (2.3:1, valore mantenuto); hover e focus `button-hover-bg` (`gold-deep`), transizione dello sfondo 0.2s.
- **A contorno** (solo su sezioni scure o sulla foto dell'apertura, accanto alla principale): sfondo trasparente, bordo 1px `button-outline-border` (`gold`), testo `button-outline-text` (`gold`); padding 17px × 41px per compensare il bordo, così è alta 50px come la principale. Hover e focus: diventa uguale alla principale in hover, cioè fondo e bordo `button-outline-hover-bg` (`gold-deep`) con testo `button-outline-hover-text` (`white`); transizione di sfondo, bordo e colore 0.2s. Così le due CTA dell'apertura, attive, sono identiche.
- **Disabilitata** (posti esauriti): sfondo `button-disabled-bg`, testo bianco, etichetta «Sold out», nessun hover.
- **Di attesa** «Avvisami» (weekend esaurito, senza una nuova data): sfondo `button-notify-bg` (`stone`), testo bianco (4.2:1); hover e focus `button-notify-hover-bg` (`navy`), transizione dello sfondo 0.2s `ease`. Prende il posto della disabilitata quando la pagina ha il modulo dell'avviso: porta al modulo (link all'ancora `#avvisami`), che sta nella sezione dell'offerta ed è sempre aperto, con gli stessi campi del modulo della card (vedi CardCatalogo e FormField). Stesse misure delle altre CTA di pagina. La regola «Niente CTA doppie con la barra attaccata» vale anche per «Avvisami».
- Una sola CTA piena per schermata; nell'apertura si affiancano la principale e quella a contorno, a `space-occhiello` (16px). Su mobile vanno in colonna, sempre a 16px, e hanno **la stessa larghezza**: entrambe a tutta la larghezza del contenuto, allineate ai margini del testo.
- **Niente CTA doppie con la barra attaccata (desktop):** se su desktop una barra attaccata in alto mostra già una CTA (vedi BarraDati), nel resto della pagina non si ripete un bottone con la stessa azione. Resta solo quella dell'apertura, che la barra riprende quando l'apertura esce dallo schermo. Su tablet e mobile (fino a 1024px) la barra non si attacca, quindi lì la stessa CTA si può ripetere nelle sezioni, per esempio in fondo all'offerta.

### CTA con icona WhatsApp

La CTA che apre una chat WhatsApp porta il glifo ufficiale di WhatsApp prima dell'etichetta («Richiedi informazioni»).

- Icona `assets/Icons/icona-whatsapp.svg`, 18 × 18px, nel colore del testo del bottone (`button-text`, bianco, sulla principale), senza cambi all'hover.
- A sinistra dell'etichetta, a `space-10` (10px), centrata in verticale.
- Padding verticale `space-16` (16px), così la CTA resta alta 50px; padding orizzontale come le altre CTA di pagina: `space-42` e larghezza minima 249px nell'apertura, `space-51` altrove.
- L'icona è decorativa: il testo dell'etichetta basta a dire dove porta il link.
- Il glifo non si ridisegna, non si ricolora in verde e non si usa fuori dalle CTA WhatsApp.

### CTA di pagina nelle card

Nelle card e nelle righe del catalogo (CardCatalogo) la CTA di pagina occupa tutta la sua colonna: stessa etichetta `button-cta`, stessa altezza (50px) e stessi colori, ma padding orizzontale 16px al posto di `space-51`, su una riga.

- **Principale** «Scopri il weekend»: come la CTA principale.
- **Di attesa** «Avvisami» (weekend esaurito, per ricevere la nuova data): sfondo `button-notify-bg` (`stone`), testo bianco (4.2:1); hover e focus `button-notify-hover-bg` (`navy`), transizione dello sfondo 0.2s `ease`. È anche il bottone che invia il modulo dell'avviso.
- **Disabilitata** «Sold out»: dopo l'invio dell'avviso, come la CTA disabilitata.

## Bottone secondario chiaro

Il bottone secondario delle sezioni chiare (per esempio «Vedi 1 partenza», «Guarda il percorso» nelle card del catalogo). Non è una CTA: non è in maiuscolo e non ha fondo pieno.

- Alto 50px, `radius-pill`, fondo `button-light-bg` (`white`), bordo 1px `list-divider`, testo `nav-link` (DM Sans Medium 16px) in `navy`.
- Icona di linea a 22px a sinistra dell'etichetta, a 10px, nel colore del testo.
- Hover: il bordo diventa `button-light-hover-border` (`navy`), transizione 0.2s `ease`.
- Focus da tastiera: come l'hover (bordo `navy`), senza contorno.
- Il bottone tondo di chiusura (44 × 44px, `icona-chiudi` a 18px) usa gli stessi colori e stati.
