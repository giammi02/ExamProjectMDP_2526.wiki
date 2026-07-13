Il progetto distingue è stato pensato e creato per essere il più possibile estendibile,

Si distinguono due tipi di estensione:

- **nuovi contenuti**, costruiti utilizzando i meccanismi già presenti;
- **nuove funzionalità**, ad esempio nuove meccaniche di gioco.

L'aggiunta di contenuti come mappe, dialoghi e oggetti passivi avviene principalmente tramite configurazioni. Le nuove meccaniche richiedono invece l'introduzione di componenti specifici nei layer coinvolti, processo comunque facilitato dall'alta presenza di interfacce nel progetto.

## Meccanismi principali

L'estendibilità si basa soprattutto su:

- separazione tra `ResourceId` e `InstanceId`;
- configurazioni JSON;
- capability delle entità;
- composizione di `Condition` ed `Effect`;
- sistemi definiti tramite interfacce;
- repository e loader astratti;
- dependency injection nel composition root.

`ResourceId` permette a più istanze runtime di riferirsi allo stesso contenuto statico, mentre `InstanceId` mantiene distinta l'identità di ogni oggetto creato durante la partita. Questa è già da se' un punto di estendibilità non indifferente, esso lascia aperte molte porte per il futuro.

## Nuove mappe

Una nuova mappa composta da elementi già supportati può essere aggiunta attraverso:

1. definizione della griglia in `worlds.json`;
2. aggiunta degli spawn;
3. eventuale definizione dei portali;
4. inserimento degli sprite necessari.

`GameConfigBuilder` carica la nuova configurazione, mentre `StandardWorldsBuilder` crea la relativa `WorldInstance` e ne popola la mappa.

I portali fanno riferimento al mondo di destinazione tramite `ResourceId`. Poiché tutti i mondi vengono creati prima di essere popolati, anche i collegamenti verso mappe definite successivamente nel JSON possono essere risolti.

L'implementazione corrente crea una sola `WorldInstance` per ogni configurazione. La creazione di più istanze runtime dello stesso mondo richiederebbe di distinguere ulteriormente la configurazione dalla specifica destinazione del portale.

## Nuovi NPC

Un nuovo NPC con le capacità già previste richiede:

- una voce in `npcs.json`;
- uno spawn in `worlds.json`;
- dialoghi associati;
- sprite per i diversi orientamenti;
- una o più interazioni.

`NpcMapper` utilizza il `ResourceId` dello spawn per recuperare la configurazione corretta e costruire una nuova istanza con un `InstanceId` distinto.

Il nome e le interazioni vengono condivisi attraverso la configurazione, mentre posizione e orientamento appartengono alla specifica istanza runtime.

## Nuovi tipi di entità

Le capability permettono di comporre entità con caratteristiche differenti.

Un nuovo personaggio può estendere `AbstractCharacter` e implementare soltanto le capacità necessarie:

- `Named`;
- `Directionable`;
- `Interactable`;
- `HasInventory`.

Un'entità che non rappresenta un personaggio può invece estendere direttamente `AbstractEntity`.

Quando il nuovo tipo possiede stato runtime specifico, è necessario rappresentarlo anche nella configurazione, nel bootstrap e nel salvataggio. L'integrazione coinvolge quindi DTO, mapper e builder, mantenendo però separate le rispettive responsabilità.

## Nuovi nemici

Un nemico statico e interagibile può essere modellato utilizzando le capability già disponibili, definendo magari altri tipi di interazione.

Un nemico autonomo richiederebbe invece nuovi comportamenti, come:

- movimento indipendente;
- rilevamento del player;
- statistiche;
- stato runtime;
- aggiornamento periodico o a turni.

Questa estensione richiederebbe un sistema dedicato, mantenendo la decisione del comportamento separata dalla rappresentazione grafica dell'entità.

## Nuovi items

Un nuovo item può essere aggiunto tramite:

- una definizione in `items.json`;
- uno sprite associato al suo `ResourceId`;
- un'interazione che lo assegna al player.

`ItemDefinition` contiene i dati condivisi, mentre ogni `ItemInstance` conserva il proprio `InstanceId`.

Due oggetti dello stesso tipo possono quindi utilizzare la stessa definizione senza perdere la propria identità runtime.

Un oggetto utilizzabile richiederebbe anche un comportamento associato e un comando applicativo attraverso il quale il player possa attivarlo.

## Nuove condizioni ed effetti

Il sistema delle interazioni è basato sulla composizione, una nuova `Interaction` è facilmente componibile facendo uso dell'`InteractionBuilder`

Per introdurre una nuova condizione è sufficiente implementare `Condition`; per una nuova conseguenza si implementa `Effect`.

`StandardInteractionSystem` continua a:

1. valutare tutte le condizioni;
2. selezionare l'interazione valida;
3. applicare gli effetti in ordine.

Il sistema non deve essere modificato per conoscere i nuovi tipi concreti.

Le interazioni vengono attualmente registrate in `InteractionLibrary`.

## Nuove implementazioni per sistemi già esistenti

Tutti i sistemi e state managers sono rappresentati con delle astrazioni, per cui è comunque sempre possibile estendere agevolmente i loro comportamenti. Se prediamo come esempio MovementSystem, in futuro potrebbe avere nuove implementazioni, con funzionalità diverse/nuove ad esempio:

- movimento diagonale;
- regole di collisione differenti per npc particolari.

La nuova implementazione continuerebbe a operare sul contratto `WorldMap` e sui dati contenuti in `MovementCommand`.

## Sistemi nuovi

Si potrebbero potenzialmente aggiungere in modo abbastanza agevole nuovi sistemi, questo grazie alla forte modularità del progett, ad esempio un potenzialmente sistema di combattimento:

La sua introduzione potrebbe utilizzare capability dedicate, ad esempio per rappresentare entità in grado di attaccare o ricevere danno, insieme a un `CombatSystem` responsabile delle regole.

`GameEngine` coordinerebbe il nuovo sistema nello stesso modo in cui coordina movimento e interazioni.

## Nuovi formati di salvataggio

`GameSaveRepository` separa il caso d'uso dal formato utilizzato.

Una nuova implementazione potrebbe salvare lo stesso `GameSaveDTO` tramite XML, database o altri formati.

La nuova implementazione verrebbe selezionata nella factory senza modificare `StandardGameSaveService`.

Se cambiasse anche la struttura dei dati persistiti, sarebbe necessario introdurre DTO o mapper adeguati al nuovo contratto.

## Nuove interfacce utente

Il model, i sistemi e i servizi applicativi non dipendono da JavaFX.

Una nuova interfaccia grafica potrebbe riutilizzare:

* il package `model` ;
* il package`bootstrap` e le implementazioni `gson`;
* il package `applcation`;
* `GameController`.