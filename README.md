# Segno e spazio



Laboratorio per costruire, rappresentare e comunicare: disegno tecnico, geometria, grafici e algoritmi e altro ancora

Pagine statiche, senza dipendenze esterne e senza raccolta di dati. Si parte da `index.html`.

| File | Laboratorio |
|---|---|
| `index.html` | Home |
| `tema.css` | Palette "Ardesia e avorio", condivisa da tutte le pagine |
| `trasformazioni.html` | Movimenti, mandala, frattali, proiezione e sezione, sviluppo |
| `costruzioni-geometriche.html` | 55 costruzioni passo passo (anche archi, sezione aurea, formati A), tavole A4 |
| `lettering.html` | Anatomia delle lettere, spaziatura, font da disegnare ed esportare |
| `proiezioni-ortogonali.html` | Triedro, tavola a fasi, sezione e vera forma |
| `proiezioni-quotate.html` | **Segnaposto: da sostituire con l'app, mantenendo questo nome** |
| `assonometria.html` | Assi e quadro, isometrica, cavaliera, planometrica, quadro libero, confronto |
| `prospettiva.html` | Raggi visuali, punti di fuga, punto di distanza, tre fughe |
| `proiezioni-cartografiche.html` | Globo e carte, deformazioni, rotte, fusi da ritagliare |
| `teoria-delle-ombre.html` | Ombra propria e portata in ortogonali, assonometria e prospettiva |
| `disegno-architettonico.html` | Rilievo, pianta, sezioni, simboli, scale |
| `grafici-e-dati.html` | Costruire e scegliere un grafico, percezione, grafici ingannevoli |
| `diagrammi-di-flusso.html` | Simboli, esecuzione passo passo, caccia all'errore, editor |
| `tassellazioni-e-sviluppi.html` | Nodi, tassellazioni, poliedri, sviluppi in scala 1:1 |

## Pubblicare con GitHub Pages

1. Crea un repository pubblico, per esempio `segno-e-spazio`.
2. Carica tutti i file di questa cartella nella radice del repository.
3. Apri Settings, poi Pages. Come sorgente scegli il ramo `main` e la cartella `/ (root)`, poi salva.
4. Dopo qualche minuto il sito risponde all'indirizzo `https://NOME-ACCOUNT.github.io/segno-e-spazio/`.
5. In Google Sites aggiungi un pulsante che apre quell'indirizzo.

## Aggiornare

Sostituisci il file con la nuova versione, lasciando lo stesso nome. I collegamenti e il Google Sites non cambiano.

## Colori

I colori dell'interfaccia si cambiano solo in `tema.css`, che deve stare nella stessa cartella delle pagine. I colori con significato didattico (assi, facce, raggi, quote, carte, grafici) restano nei singoli laboratori. Il tema è sempre chiaro. Le tavole sono avorio a schermo e bianche in stampa ed esportazione.

## Aggiungere un laboratorio

Nel file `index.html` cerca `const FAM=`. Ogni voce è `['chiave','descrizione','nome-file.html']`: senza il nome del file la voce appare "In preparazione".
