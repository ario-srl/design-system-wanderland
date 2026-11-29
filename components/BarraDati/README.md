La fascia dei dati sotto la foto di apertura delle pagine itinerario. Mostra Esperienza, Durata, Distanza e Prezzo e, scorrendo, si attacca in alto con la CTA WhatsApp.

**Cosa fornisce chi lo usa:** i quattro valori e il link WhatsApp con il messaggio già scritto.

- **Ordine:** Esperienza, Durata, Distanza, Prezzo. Esperienza viene prima perché risponde alla prima domanda di chi non ha mai fatto fuoristrada.
- **Stili:** sfondo `band-soft`; etichette in `etichetta-dato`, valori in `valore-dato`, colore `text-heading`.
- **Al suo posto** (sotto la foto di apertura) la fascia mostra solo i dati, senza CTA.
- **Attaccata in alto:** quando il bordo superiore della fascia arriva in cima allo schermo, la fascia resta fissa in alto, con una linea di 1px `section-divider` sotto, e compare la CTA principale con icona WhatsApp (vedi Button, «CTA con icona WhatsApp») con l'etichetta «Richiedi informazioni». Il contenuto sotto non si sposta.
- **Desktop (oltre 1024px):** i quattro dati su una riga, ciascuno largo quanto il suo testo (nessun valore va a capo), e la CTA a destra, a 50px.
- **Tablet (fino a 1024px):** solo Esperienza e Prezzo, con la CTA a destra sulla stessa riga; padding verticale `space-12`.
- **Mobile:** solo Esperienza e Prezzo, affiancati, e sotto la CTA a tutta larghezza; padding verticale e distanza tra dati e CTA `space-12`.
- **Una sola CTA WhatsApp per pagina:** è questa. Le CTA «Scrivi a Roberto» dell'apertura, di «Prima di partire» e dell'offerta non si usano più. Nell'apertura resta la CTA a contorno «Scopri il percorso».
- La fascia compare e scompare senza animazione, quindi non serve una variante per `prefers-reduced-motion`.
