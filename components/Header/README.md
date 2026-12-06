L'intestazione del sito: logo a sinistra, link a destra. Su desktop resta attaccata in alto mentre si scorre. Nelle pagine con foto o video di apertura passa dalla versione trasparente sulla foto all'effetto vetro chiaro, lo stesso della fascia dei dati (BarraDati); nelle pagine senza foto di apertura è a vetro chiaro fin dall'inizio.

**Cosa fornisce chi lo usa:** gli indirizzi delle voci e lo stato delle linee nel sottomenu «Esperienze» (vedi MenuEsperienze).

## Struttura

- **Logo** a sinistra, largo 148px, link alla home. **Voci** a destra, a 36px l'una dall'altra, in quest'ordine: Manifesto, Come viaggiamo, Esperienze (con il sottomenu, vedi MenuEsperienze), Chi siamo. Stile `nav-link` (DM Sans Medium 16px), nessuna sottolineatura.
- La fascia interna è larga al massimo 1200px, centrata, con 28px sopra e sotto e 24px ai lati: l'intestazione è alta circa 80px.
- Sta sopra la foto o il video di apertura, senza spingere giù il contenuto.

## In cima alla pagina (sulla foto di apertura)

- Fondo trasparente, logo sabbia con la scritta, voci in `nav-link` (`sand-96`), che al passaggio del mouse diventano `nav-link-hover` (`white`).

## Attaccata in alto (solo desktop, oltre 1024px)

