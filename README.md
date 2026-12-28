Wanderland è un brand di viaggi in 4x4, in italiano, con tre linee: **Wanderland Labs**, **Wanderland Weekends** e **Wanderland Expeditions**. Il sistema si regge su crema e marrone scuro, un blu notte profondo, un oro tenue per le azioni e titoli in Feature Display.

## Contenuti e voce

- Scrivi in italiano. I bottoni sono verbi brevi all'imperativo: "Procedi", "Indietro", "Iscriviti". Le risposte del form sono "Sì" e "No".
- Scrivi "fuoristrada", non "off-road" (es. "90% fuoristrada").
- Nelle date del viaggio i giorni della settimana e i mesi hanno sempre l'iniziale maiuscola: "Sabato 14 e Domenica 15 Novembre", "Domenica 10 Gennaio". Vale per hero, programma e offerta. Nel testo corrente, quando non è una data, il giorno resta minuscolo ("il pranzo della domenica").
- Scrivi il nome delle linee come "Wanderland" seguito dal nome della linea in grassetto: Wanderland **Labs**, Wanderland **Weekends**, Wanderland **Expeditions**.
- Il titolo di esempio della landing parte dalla prima persona plurale ("Progettiamo itinerari, viaggi, …") e mette in corsivo, con il gradiente oro, una sola parola chiave: "Insieme" nell'H1.

## Colore

