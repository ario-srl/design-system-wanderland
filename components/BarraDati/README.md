La fascia dei dati sotto la foto di apertura delle pagine itinerario. Mostra Esperienza, Durata, Distanza e Prezzo e, scorrendo, si attacca in alto con la CTA WhatsApp.

**Cosa fornisce chi lo usa:** i quattro valori e il link WhatsApp con il messaggio già scritto.

- **Ordine:** Esperienza, Durata, Distanza, Prezzo. Esperienza viene prima perché risponde alla prima domanda di chi non ha mai fatto fuoristrada.
- **Stili:** sfondo `band-soft`; etichette in `etichetta-dato`, valori in `valore-dato`, colore `text-heading`.
- **Al suo posto** (sotto la foto di apertura) la fascia mostra solo i dati, senza CTA.
- **Attaccata in alto:** quando il bordo superiore della fascia arriva in cima allo schermo, la fascia resta fissa in alto, con una linea di 1px `section-divider` sotto, e compare la CTA principale con icona WhatsApp (vedi Button, «CTA con icona WhatsApp») con l'etichetta «Richiedi informazioni». Il contenuto sotto non si sposta.
- **Desktop (oltre 1024px):** i quattro dati su una riga, ciascuno largo quanto il suo testo (nessun valore va a capo), e la CTA a destra, a 50px. Ogni dato ha 12px sopra e 12px sotto, così il blocco etichetta + valore ha lo stesso centro verticale della CTA.
- **Movimento (desktop):** quando la fascia si attacca o si stacca, i dati scivolano nella nuova posizione in 420ms con la curva `cubic-bezier(.2,.8,.2,1)`, la stessa delle card a ventaglio, senza scatti. La CTA entra in dissolvenza, con uno spostamento di 16px da destra, nello stesso tempo e con la stessa curva, ma parte 140ms dopo, così non si sovrappone ai dati in movimento. Con `prefers-reduced-motion` il cambio è immediato.
- **Tablet (fino a 1024px):** solo Esperienza e Prezzo, con la CTA a destra sulla stessa riga; padding verticale `space-12`.
- **Mobile:** la fascia non si attacca in alto e resta al suo posto, senza CTA. Il contatto lo dà il pulsante WhatsApp fisso (componente WhatsAppFisso).
- **Due posizioni per la stessa CTA:** nell'apertura c'è la CTA principale «Richiedi informazioni» con icona WhatsApp, accanto a «Scopri il percorso» a contorno. Quando la fascia si attacca in alto, l'apertura è già fuori dallo schermo e la stessa CTA compare nella fascia: resta una sola CTA piena per schermata. Le sezioni «Prima di partire» e offerta non hanno più una CTA propria.
