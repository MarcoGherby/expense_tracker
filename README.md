# Expense Tracker

App per gestire entrate e uscite, pensata per essere usata **sul telefono** da me e dalla mia famiglia.
È una PWA (Progressive Web App) in HTML e JavaScript puro: **nessun server, nessun account, nessuna app da installare dallo store**. I dati restano sul dispositivo.

## Funzionalità

**Transazioni**
- Entrate e uscite con categoria, descrizione, importo e data
- Modifica ed eliminazione delle transazioni
- Entrate ricorrenti: aggiungendo un'entrata si può scegliere "Ogni mese" (utile per lo stipendio) e l'app la registra da sola ogni mese; le entrate ricorrenti si gestiscono e si interrompono dalle Impostazioni

**Scansione scontrini**
- Foto dello scontrino con la fotocamera o scelta dalla galleria
- Il testo viene letto direttamente sul telefono con [Tesseract.js](https://github.com/naptha/tesseract.js) (OCR): nessuna immagine viene inviata a server esterni
- L'app propone totale, data, nome del negozio e categoria (riconosciuta da un elenco di catene italiane e spagnole); i campi si possono correggere prima di salvare

**Budget e riepiloghi**
- Budget mensile facoltativo (per tutti i mesi oppure solo per un mese), con percentuale di spesa accanto alle uscite
- Budget annuale e pagina con la panoramica dell'anno
- Uscite del mese raggruppate per categoria

**Pagamenti a rate e abbonamenti**
- Pagamenti a rate: totale da rateizzare oppure importo della singola rata, numero di rate, frequenza (settimane, mesi, anni) e tasso d'interesse (TAN) facoltativo
- Abbonamenti (es. Netflix) con frequenza e data di scadenza facoltativa
- Le rate e gli addebiti vengono creati automaticamente alla scadenza

**Impostazioni**
- Categorie personalizzabili per entrate e uscite (la categoria "Altro" è fissa)
- Tema automatico, chiaro o scuro
- Lingua: italiano, inglese, tedesco, spagnolo
- Backup: esportazione e importazione in formato JSON

**Funziona offline**: grazie al service worker l'app si apre anche senza connessione. Solo la prima scansione di uno scontrino richiede internet, per scaricare il lettore di testo.

## Struttura del progetto

| File | Contenuto |
| --- | --- |
| `index.html` | Interfaccia, stile e logica principale dell'app |
| `receipt.js` | Analisi del testo dello scontrino: totale, data, negozio, categoria |
| `plans.js` | Calcolo di rate, interessi e date di rate e abbonamenti |
| `i18n.js` | Traduzioni (il testo italiano è la chiave) e formati per lingua |
| `sw.js` | Service worker: cache dei file per l'uso offline |
| `manifest.json`, `icon-192.png`, `icon-512.png` | Dati per installare l'app sulla schermata Home |

Non c'è nessuna fase di build e nessuna dipendenza da installare: l'unica libreria esterna è Tesseract.js, caricata da CDN quando serve.

`receipt.js` e `plans.js` contengono solo logica pura e si possono importare in Node (`require`) per provarle senza browser.

## Pubblicazione con GitHub Pages

1. Su GitHub apri **Settings → Pages**.
2. In **Source** scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, poi salva.
3. Dopo qualche minuto l'app è online all'indirizzo `https://<utente>.github.io/expense_tracker/` (nel mio caso `https://marcogherby.github.io/expense_tracker/`).

## Installazione sul telefono

Apri l'indirizzo dell'app nel browser del telefono, poi:
- **Android (Chrome)**: menu ⋮ → *Installa app* oppure *Aggiungi a schermata Home*
- **iPhone (Safari)**: pulsante Condividi → *Aggiungi alla schermata Home*

Ogni telefono ha i propri dati, separati da quelli degli altri.

## Provarla sul computer

Il service worker funziona solo su `localhost` o `https`, quindi per provarla in locale serve un piccolo server:

```bash
python3 -m http.server 8000
```

e poi si apre `http://localhost:8000`.

## Dati e privacy

- Tutti i dati sono salvati nel `localStorage` del browser, con chiavi che iniziano per `expense_tracker_`.
- Non esiste nessun server né sincronizzazione tra dispositivi.
- Cancellare i dati del sito dal browser, o disinstallare l'app, **elimina anche le spese**: conviene usare ogni tanto **Impostazioni → Esporta backup**.
- L'unica richiesta di rete è il download di Tesseract.js (e dei dati della lingua) alla prima scansione di uno scontrino.

## Aggiornare l'app

Dopo aver modificato un file, aumenta il numero di versione di `CACHE_NAME` in `sw.js` (per esempio da `expense-tracker-v8` a `expense-tracker-v9`): senza questo passaggio i telefoni continuano a usare i file salvati in cache. Alla successiva apertura con connessione l'app si aggiorna.

## Limiti noti

- La valuta è fissa: euro.
- La lettura degli scontrini dipende dalla qualità della foto (buona luce, scontrino ben steso e a fuoco): totale, data e categoria vanno sempre controllati prima di salvare.
- Il riconoscimento della categoria funziona per i negozi presenti nell'elenco in `receipt.js`, che si può ampliare.
- Nessuna sincronizzazione tra più dispositivi.
