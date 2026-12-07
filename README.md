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
- Unica eccezione alla palette: `whatsapp-green` (#25D366), solo come sfondo del pulsante WhatsApp fisso su mobile e tablet (componente WhatsAppFisso).
- I colori del logo (`forest`, `ember`, `stone`) sono decorativi. `forest` si usa solo su sezioni chiare; `ember` e `stone` non vanno usati per testo piccolo.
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
- Il corpo del testo è DM Sans Regular 18px (`body`); le caption sono DM Sans Light 14px (`caption`). I crediti delle foto in fondo alla pagina usano `crediti-foto` (DM Sans Light 12px, `sand`).
- Niente grassetto nel testo: nei paragrafi non usare `<strong>`, `<b>` o pesi Bold/Black per evidenziare parole o frasi. Le eccezioni sono il nome della linea (Wanderland **Weekends**), anche nelle caption delle polaroid, e il titoletto in grassetto all'inizio di una voce di elenco che fa da titolo della voce (per esempio «**Per chi vuole iniziare:**» nella sezione «Per chi è pensato» della home). Niente corsivo nel testo: il corsivo è solo per la parola evidenziata dei titoli (GradientWord). Una frase di chiusura che deve spiccare usa il colore `text-heading` con DM Sans Semi Bold 600 18px, come `valore-dato`.
- Su mobile usa `h1-mobile`, `h2-mobile`, `h2-offerta-mobile` e `h3-mobile`. Tablet, laptop e desktop condividono gli stessi valori; H4-H6, body e caption sono uguali ovunque.
- Per la parola evidenziata in corsivo usa Feature Display Regular Italic (file nel sistema).
- Titoli e paragrafi non lasciano una parola sola sull'ultima riga: H1-H4 e occhielli (`eyebrow`) usano `text-wrap-style: balance`, i titoli con a capo forzato (`<br>`) e i paragrafi `text-wrap-style: pretty`. Si usano le proprietà estese `text-wrap-style`, non lo shorthand `text-wrap`, che azzererebbe il `nowrap` degli elementi che devono restare su una riga. Dove il browser non le supporta il testo va a capo normalmente. `balance` agisce fino a 6 righe e solo prima di un a capo forzato: nei titoli più lunghi l'ultima riga va curata nel testo.
- I font del sistema sono **solo due: DM Sans e Feature Display**. Non usare altri caratteri (per esempio Inter o Roboto), nemmeno per i titoli piccoli.
- DM Sans è un Google Font: caricalo dal CSS di Google Fonts nelle pagine che consumano il sistema (DM Sans 300, 400, 500, 600, 700, 900; il 900 serve all'etichetta delle CTA di pagina). Feature Display è un font con licenza: i file sono in `fonts/` e vanno caricati con `@font-face` come descritto in `tokens.json`.

## Forme, spazio e ombre

- I bottoni usano `radius-pill` (9999px, il massimo); i campi del form `radius-field` (4px).
- Le card e le righe del catalogo e la foto di apertura del catalogo usano `radius-box` (25px).
- Le card polaroid usano `radius-card` (14px) per la cornice e `radius-photo` (10px) per la foto, con `shadow-polaroid`; la card in primo piano usa `shadow-polaroid-active`.
- Il box dei requisiti e la foto dell'offerta usano `radius-box` (25px); le slide della Galleria `radius-slide` (12px). Non uniformarli a `radius-card` o `radius-photo`.
- Quando due card polaroid si sovrappongono, nessuna copre la caption dell'altra: in coppia sfalsata la prima (in alto a sinistra) sta sopra la seconda.
- La spaziatura documentata è quella dei componenti noti: `space-10` nei campi, `space-12` tra bottoni, `space-14` e `space-26` nelle cornici e nei bottoni, `space-18` sui bottoni stretti. Non esiste una scala generale: non inventare passaggi intermedi.
- Le foto hanno una leggera correzione: saturazione 0.95, contrasto 1.02.

## Adesivo

L'adesivo è l'etichetta inclinata che segnala un fatto di una card di sezione, per esempio «Sold out in 3 giorni!» sulla card di un weekend in home. È un pezzo di voce, non un componente del catalogo: si usa al massimo uno per sezione, e non sostituisce le chip di stato (vedi CardCatalogo e `chip-linea`).

- **Dove:** angolo in alto a sinistra di una card grande su foto, a cavallo del bordo (circa -22px in alto e -26px a sinistra; -20px e -8px su mobile), sopra il resto della card.
- **Colori, solo token:** fondo `navy`; bordo 1px `sand` (`field-border`); prima riga («Sold out») in `sand-96`, il colore dei titoli sulle sezioni scure; seconda riga («in 3 giorni!») in `gold`, come le etichette brevi su `navy` (vedi `etichetta-numerata`). Niente bianco puro e niente trasparenze del bordo. Contrasto sul fondo: 8.9:1 la prima riga, 7.0:1 la seconda.
- **Forma e ombra:** `radius` di 12px, ombra `shadow-photo`; rotazione di -8° con origine in alto a sinistra: la rotazione fa parte dell'effetto adesivo e si mantiene su tutti i dispositivi.
- **Testo:** DM Sans, sempre in maiuscolo via CSS. Prima riga Bold 16px (13px su mobile) con tracking 2px; seconda riga Medium 12px (10px su mobile) con tracking 2px. Le due righe sono allineate a sinistra, sulla stessa linea di partenza, e hanno quasi la stessa larghezza: non si centrano.
- **Emoji ammessa:** l'adesivo può avere una emoji a sinistra del testo (26px, 20px su mobile), centrata in verticale sulle due righe, a 10px di distanza. Nell'adesivo l'emoji è ammessa e non si toglie né si cambia; fuori dall'adesivo il DS non la prevede.
- **Occhiello della card:** l'occhiello di una card su foto resta `eyebrow`, quindi `gold`, anche quando sta sotto un adesivo.

## Movimento

- Effetto di lettura allo scroll: le parole passano da `read-off` a `read-on` (sezioni chiare) con una transizione colore di 200ms lineare.
- La parola evidenziata fluttua con un gradiente tra `gold-glow`, `gold-light`, `gold-deep` e `sage` in un ciclo di 5.2s.
- Le card a ventaglio si muovono con 420ms e curva `cubic-bezier(.2,.8,.2,1)`; con la stessa durata e la stessa curva si spostano i dati della fascia dei dati quando si attacca in alto (vedi BarraDati).
- La galleria fotografica scorre in continuo, lineare, con un passaggio ogni 9s (vedi componente **Galleria**).
- Transizioni di interfaccia, sempre con curva `ease`: colore dei link di navigazione 0.2s; sfondo (e colore) dei bottoni 0.2s; voci delle FAQ 0.3s per sfondo, bordo e ombra, 0.4s per lo spostamento.
- **Focus da tastiera: mai un contorno sui controlli.** Bottoni, CTA, logo, voci del menu e del sottomenu, filtri, interruttori («Vedi per», «Mostra come», «Solo con posti disponibili»), frecce, bottoni (i), chiusure e domande delle FAQ non hanno contorno (`outline`) né ombra di focus: un contorno su un controllo è un anti-pattern. Al focus ogni controllo ha lo stesso aspetto del suo hover, quindi ogni controllo deve avere un hover visibile. Il contorno resta solo sui link dentro il testo (per esempio un numero di telefono): 2px `navy` (`focus-light`) a 2px sulle sezioni chiare, 2px `sand` a 4px sulle sezioni scure.
- Rispetta sempre `prefers-reduced-motion`: niente animazioni, gradiente fermo, galleria ferma e scorrimento della pagina senza animazione.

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

## Navigazione

- **Intestazione (desktop):** logo a sinistra e link a destra, distanziati di 36px, in quest'ordine: Manifesto, Come viaggiamo, Esperienze (con il sottomenu delle tre linee, vedi MenuEsperienze), Chi siamo. Sulle pagine senza foto di apertura (per esempio il catalogo) l'intestazione è sempre a vetro chiaro, su desktop attaccata in alto, su tablet e mobile in cima alla pagina. Stile `nav-link`: DM Sans Medium 16px, colore `nav-link` (`sand-96`), che diventa `white` al passaggio del mouse; nessuna sottolineatura. Da 1024px in giù i link si nascondono e compare il bottone del menu; su pagine lunghe, scorrendo verso l'alto, l'intestazione ricompare compatta in vetro chiaro (vedi Header, «Tablet e mobile»). Su desktop, nelle pagine con foto di apertura, l'intestazione resta attaccata in alto e scorrendo passa all'effetto vetro chiaro, con voci `nav-link-vetro` che diventano `nav-link-vetro-hover` (solo colore) e il sottomenu «Esperienze» in vetro chiaro (vedi Header e MenuEsperienze).
- **Menu mobile:** pannello a tutto schermo in vetro chiaro, con la stessa ricetta dell'intestazione desktop: fondo `menu-bg` (`band-soft-vetro`) con `backdrop-filter: saturate(180%) blur(20px)` (dove la sfocatura non è supportata, `band-soft` pieno) e logo a colori con la scritta in alto. Le voci usano lo stile `menu-link` (DM Sans Medium 26px) in `nav-link-vetro`, che al passaggio del mouse, al focus e nella pagina corrente diventano `nav-link-vetro-hover` (`navy`): cambia solo il colore, senza fondo né contorno. Allineate a sinistra, con 20px sopra e sotto e un separatore 1px `menu-divider` tra l'una e l'altra.
- Il menu si chiude con il bottone di chiusura, con il tasto Esc o toccando una voce. Mentre è aperto la pagina sotto non scorre e il focus passa al bottone di chiusura.
- Le icone del menu (apri e chiudi) sono tracciate in `sand` sulla foto di apertura e in `navy` sul vetro chiaro (barra delle pagine senza foto e menu aperto).
- **Stato delle linee:** le chip «In arrivo» (Labs) e «Prossimamente» (Expeditions) della home si ripetono uguali nel sottomenu «Esperienze»; una linea senza chip ha la sua pagina di catalogo. Quando lo stato cambia, cambia in entrambi i posti.
- **Percorso (breadcrumb):** nelle pagine di catalogo, sopra il titolo; vedi FiltriCatalogo.

## Componenti

- **Button**: bottone principale e secondario del form multistep, CTA di pagina (anche nelle card, con la variante di attesa «Avvisami») e bottone secondario chiaro.
- **FormField**: campo di testo, select ed etichette radio su sezione scura; campo di testo su sezione chiara; stato d'errore con messaggio sotto il campo.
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
- **MenuEsperienze**: voce «Esperienze» dell'intestazione con il sottomenu in vetro chiaro delle tre linee, che scende all'apertura, e le stesse chip di stato della home.

## Icone

- Icone di linea, 24 × 24 mostrate a 30px, tratto 1.6 arrotondato, senza riempimento, colore `navy` sulle sezioni chiare. I file sono nel gruppo `assets/Icons/`.
- Un'icona per voce, con un significato concreto (per esempio lo schema del cambio per le marce ridotte). Non usare la spunta ✔ come icona.
- Unica eccezione alle icone di linea: il glifo ufficiale di WhatsApp (`icona-whatsapp.svg`), pieno, solo dentro una CTA che apre una chat WhatsApp e nel colore del testo del bottone. Vedi il componente Button.
