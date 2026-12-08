# FRITZ!SYNC

**Una semplice utility Windows Batch per sincronizzare i dischi FRITZ!NAS con una o più destinazioni di backup.**

FRITZ!SYNC è un'applicazione sviluppata in Windows Batch che utilizza l'utility Microsoft `ROBOCOPY` per sincronizzare il contenuto dei dischi collegati a un FRITZ!Box con uno o più dispositivi di archiviazione locali.

Il software è stato progettato per automatizzare le operazioni di sincronizzazione, mantenere più copie dei propri dati e semplificare la pianificazione dei backup.

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

---

## Indice

- [Introduzione](#introduzione)
- [Caratteristiche principali](#caratteristiche-principali)
- [Come funziona](#come-funziona)
- [Requisiti](#requisiti)
- [Installazione](#installazione)
- [Configurazione](#configurazione)
- [Utilizzo da riga di comando](#utilizzo-da-riga-di-comando)
- [Parametri disponibili](#parametri-disponibili)
- [Modalità simulazione](#modalità-simulazione)
- [Spegnimento automatico](#spegnimento-automatico)
- [Gestione di più destinazioni](#gestione-di-più-destinazioni)
- [Sincronizzazione pianificata](#sincronizzazione-pianificata)
- [File di LOG](#file-di-log)
- [Protezione del disco di destinazione](#protezione-del-disco-di-destinazione)
- [Verifica del backup](#verifica-del-backup)
- [Risoluzione dei problemi](#risoluzione-dei-problemi)
- [Dettagli tecnici](#dettagli-tecnici)
- [Informazioni sul progetto](#informazioni-sul-progetto)

---

## Introduzione

Un NAS non dovrebbe mai essere considerato un backup di per sé. Anche in presenza di una configurazione RAID, un guasto hardware, una cancellazione accidentale o altri problemi potrebbero causare la perdita dei dati.

FRITZ!SYNC permette di creare ulteriori copie dei dati presenti nel proprio FRITZ!NAS.

L'applicazione utilizza `ROBOCOPY`, un'utility a riga di comando integrata in Microsoft Windows, per sincronizzare le directory di origine con quelle di destinazione.

Lo scopo principale è creare una copia fedele di un disco FRITZ!NAS su uno o più dispositivi di archiviazione separati.

## Caratteristiche principali

- Sincronizzazione dei dischi FRITZ!NAS con dispositivi di archiviazione locali.
- Supporto per un massimo di dieci destinazioni configurabili.
- Sincronizzazione incrementale: vengono elaborate soltanto le differenze rilevate.
- Modalità mirror tra origine e destinazione.
- Modalità simulazione per verificare le modifiche prima di applicarle.
- Spegnimento automatico del computer al termine della sincronizzazione.
- Esecuzione tramite riga di comando.
- Supporto per script Batch e operazioni pianificate di Windows.
- File di LOG separati per ogni sessione di sincronizzazione.
- Identificazione e verifica del disco di destinazione.

## Come funziona

FRITZ!SYNC utilizza la funzionalità di mirroring di `ROBOCOPY` per mantenere allineati il contenuto della sorgente e quello della destinazione.

La prima sincronizzazione potrebbe richiedere parecchio tempo, a seconda della quantità di dati e delle prestazioni della rete e dei dispositivi di archiviazione.

Le esecuzioni successive elaboreranno soltanto le differenze rilevate da `ROBOCOPY`.

### Comportamento della sincronizzazione

| Modifica nell'origine | Comportamento della destinazione |
|---|---|
| Viene aggiunto un nuovo file | Il file viene copiato |
| Viene modificato un file esistente | Il file di destinazione viene aggiornato |
| Viene eliminato un file | Il file viene eliminato anche dalla destinazione |
| Un file manca nella destinazione | Il file viene copiato nuovamente |
| Un file di destinazione è diverso dall'origine | La versione presente nell'origine sostituisce quella di destinazione |

**Importante:** FRITZ!SYNC esegue una sincronizzazione, non un backup con versioning. Poiché la modalità mirror replica anche le eliminazioni, un file cancellato dall'origine potrebbe scomparire anche dalla destinazione.

Per questo motivo è utile utilizzare più dischi di backup e conservarli in luoghi fisicamente separati.

## Requisiti

- Microsoft Windows.
- Un FRITZ!Box dotato della funzionalità FRITZ!NAS.
- Un dispositivo di archiviazione collegato al FRITZ!Box.
- Una o più destinazioni di backup locali.
- Accesso alla rete FRITZ!NAS.
- Credenziali valide per accedere ai dati da sincronizzare.

`ROBOCOPY` è già integrato nelle versioni supportate di Windows.

## Installazione

1. Scarica l'ultima versione disponibile di FRITZ!SYNC.
2. Estrai il contenuto dell'archivio.
3. Posiziona `FRITZ!SYNC.BAT` in una directory inclusa nel PATH di Windows, se desideri avviarlo da qualsiasi prompt dei comandi.
4. Configura i valori relativi a sorgente, disco e destinazione.
5. Avvia il programma.

Il metodo di configurazione originale prevede la personalizzazione delle variabili presenti nel codice sorgente Batch.

## Configurazione

FRITZ!SYNC può essere configurato attraverso le variabili personalizzate oppure avviato specificando i parametri da riga di comando.

Le principali variabili di configurazione sono:

```batch
REM --------------------------------------------------
REM CUSTOM VARIABLES
REM --------------------------------------------------

SET SOURCE=192.168.100.1

SET DRIVE=FRITZ!NAS

SET DESTINATION_01=F:
SET DESTINATION_02=H:
SET DESTINATION_03=I:

SET DESTINATION_04=
SET DESTINATION_05=
SET DESTINATION_06=
SET DESTINATION_07=
SET DESTINATION_08=
SET DESTINATION_09=
SET DESTINATION_10=

REM --------------------------------------------------
```

### SOURCE

Specifica l'indirizzo IP o l'hostname del FRITZ!Box.

Esempi:

```batch
SET SOURCE=fritz.box
SET SOURCE=fritz.nas
SET SOURCE=192.168.100.1
```

Utilizzare un indirizzo IP può aiutare a evitare eventuali problemi legati alla risoluzione dei nomi.

### DRIVE

Specifica il nome del dispositivo di archiviazione collegato al FRITZ!Box.

Esempio:

```batch
SET DRIVE=FRITZ!NAS
```

### DESTINATION_01 – DESTINATION_10

Queste variabili permettono di specificare le unità locali sulle quali verranno sincronizzati i dati.

Esempio:

```batch
SET DESTINATION_01=F:
SET DESTINATION_02=H:
SET DESTINATION_03=I:
```

Le destinazioni vengono elaborate rispettando l'ordine numerico crescente.

Se desideri configurare due destinazioni, utilizza `DESTINATION_01` e `DESTINATION_02`.

Lascia vuote le variabili non utilizzate.

## Utilizzo da riga di comando

Dalla versione 1.2 FRITZ!SYNC supporta l'utilizzo di parametri da riga di comando.

La sintassi generale è:

```text
FRITZ!SYNC [SOURCE] [DRIVE] [DESTINATION:] [/PARAMETER]
```

Dove:

| Argomento | Descrizione |
|---|---|
| `SOURCE` | Indirizzo IP o hostname del FRITZ!Box |
| `DRIVE` | Nome del disco collegato al FRITZ!Box |
| `DESTINATION:` | Unità locale di destinazione |
| `/PARAMETER` | Parametro opzionale di esecuzione |

Esempio:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:
```

Questo comando sincronizza il disco `FRITZ!NAS`, raggiungibile attraverso il FRITZ!Box specificato, con l'unità locale `I:`.

Quando vengono specificati gli argomenti da riga di comando, la destinazione indicata nel comando ha la precedenza rispetto al valore di `DESTINATION_01`.

Le altre destinazioni configurate possono comunque essere elaborate sulla base delle rispettive variabili.

## Parametri disponibili

| Parametro | Descrizione |
|---|---|
| `/?` | Visualizza la guida dei comandi |
| `/SIM` | Simula la sincronizzazione senza applicare le modifiche |
| `/SHUTDOWN` | Spegne il computer al termine della sincronizzazione |

È possibile utilizzare un solo parametro di esecuzione alla volta.

### Esempi

Visualizzare la guida:

```batch
FRITZ!SYNC /?
```

Eseguire una simulazione:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SIM
```

Sincronizzare e spegnere il computer:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SHUTDOWN
```

Eseguire una sincronizzazione standard:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:
```

## Modalità simulazione

Il parametro `/SIM` consente di verificare le modifiche che verrebbero applicate durante la sincronizzazione senza modificare effettivamente il contenuto della destinazione.

Questa funzionalità è particolarmente utile quando:

- Si configura FRITZ!SYNC per la prima volta.
- Si modifica il percorso di origine o di destinazione.
- Si desidera verificare le conseguenze di una sincronizzazione.
- Si vogliono individuare file e directory che verrebbero aggiunti, modificati o eliminati.

Al termine della simulazione, consulta il file di LOG generato.

Se le modifiche previste sono corrette, avvia nuovamente FRITZ!SYNC senza il parametro `/SIM` per eseguire la sincronizzazione effettiva.

## Spegnimento automatico

Il parametro `/SHUTDOWN` consente di spegnere automaticamente il computer al termine del processo di sincronizzazione.

Questa funzionalità è particolarmente utile per le operazioni che richiedono molto tempo, soprattutto quando i backup vengono eseguiti durante la notte.

Esempio:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SHUTDOWN
```

## Gestione di più destinazioni

FRITZ!SYNC può essere configurato per sincronizzare i dati su un massimo di dieci destinazioni.

Esempio:

```batch
SET DESTINATION_01=F:
SET DESTINATION_02=H:
SET DESTINATION_03=I:
```

Il programma elaborerà le destinazioni configurate rispettando l'ordine numerico.

In alternativa, è possibile avviare più comandi di sincronizzazione distinti:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS G:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS H:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:
```

Per spegnere il computer al termine dell'ultima sincronizzazione:

```batch
FRITZ!SYNC 192.168.100.1 FRITZ!NAS G:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS H:
FRITZ!SYNC 192.168.100.1 FRITZ!NAS I: /SHUTDOWN
```

## Sincronizzazione pianificata

FRITZ!SYNC è stato progettato per funzionare senza richiedere l'immissione di dati da parte dell'utente durante la sincronizzazione.

Questa caratteristica lo rende adatto all'automazione attraverso l'Utilità di pianificazione di Windows.

È possibile creare attività pianificate con frequenze e destinazioni differenti.

Ad esempio, potresti mantenere:

- Un backup mensile su un disco esterno.
- Un backup meno frequente su un secondo disco esterno.
- Ulteriori copie conservate in luoghi fisicamente separati.

L'interfaccia a riga di comando permette inoltre di integrare FRITZ!SYNC all'interno di script Batch personalizzati.

### Esempio di script Batch

```batch
@ECHO OFF

TITLE AUTOMATIC FRITZ!SYNC

COLOR 02

CLS

CALL FRITZ!SYNC 192.168.100.1 FRITZ!NAS I:

CALL FRITZ!SYNC 192.168.100.1 CLOUD K:
```

Quando si richiama un altro file Batch da uno script Batch, è necessario utilizzare `CALL` affinché l'esecuzione possa tornare allo script chiamante.

## File di LOG

FRITZ!SYNC genera dei file di LOG per conservare lo storico delle operazioni di sincronizzazione.

Dalla versione 1.2 i file vengono salvati all'interno del percorso:

```text
C:\FRITZ!SYNC\LOG
```

Per ogni disco FRITZ!NAS sincronizzato viene creata una directory dedicata.

I file di LOG vengono identificati attraverso un timestamp, in modo da conservare lo storico delle precedenti sessioni di sincronizzazione.

Esempio di struttura delle directory:

```text
C:\
└── FRITZ!SYNC
    └── LOG
        ├── FRITZ!NAS
        │   ├── 20260726195048.LOG
        │   └── 20260726100407.LOG
        └── CLOUD
            └── 20260726195149.LOG
```

Al termine di ogni sincronizzazione consulta il LOG per individuare eventuali errori o trasferimenti di file inaspettati.

## Protezione del disco di destinazione

Dalla versione 1.3 FRITZ!SYNC introduce un ulteriore sistema di verifica, progettato per impedire la sincronizzazione con un disco di destinazione identificato in modo errato.

Il disco di destinazione deve avere lo stesso nome del disco di origine.

| Disco di origine | Disco di destinazione | Risultato |
|---|---|---|
| `DISK_01` | `DATA` | Non autorizzata |
| `DISK_02` | `EXTRA` | Non autorizzata |
| `DISK_01` | `DISK_01` | Autorizzata |
| `DISK_02` | `DISK_02` | Autorizzata |

Ad esempio, se il disco di origine si chiama `DISK_02`, anche quello di destinazione dovrà chiamarsi `DISK_02`.

Presta attenzione agli spazi e agli underscore. Un disco denominato `DISK 02` potrebbe essere visualizzato dal FRITZ!Box come `DISK_02`.

Questa verifica riduce la possibilità di avviare accidentalmente una sincronizzazione verso un disco non destinato a tale operazione.

## Verifica del backup

Al termine della sincronizzazione è buona norma verificare che la destinazione contenga effettivamente i dati previsti.

Alcuni controlli utili:

1. Consulta il file di LOG.
2. Confronta il numero dei file presenti nell'origine e nella destinazione.
3. Verifica che siano presenti le directory previste.
4. Controlla alcuni file confrontando i rispettivi checksum MD5.
5. Esegui una nuova sincronizzazione per verificare che non vengano rilevate modifiche inaspettate.

Quando si gestiscono grandi quantità di dati, il confronto del numero dei file e dei checksum può aiutare a individuare copie incomplete o file danneggiati.

## Risoluzione dei problemi

### Errore ROBOCOPY 87 (0x00000057)

Questo errore può verificarsi quando si tenta di copiare un file di dimensioni superiori a 4 GB all'interno di una destinazione formattata in FAT32.

FAT32 non supporta file singoli di dimensioni superiori a 4 GB.

Quando i requisiti di compatibilità lo consentono, valuta l'utilizzo del file system NTFS per i dischi di backup destinati a Windows.

### File copiati nuovamente senza modifiche apparenti

Le differenze nei timestamp dei file possono indurre `ROBOCOPY` a considerarli differenti, anche quando il loro contenuto è identico.

Questo comportamento può verificarsi durante la sincronizzazione tra file system caratterizzati da una diversa precisione temporale.

Consulta il LOG e verifica le proprietà dei file presenti nell'origine e nella destinazione prima di ripetere operazioni di sincronizzazione particolarmente onerose.

### File o directory mancanti

Verifica:

- L'indirizzo della sorgente.
- Il nome del disco configurato.
- La lettera dell'unità di destinazione.
- La connettività di rete.
- I permessi di accesso a FRITZ!NAS.
- Le credenziali Windows utilizzate per accedere alla condivisione di rete.

### Problemi di accesso

Assicurati che l'account Windows utilizzato per eseguire FRITZ!SYNC disponga dei permessi necessari per accedere alle directory FRITZ!NAS e scrivere nella destinazione.

## Dettagli tecnici

FRITZ!SYNC è sviluppato in Windows Batch e utilizza `ROBOCOPY` per eseguire la sincronizzazione dei file.

L'implementazione originale utilizza una struttura di comando simile alla seguente:

```batch
ROBOCOPY "%SOURCE%" "%DESTINATION_01%" /MIR /R:3 /W:30 /NP /ETA /UNILOG:"%LOG_01%\%CODE%.LOG" /TEE
```

| Parametro | Funzione |
|---|---|
| `/MIR` | Esegue il mirroring della struttura e del contenuto della directory di origine |
| `/R:3` | Ripete le operazioni non riuscite per un massimo di tre tentativi |
| `/W:30` | Attende 30 secondi tra un tentativo e l'altro |
| `/NP` | Nasconde la percentuale di avanzamento dei singoli file |
| `/ETA` | Mostra il tempo stimato di completamento |
| `/UNILOG` | Crea un file di LOG in formato Unicode |
| `/TEE` | Mostra l'output durante la scrittura del LOG |

L'implementazione esatta può variare tra le diverse versioni.

## Informazioni sul progetto

**Progetto:** FRITZ!SYNC  
**Autore:** Leonardo Pumo  
**Sito web:** [Il Favoloso Mondo di Leo](https://ilfavolosomondodileo.wordpress.com/)  
**Articolo:** [Come eseguire il backup di un FRITZ!NAS](https://ilfavolosomondodileo.wordpress.com/2026/05/19/come-eseguire-il-backup-di-un-fritznas/)

FRITZ!SYNC fa parte dei progetti software e tecnologici pubblicati su *Il Favoloso Mondo di Leo*.

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
