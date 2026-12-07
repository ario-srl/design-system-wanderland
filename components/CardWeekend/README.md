Card a tutta larghezza della home che presenta un weekend in evidenza (oggi «La Via dei Laghi»). Stato approvato il 7 dicembre 2026.

**Cosa fornisce chi lo usa:** la foto, l'occhiello, il titolo, una frase di presentazione, il link della CTA e, se serve, il testo dell'adesivo.

- **Contenitore:** larghezza della colonna (1160px a 1440), `radius-box` (25px), ombra `0 10px 35px 5px rgba(0,0,0,.4)` spostata di 3px a destra, foto di sfondo a tutta card con lo stesso raggio. Alto quanto il contenuto: circa 400px su desktop, 480px su mobile.
- **Velo:** sfumatura `umber` dall'alto (opacità .94) verso il basso (.48), così occhiello e testo restano leggibili su qualsiasi foto (contrasto minimo 4.6:1 dell'occhiello).
- **Contenuto:** in alto a sinistra, padding 40px 25px.
  - Occhiello in `eyebrow` `gold` (DM Sans Bold 14px, tracking 3px, maiuscolo), per esempio «Nuova data in arrivo · Tuscia · Lazio · Wanderland».
  - Titolo H2 con le misure di `h1`: Feature Display Regular 400, 55px (42px su mobile), interlinea 1.2, tracking -0.5px, colore `sand-96`.
  - Testo in `body` (DM Sans Regular 18px) `sand-96`, larghezza massima circa 530px.
  - CTA di pagina piena (Button): fondo `gold`, testo bianco DM Sans Black 14px maiuscolo, tracking 1.5px, `radius-pill`, padding 18px 51px.
- **Adesivo facoltativo** in alto a destra, ruotato di -8°: segue la sezione «Adesivo» del README (fondo `navy`, `radius-chip` 12px, ombra `shadow-photo`, testo «Sold out» in `sand-96` e riga piccola in `gold`; su mobile più piccolo).
- **Una sola CTA** per card. La card non ha hover propri: l'hover è quello della CTA.
