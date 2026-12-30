# Percorso – Allenamento & Postura

Una web app personale per tenere traccia degli allenamenti a casa, degli esercizi posturali e della mobilità. Funziona nel browser e si può installare sulla schermata Home di iPhone e Android, dove si apre come un'app vera.

I dati restano sul tuo telefono: niente account, niente server, niente abbonamenti.

---

## Indice

1. [Installare l'app sul telefono](#1-installare-lapp-sul-telefono)
2. [Come si usa](#2-come-si-usa)
3. [Promemoria giornaliero](#3-promemoria-giornaliero)
4. [Dati, backup e privacy](#4-dati-backup-e-privacy)
5. [Lavorare al repository dal PC](#5-lavorare-al-repository-dal-pc)
6. [Pubblicare un aggiornamento](#6-pubblicare-un-aggiornamento)
7. [Problemi frequenti](#7-problemi-frequenti)

---

## 1. Installare l'app sul telefono

L'indirizzo dell'app è quello della GitHub Page:

```
https://TUO-USERNAME.github.io/NOME-REPOSITORY/
```

### iPhone

1. Apri il link con **Safari** (non con Chrome o altri browser).
2. Tocca **Condividi** (il quadrato con la freccia verso l'alto).
3. Scegli **Aggiungi alla schermata Home**, poi **Aggiungi**.
4. Da questo momento apri l'app **solo dall'icona sulla Home**.

> ⚠️ Su iPhone l'app sulla Home e Safari salvano i dati in due archivi separati. Se registri qualcosa in Safari, non lo ritrovi nell'app, e viceversa. Scegli l'icona e usa sempre quella.

### Android

1. Apri il link con **Chrome**.
2. Tocca il menu **⋮** in alto a destra.
3. Scegli **Installa app** (su alcuni telefoni si chiama **Aggiungi a schermata Home**).

Su Android l'app installata e Chrome condividono gli stessi dati.

---

## 2. Come si usa

L'app ha quattro schede.

### Oggi

È la schermata di tutti i giorni.

- **Anello di progresso:** la percentuale di esercizi previsti oggi che hai già completato, con la tua **serie** di giorni completi di fila.
- **Lista esercizi**, divisa per categoria:
  - 🟢 **Allenamento**: corpo libero, camminata…
  - 🟠 **Postura**: chin tuck, wall angels, bird dog…
  - 🔵 **Mobilità**: stretching, estensioni…
- **Segnare un esercizio:**
  - tocca il **cerchio** a sinistra per segnarlo come fatto, o per annullarlo;
  - oppure usa **− / +** per registrare quante ripetizioni, secondi o minuti hai fatto. L'esercizio si completa da solo quando raggiungi l'obiettivo.
- **Altre abitudini (non previste oggi):** apri questa sezione se hai fatto un esercizio fuori programma.
- **Frecce ‹ ›** in alto: servono a tornare ai giorni passati, se hai dimenticato di segnare qualcosa.
- **Come stai oggi?**
  - **Rigidità / dolore** (0–10): quanto senti collo, spalle o schiena.
  - **Energia** (0–10).
  - **Note** libere, per esempio "collo più sciolto dopo i wall angels".

> 💡 Compila la rigidità con costanza, anche solo un tocco al giorno. È il dato che ti dice se gli esercizi posturali stanno funzionando.

### Settimana

Una griglia con un esercizio per riga e un giorno per colonna. Tocca una casella per segnarla o annullarla.

| Casella | Significato |
|---|---|
| Piena con ✓ | Fatto |
| Rosata | Previsto ma saltato |
| Tratteggiata | Da fare (oggi o nei prossimi giorni) |
| Grigia | Giorno libero per quell'esercizio |

Usa le frecce per spostarti tra le settimane.

### Progressi

- **Riepilogo:** serie attuale, percentuale della settimana e degli ultimi 30 giorni.
- **Costanza · ultimo anno:** una mappa in stile GitHub con un quadratino per giorno. Più è scuro, più esercizi hai completato quel giorno. Tieni il dito su un quadratino (o passaci sopra col mouse) per vedere data e percentuale.
- **Completamento settimanale:** le ultime 12 settimane, con la media (linea tratteggiata) e il confronto con la settimana scorsa.
- **Per abitudine:** quanto sei costante su ogni singolo esercizio negli ultimi 30 giorni. Serve a capire quali tendi a saltare.
- **Rigidità / dolore:** l'andamento degli ultimi 30 giorni. L'obiettivo è vedere la linea scendere nel tempo.

### Abitudini

Qui personalizzi il programma.

- **+ Aggiungi** per creare un nuovo esercizio:
  - **Nome**;
  - **Categoria** (Allenamento, Postura, Mobilità);
  - **Tipo**: *con quantità* (ripetizioni, secondi, minuti, serie, km) oppure *Sì / No*;
  - **Obiettivo**, per esempio 10 ripetizioni o 60 secondi;
  - **Giorni previsti**;
  - **Promemoria sull'esecuzione**: come farlo bene. Compare sotto il nome nella scheda Oggi.
- **Modifica** o **✕** per cambiare o eliminare un esercizio.

> Gli esercizi iniziali sono solo un esempio generico. Se hai dolori persistenti, fatti consigliare da un fisioterapista e inserisci qui gli esercizi che ti assegna.

---

## 3. Promemoria giornaliero

Si imposta nella scheda **Abitudini → Promemoria giornaliero**. Prima scegli **orario** e **giorni**, poi uno o più di questi metodi.

### A. Evento nel Calendario (consigliato)

1. Tocca **📅 Aggiungi al Calendario**.
2. Su iPhone tocca **Aggiungi tutto**. Su Android apri il file scaricato con Google Calendar.
3. Riceverai un avviso ogni giorno all'orario scelto.

> Se dall'app sulla Home il download non parte, fallo una volta da Safari (o da Chrome): l'evento è lo stesso.
> Il Calendario ti avvisa anche nei giorni in cui hai già finito tutto.
> Se cambi orario, elimina il vecchio evento dal Calendario e aggiungi quello nuovo.

### B. Banner nell'app

Con **"Mostra se non ho finito"** attivo, se apri l'app dopo l'orario scelto e non hai completato la giornata, in cima alla scheda Oggi compare un avviso con gli esercizi che mancano.

### C. Comandi Rapidi (solo iPhone)

Questo metodo apre direttamente l'app all'orario scelto.

1. Apri **Comandi Rapidi** → **Automazione** → **+** → **Ora del giorno**.
2. Imposta orario e giorni, poi scegli **Esegui immediatamente** (oppure **Chiedi conferma** per ricevere una notifica).
3. Come azione scegli **Apri URL** e incolla l'indirizzo dell'app. Lo trovi scritto nella card del promemoria.

---

## 4. Dati, backup e privacy

- **Dove sono i dati:** solo nella memoria del telefono (o del browser) che usi. Non vengono mai inviati da nessuna parte, nemmeno su GitHub.
- **Il repository è pubblico, ma i tuoi dati no.** Chi apre il link vede solo un'app vuota.
- **I dispositivi non si sincronizzano tra loro.** Per passare da un telefono all'altro usa il backup.

### Fare un backup

1. **Abitudini → Backup dei dati → Esporta.**
2. Viene scaricato un file `.json` e il testo compare anche nel riquadro. Puoi usare **Copia** e incollarlo nelle Note, in una mail a te stesso o in un cloud.

### Ripristinare un backup

1. Incolla il testo del backup nel riquadro.
2. Tocca **Importa** e conferma. I dati attuali vengono sostituiti.

### Quando si rischia di perdere i dati

- **iPhone:** se elimini l'icona dell'app dalla Home.
- **Android:** se cancelli i dati di navigazione di Chrome per quel sito, o "Cancella dati" dell'app Chrome.
- **Entrambi:** se usi la modalità di navigazione privata.

> 💡 Fai un **Esporta** almeno una volta al mese e prima di ogni aggiornamento dell'app.

---

## 5. Lavorare al repository dal PC

### Serve configurare qualcosa?

**No.** Per caricare e aggiornare i file basta il browser: vai su github.com, accedi e usa **Add file → Upload files**. Non serve installare nulla.

Gli strumenti qui sotto sono **facoltativi**. Servono se vuoi modificare il codice comodamente, provarlo sul PC prima di pubblicarlo o tenere una copia sincronizzata.

### Opzione 1: solo browser (la più semplice)

| Cosa vuoi fare | Come |
|---|---|
| Sostituire i file | Repository → **Add file → Upload files** → trascina → **Commit changes** |
| Piccole modifiche al testo | Apri il file → icona ✏️ → modifica → **Commit changes** |
| Modifiche più comode | Nel repository premi il tasto **`.`** (punto): si apre un editor completo nel browser (github.dev) |

### Opzione 2: GitHub Desktop (consigliata se vuoi lavorare in locale)

È un programma con interfaccia grafica, quindi non devi usare il terminale.

1. Scarica **GitHub Desktop** da [desktop.github.com](https://desktop.github.com) (Windows e Mac).
2. Accedi con il tuo account GitHub. Il login avviene dal browser, senza bisogno di password o token.
3. **File → Clone repository** → scegli il repository → scegli una cartella sul PC.
4. Modifica i file in quella cartella.
5. In GitHub Desktop scrivi una breve descrizione (per esempio "Aggiunto esercizio dead bug") → **Commit to main** → **Push origin**.

### Opzione 3: Git da terminale (per chi lo conosce)

Configurazione da fare **una volta sola**:

```bash
git config --global user.name "Il tuo nome"
git config --global user.email "la-tua-email@esempio.com"
```

Su Windows installa **Git for Windows** ([git-scm.com](https://git-scm.com)). Include già il Credential Manager, che al primo `push` ti fa accedere dal browser. Su Mac Git si installa da solo al primo utilizzo del comando `git`.

> GitHub non accetta più la password dell'account dal terminale. Usa il login dal browser proposto dal Credential Manager, oppure un *Personal access token*.

Flusso di lavoro:

```bash
git clone https://github.com/TUO-USERNAME/NOME-REPOSITORY.git
cd NOME-REPOSITORY
# ... modifichi i file ...
git add .
git commit -m "Descrizione della modifica"
git push
```

### Editor di testo (facoltativo)

**Visual Studio Code** ([code.visualstudio.com](https://code.visualstudio.com)) è gratuito ed è comodo per modificare `index.html`. L'estensione **Live Server** ti fa vedere l'anteprima nel browser e la aggiorna a ogni salvataggio.

### Provare l'app sul PC

- Puoi aprire `index.html` con un doppio clic e funziona.
- Su `file://` il manifest e le icone non si caricano: è normale, online funzionano.
- I dati che inserisci sul PC restano separati da quelli del telefono.

### Struttura del repository

```
├── index.html               ← l'app (tutto il codice è qui dentro)
├── manifest.json            ← nome, colori e apertura a schermo intero (Android)
├── icon-192.png             ← icona Android
├── icon-512.png             ← icona Android ad alta risoluzione
├── icon-maskable-512.png    ← icona Android adattiva (tonda/squadrata)
├── apple-touch-icon.png     ← icona iPhone
└── README.md                ← queste istruzioni
```

> Il file principale deve chiamarsi esattamente **`index.html`** e stare nella cartella principale del repository, non in una sottocartella.

---

## 6. Pubblicare un aggiornamento

1. **Sul telefono:** fai un **Esporta** del backup (per sicurezza).
2. **Sul repository:** carica i file aggiornati con lo stesso nome (browser, GitHub Desktop o `git push`).
3. Attendi **1–2 minuti**. Puoi seguire la pubblicazione nella scheda **Actions** del repository: quando compare la spunta verde, è online.
4. **Sul telefono:** chiudi completamente l'app e riaprila.

L'indirizzo non cambia, quindi l'app sulla Home si aggiorna da sola e **i dati restano**.

---

## 7. Problemi frequenti

**La pagina dà errore 404**
- Controlla in **Settings → Pages** che la sorgente sia **main** e **/ (root)**.
- Il file deve chiamarsi `index.html`, tutto minuscolo.
- Il repository deve essere **Public**: con l'account gratuito Pages funziona solo sui repository pubblici.
- Dopo il primo caricamento possono servire alcuni minuti.

**Ho aggiornato ma vedo ancora la versione vecchia**
- Chiudi l'app del tutto (su iPhone scorri via l'app dal multitasking) e riaprila.
- Aspetta qualche minuto, a volte la cache del telefono è lenta ad aggiornarsi.

**Su iPhone l'app si apre con la barra di Safari**
- Devi averla aggiunta alla Home **da Safari**, non da un altro browser.

**Su Android si apre dentro Chrome con la barra in alto**
- Verifica di aver caricato **tutti** i file (`manifest.json` e icone compresi), poi rimuovi l'icona e reinstallala da Chrome con **⋮ → Installa app**.

**In alto compare "⚠ Salvataggio automatico non disponibile"**
- Stai usando la navigazione privata, oppure il browser blocca il salvataggio. Apri l'app normalmente. Nel frattempo usa **Esporta** per non perdere i dati della sessione.

**Ho perso i dati**
- Se hai un backup, incollalo in **Abitudini → Backup dei dati → Importa**.
- Senza backup purtroppo non si possono recuperare, perché non esiste una copia online. Fai backup regolari.
