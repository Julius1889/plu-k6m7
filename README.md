# PLU-numre

- `index.html`: siden
- `plu.json`: alle varer, én pr. linje
- `ikoner.js`: tegningerne

## Tilføj eller ret en vare

    {"plu": 113, "navn": "Ananas", "kat": "Frugt", "ikon": "ananas", "foto": "", "tilfoejet": "2027-01-04"}

`kat` er Brød, Frugt, Grønt eller Andet. Nye varer får mærket "Ny" i 14 dage efter `tilfoejet`.
Vil du bruge et foto, så læg det i mappen `fotos` og skriv f.eks. `"foto": "fotos/113.jpg"`.
Ret også `opdateret` øverst.