- Ci sono due temi. `light` per le sezioni chiare, `dark` per quelle scure. Imposta `data-theme` sul contenitore della sezione.
- Sezioni chiare: `cream` (principale), `white`, `mist`, `section-soft`. Sezioni scure: `umber` (marrone) e `navy` (blu notte). Nei temi usa `surface` e `surface-alt` invece dei valori fissi.
- Gli sfondi delle sezioni sono solo colori della palette, mai valori vicini a occhio. Nelle pagine itinerario: programma e offerta su `section-soft` (#F8F7F5, non `cream`), fascia dei dati su `band-soft` (#FAFAF9), linea divisoria di 1px in `section-divider` (#EFEFEF). Il velo sulla foto di apertura è `overlay`.
- Titoli H1-H6 con `text-heading`: `navy` su sezioni chiare, `sand-96` su sezioni scure. Non usare `navy` come colore di testo su `navy`.
- Corpo del testo con `text-body`: `slate-70` su sezioni chiare, `sand` su sezioni scure (non `amber`). Le caption usano `text-caption`, con gli stessi colori.
- Sulle pagine del sito (fuori dai form) i bottoni sono **CTA di pagina**: etichetta `button-cta` (DM Sans Black 14px, maiuscolo, tracking 1.5px), alti 50px; vedi il componente Button.
- Il bottone principale è `button-bg` con testo `button-text`. Il bottone secondario "Indietro" vive solo su sezioni scure e usa `button-secondary-bg` e `button-secondary-border`. Tutti i bottoni hanno sempre `radius-pill`.
- I campi del form sono un bordino `field-border` di 1px su `field-bg` trasparente (19%; il select 12%, `field-select-bg`), con `radius-field`. Radio e checkbox usano `field-check` (#D2C8BB), mai blu.
- Oro (`gold`, `gold-glow`, `gold-light`, `gold-deep`) e salvia (`sage`) servono ad azioni, alla parola evidenziata e (solo `gold`) agli eyebrow, mai come sfondo di sezione.
- La scala della difficoltà (`difficolta-1` … `difficolta-5`, dal verde all'arancio del logo) è solo grafica: colora le barre del livello nel catalogo, mai testo o sfondi di sezione. Il livello è sempre scritto accanto.
- Seconda eccezione, creativa: `data-pellicola` (#FF8A1F), solo per la data impressa sulle foto del team (vedi «Foto del team: stampe anni '90»).
- Unica eccezione alla palette: `whatsapp-green` (#25D366), solo come sfondo del pulsante WhatsApp fisso su mobile e tablet (componente WhatsAppFisso).
- Terza eccezione: il **fondo della mappa** degli articoli segue i colori delle mappe stradali più usate (strade gialle, acqua azzurra, boschi verdi), perché chi legge le riconosce subito. Vale solo per il fondo: segnaposto, nomi, popup e comandi usano colori e caratteri del sistema (vedi ZoneMappa e MappinaZona).
- I colori del logo (`forest`, `ember`, `stone`) sono decorativi. `forest` si usa solo su sezioni chiare; `ember` e `stone` non vanno usati per testo piccolo. Unica eccezione: il numero bianco della zona su `ember` (3.7:1) negli articoli, sempre accompagnato dal nome.
- Gli errori dei campi usano due varianti di `ember`: `ember-light` sulle sezioni scure ed `ember-deep` su quelle chiare (vedi FormField, «Stato d'errore»). Non si usano per altro.
- Tre coppie sono sotto la soglia 4.5:1 e restano esatte: `slate-70` come testo corrente sulle sezioni chiare (3.7-4.1:1), `button-text` bianco su `button-bg` (2.3:1) e gli eyebrow `gold` sulle sezioni chiare (2.0-2.3:1). Se ti serve la leggibilità piena, usa `slate` (solido) per il corpo e `navy` sul bottone (7.0:1), e dichiaralo. Sotto soglia anche il testo `calendario-evento-text` sulle partenze esaurite del calendario (3.7:1), mantenuto dal design: lo stato è sempre scritto.

## Tipografia

- I titoli H1-H4 usano Feature Display (stile `h1` … `h4`). `h1` è Regular 400; `h2` e `h3` sono Bold 700 (file `FeatureDisplay-NormalBold.ttf`), `h2-offerta` Medium 500; `h4` è Medium 500 (file `FeatureDisplay-NormalMedium.ttf`). La famiglia non ha un SemiBold: non dichiarare 600, che il browser renderebbe comunque con il Bold; per il Bold dichiara 700.
- Gli H2 di sezione misurano come gli H3: 36px, 30px su mobile (stile `h2`); la gerarchia la danno eyebrow e posizione. Il titolo della sezione offerta, quella con il prezzo, è un H2 con le misure di h1: stile `h2-offerta`, 55px (42px su mobile), Medium 500: a quella misura il Medium ha lo stesso peso visivo del Bold degli altri titoli (il Bold sembrerebbe più pesante). Regola generale: titoli più grandi usano un peso più leggero, perché lo spessore delle aste cresce con la misura.
- Nelle pagine itinerario, i numeri dei giorni («01», «02») usano `numero-giorno` (le misure di h1: 55px, 42px su mobile, Regular) e il prezzo usa `prezzo` (Feature Display Medium 70px su tutti i dispositivi). Il prezzo è volutamente più grande del titolo dell'offerta. Accanto al prezzo, in DM Sans Semi Bold 18px dello stesso colore del prezzo (come `valore-dato`) e a 10px, va scritto per chi vale («per pilota e veicolo»); sotto, in `caption`, i prezzi degli altri passeggeri.
- H5 è DM Sans Semi Bold 600, 20px (`h5`). H6 è DM Sans Bold con tracking 3px (`h6`), senza trasformazione in maiuscolo.
- Gli eyebrow, le etichette brevi sopra i titoli H1-H4 ("IL PERCORSO", "PROGRAMMA"), vanno sempre in MAIUSCOLO: stile `eyebrow`, cioè DM Sans Bold 14px con tracking 3px e `text-transform: uppercase`, sempre in `gold` sia sulle sezioni chiare sia su quelle scure. Scrivi il testo normalmente e lascia il maiuscolo al CSS.
- Due etichette piccole, entrambe 12px, tracking 2px e sempre in maiuscolo via CSS: `etichetta-dato` (Regular, colore `text-heading`) sopra i valori della fascia dei dati, ed `etichetta-numerata` (Semi Bold) per le sequenze «01 / …» sopra un titoletto: `gold` sulle sezioni `navy` e scure, `navy` sulle sezioni chiare (in oro su fondo chiaro il contrasto scende a circa 2.2:1). Non sostituiscono l'eyebrow, che resta l'etichetta sopra i titoli H1-H4.
- I dati sotto ogni giorno del programma («90 km», «Cena e pernotto inclusi»), con la loro icona, usano `dato-giorno`: DM Sans Medium 14px, colore `text-heading`. Non sono caption. Le diciture dei dati del giorno con icona sono formule fisse, uguali su tutte le pagine itinerario: per pasti e pernotto «Cena e pernotto inclusi» e «Pranzo tipico incluso». Le formule restano statiche nel testo: non si riformulano pagina per pagina.
- Il valore sotto `etichetta-dato` usa `valore-dato`: DM Sans Semi Bold 18px, la misura del `body` con il peso del Semi Bold, colore `text-heading`.
- Il corpo del testo è DM Sans Regular 18px (`body`); le caption sono DM Sans Light 14px (`caption`). I crediti delle foto in fondo alla pagina usano `crediti-foto` (DM Sans Light 12px, `sand`). Nelle pagine articolo il corpo usa `body-articolo` (stessa misura, interlinea 1.5, `slate`) e i crediti, che stanno su sezione chiara, sono in `slate`.
- Niente grassetto nel testo: nei paragrafi non usare `<strong>`, `<b>` o pesi Bold/Black per evidenziare parole o frasi. Le eccezioni sono il nome della linea (Wanderland **Weekends**), anche nelle caption delle polaroid, e il titoletto in grassetto all'inizio di una voce di elenco che fa da titolo della voce (per esempio «**Per chi vuole iniziare:**» nella sezione «Per chi è pensato» della home). Niente corsivo nel testo: il corsivo è solo per la parola evidenziata dei titoli (GradientWord). Una frase di chiusura che deve spiccare usa il colore `text-heading` con DM Sans Semi Bold 600 18px, come `valore-dato`.
- **Periodo chiave:** quando nel sito bisogna spiegare qualcosa con un periodo più lungo dei classici titoli e sottotitoli, e quel testo ha un ruolo importante nella pagina, si usa lo stile `periodo-chiave`: DM Sans Medium 500, 32px, interlinea 40px, tracking -0.5px, colore `read-on`, uguale su tutti i dispositivi, **sempre con l'effetto di lettura allo scroll** (vedi Movimento). Non è un titolo di sezione: non segue la regola degli H2 e non si accorcia per farlo stare in poche righe. Esempi: in home «Progettiamo itinerari, viaggi, workshop…» (sotto «Cos'è Wanderland») e «Non ci importa per quanti chilometri hai viaggiato…». Sul sito si attiva con l'attributo `data-wl-readline`.
- **Titoli grandi della home:** la frase del panorama («Ci sono sterrati che ricordi…») e il titolo della chiusura usano le misure e il peso di `h1` (Feature Display Regular 400, 55px, 42px su mobile, interlinea 1.2), anche se sono H2: sono frasi a tutta larghezza, non titoli di sezione. Lo stesso vale per il titolo della **CardWeekend**. Gli altri H2 di sezione restano `h2`.
- Su mobile usa `h1-mobile`, `h2-mobile`, `h2-offerta-mobile` e `h3-mobile`. Tablet, laptop e desktop condividono gli stessi valori; H4-H6, body e caption sono uguali ovunque.
- Per la parola evidenziata in corsivo usa Feature Display Regular Italic (file nel sistema).
- Titoli e paragrafi non lasciano una parola sola sull'ultima riga: H1-H4 e occhielli (`eyebrow`) usano `text-wrap-style: balance`, i titoli con a capo forzato (`<br>`) e i paragrafi `text-wrap-style: pretty`. Si usano le proprietà estese `text-wrap-style`, non lo shorthand `text-wrap`, che azzererebbe il `nowrap` degli elementi che devono restare su una riga. Dove il browser non le supporta il testo va a capo normalmente. `balance` agisce fino a 6 righe e solo prima di un a capo forzato: nei titoli più lunghi l'ultima riga va curata nel testo.
- I font del sistema sono **solo due: DM Sans e Feature Display**. Non usare altri caratteri (per esempio Inter o Roboto), nemmeno per i titoli piccoli. Unica eccezione: la data impressa sulle foto del team usa DSEG7 Classic Italic (a sette segmenti, licenza SIL OFL, file `fonts/DSEG7Classic-Italic.woff2`), solo per quelle cifre.
- DM Sans è un Google Font: caricalo dal CSS di Google Fonts nelle pagine che consumano il sistema (DM Sans 300, 400, 500, 600, 700, 900; il 900 serve all'etichetta delle CTA di pagina). Feature Display è un font con licenza: i file sono in `fonts/` e vanno caricati con `@font-face` come descritto in `tokens.json`.

## Forme, spazio e ombre

- I bottoni usano `radius-pill` (9999px, il massimo); i campi del form `radius-field` (4px).
- Le card e le righe del catalogo e la foto di apertura del catalogo usano `radius-box` (25px).
- Le card polaroid usano `radius-card` (14px) per la cornice e `radius-photo` (10px) per la foto, con `shadow-polaroid`; la card in primo piano usa `shadow-polaroid-active`.
- Il box dei requisiti e la foto dell'offerta usano `radius-box` (25px); le slide della Galleria `radius-slide` (12px). Non uniformarli a `radius-card` o `radius-photo`.
- Quando due card polaroid si sovrappongono, nessuna copre la caption dell'altra: in coppia sfalsata la prima (in alto a sinistra) sta sopra la seconda.
- Le foto hanno una leggera correzione: saturazione 0.95, contrasto 1.02.

### Scala degli spazi

Tutti gli spazi di impaginazione vengono da una sola scala, ricavata dalle misure del sito (dicembre 2026): passi di 8px, più 4, 6, 10, 12 e 20 per le distanze piccole. Valori: 4, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 120 (`space-4` … `space-120`). Non usare valori fuori scala (25, 27, 45, 50, 145…): se una misura nuova non torna, prendi il passo più vicino, non inventare passaggi intermedi.

Le misure interne dei componenti restano quelle del componente e non servono a impaginare: `space-14`, `space-18`, `space-26`, `space-42` e `space-51` di bottoni e polaroid, i 35px (25px su mobile) del box dei requisiti, i 26px e 20px in fondo alle card del catalogo (compensazioni ottiche).

Breakpoint come Elementor: **desktop** oltre 1024px, **tablet** da 768 a 1024px, **mobile** fino a 767px. Come per la tipografia, tablet e desktop condividono gli stessi valori; su mobile si accorciano gli spazi grandi, quelli dentro il testo restano uguali.

| Token | Desktop | Tablet | Mobile | Uso |
|---|---|---|---|---|
| `space-sezione` | 96 | 96 | 80 | Padding sopra e sotto di ogni sezione. Anche tra due blocchi con titolo proprio nella stessa sezione (tra i giorni del programma, tra requisiti e FAQ). |
| `space-sezione-raccordo` | 64 | 64 | 48 | Padding sopra di una sezione con lo stesso fondo della precedente, se si apre con occhiello o titolo. |
| `space-sezione-ampia` | 120 | 120 | 80 | Sopra il contenuto del footer su foto. |
| `space-intro` | 64 | 64 | 48 | Dall'intestazione della sezione (occhiello, titolo, testo) al contenuto: griglia, elenco, galleria, box. |
| `space-colonne` | 48 | 48 | 40 | Gap delle griglie di contenuto, tra colonne e tra righe impilate. |
| `space-stacco` | 32 | 32 | 32 | Testo → CTA; tra due gruppi dello stesso testo (date → prezzo → inclusi); sopra la griglia del catalogo; gap tra le card del catalogo. |
| `space-titolo` | 24 | 24 | 24 | Titolo (H1-H4) → testo. |
| `space-paragrafo` | 20 | 20 | 20 | Tra due paragrafi. |
| `space-occhiello` | 16 | 16 | 16 | Occhiello o etichetta numerata → titolo; tra due CTA affiancate o in colonna. |
| `space-elenco` | 10 | 10 | 10 | Tra le voci di un elenco breve (inclusi dell'offerta) e tra icona e testo. |

**Tra le sezioni**
- Lo spazio di una sezione sta nel suo padding, mai in un margine esterno: un margine mostra il fondo della pagina e raddoppia lo spazio. L'ultimo elemento di una sezione non ha margine sotto e nessun contenitore interno aggiunge padding proprio (niente 10px in più sopra l'occhiello).
- **Fondi diversi:** ogni sezione tiene il suo `space-sezione`, quindi tra i contenuti ci sono 192px (160px su mobile).
- **Stesso fondo:** se la seconda sezione si apre con occhiello o titolo, sopra ha `space-sezione-raccordo` (in tutto 160px, 128px su mobile); se si apre con una card o una foto tiene il padding pieno.
- **Apertura e finale su foto:** l'altezza la decide la foto (vedi BarraHero, in fondo all'apertura): il padding verticale non segue la scala, dentro valgono le regole del testo. Il footer su foto ha `space-sezione-ampia` sopra e 40px sotto; 96px sotto dove c'è il pulsante WhatsApp fisso (tablet e mobile delle pagine itinerario: 16px + 56px del pulsante + 24px), così la riga societaria non finisce sotto il pulsante.
- La sezione prima del footer chiude con il suo `space-sezione`, come le altre.

**Dentro la sezione**
- Occhiello → titolo `space-occhiello` (16), titolo → testo `space-titolo` (24), tra paragrafi `space-paragrafo` (20), testo → CTA `space-stacco` (32). Le stesse misure valgono per i titoletti delle voci (etichetta numerata → H4 → testo).
- Dall'intestazione al contenuto `space-intro`. Tra due blocchi con titolo proprio `space-sezione`; se c'è una linea divisoria sta a metà (48px per lato, 40px su mobile).
- Griglie di contenuto (testo e foto, voci in colonna): `space-colonne` tra colonne e tra righe. Card del catalogo: 32px. Dentro card e box valgono le misure del componente (CardCatalogo, ListaRequisiti, PolaroidCard).
- Fascia dei dati: 24px sopra e sotto, ogni dato 12px sopra e sotto; in 2 × 2 (tablet e mobile) 16px tra le righe e tra le colonne (vedi BarraDati).

**Margini laterali (griglia)**
- L'intestazione sta in una fascia di 1200px, centrata, con 24px ai lati, in ogni pagina (vedi Header).
- Contenuto del catalogo: largo al massimo 1200px con 40px ai lati (testo a 160px dal bordo a 1440, 40px a 1024), 24px fino a 900px, 20px fino a 420px.
- Sezioni di home e itinerari: `max(7vw, calc(50% − 580px))` ai lati (140px a 1440, 72px a 1024), 24px fino a 900px, 20px fino a 420px; l'apertura segue il logo dell'intestazione (144px a 1440).
- I passaggi a 900px e 420px dei margini laterali (classe globale `wl-sezione`) non coincidono con i breakpoint di Elementor: sono una scelta della griglia già approvata e restano così finché non si decide di allinearli.

- **Sul sito (WordPress + Elementor):** i ruoli sono variabili globali di Elementor con lo stesso nome (`space-sezione`, `space-sezione-mobile`, `space-sezione-raccordo`, `space-intro`, `space-colonne`, `space-stacco`, `space-titolo`, `space-paragrafo`, `space-occhiello` e le varianti `-mobile`), in Impostazioni del sito › Variabili. Il blocco «Scala degli spazi» del Codice personalizzato condiviso dice quale elemento usa quale variabile per desktop, tablet e mobile. Per cambiare uno spazio su tutto il sito si cambia la variabile; un elemento nuovo va aggiunto al blocco (o, nei template, usa direttamente la variabile nello stile).

## Adesivo

L'adesivo è l'etichetta inclinata che segnala un fatto di una card di sezione, per esempio «Sold out in 3 giorni!» sulla card di un weekend in home. È un pezzo di voce, non un componente del catalogo: si usa al massimo uno per sezione, e non sostituisce le chip di stato (vedi CardCatalogo e `chip-linea`).

- **Dove:** angolo in alto a sinistra di una card grande su foto, a cavallo del bordo (circa -22px in alto e -26px a sinistra; -20px e -8px su mobile), sopra il resto della card.
- **Colori, solo token:** fondo `navy`, **senza bordo** (il bordino chiaro `sand` è stato tolto il 10 dicembre 2026); prima riga («Sold out») in `sand-96`, il colore dei titoli sulle sezioni scure; seconda riga («in 3 giorni!») in `gold`, come le etichette brevi su `navy` (vedi `etichetta-numerata`). Niente bianco puro. Contrasto sul fondo: 8.9:1 la prima riga, 7.0:1 la seconda.
- **Forma e ombra:** `radius` di 12px, ombra `shadow-photo`; rotazione di -8° con origine in alto a sinistra: la rotazione fa parte dell'effetto adesivo e si mantiene su tutti i dispositivi.
- **Testo:** DM Sans, sempre in maiuscolo via CSS. Prima riga Bold 16px (13px su mobile) con tracking 2px; seconda riga Medium 12px (10px su mobile) con tracking 2px. Le due righe sono allineate a sinistra, sulla stessa linea di partenza, e hanno quasi la stessa larghezza: non si centrano.
- **Emoji ammessa:** l'adesivo può avere una emoji a sinistra del testo (26px, 20px su mobile), centrata in verticale sulle due righe, a 10px di distanza. L'emoji accompagna il fatto che l'adesivo segnala e cambia con lui: 😱 per «Sold out in 3 giorni!», ❄️ per un weekend d'inverno con le date (10 dicembre 2026). Una sola emoji per adesivo; fuori dall'adesivo il DS non la prevede.
- **Occhiello della card:** l'occhiello di una card su foto resta `eyebrow`, quindi `gold`, anche quando sta sotto un adesivo.

## Movimento

- Effetto di lettura allo scroll: le parole passano da `read-off` a `read-on` (sezioni chiare) con una transizione colore di 200ms lineare. Si usa solo con lo stile `periodo-chiave`: le parole si accendono una alla volta mentre il testo sale dall'85% al 70% dell'altezza dello schermo; il testo intero resta leggibile ai lettori di schermo (`aria-label`).
- La parola evidenziata fluttua con un gradiente tra `gold-glow`, `gold-light`, `gold-deep` e `sage` in un ciclo di 5.2s.
- Le card a ventaglio si muovono con 420ms e curva `cubic-bezier(.2,.8,.2,1)`; con la stessa durata e la stessa curva si spostano i dati della fascia dei dati quando si attacca in alto (vedi BarraDati).
- La galleria fotografica scorre in continuo, lineare, con un passaggio ogni 9s (vedi componente **Galleria**).
- Transizioni di interfaccia, sempre con curva `ease`: colore dei link di navigazione 0.2s; sfondo (e colore) dei bottoni 0.2s; voci delle FAQ 0.3s per sfondo, bordo e ombra, 0.4s per lo spostamento.
- **Focus da tastiera: mai un contorno sui controlli.** Bottoni, CTA, logo, voci del menu e del sottomenu, filtri, interruttori («Vedi per», «Mostra come», «Solo con posti disponibili»), frecce, bottoni (i), chiusure e domande delle FAQ non hanno contorno (`outline`) né ombra di focus: un contorno su un controllo è un anti-pattern. Al focus ogni controllo ha lo stesso aspetto del suo hover, quindi ogni controllo deve avere un hover visibile. Il contorno resta solo sui link dentro il testo (per esempio un numero di telefono): 2px `navy` (`focus-light`) a 2px sulle sezioni chiare, 2px `sand` a 4px sulle sezioni scure.
- **Bersagli:** ogni controllo ha un'area cliccabile di almeno 44 × 44px. Dove la grafica è più piccola (bottoni (i), voci dei selettori) l'area si allarga con uno pseudo-elemento trasparente centrato, senza cambiare l'aspetto; le aree di controlli affiancati non si sovrappongono (le voci affiancate si allargano solo in verticale).
- Rispetta sempre `prefers-reduced-motion`: niente animazioni, gradiente fermo, galleria ferma e scorrimento della pagina senza animazione.

## Foto del team: stampe anni '90

Le foto dei fondatori («Chi c'è dietro» della home) sono presentate come le stampe di un rullino portato al negozio Kodak negli anni '90. L'effetto è solo CSS: le foto originali non si toccano e non si caricano immagini nuove. È una scelta creativa e vale solo per la pila del team: le altre foto restano con la leggera correzione standard (saturazione 0.95, contrasto 1.02) e la PolaroidCard resta quella delle tre linee.

- **Cornice:** stampa 10 × 15 lucida con bordo bianco sottile, non una polaroid. Rapporto 2 / 3, bordo bianco di `space-10` (10px, circa 3 mm) uguale sui quattro lati, senza lato inferiore più alto, bordo 1px `polaroid-border`, raggio `radius-field` (4px), ombre `shadow-polaroid` (a riposo) e `shadow-polaroid-active` (foto in cima), riflesso lucido diagonale al 16%. La polaroid dalla base alta è una foto istantanea: il rullino in negozio dava stampe con il bordo uguale su tutti i lati.
- **Colore:** caldo e un po' slavato. Neri sollevati (strato `#33261C` in `lighten`), alte luci morbide e dominante calda (`soft-light` ambra al 30%), sepia .24, saturazione 1.1, contrasto .9. Grana fine da pellicola (opacità .45), vignettatura appena accennata (20%) e un leggero light leak arancio in alto a sinistra (28%).
- **Data impressa:** `data-pellicola` (#FF8A1F), DSEG7 Classic Italic 22px, tracking 1px, bagliore `0 0 6px rgba(255,120,20,.85)`, in basso a destra, nel formato italiano `GG MM 'AA` (per esempio `12 08 '23`). Una data diversa per foto, recente e coerente con un gruppo che viaggia insieme (oggi dal 2023 al 2026). Le date sono decorative: non cambiano i testi del sito.
- **Altri elementi della sezione:** fondo `cream`; «Trascina le foto» in `caption` `slate` (8.4:1); contatore `etichetta-numerata` in `navy`; nome in stile `h2-offerta` (55px, 42px su mobile, Medium 500: il nome è il titolo più grande della sezione, quindi peso più leggero); frecce con `icona-freccia-sinistra` e `icona-freccia-destra` in bottoni tondi da 44px (come il bottone tondo di chiusura: fondo `white`, bordo 1px `list-divider`, hover e focus bordo `navy`, nessun contorno).
- **Hover e focus:** su desktop (`hover: hover` e puntatore preciso), con il mouse sulla pila o con il focus da tastiera, la foto in cima si alza di 10px in 0,35 s (proprietà `translate`, indipendente dal trascinamento) e l'ombra si allarga. La pila non ha contorno al focus. Su telefono e tablet non si muove.
- Con `prefers-reduced-motion` nessuna animazione aggiunta: la foto in cima non si alza e la pila resta ferma come le altre.

## Logo e favicon

- Il simbolo esiste in tre versioni con sfondo trasparente: a colori (`forest`, `ember`, `stone`), sabbia (`sand`) e bianco. Usa quello a colori su `cream`, `white` e `mist`; sabbia o bianco su `umber` e `navy`.
- Non ridisegnare il simbolo: usa sempre i file del gruppo `Logos`.
- Per la favicon usa i PNG del gruppo `Favicon` (16, 32, 48, 64, 180, 192, 512 px). Per i loghi in pagina usa le versioni `-trim`, ritagliate sul simbolo.
- Il logo è disponibile solo come PNG, senza SVG. Con la scritta esiste solo la versione a colori per le sezioni chiare (`wanderland-logo-color-trim.png`: simbolo a colori e scritta `navy`), usata dall'intestazione a vetro (vedi Header).

## Immagini

Le immagini si definiscono per gruppi. Gruppi definiti finora: il ruolo del veicolo; colore e momenti di vita quotidiana.

### Il veicolo è un elemento secondario

Il fuoristrada non è mai il protagonista. Un'immagine Wanderland regge anche se togli il veicolo con la mente: restano il paesaggio e i suoi dettagli, l'emozione del viaggio, le persone, il gruppo e l'avventura nel suo complesso.

- Il veicolo occupa una frazione ridotta dell'inquadratura; il paesaggio (terra, cielo, acqua, bosco) ne occupa la maggior parte.
- Mai frontale e centrato come in un catalogo. Preferisci inquadrature laterali, lontane, di tre quarti, tagliate dal bordo o viste da dentro (cornice dello sguardo verso l'esterno).
- Per avvicinarti usa controluce e silhouette, sfocato di movimento, oppure dettagli: portapacchi, portiera aperta, fari accesi, un fuoco accanto.
- Le persone ci sono o sono evocate: di spalle, in silhouette, piccole nello spazio, in gruppo mentre fanno qualcosa. Non posano e non guardano in camera.
- Luce naturale (alba, tramonto, nebbia, pioggia, notte con luci calde); colori spenti e cinematografici, vicini a `forest`, `sand`, `ember`, `umber` e `navy`. Mai saturi.
- Il mezzo è scuro, datato e vissuto, con il portapacchi carico; non lucido né nuovo.
- Le targhe non devono essere leggibili: coprile o scegli un'altra foto.

**Da evitare:** veicolo in posa frontale come hero o in primo piano; foto da concessionario o da studio; veicoli dai colori vivaci che attirano più del paesaggio; scene senza persone né segni di vita con il mezzo solo al centro.

### Vita quotidiana, dettagli e colore

I viaggi Wanderland servono a scoprire il mondo. Le immagini cercano l'intensità in ciò che sembra banale.

- Momenti di vita quotidiana: sempre spontanei, mai in posa. Le persone sono impegnate in un gesto, di profilo, di spalle, tagliate o in silhouette; evita lo sguardo in camera. Il soggetto è il luogo, il gesto e l'atmosfera, non l'oggetto turistico.
- Paesaggio: fotografa un elemento di dettaglio apparentemente insignificante (una scaletta arrugginita, l'erba, un riflesso, la linea di un ruscello) con un taglio deciso, finché mostra tutta la sua bellezza. Lascia spazio al vuoto o alla texture.
- Luoghi noti: mostrali di lato, con una guida visiva (ruscello, strada, sentiero), non a figura intera da cartolina.
- Colore: viene dal luogo, mai aggiunto in post. Base calda e spenta, da pellicola leggermente sbiadita, con al massimo un accento vivo già presente nella scena (cassette, giubbotto, stufa, reti). Riferimenti ai token: ocra e rame vicini a `amber` e `gold`, il verde profondo a `forest`, il crepuscolo a `ember` e `umber`, gli azzurri freddi a `navy` e `stone`.
- Luce naturale e bassa (alba, tramonto, finestra, cielo velato); mai flash o luce da studio.

**Da evitare:** pose da catalogo e sorrisi in camera, scene pulite e sterili, colori saturati o neon in post, monumenti frontali da cartolina, composizioni piene e simmetriche senza respiro.

**Persone e luoghi riconoscibili:** se nella foto si vedono volti riconoscibili, nomi o numeri di imbarcazioni, targhe o simili, servono liberatorie o una scelta diversa prima dell'uso commerciale.

### La copertina di un itinerario

Ogni itinerario ha una sola immagine di copertina, ripetuta in tre posti che devono sempre combaciare:

1. la foto di apertura (hero) della pagina itinerario: è il riferimento;
2. la foto della sua card nel catalogo della linea (per esempio `/weekends/`);
3. l'anteprima per la condivisione (`og:image` e `twitter:image`) della pagina itinerario.

- È lo stesso scatto, con la stessa correzione: cambiano solo il ritaglio e il formato richiesti da ciascun posto (hero a tutta pagina, card 16:10, anteprima 1200 × 630).
- L'anteprima è un file JPG 1200 × 630 sotto i 300 KB: con il WebP WhatsApp non la mostra.
- Quando cambia la foto di apertura, card e anteprima si aggiornano insieme, nella stessa pubblicazione.

## Navigazione

- **Intestazione (desktop):** logo a sinistra e link a destra, distanziati di 36px, in quest'ordine: Manifesto, Come viaggiamo, Esperienze (con il sottomenu delle tre linee, vedi MenuEsperienze), Chi siamo. Sulle pagine senza foto di apertura (per esempio il catalogo) l'intestazione è sempre a vetro chiaro, su desktop attaccata in alto, su tablet e mobile in cima alla pagina. Stile `nav-link`: DM Sans Medium 16px, colore `nav-link` (`sand-96`), che diventa `white` al passaggio del mouse; nessuna sottolineatura. Da 1024px in giù i link si nascondono e compare il bottone del menu; su pagine lunghe, scorrendo verso l'alto, l'intestazione ricompare compatta in vetro chiaro (vedi Header, «Tablet e mobile»). Su desktop, nelle pagine con foto di apertura, l'intestazione resta attaccata in alto e scorrendo passa all'effetto vetro chiaro, con voci `nav-link-vetro` che diventano `nav-link-vetro-hover` (solo colore) e il sottomenu «Esperienze» in vetro chiaro (vedi Header e MenuEsperienze).
- **Menu mobile:** pannello a tutto schermo in vetro chiaro, con la stessa ricetta dell'intestazione desktop: fondo `menu-bg` (`band-soft-vetro`) con `backdrop-filter: saturate(180%) blur(20px)` (dove la sfocatura non è supportata, `band-soft` pieno) e logo a colori con la scritta in alto. Le voci usano lo stile `menu-link` (DM Sans Medium 26px) in `nav-link-vetro`, che al passaggio del mouse, al focus e nella pagina corrente diventano `nav-link-vetro-hover` (`navy`): cambia solo il colore, senza fondo né contorno. Allineate a sinistra, con 20px sopra e sotto e un separatore 1px `menu-divider` tra l'una e l'altra.
- Il menu si chiude con il bottone di chiusura, con il tasto Esc o toccando una voce. Mentre è aperto la pagina sotto non scorre e il focus passa al bottone di chiusura.
- Le icone del menu (apri e chiudi) sono tracciate in `sand` sulla foto di apertura e in `navy` sul vetro chiaro (barra delle pagine senza foto e menu aperto).
- **Stato delle linee:** le chip «In arrivo» (Labs) e «Prossimamente» (Expeditions) della home si ripetono uguali nel sottomenu «Esperienze»; una linea senza chip ha la sua pagina di catalogo. Quando lo stato cambia, cambia in entrambi i posti.
- **Percorso (breadcrumb):** nelle pagine di catalogo, sopra il titolo; vedi FiltriCatalogo.

## Pagine articolo

Guide e articoli hanno un'impaginazione propria, pensata per leggere. Colori, scala degli spazi, titoli e occhielli restano quelli del sistema.

- **Colonna di lettura:** larga al massimo 760px, centrata. Ci stanno testo, foto, caroselli, video, box e voci che si aprono. Solo la tabella con la mappa e le foto panoramiche ne escono, fino alla larghezza delle sezioni (1160px).
- **Fondi:** la prima sezione dopo la foto di apertura è `mist`; tutte le altre sono `white`. Niente sezioni `navy`, `umber` o sabbia dentro un articolo: lo scuro resta all'apertura e al footer. Tra due sezioni bianche vale `space-sezione-raccordo`.
- **Inizio:** la sezione `mist` si apre con un `periodo-chiave` che riassume l'articolo, poi il testo.
- **Testo:** `body-articolo` in `slate`, `space-paragrafo` tra i paragrafi.
- **Link nel testo:** `navy`, sottolineati (1px, a 3px dal testo); al passaggio del mouse `gold-deep`. Al focus tengono il contorno dei link nel testo (vedi Movimento).
- **Zone o tappe:** ognuna si apre con `etichetta-numerata` («01 / A nord-ovest di Roma»), titolo `h3` e DatiZona. Tra una e l'altra `space-sezione`.
- **Firma e data:** nell'apertura, sotto il testo, a `space-stacco`: «Di Andrea Gattini. Aggiornato il …» in `caption` `sand-96`. La data è quella dell'ultima modifica vera.
- **Percorso (breadcrumb):** nell'apertura, sopra l'occhiello, a `space-stacco`: «Home / Guide / Lazio» in `caption` `sand-96`, con i link sottolineati nello stesso colore.
- **Fonti e crediti delle foto:** in fondo all'ultima sezione, in due VociArticolo chiuse. I crediti usano `crediti-foto` in `slate`.
- **Mobile:** tutto in una colonna; la mappa viene dopo la tabella e la mappina occupa tutta la larghezza.

## Componenti

- **Button**: bottone principale e secondario del form multistep, CTA di pagina (anche nelle card, con la variante di attesa «Avvisami») e bottone secondario chiaro.
- **FormField**: campo di testo, select ed etichette radio su sezione scura; campo di testo su sezione chiara; stato d'errore con messaggio sotto il campo; consensi a privacy e termini con il link dentro il testo della casella (nella descrizione solo dove non si può, come in Tally).
- **PolaroidCard**: card polaroid con foto e caption "Wanderland **Linea**".
- **GradientWord**: parola evidenziata in corsivo con gradiente nell'H1.
- **Galleria**: carosello fotografico in prospettiva (coverflow) che scorre in continuo.
- **ListaRequisiti**: requisiti del veicolo con un'icona dedicata per voce, nome in DM Sans Bold e spiegazione.
- **InfoRequisito**: bottone (i) accanto a una voce della lista dei requisiti e pannello con spiegazione e foto.
- **WhatsAppFisso**: pulsante tondo verde di WhatsApp fisso in basso a destra, su mobile e tablet.
- **BarraHero**: date e tappe in fondo alla foto di apertura delle pagine itinerario, sotto una linea di 1px; su mobile si dispongono in colonna, una sotto l'altra.
- **BarraDati**: la fascia dei dati sotto la foto di apertura (Esperienza, Durata, Distanza, Prezzo). Scorrendo si attacca in alto e mostra la CTA «Richiedi informazioni» con l'icona WhatsApp, la stessa dell'apertura.
- **CardCatalogo**: card di un itinerario nel catalogo di una linea, riga e calendario mensile della vista «Partenze», con la scala della difficoltà e l'avviso «Avvisami» per i weekend esauriti.
- **FiltriCatalogo**: apertura del catalogo (percorso, titolo, foto), filtri a pillola, conteggio, selettore «Itinerari» / «Partenze» e, nella vista «Partenze», «Lista» / «Calendario».
- **Header**: intestazione con logo e voci; su desktop resta attaccata in alto e, scorrendo, passa dalla versione trasparente sulla foto all'effetto vetro chiaro con logo a colori; la voce attiva cambia solo colore; su tablet e mobile, scorrendo verso l'alto, ricompare compatta in vetro chiaro e si nasconde scorrendo verso il basso.
- **CardWeekend**: card a tutta larghezza della home che presenta un weekend in evidenza, con foto, velo, adesivo facoltativo, occhiello, titolo, testo e CTA.
- **MenuEsperienze**: voce «Esperienze» dell'intestazione con il sottomenu in vetro chiaro delle tre linee, che scende all'apertura, e le stesse chip di stato della home.
- **AperturaArticolo**: apertura di un articolo con foto a rotazione, luogo di ogni foto, puntini e pausa.
- **CaroselloFoto**: due o più foto dello stesso luogo in un articolo, con frecce e puntini; non scorre da solo.
- **FotoArticolo**: foto con didascalia nella colonna di lettura e foto panoramica che ne esce.
- **VociArticolo**: voci che si aprono su sezione chiara (nota sul metodo, fonti, crediti).
- **BoxRegole**: box «Le regole qui» di una zona, con un titolo per ogni regola.
- **ZoneMappa**: tabella numerata delle zone con la mappa ferma accanto, segnaposto e popup, e grafico delle altitudini.
- **DatiZona**: quattro dati sotto il titolo di una zona.
- **IndiceLaterale**: indice delle zone, fermo a sinistra della colonna su desktop.
- **MappinaZona**: piccola mappa di una zona dentro il testo.

## Icone

- Icone di linea, 24 × 24 mostrate a 30px, tratto 1.6 arrotondato, senza riempimento, colore `navy` sulle sezioni chiare. I file sono nel gruppo `assets/Icons/`.
- Un'icona per voce, con un significato concreto (per esempio lo schema del cambio per le marce ridotte). Non usare la spunta ✔ come icona.
- Unica eccezione alle icone di linea: il glifo ufficiale di WhatsApp (`icona-whatsapp.svg`), pieno, solo dentro una CTA che apre una chat WhatsApp e nel colore del testo del bottone. Vedi il componente Button.
