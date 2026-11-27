## Avvio locale

Servono un browser moderno, Git e Python 3.
Per scaricare il progetto per la prima volta:

```bash
git clone https://github.com/Alexandru-Botez/FocusX.git
cd FocusX
```

Se hai già il progetto, apri il terminale direttamente nella sua cartella.
Avvia quindi il server locale:

```bash
python -m http.server 8765 --bind 127.0.0.1
```

Apri [FocusX nel browser](http://127.0.0.1:8765/).
Lascia aperto il terminale mentre usi l'anteprima; premi `Ctrl+C` per fermare il server.
Dopo una modifica ai file, aggiorna la pagina del browser.

Se il comando `python` non è disponibile su Windows, prova a sostituirlo con `py`.
Se la porta 8765 è già occupata, usa una porta libera, per esempio 8766,
e apri l'indirizzo con lo stesso numero di porta.

## Struttura del progetto

```text
FocusX/
├── README.md
├── index.html              Pagina del timer
├── progetti.html           Pagina dei progetti
├── obiettivi.html          Pagina degli obiettivi
├── css/
│   └── styles.css          Stile di tutte le pagine
├── js/                    Moduli JavaScript (type="module")
│   ├── archivio.js         Comune: chiavi e lettura dei dati salvati
│   ├── fiammine.js         Comune: valore, testi e disegno delle fiammine
│   ├── timer.js            Timer: avvio, pausa, stop e fine della sessione
│   ├── timer-salvato.js    Comune: lettura e scrittura del timer salvato, conti sull'orologio
│   ├── impostazioni-salvate.js  Comune: durate scelte dall'utente, limiti, lettura e scrittura
│   ├── impostazioni.js     Finestra delle impostazioni, su tutte le pagine
│   ├── home-obiettivo.js   Home: obiettivo scelto sopra il timer
│   ├── calendario.js       Obiettivi: calendario della data prevista
│   ├── scelta-progetto.js  Obiettivi: elenco per scegliere il progetto
│   ├── menu.js             Menu laterale, condiviso da tutte le pagine
│   ├── progetti.js         Creazione, modifica, eliminazione e salvataggio dei progetti
│   └── obiettivi.js        Creazione, modifica, stati e salvataggio degli obiettivi
├── assets/
│   ├── focusx-mark.svg     Logo e favicon
│   └── fonts/
│       ├── ADLaMDisplay-Regular.ttf
│       └── ADLaMDisplay-OFL.txt
└── docs/
    ├── guida-sviluppo.md
    └── documentazione.md
```

## Documentazione

- [Guida allo sviluppo](docs/guida-sviluppo.md): organizzazione del codice, scelte e verifiche manuali.
- [Come scrivere e mantenere la documentazione](docs/documentazione.md): dove conservare le spiegazioni e quali convenzioni seguire.

## Funzioni da sviluppare

- [ ] Segnalazione della fine della sessione.
- [ ] Modifica ed eliminazione degli obiettivi.
- [ ] Continuità del timer nel passaggio da una pagina all'altra.
- [ ] Backend e database per il salvataggio dei progetti online.

Questa lista descrive il lavoro previsto, non funzionalità già disponibili.

## Segnalazioni e contributi

Per segnalare un problema, apri una [issue nel repository](https://github.com/Alexandru-Botez/FocusX/issues).
Indica i passaggi per riprodurlo, il risultato atteso, quello ottenuto e il browser usato.
Per una modifica al codice, segui la guida allo sviluppo e aggiorna la documentazione interessata.

## Licenze

Il codice del progetto non ha ancora un file `LICENSE`.
Il font ADLaM Display è distribuito con la SIL Open Font License 1.1:
il testo è incluso in [ADLaMDisplay-OFL.txt](assets/fonts/ADLaMDisplay-OFL.txt).
Questa licenza riguarda il font.
