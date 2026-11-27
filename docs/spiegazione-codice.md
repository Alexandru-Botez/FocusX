# Come funziona il codice JavaScript di FocusX

Una spiegazione semplice della logica del progetto, pensata per chi sta imparando.
Per ora copre il **timer** e il **blocco dell'obiettivo nella Home**; le altre parti
sono elencate in fondo, in [Prossimi capitoli](#prossimi-capitoli).

## Indice

1. [La mappa: chi fa cosa](#1-la-mappa-chi-fa-cosa)
2. [Dove vivono i dati: localStorage](#2-dove-vivono-i-dati-localstorage)
3. [Il timer (timer.js e timer-salvato.js)](#3-il-timer-timerjs-e-timer-salvatojs)
4. [L'obiettivo nella Home (home-obiettivo.js)](#4-lobiettivo-nella-home-home-obiettivojs)
5. [Schemi](#5-schemi)
6. [Prossimi capitoli](#prossimi-capitoli)

---

## 1. La mappa: chi fa cosa

Ogni pagina HTML carica i suoi script con `<script type="module">`. Un **modulo** è un file
con le sue variabili private: per condividere qualcosa lo **esporta** con `export`,
e un altro file lo **importa** con `import`.

I file sono di due tipi.

**File "di pagina"**, che toccano l'HTML:

| File | Cosa fa |
|---|---|
| `menu.js` | apre e chiude il menu laterale (su tutte le pagine) |
| `impostazioni.js` | la finestra delle Impostazioni (su tutte le pagine) |
| `timer.js` | il timer della Home |
| `home-obiettivo.js` | il blocco "obiettivo in corso" sopra il timer |
| `obiettivi.js` | la pagina Obiettivi |
| `progetti.js` | la pagina Progetti |

**File "di servizio"**, che non toccano nessuna pagina e danno strumenti agli altri:

| File | Cosa offre |
|---|---|
| `archivio.js` | i nomi delle "chiavi" con cui i dati sono salvati nel browser |
| `timer-salvato.js` | lettura e scrittura del timer salvato, conti sull'orologio |
| `impostazioni-salvate.js` | lettura e scrittura delle durate scelte dall'utente |
| `fiammine.js` | quanto vale una fiammina e come si disegna |
| `calendario.js`, `scelta-progetto.js` | due finestrelle usate dalla pagina Obiettivi |

L'idea è **non scrivere due volte la stessa cosa**: Home e Obiettivi devono entrambe sapere
quanto manca al timer, quindi quel calcolo sta una volta sola in `timer-salvato.js`.

---

## 2. Dove vivono i dati: localStorage

Il progetto non ha un server né un database: tutto è salvato nel **`localStorage`** del browser.
È come un armadio con dei cassetti: ogni cassetto ha un nome (la *chiave*) e contiene **solo testo**.

```js
// archivio.js
export const chiaveTimer = "focusx.timer.v1";
```

Gli oggetti JavaScript non sono testo, quindi servono due traduzioni:

- `JSON.stringify(oggetto)` trasforma l'oggetto in testo, per salvarlo;
- `JSON.parse(testo)` trasforma il testo di nuovo in oggetto, per rileggerlo.

```js
// timer-salvato.js
localStorage.setItem(chiaveTimer, JSON.stringify(dati));    // salva
const dati = JSON.parse(localStorage.getItem(chiaveTimer));  // rilegge
```

> **Prova:** apri gli strumenti per sviluppatori (F12) → **Application** → **Local Storage**
> e guarda il cassetto `focusx.timer.v1` mentre premi Avvia, Pausa e Stop.

---

## 3. Il timer (timer.js e timer-salvato.js)

### L'idea furba: guardare l'orologio

Il modo "ingenuo" di fare un timer è partire da 1500 secondi e togliere 1 ogni secondo.
Ha due problemi:

1. se ricarichi la pagina, il conteggio riparte da capo;
2. se la scheda resta in background, il browser rallenta gli intervalli e il timer resta indietro.

FocusX fa invece così: **quando premi Avvia, salva a che ora finirà la sessione**.

```js
// timer.js, avviaTimer()
fineSessione = Date.now() + secondiRimanenti * 1000;
```

`Date.now()` è l'ora attuale in millisecondi. Da quel momento, per sapere quanto manca
basta guardare l'orologio:

```js
// timer-salvato.js, calcolaSecondiRimanenti()
return Math.max(0, Math.ceil((fine - Date.now()) / 1000));
```

- `fine - Date.now()` dà i millisecondi che mancano, e `/ 1000` li trasforma in secondi;
- `Math.ceil` arrotonda per eccesso (così per tutto il primo secondo si legge 25:00);
- `Math.max(0, …)` evita i numeri negativi se la fine è già passata.

Visto che l'ora di fine è salvata nel `localStorage`, puoi chiudere la scheda e tornare dopo:
il timer mostra il tempo giusto. È come un forno: non conti i secondi, guardi a che ora suona.

### Le variabili di stato

```js
let modalita = "fiammina";        // "fiammina" (lavoro) o "pausa" (riposo)
let durataSessione = 1500;        // quanto dura questa sessione, in secondi
let fineSessione = null;          // a che ora finisce; null = timer fermo
let secondiRimanenti = 1500;      // quanto manca
let sessioneAvviata = false;      // è stato premuto Avvia?
let secondiAnnunciati = 0;        // secondi già passati all'obiettivo
```

Il trucco: **`fineSessione` decide se il timer sta contando**. `null` vuol dire fermo,
un numero vuol dire che conta. Non serve una variabile in più tipo `staContando`.

### Il ciclo del conteggio

```js
intervalloTimer = setInterval(aggiornaConteggio, 250);
```

`setInterval` chiama `aggiornaConteggio` ogni 250 ms (4 volte al secondo, così il numero
cambia puntuale):

```js
function aggiornaConteggio() {
  secondiRimanenti = calcolaSecondiRimanenti(fineSessione); // 1. guarda l'orologio
  aggiornaTimer();                                          // 2. aggiorna lo schermo
  annunciaSecondiLavorati();                                // 3. avvisa l'obiettivo
  if (secondiRimanenti === 0) finisciSessione();            // 4. finito? cambia modalità
}
```

`aggiornaTimer` trasforma i secondi nel formato `MM:SS`:

```js
const minuti = Math.floor(secondiRimanenti / 60);  // 905 / 60 = 15.08 → 15
const secondi = secondiRimanenti % 60;              // resto: 905 % 60 = 5
// padStart(2, "0") trasforma "5" in "05" → "15:05"
```

### I tre pulsanti

```js
pulsanteAvvia.addEventListener("click", avviaTimer);
pulsantePausa.addEventListener("click", pausaTimer);
pulsanteStop.addEventListener("click", fermaSessione);
```

- **Avvia** calcola `fineSessione` e fa partire `setInterval`.
- **Pausa** fa un ultimo calcolo dei secondi rimasti, ferma l'intervallo con `clearInterval`
  e rimette `fineSessione = null`. I secondi rimasti restano: Avvia riparte da lì.
- **Stop** riusa `pausaTimer()` per fermare tutto, poi `impostaModalita("fiammina")`
  riporta a 25:00. Riusare una funzione invece di riscriverla è una buona abitudine.

`aggiornaPulsanti()` abilita e disabilita i pulsanti secondo lo stato:

```js
const staContando = fineSessione !== null;
pulsanteAvvia.disabled = staContando;
pulsantePausa.disabled = !staContando;
```

### Fiammina ↔ pausa

```js
function finisciSessione() {
  const eraFiammina = modalita === "fiammina";
  pausaTimer();
  impostaModalita(eraFiammina ? "pausa" : "fiammina");
  // ...
}
```

`condizione ? A : B` vuol dire "se è vero A, altrimenti B".

Il colore (arancione per la fiammina, lilla per la pausa) **non lo decide il JavaScript**:
il JS scrive solo un attributo nell'HTML,

```js
sezioneTimer.dataset.modalita = modalita;   // diventa data-modalita="pausa"
```

e il CSS dice "se `data-modalita="pausa"`, usa il lilla". Il JS gestisce lo stato,
il CSS l'aspetto.

### Come il timer "parla" con l'obiettivo: gli eventi

`timer.js` e `home-obiettivo.js` non si chiamano a vicenda. Comunicano con **eventi
personalizzati**, come una radio: uno trasmette, l'altro ascolta.

```js
// timer.js trasmette: "sono passati N secondi di lavoro"
timer.dispatchEvent(new CustomEvent("secondi-lavorati", { detail: secondiNuovi }));

// home-obiettivo.js ascolta
timer.addEventListener("secondi-lavorati", aggiungiSecondiLavorati);
```

Il timer non sa nemmeno che esistono gli obiettivi: annuncia e basta. Questo si chiama
**basso accoppiamento**.

`secondiAnnunciati` evita di dare due volte gli stessi secondi: si annuncia solo la differenza
tra i secondi trascorsi e quelli già annunciati. Di solito è 1, ma tornando da un'altra pagina
possono essere centinaia, tutti insieme.

### Riassunto del timer

1. Lo stato del timer sta in poche variabili, salvate nel `localStorage`.
2. Non si contano i secondi: si salva l'ora di fine e si guarda l'orologio.
3. Il JS decide lo stato; il CSS decide i colori leggendo gli attributi `data-*`.
4. I moduli comunicano con eventi, senza dipendere l'uno dall'altro.

---

## 4. L'obiettivo nella Home (home-obiettivo.js)

Questo file gestisce la "pillola" sopra il timer. Ha tre compiti:

1. **mostrare** l'obiettivo scelto (nome, fiammine, tempo);
2. **farlo scegliere** da una finestrella;
3. **dargli i secondi lavorati** mentre il timer conta.

### Com'è fatto un obiettivo

Nel `localStorage`, sotto la chiave `focusx.obiettivi.v1`, c'è un **array di oggetti**:

```js
{
  id: "abc123",
  nome: "Studiare Analisi",
  fiammine: 4,              // fiammine previste (4 × 25 min = 1 h 40 min)
  minutiLavorati: 37.5,     // tempo lavorato davvero (con i decimali)
  stato: "non-completato",  // oppure "in-corso" o "completato"
  progettoId: "xyz"         // il progetto a cui appartiene
}
```

Lo **stato** ha tre valori:

- `"non-completato"`: da fare, ma non ci stai lavorando adesso;
- `"in-corso"`: ci stai lavorando **in questo momento** (il timer conta);
- `"completato"`: finito.

Regola d'oro: **un solo obiettivo alla volta può essere in corso**, e solo mentre il timer conta.

### All'apertura della pagina

```js
const progetti = caricaProgetti();
let obiettivi = caricaObiettivi();
let idScelto = scegliObiettivoIniziale();
```

Il file ricorda **solo l'id** dell'obiettivo scelto. Quando serve l'obiettivo completo,
lo cerca nell'array:

```js
return obiettivi.find(obiettivo => obiettivo.id === idScelto);
```

`find` restituisce il **primo** elemento per cui la funzione dà `true`, oppure `undefined`.

Per scegliere l'obiettivo iniziale c'è una scaletta di priorità:

```js
// 1. quello scelto l'ultima volta, se esiste ancora
if (obiettivi.some(obiettivo => obiettivo.id === salvato)) return salvato;
// 2. altrimenti quello in corso
const inCorso = obiettivi.find(obiettivo => obiettivo.stato === "in-corso");
// 3. altrimenti nessuno (null)
return inCorso === undefined ? null : inCorso.id;
```

`some` risponde solo sì o no: c'è almeno un elemento che soddisfa la condizione?

**Difesa contro i dati rotti:** `caricaObiettivi` controlla con `every` ("tutti soddisfano
la condizione?") che ogni obiettivo abbia i campi giusti. Se qualcosa non torna restituisce
`null`, e da quel momento il file **non scrive più niente**, per non peggiorare un archivio
già danneggiato.

### Una funzione che ridisegna tutto

```js
function mostraBloccoObiettivo() { ... }
```

Non si aggiorna "un pezzetto qui e uno là": **ogni volta che qualcosa cambia, si chiama
una sola funzione che ridisegna il blocco intero** leggendo i dati.

```
i dati cambiano  →  mostraBloccoObiettivo()  →  lo schermo è giusto
```

Così lo schermo rispecchia sempre i dati. È la stessa idea alla base di librerie come React,
qui fatta a mano.

Il cerchio per completare resta disabilitato finché non hai lavorato almeno un minuto:

```js
const senzaTempo = lavoroInsufficiente(obiettivo) && obiettivo.stato !== "completato";
pulsanteCompleta.disabled = senzaTempo;
```

### La finestrella: i template

Per creare una voce dell'elenco **non** si scrive HTML dentro il JavaScript. Nell'HTML c'è
un `<template>`, un pezzo di HTML "dormiente" che il browser non mostra, e il JS lo **clona**:

```js
const voce = modelloSceltaObiettivo.content.firstElementChild.cloneNode(true);
voce.querySelector(".home-goal-option-name").textContent = obiettivo.nome;
elencoSceltaObiettivi.append(voce);
```

È uno stampino: lo copi, riempi i buchi e lo attacchi alla pagina.

`textContent` invece di `innerHTML` è anche una protezione: se un obiettivo si chiama
`<script>…`, viene mostrato come testo e non eseguito (difesa dagli attacchi XSS).

Prima di riempire, si tengono solo gli obiettivi da fare:

```js
const daFare = obiettivi.filter(obiettivo => obiettivo.stato !== "completato");
```

`filter` restituisce un array nuovo con solo gli elementi che passano il test.

### Cambiare i dati senza "rompere" quelli vecchi

```js
const elencoAggiornato = obiettivi.map(elemento => {
  if (elemento.id === id)            return { ...elemento, stato: "in-corso" };
  if (elemento.stato === "in-corso") return { ...elemento, stato: "non-completato" };
  return elemento;
});
if (!salvaObiettivi(elencoAggiornato)) return;
obiettivi = elencoAggiornato;
mostraBloccoObiettivo();
```

Tre concetti in poche righe:

- **`map`** crea un array **nuovo** trasformando ogni elemento; quello vecchio non viene toccato.
- **`{ ...elemento, stato: "in-corso" }`**: i tre puntini (*spread*) copiano tutti i campi,
  poi `stato` viene sovrascritto. Il risultato è una copia con un campo diverso.
- **Prima salvo, poi cambio**: l'elenco nuovo si usa **solo se il salvataggio riesce**.
  Così la memoria resta sempre uguale a ciò che c'è nel browser.

La regola "un solo obiettivo in corso" è garantita proprio qui: nello stesso giro
quello nuovo va in corso e quello vecchio torna non completato.
Lo stesso schema (`map` + spread + salva + ridisegna) si ritrova in `fermaObiettivoInCorso`,
`alternaCompletato` e `aggiungiSecondiLavorati`.

### Come sa se si sta lavorando

```js
function staLavorando() {
  return !pulsantePausa.disabled && sezioneTimer.dataset.modalita === "fiammina";
}
```

Questo file **non importa niente da `timer.js`**: per capire lo stato del timer **legge
la pagina**. Se Pausa è attivo il timer conta, e `data-modalita` dice se è fiammina o pausa.
La pagina HTML fa da lavagna condivisa: `timer.js` scrive, `home-obiettivo.js` legge.

### Due ascoltatori sullo stesso pulsante

```js
// in timer.js
pulsanteAvvia.addEventListener("click", avviaTimer);
// in home-obiettivo.js
pulsanteAvvia.addEventListener("click", avviaConObiettivo);
```

Un elemento può avere **più listener**, chiamati **nell'ordine in cui sono stati aggiunti**.
`timer.js` è caricato prima nell'HTML, quindi premendo Avvia:

1. `avviaTimer` fa partire il timer e Pausa diventa attivo;
2. `avviaConObiettivo` chiama `staLavorando()`, che ora risponde `true`: l'obiettivo va in corso.

Con l'ordine invertito `staLavorando()` direbbe `false` e l'obiettivo non partirebbe:
**l'ordine degli `<script>` nell'HTML conta.**

Allo stesso modo Pausa e Stop chiamano `fermaObiettivoInCorso`.

### I secondi lavorati

```js
const secondi = Math.round(obiettivo.minutiLavorati * 60) + evento.detail;
// ... minutiLavorati: secondi / 60
```

Perché non `minutiLavorati += 1/60`? Perché **i decimali nei computer non sono esatti**.
Prova nella console:

```js
0.1 + 0.2   // 0.30000000000000004
```

Sommare 1/60 migliaia di volte accumulerebbe errori. Quindi si torna ai **secondi interi**
(`Math.round`), si somma lì e solo alla fine si divide per 60.
`Math.min(..., oreMassime * 60 * 60)` impedisce di superare le 16 ore.
Si salva **a ogni secondo**: chiudendo la scheda di colpo non si perde niente.

### Le fiammine (fiammine.js)

```js
const fiammineFatte = Math.min(obiettivo.fiammine,
                               Math.floor(obiettivo.minutiLavorati / minutiPerFiammina));
```

Esempio con 55 minuti lavorati su 4 fiammine da 25:

- `55 / 25 = 2.2` → `Math.floor` → **2 fiammine fatte**;
- la terza è piena al `(55 - 50) / 25 = 0.2` → **20%**;
- la quarta è vuota.

Anche qui il JS scrive una **variabile CSS** e il CSS disegna:

```js
fiammina.style.setProperty("--riempimento", "20%");
```

### Il play dalla pagina Obiettivi

Il play di un obiettivo porta a `index.html?avvia`. Alla fine del file:

```js
const parametri = new URLSearchParams(location.search);
if (parametri.has("avvia")) {
  history.replaceState(null, "", location.pathname);  // toglie ?avvia dall'indirizzo
  pulsanteAvvia.click();                               // preme Avvia via codice
}
```

- `replaceState` pulisce l'indirizzo **senza ricaricare**: premendo F5 il timer non riparte da solo.
- `.click()` simula un clic vero, quindi partono **entrambi** i listener (timer e obiettivo).

### Riassunto dell'obiettivo

1. **Un'unica funzione ridisegna tutto** (`mostraBloccoObiettivo`): i dati comandano, lo schermo segue.
2. **I dati non si modificano, si sostituiscono** con `map` e spread, e si salvano prima di usarli.
3. **I moduli non si importano a vicenda**: comunicano tramite la pagina (`data-*`, pulsanti) ed eventi.
4. **L'ordine conta**: degli script nell'HTML, e quindi dei listener sullo stesso pulsante.
5. **Attenzione ai decimali**: i conti si fanno con gli interi.

> **Prova:** nella console della Home scrivi
> `JSON.parse(localStorage.getItem("focusx.obiettivi.v1"))`, premi Avvia con un obiettivo
> scelto, aspetta qualche secondo e rilancia il comando: `stato` diventa `"in-corso"`
> e `minutiLavorati` cresce.

---

## 5. Schemi

### Come comunicano i pezzi della Home

I due file non si importano a vicenda. Comunicano in tre modi: con gli **eventi**,
attraverso la **pagina HTML** e attraverso il **localStorage**, dove ognuno ha il suo cassetto.

```mermaid
flowchart TB
  T["timer.js<br/>conta il tempo"]
  H["home-obiettivo.js<br/>gestisce l'obiettivo"]
  P["Pagina HTML<br/>pulsanti e data-modalita"]
  subgraph LS["localStorage del browser"]
    TS["focusx.timer.v1"]
    OS["focusx.obiettivi.v1"]
  end
  T -- "CustomEvent<br/>secondi-lavorati, sessione-finita" --> H
  T -- scrive --> P
  P -- legge --> H
  T <-->|salva / rilegge| TS
  H <-->|salva / rilegge| OS

  classDef modulo fill:#EEEDFE,stroke:#534AB7,color:#3C3489
  classDef dato fill:#E1F5EE,stroke:#0F6E56,color:#085041
  class T,H modulo
  class P,TS,OS dato
```

### Cosa succede premendo Avvia

In viola le funzioni di `timer.js`, in verde acqua quelle di `home-obiettivo.js`.
I passi 3 e 4 si ripetono finché il timer conta. Il ciclo si chiude con Pausa o Stop
(che chiamano `fermaObiettivoInCorso`) oppure quando il timer arriva a zero e annuncia
`"sessione-finita"`: in entrambi i casi l'obiettivo torna `"non-completato"`.

```mermaid
flowchart TB
  A["Clic su Avvia<br/>due listener sullo stesso pulsante"]
  B["1. timer.js · avviaTimer<br/>salva l'ora di fine"]
  C["2. home-obiettivo.js · avviaConObiettivo<br/>l'obiettivo diventa in corso"]
  D["3. timer.js · aggiornaConteggio<br/>ogni 250 ms: evento secondi-lavorati"]
  E["4. home-obiettivo.js · aggiungiSecondiLavorati<br/>salva e ridisegna il blocco"]
  A --> B --> C --> D --> E
  E -- "finché il timer conta" --> D

  classDef timer fill:#EEEDFE,stroke:#534AB7,color:#3C3489
  classDef obiettivo fill:#E1F5EE,stroke:#0F6E56,color:#085041
  class B,D timer
  class C,E obiettivo
```

---

## Prossimi capitoli

Le parti ancora da spiegare, nell'ordine consigliato:

| File | Di cosa parla |
|---|---|
| `progetti.js` | La pagina Progetti: stesso schema degli obiettivi, ma più semplice. |
| `obiettivi.js` | La pagina Obiettivi: creare, modificare, eliminare, tempo in diretta, play. |
| `impostazioni.js` + `impostazioni-salvate.js` | La finestra delle Impostazioni e l'evento `"impostazioni-cambiate"`. |
| `calendario.js` | Un calendario fatto a mano: calcoli con le date e tastiera. |
| `scelta-progetto.js` | La finestrella per scegliere il progetto di un obiettivo. |
| `menu.js` | Il menu laterale: aprire, chiudere, clic fuori, tasto Esc. |
