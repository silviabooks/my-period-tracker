# Luna — Diario del ciclo

PWA per registrare il ciclo mestruale, i sintomi e le note di ogni giorno.
Tutti i dati restano **solo sul dispositivo** (IndexedDB): nessun account, nessun server, nessuna richiesta di rete.

## File

| File | Cosa è |
|---|---|
| `index.html` | l'app intera (HTML, CSS e JS in un solo file) |
| `manifest.webmanifest` | nome, icone e modalità standalone |
| `sw.js` | service worker: funziona anche senza connessione |
| `icon-192.png`, `icon-512.png` | icone dell'app |

## Pubblicazione su GitHub Pages

1. Crea un repository (es. `luna-ciclo`), pubblico.
2. Carica tutti i file di questa cartella nella radice del repository.
3. **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Dopo un minuto l'app è su `https://<tuoutente>.github.io/luna-ciclo/`.
5. Apri quel link dal telefono: Chrome → menu → *Installa app*; Safari (iOS) → Condividi → *Aggiungi a Home*.

## Come funziona

- **Calendario**: tocca un giorno per segnare flusso (nessuno / leggero / medio / abbondante), sintomi e nota.
- **Cicli**: sono ricavati dai giorni con flusso; due giorni consecutivi (o con un giorno di pausa) appartengono allo stesso ciclo.
- **Previsioni**: prossimo ciclo = inizio dell'ultimo ciclo + media degli ultimi 6 intervalli. Finestra fertile = ovulazione stimata (14 giorni prima del ciclo successivo) ± 5 giorni.
- **Ritardo**: se la data prevista è passata, l'app lo segnala e nasconde la finestra fertile finché non registri il nuovo ciclo.

## Backup

Impostazioni → *Esporta backup* produce un file `luna-backup-AAAA-MM-GG.json`.
Per ripristinare: *Importa backup*. L'import sostituisce i dati presenti.

## Dati importati dall'app precedente

Il file `Luna - Backup da Il mio Calendario.json` contiene lo storico estratto dal backup `.pc` di *Il mio Calendario*: 137 cicli dal settembre 2014 a novembre 2026, con le note scritte a mano. Nel vecchio backup non era registrata l'intensità del flusso, quindi tutti i giorni risultano *medio*; i sintomi erano salvati come codici numerici e sono conservati nel testo della nota (es. «Sintomo #35 (intensità 3/4)»).

## Nota

Le previsioni sono stime statistiche sui tuoi dati: non sono un metodo contraccettivo né un consiglio medico.
