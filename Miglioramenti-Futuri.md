La versione attuale è volutamente piccola e utilizza soluzioni proporzionate alle funzionalità presenti.

I seguenti miglioramenti riguardano tre aree che diventerebbero particolarmente importanti aumentando contenuti, durata della partita e complessità del gameplay.

## InteractionLibrary configurabile

### Situazione attuale

`InteractionLibrary` costruisce in Java tutte le interazioni disponibili.

Questo permette di comporre in modo tipizzato:

* `Condition`;
* `Effect`;
* dialoghi;
* oggetti;
* avanzamento della storia.

La soluzione mantiene i comportamenti espliciti e facilmente verificabili nel codice, ma richiede una modifica e una nuova compilazione per aggiungere o modificare un'interazione.

### Possibile miglioramento

Le composizioni potrebbero essere descritte tramite DTO JSON.

Una configurazione potrebbe indicare:

* identificatore dell'interazione;
* tipi e parametri delle condizioni;
* tipi e parametri degli effetti;
* riferimenti a dialoghi, item o mondi.

Il JSON non conterrebbe direttamente il comportamento, ma soltanto la sua descrizione. Factory registrate in Java trasformerebbero ogni tipo configurato nella corretta implementazione di `Condition` o `Effect`.

Il flusso diventerebbe:

```text
InteractionDTO
      ↓
ConditionFactory / EffectFactory
      ↓
Condition / Effect
      ↓
Interaction
```

In questo modo sarebbe possibile aggiungere nuove combinazioni di comportamenti senza modificare `InteractionLibrary`, mantenendo comunque in Java l'implementazione effettiva delle regole.

Questo approccio richiederebbe una validazione accurata dei tipi, dei parametri e dei `ResourceId` presenti nelle configurazioni.

## Miglioramento del sistema di salvataggio

### Situazione attuale

Il progetto utilizza un unico file JSON gestito da `GsonGameSaveRepository`.

Il salvataggio contiene lo stato necessario a ricostruire la partita, tra cui:

* mondi runtime;
* posizione e orientamento delle entità;
* inventario del player;
* stato della storia;
* prossimo `InstanceId` disponibile.

Questa soluzione è adeguata alle dimensioni attuali del gioco e mantiene la persistenza separata dal dominio tramite `GameSaveRepository`, `GameSaveMapper` e DTO dedicati.

### Possibile miglioramento

Una prima evoluzione potrebbe introdurre più slot di salvataggio.

Ogni salvataggio potrebbe contenere anche alcune informazioni descrittive:

* data e ora del salvataggio;
* versione del formato;

L'interfaccia grafica potrebbe mostrare l'elenco degli slot e permettere all'utente di scegliere quale partita caricare o sovrascrivere.

Un altro miglioramento riguarderebbe la gestione degli errori. Attualmente un file JSON non valido o incoerente impedisce il normale caricamento della partita. Il repository potrebbe distinguere meglio tra:

* salvataggio assente;
* file non leggibile;
* JSON non valido;
* dati incompatibili con le configurazioni.

Il controller potrebbe quindi mostrare un messaggio comprensibile e permettere all'utente di iniziare una nuova partita.

Infine, il salvataggio dell'inventario potrebbe conservare anche lo `SlotIndex` di ogni oggetto. Attualmente gli item vengono reinseriti nei primi slot disponibili; memorizzare l'indice diventerebbe necessario introducendo la possibilità di riordinare manualmente l'inventario.

L'astrazione `GameSaveRepository` permette di evolvere queste operazioni mantenendo la logica di persistenza separata dal model.

## Evoluzione della storia e sistema di quest

### Situazione attuale

`StoryStateManager` conserva lo `StoryStep` corrente e permette di avanzare allo step successivo.

La progressione è lineare:

```text
START
   ↓
TALKED_WITH_WIZARD
```

Questa struttura fornisce il minimo stato necessario per selezionare interazioni differenti durante la breve storia presente nel gioco.

### Possibile miglioramento

Una prima possibilità sarebbe rendere la progressione non lineare, permettendo allo stato successivo di dipendere dalle azioni del player.

Questo consentirebbe di rappresentare:

* percorsi narrativi differenti;
* decisioni del giocatore;
* eventi opzionali;
* finali multipli.

Una soluzione più completa consisterebbe nel mantenere `StoryStateManager` per lo stato narrativo globale e affiancargli un nuovo `QuestSystem`.

`QuestSystem` potrebbe gestire:

* missioni attive;
* obiettivi;
* stato di completamento;
* ricompense;
* dipendenze tra missioni.

Il rapporto tra i due sistemi sarebbe:

```text
Completamento degli obiettivi
            ↓
        QuestSystem
            ↓
Completamento della missione
            ↓
    StoryStateManager
```

Le `Condition` potrebbero interrogare sia lo stato globale della storia sia quello delle singole missioni.

In questo modo lo `StoryStateManager` continuerebbe a rappresentare i passaggi principali della narrazione, mentre `QuestSystem` gestirebbe progressi più dettagliati e indipendenti. Entrambi gli stati dovrebbero essere aggiunti alla persistenza.