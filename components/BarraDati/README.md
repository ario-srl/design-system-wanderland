La fascia dei dati sotto la foto di apertura delle pagine itinerario. Mostra Esperienza, Durata, Distanza e Prezzo e, scorrendo, si attacca in alto con la CTA WhatsApp.

**Cosa fornisce chi lo usa:** i quattro valori e il link WhatsApp con il messaggio già scritto.

- **Ordine:** Esperienza, Durata, Distanza, Prezzo. Esperienza viene prima perché risponde alla prima domanda di chi non ha mai fatto fuoristrada.
- **Stili:** sfondo `band-soft`; etichette in `etichetta-dato`, valori in `valore-dato`, colore `text-heading`.
- **Al suo posto** (sotto la foto di apertura) la fascia mostra solo i dati, senza CTA.
- **Attaccata in alto:** quando il bordo superiore della fascia arriva in cima allo schermo, la fascia resta fissa in alto, con una linea di 1px `section-divider` sotto, e compare la CTA principale con icona WhatsApp (vedi Button, «CTA con icona WhatsApp») con l'etichetta «Richiedi informazioni». Il contenuto sotto non si sposta.
- **Desktop e tablet:** i quattro dati su una riga e la CTA a destra, a 50px dall'ultimo dato.
- **Mobile:** solo Esperienza e Prezzo, affiancati, e sotto la CTA a tutta larghezza; padding verticale e distanza tra dati e CTA `space-12`.
- **Una sola CTA WhatsApp per pagina:** è questa. Le CTA «Scrivi a Roberto» dell'apertura, di «Prima di partire» e dell'offerta non si usano più. Nell'apertura resta la CTA a contorno «Scopri il percorso».
- La fascia compare e scompare senza animazione, quindi non serve una variante per `prefers-reduced-motion`.
