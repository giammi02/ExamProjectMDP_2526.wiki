Durante lo sviluppo alcuni problemi sono emersi gradualmente, soprattutto quando nuove funzionalità hanno messo in evidenza accoppiamenti o responsabilità poco chiare.

Per questa sezione ho scelto tre problemi progettuali significativi e il percorso seguito per risolverli.

## Identità statica e identità runtime

### Problema

Inizialmente non avevo chiaro come distinguere la tipologia di una risorsa dalla sua specifica istanza runtime.

Due oggetti dello stesso tipo devono poter condividere configurazione, nome e sprite, ma devono comunque essere considerati oggetti differenti durante una partita.

Utilizzare un solo identificatore avrebbe reso ambigui casi come:

- due istanze dello stesso item;
- salvataggio e ripristino degli oggetti;
- riconoscimento dello sprite corretto;
- collegamento tra oggetto runtime e configurazione JSON.

È stata valutata anche l'introduzione di una `Definition` separata per ogni categoria del dominio. Questa soluzione avrebbe però duplicato molti dati nel momento di introduzione dei DTO. Inoltre per le entity era stato introdotto un complicato sistema di definition correlate alle entity con generics (verificale dalla storia dei commit), ma questo sistema seppure presentasse dei vantaggi era troppo complicato.

### Soluzione

Sono stati distinti due value object:

- `ResourceId`, che identifica una risorsa o tipologia condivisa;
- `InstanceId`, che identifica una specifica istanza runtime.

Ad esempio, più oggetti possono condividere il `ResourceId` `neptune_rock`, ma possedere `InstanceId` differenti.

Per gli item è stata mantenuta una `ItemDefinition`, per semplcità. Per entità e mondi, invece, è stata evitata una gerarchia completa di definition: i DTO vengono utilizzati durante il bootstrap per costruire direttamente gli oggetti runtime.

I registry delle configurazioni rimangono quindi confinati alla fase di costruzione, evitando continui lookup durante il gameplay.

### Risultato

La soluzione mantiene chiara la differenza tra contenuto statico e stato runtime senza introdurre un layer di definition per ogni categoria.

Il salvataggio conserva entrambi gli identificatori:

- `ResourceId` per recuperare la configurazione corretta;
- `InstanceId` per preservare l'identità dell'oggetto runtime.

## Responsabilità della posizione delle entità

### Problema

Durante la progettazione è stato necessario stabilire se la posizione dovesse appartenere a `Entity` oppure al mondo.

Inserire una `Position` direttamente nell'entità sarebbe stato semplice, ma la posizione ha significato soltanto rispetto a una specifica mappa. La stessa entità può inoltre essere trasferita da un mondo a un altro tramite un portale.

Se posizione ed entità fossero state mantenute sia dall'oggetto sia dalla mappa, sarebbero potute esistere due fonti di verità, il che avrebbe potuto generare incoerenza. Il discorso è diverso per il facing, che viene mantenuto anche nel trasferimento da mondo a mondo.

Anche la prima versione di `StandardMovementSystem` era legata a una specifica `WorldMap` ricevuta nel costruttore, rendendo il sistema meno adatto a operare su più mondi.

### Soluzione

La posizione è stata assegnata alla responsabilità di `WorldMap`.

La relazione viene mantenuta dalla `EntityMap` interna:

```text
Entity ↔ Position
```

L'implementazione `SingleEntityMap` utilizza una `BiMap`, permettendo di recuperare in modo efficiente:

- l'entità presente in una posizione;
- la posizione associata a un'entità.

`Entity` conserva soltanto `InstanceId` e `ResourceId`.

Anche `StandardMovementSystem` è stato reso indipendente da una mappa specifica. Il metodo riceve la `WorldMap` corrente insieme a un `MovementCommand`:

```java
boolean tryMove(WorldMap world, MovementCommand command);
```

Il trasferimento tra mondi viene invece coordinato da `WorldStateManager`, che rimuove l'entità dalla mappa sorgente e la colloca in quella di destinazione.

### Risultato

La mappa è l'unica fonte della posizione delle entità.

## Accoppiamento tra interazioni e storia

### Problema

Un'`Interaction` rappresenta una sequenza di `Effect`, eventualmente eseguibile soltanto quando determinate condizioni sono soddisfatte.

Nella prima versione, `Interactable` collegava direttamente ogni interazione a uno `StoryStep`. In forma semplificata, il contratto era simile al seguente:

```java
public interface Interactable {
    Map<InteractionId, StoryStep> interactions();
}
```

Questa struttura obbligava tutte le entità interagibili a conoscere la progressione narrativa.

Anche un oggetto non collegato alla storia avrebbe dovuto:

- possedere una mappa verso gli step narrativi;
- utilizzare valori artificiali;
- dipendere da concetti che non appartenevano alla sua responsabilità.

### Primo tentativo

Inizialmente è stato introdotto un oggetto intermedio che nascondesse la relazione tra interazione e stato della storia.

Questo intervento rendeva meno visibile la dipendenza, ma non la eliminava: la selezione dell'interazione continuava a essere basata strutturalmente sulla storia.

Il problema è diventato evidente con l'introduzione di `PortalEntity`. Un portale è interagibile, ma la sua interazione di cambio mondo non deve necessariamente dipendere dalla progressione narrativa.

### Soluzione finale

La responsabilità è stata divisa tra tre concetti:

```java
public interface Interactable {
    Set<Interaction> interactions();
}
```

Un'entità `Interactable` dichiara soltanto quali interazioni mette a disposizione.

Ogni `Interaction` contiene invece:

```java
public record Interaction(
        ResourceId id,
        List<Effect> effects,
        Set<Condition> conditions) {
}
```

Le eventuali dipendenze dalla storia sono rappresentate tramite una specifica implementazione di `Condition`: `StoryStepCondition`.

La selezione viene effettuata esternamente da `StandardInteractionSystem`, che:

1. recupera le interazioni dell'entità;
2. valuta le condizioni nel `GameContext`;
3. seleziona l'unica interazione applicabile;
4. esegue gli effetti in ordine.

Un portale può quindi esporre un'interazione priva di condizioni narrative, mentre un NPC può offrire interazioni differenti in base allo stato della storia.

Gli identificatori presenti nelle configurazioni degli NPC vengono risolti durante il bootstrap. A runtime, l'entità conserva direttamente un insieme di `Interaction`, senza effettuare lookup continui.

### Risultato

`Interactable` non dipende più da `StoryStep` e non decide quale interazione debba essere eseguita.

La storia è diventata una possibile condizione, non una caratteristica obbligatoria di ogni interazione. La soluzione ottenuta è più semplice e allo stesso tempo molto più estendibile.