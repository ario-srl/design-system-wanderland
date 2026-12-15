Icone di linea di Wanderland, disegnate per le pagine del sito.

- Griglia 24 × 24 (`viewBox="0 0 24 24"`), mostrate a 30px.
- Solo tratto, senza riempimento: spessore 1.6, estremità e giunzioni arrotondate.
- Colore `navy` (#182433) sulle sezioni chiare.
- Una sola icona per voce, con un significato concreto: niente decorazioni generiche.

Icone dei requisiti del veicolo (componente **ListaRequisiti**):

| File | Voce |
|---|---|
| `icona-marce-ridotte.svg` | Marce ridotte (schema del cambio) |
| `icona-gomme-all-terrain.svg` | Gomme All-terrain o Mud-terrain (pneumatico con battistrada) |
| `icona-gomme-neve-catene.svg` | Gomme M+S o catene da neve (fiocco di neve) |
| `icona-ruota-di-scorta.svg` | Ruota di scorta (cerchio con razze) |
| `icona-radio-cb.svg` | Radio CB o PMR (ricetrasmittente) |
| `icona-ganci-recupero.svg` | Ganci e attrezzature di recupero (grillo) |

Icone di interfaccia:

| File | Voce |
|---|---|
| `icona-info.svg` | Informazioni (cerchio con «i»): bottone del componente InfoRequisito |
| `icona-chiudi.svg` | Chiudi (croce): chiusura dei pannelli |
| `icona-freccia-giu.svg` | Freccia in giù: apertura di un select o di un sottomenu (FiltriCatalogo, MenuEsperienze), mostrata a 14px |
| `icona-freccia-sinistra.svg` | Freccia a sinistra: mese precedente nel calendario del catalogo (CardCatalogo), mostrata a 18px |
| `icona-freccia-destra.svg` | Freccia a destra: mese successivo nel calendario del catalogo (CardCatalogo), mostrata a 18px |

Icone dei dati del catalogo (componente **CardCatalogo**):

| File | Voce |
|---|---|
| `icona-calendario.svg` | Prossima partenza (calendario); anche nel bottone «Vedi le partenze» e nella voce «Calendario» di «Mostra come» |
| `icona-distanza.svg` | Distanza (percorso tra due punti); anche nel bottone «Guarda il percorso» |
| `icona-fuoristrada.svg` | Percentuale di fuoristrada (ruota vista di fronte) |
| `icona-pernotto.svg` | Pernotto incluso (letto) |
| `icona-pasti.svg` | Pasti inclusi (forchetta e coltello) |
| `icona-lista.svg` | Lista (tre righe con un punto): voce «Lista» di «Mostra come» nella vista «Partenze» (FiltriCatalogo), mostrata a 16px |

Icone dei dati dell'evento nelle pagine itinerario (apertura e offerta):

| File | Voce |
|---|---|
| `icona-luogo.svg` | Luogo (pin di posizione): partenza e arrivo («Petrella Salto → Pereto») sotto il testo dell'apertura e nella riga «Dove» dell'offerta |
| `icona-prezzo.svg` | Prezzo (cartellino): prezzo per pilota e veicolo sotto il testo dell'apertura |
| `icona-video.svg` | Video (schermo con il tasto play): CTA a contorno «Guarda cosa ti aspetta» che apre il video, mostrata a 18px nel colore del testo del bottone |

Nell'apertura le icone dei dati sono in `sand-96` sulla foto; nell'offerta in `navy`. Data e luogo usano `icona-calendario` e `icona-luogo`, non `icona-distanza`: qui dicono dove si va, non quanta strada si fa.

Icona di marca (eccezione alla regola delle icone di linea):

| File | Voce |
|---|---|
| `icona-whatsapp.svg` | Glifo ufficiale di WhatsApp, pieno (`fill="currentColor"`). Fonte: Meta, risorse del marchio WhatsApp (about.meta.com/brand/resources/whatsapp/whatsapp-brand), tracciato da Simple Icons 16.39.0. Solo nelle CTA WhatsApp (vedi Button) e nel pulsante WhatsApp fisso (vedi WhatsAppFisso) |

Su WordPress gli SVG si caricano nella libreria media e si usano come elemento Icona di Elementor (`e-svg`). Le icone inserite in passato come immagine in linea (`data:image/svg+xml`) nello pseudo-elemento `::before` sono provvisorie e vanno migrate all'elemento Icona. Fa eccezione la freccia dei select, che è disegnata dal CSS del componente.
