# EzStudy

Il mio quaderno di studio per riprendere la matematica e preparare **Ingegneria gestionale** (Unimercatorum, L-9).

Si apre quando hai qualche minuto, al posto dello scroll:

- **2 minuti**: schede a ripetizione spaziata ed esercizi veloci
- **10 minuti**: un pezzo di lezione ed esercizi misti
- **Sessione lunga**: timer da 25 o 50 minuti, con carta e penna

Dentro ci sono 11 unità di ripasso (dal metodo di studio alla trigonometria), esercizi generati all'infinito, il piano degli esami, una lista di dubbi e i progressi.

## Come si usa

App online: https://ricsfuo.github.io/ezstudy/

- **Android** (Chrome): menu ⋮ → *Installa app*
- **iPhone** (Safari): Condividi → *Aggiungi alla schermata Home*

Funziona anche offline. I progressi sono salvati nel browser del dispositivo: per spostarli usa **Progressi → Backup e trasferimento**.

## Com'è fatta

Una PWA (Progressive Web App) senza dipendenze:

| File | Cosa fa |
|---|---|
| `index.html` | Tutta l'app: contenuti, esercizi, interfaccia |
| `sw.js` | Service worker: la fa funzionare offline |
| `manifest.webmanifest` | Nome, colori e icone per installarla |
| `icons/` | Icone dell'app |

Per pubblicare una modifica: aggiorna i file, aumenta `VERSION` in `sw.js` e fai push su `main`. GitHub Pages la mette online in un minuto.
