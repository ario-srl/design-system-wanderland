Campi del form di iscrizione su sezione scura, anche sopra una foto: testo, select, radio e checkbox. Il campo è un bordino beige su un fondo bianco trasparente.

**Cosa fornisce chi lo usa:** etichette e placeholder in italiano, e una sezione scura (`umber` o `navy`) o una foto scurita come fondo.

- Campo di testo: bordo 1px `field-border` (`sand`), fondo `field-bg` (bianco al 19%), `radius-field` (4px), padding `space-10`, testo `field-text` a 18px.
- Select: stesso bordo e raggio, ma fondo `field-select-bg` (bianco al 12%, come da CSS) e senza la freccia nativa; la freccia è disegnata a parte in `field-text`. Testo di default "Seleziona la regione".
- Placeholder in `field-placeholder` a 0.8em, interlettera 0.01em.
- Al focus il bordo diventa di 2px (stesso colore, senza outline del browser).
- Etichette dei campi e delle scelte in `field-label`; sopra il campo, DM Sans 18px peso 500 (peso stimato dalla schermata).
- Radio e checkbox usano `field-check` (#D2C8BB): contorno 1px, diametro 15px, interno trasparente; se selezionati si riempiono di `field-check` con il pallino (radio) o la spunta (checkbox) nel colore della sezione. Non usare mai il blu del browser: imposta `accent-color` su `field-check` per i controlli nativi.
- Campi condizionali (marca e modello del veicolo) appaiono solo se la risposta è "Sì" e si svuotano quando si nascondono.
- Non usare questi campi su sezioni chiare: i fondi sono bianchi semitrasparenti. Sulle sezioni chiare usa il campo qui sotto.
- Raggio, padding e peso delle etichette sono misurati da una schermata, non da un file sorgente: se il builder mostra altri valori, correggi i token.

## Campo su sezione chiara

Il campo di testo delle sezioni chiare (per esempio l'email di «Avvisami» nelle card del catalogo).

- Alto 50px, fondo `field-light-bg` (`white`), bordo 1px `list-divider`, `radius-field` (4px), padding 10px × 14px, testo `body` in `navy`.
- Placeholder in `field-light-placeholder` (`slate-70`), alla stessa misura del testo (es. «nome@esempio.it»).
- Al focus il bordo diventa 2px `navy` (padding 9px × 13px, così il campo non si sposta), senza outline del browser.
- Etichetta sopra il campo, collegata con `for`, in `valore-dato`.

## Stato d'errore

Vale per entrambi i campi, su sezione scura e su sezione chiara. I messaggi del browser (i fumetti di `required` e `type="email"`) non si usano: il modulo si controlla da sé (`novalidate`) e mostra gli errori nella pagina.

- **Quando:** dopo che si preme il bottone che manda avanti o invia il modulo («Procedi», «Iscriviti», «Avvisami»), non mentre si scrive. Quando il campo torna valido, l'errore sparisce subito.
- **Campo:** bordo 2px `field-error` (sezioni scure) o `field-light-error` (sezioni chiare), con il padding ridotto di 1px come al focus, così il campo non si sposta. Il campo ha `aria-invalid="true"`.
- **Messaggio:** sotto il campo, a 6px, in DM Sans 14px, nello stesso colore del bordo. Dice cosa fare, non cosa è andato storto: «Inserisci un'email valida», «Scegli la regione», «Scrivi il tuo nome». Il messaggio è collegato al campo con `aria-describedby` ed è sempre scritto: l'errore non si segnala mai solo con il colore.
- **Focus:** dopo il tentativo d'invio il focus va sul primo campo non valido. Radio e checkbox obbligatori hanno il messaggio sotto il gruppo, collegato al gruppo (`fieldset` o `role="radiogroup"`).
- **Contrasto:** `field-error` 8.5:1 su `umber`, 7.7:1 su `navy`; `field-light-error` 6.6:1 su `white`. Sopra una foto scurita vale `field-error`.
- **Movimento:** nessuna animazione, nessuno scuotimento del campo.

## Consensi: privacy e termini

Vale per ogni modulo con una casella di consenso, sul sito e nei form Tally.

- **Casella:** dichiarazione in prima persona, con il nome del documento come link dentro il testo della casella: «Dichiaro di aver letto l'[Informativa Privacy] relativa al trattamento dei miei dati personali.», «Ho letto e accetto i [Termini e Condizioni]…». Il link sta solo sul nome del documento, sottolineato e nel colore del testo, e si apre in una nuova scheda, così chi compila non perde il modulo.
- **Se il link nella casella non si può mettere** (per esempio in Tally): la casella resta senza link e il link va nella descrizione sopra la casella, in testo corrente: «Puoi leggere l'Informativa Privacy sul nostro sito.». Quando il link nella casella è possibile, ha sempre la precedenza.
- **Titolo**, quando il consenso è una domanda con il suo titolo: breve e senza link: «Privacy», «Termini e Condizioni».
- **Perché:** chi spunta la casella dichiara di aver letto il documento, quindi il link sta dove si fa la dichiarazione. Un link nel titolo lo mostrerebbe grande come un titolo e appesantirebbe il modulo.