- L'intestazione è fissa in alto (`position: fixed`; sotto la barra di amministrazione di WordPress quando c'è) e resta visibile per tutta la pagina.
- **Passaggio:** nei primi 120px di scorrimento passa gradualmente, insieme allo scorrimento e senza scatti, allo stato a vetro. Tornando in cima torna trasparente.
- **Stato a vetro:** fondo `band-soft-vetro` (`band-soft` al 72%) con `backdrop-filter: saturate(180%) blur(20px)` e una linea di 1px `section-divider` sotto (ombra interna, non bordo, così l'altezza non cambia). È la stessa ricetta della fascia dei dati attaccata in alto.
- **Logo a vetro:** il logo sabbia sfuma nel logo a colori con la scritta (`wanderland-logo-color-trim.png`: simbolo a colori e scritta `navy`), nella stessa posizione e alla stessa larghezza. Le due immagini sono sovrapposte; quella a colori è nascosta ai lettori di schermo (`aria-hidden`).
- **Voci a vetro:** colore `nav-link-vetro` (`slate-70`, 4.0:1 su `band-soft`).
- **Voce attiva:** al passaggio del mouse, al focus da tastiera e mentre il sottomenu «Esperienze» è aperto, la voce cambia solo colore: `nav-link-vetro-hover` (`navy`) sul vetro, `nav-link-hover` (`white`) in cima. Nessun fondo, nessuna pillola, nessun bordo.
- **Senza supporto alle animazioni legate allo scorrimento** (`animation-timeline: scroll()`): l'intestazione resta fissa e sempre a vetro, anche in cima.
- **Senza supporto alla sfocatura:** fondo `band-soft` pieno.
- **Livello del vetro:** fondo, sfocatura e linea stanno su uno strato dietro il contenuto dell'intestazione (in CSS un `::before`), non sull'intestazione stessa. Così il sottomenu può avere la sua sfocatura: un elemento sfocato dentro un altro elemento sfocato non sfoca la pagina.
- Il sottomenu «Esperienze» è in vetro chiaro, con la stessa ricetta dell'intestazione, sia in cima sia a vetro: vedi MenuEsperienze.

## Pagine senza foto di apertura (catalogo, solo desktop)

- L'intestazione sta in cima alla pagina, prima del contenuto (non sopra una foto), e resta attaccata in alto scorrendo (`position: sticky`): il contenuto parte sotto e non viene coperto all'apertura.
- È sempre nello stato a vetro: fondo `band-soft-vetro` con `saturate(180%) blur(20px)` e linea `section-divider`, logo a colori con la scritta, voci `nav-link-vetro` che diventano `nav-link-vetro-hover`.
- La voce della sezione corrente (per esempio «Esperienze» nel catalogo di una linea) resta in `nav-link-vetro-hover`.
- Stessa posizione delle altre pagine: fascia interna larga al massimo 1200px, centrata, con 28px sopra e sotto e 24px ai lati, a tutte le larghezze. I margini laterali non seguono quelli del contenuto della pagina: logo e bottone del menu stanno nello stesso punto in ogni pagina, così passando da una pagina all'altra l'intestazione non si sposta.

## Tablet e mobile (fino a 1024px)

- Logo e bottone del menu, che apre il menu mobile a tutto schermo in vetro chiaro (vedi Navigazione nel README).
- **In cima alla pagina** l'intestazione sta al suo posto e scorre via con la pagina. Sulla foto di apertura è trasparente con logo sabbia e icona `sand`; sulle pagine senza foto di apertura è a vetro chiaro come su desktop (`band-soft-vetro` con sfocatura, linea `section-divider` sotto), con logo a colori e icona `navy`.
- **Compatta, quando si torna indietro:** su pagine lunghe il menu deve restare a portata di mano. Quando si scorre verso l'alto e l'intestazione è già uscita dallo schermo (più della sua altezza dalla cima), ricompare fissa in alto in versione compatta: alta 64px (10px sopra e sotto il bottone del menu, 24px ai lati), fondo `band-soft-vetro` con `backdrop-filter: saturate(180%) blur(20px)` e linea 1px `section-divider` sotto (ombra interna), logo a colori con la scritta e icona del menu `navy`. È la stessa ricetta dell'intestazione desktop a vetro. Sotto la barra di amministrazione di WordPress quando c'è.
- **Si nasconde scorrendo verso il basso** e ricompare appena si torna a scorrere verso l'alto. Per non reagire ai piccoli movimenti del dito cambia stato solo dopo 8px di scorrimento nella stessa direzione. Tornando in cima riprende la versione di partenza, nella stessa posizione.
- **Niente scroll-jacking:** l'intestazione segue lo scorrimento, non lo cambia e non lo blocca. **Niente salti:** non spinge il contenuto e non cambia l'altezza della pagina; compare, si compatta e si nasconde solo con spostamenti (`transform`). Sulle pagine senza foto di apertura resta nel flusso della pagina (`position: sticky`); sulle altre è fissa sopra la foto (`position: fixed`).
- **Scorrimento breve o pagina corta:** finché l'intestazione è in vista non succede nulla; nelle pagine che non scorrono oltre la sua altezza non compare mai la versione compatta.
- **Focus da tastiera:** se il focus arriva sul logo o sul bottone del menu mentre l'intestazione è nascosta, l'intestazione ricompare.
- **Link a un'ancora della stessa pagina:** mentre la pagina scorre verso la sezione l'intestazione resta nascosta, così non copre il titolo d'arrivo.
- **Menu aperto:** il menu mobile copre l'intestazione compatta; la pagina sotto non scorre, e alla chiusura l'intestazione resta com'era.
- Non copre il pulsante WhatsApp fisso (in basso) né la fascia dei dati, che su tablet e mobile non si attacca in alto (vedi BarraDati).
- Stessa posizione in tutte le pagine, anche nel catalogo: 28px sopra e sotto, 24px ai lati.

## Movimento e accessibilità

- Il passaggio a vetro segue lo scorrimento: non ha durata propria. Il cambio di colore delle voci dura 0.2s `ease`.
- Tablet e mobile: l'intestazione compatta entra e esce scivolando dall'alto in 0.2s `ease` (solo `transform`); nello stesso tempo il logo sabbia sfuma in quello a colori. Con `prefers-reduced-motion` compare e scompare senza animazione.
- Il focus da tastiera su voci, logo e bottone del menu ha lo stesso aspetto dell'hover (vedi «Voce attiva»): nessun contorno, nessuna ombra.
