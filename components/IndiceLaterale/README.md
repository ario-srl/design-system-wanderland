Indice delle zone di un articolo, a sinistra della colonna di lettura.

**Cosa fornisce chi lo usa:** un nome breve per ogni zona.

- **Dove:** nel margine sinistro, a 24px dalla colonna, largo al massimo 176px. Si vede solo da 1280px in su, dove il margine basta; sotto non c'è, perché i nomi della tabella portano già alle schede.
- **Fermo** a 120px dall'alto finché si scorrono le zone; finisce con l'ultima.
- **Titolo:** «Zona per zona» in `etichetta-dato`, 16px sotto.
- **Voci:** `voce-indice` in `slate`, alte almeno 44px. Hover, focus e voce attiva in `navy`; quella attiva ha davanti una linea di 12 × 1px `gold`, a 8px dal testo. Nessun contorno al focus.
- La voce attiva è quella della zona che ha superato il 40% dell'altezza dello schermo (`aria-current`).
- Si usa con almeno due zone.
