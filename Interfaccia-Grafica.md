L'interfaccia grafica è realizzata con JavaFX 26.0.1. La struttura della schermata è definita tramite FXML, lo stile principale tramite CSS, mentre la mappa viene disegnata dinamicamente su un `Canvas`.

## Struttura della schermata

La schermata principale è definita nel file `game-view.fxml`, costruito con Scene Builder, ed è organizzata nel seguente modo:

```text
BorderPane
├── center: StackPane gameArea
│   ├── Canvas mapCanvas
│   ├── VBox dialoguePane
│   ├── VBox inventoryOverlay
│   │   └── TilePane inventoryPane
│   └── Label interactHintLabel
└── right: BorderPane commandPanel
    ├── top: VBox legendPane
    └── bottom: VBox savePane
```

Il `BorderPane` divide l'area di gioco dal pannello laterale.

Lo `StackPane` centrale permette di sovrapporre alla mappa:

- pannello dei dialoghi;
- inventario;
- indicatore di interazione.

Il pannello laterale mostra invece la legenda dei comandi e il pulsante di salvataggio con una grafica minimale.

## Organizzazione del rendering

Il rendering è suddiviso tra componenti specializzati:

- `GameRenderer` coordina l'aggiornamento complessivo;
- `MapRenderer` disegna mappa ed entità;
- `InventoryRenderer` rappresenta gli slot dell'inventario;
- `DialogueView` aggiorna il pannello dei dialoghi;
- `SpriteCatalog` carica e mantiene in cache gli sprite.

`GameRenderer` legge dal `GameContext` il mondo corrente e l'inventario del player, delegandone la rappresentazione ai renderer specifici.

`DialogueView` viene aggiornata separatamente quando il dialogo avanza, perché riceve una `ResolvedDialogueLine` già pronta per essere mostrata.

## Rendering della mappa

`MapRenderer` utilizza il `GraphicsContext` del `Canvas`.

Ogni aggiornamento segue questi passaggi:

1. recupera la posizione del player nella mappa corrente;
2. pulisce il canvas;
3. calcola il numero di righe e colonne visibili;
4. disegna le celle comprese nel viewport;
5. disegna le entità presenti nel mondo corrente.

## Adattamento alla finestra

Le dimensioni del `Canvas` sono collegate a quelle dello `StackPane` centrale:

```java
mapCanvas.widthProperty().bind(gameArea.widthProperty());
mapCanvas.heightProperty().bind(gameArea.heightProperty());
```

Quando larghezza o altezza cambiano, un listener richiede un nuovo rendering.

La scena viene aperta inizialmente con dimensioni `900 × 600`, ma il contenuto della mappa si adatta al ridimensionamento della finestra.


## Inventario

L'inventario viene mostrato come overlay all'interno dell'area di gioco.

`InventoryRenderer` legge gli slot del model e crea per ciascuno una rappresentazione di dimensione stabile. Se uno slot contiene un oggetto, viene mostrato il relativo sprite; se lo sprite dovesse non essere disponibile, viene utilizzato il nome dell'oggetto.

Il `TilePane` organizza automaticamente gli slot, mentre la visibilità dell'overlay viene controllata attraverso `GameController`.

## Dialoghi

Il pannello dei dialoghi viene visualizzato nella parte inferiore dell'area di gioco.

La ricerca dello speaker e la sostituzione delle variabili non vengono eseguite dalla view, ma da `DialogueLineResolver`.

Quando non è presente una nuova battuta, il pannello viene nascosto.

## Indicatore di interazione

L'indicatore `[E] Interagisci` viene mostrato soltanto quando davanti al player è presente un'entità che implementa `Interactable`.

`GameViewController` ottiene questa informazione tramite `GameController.canInteract()`, senza duplicare nella view la ricerca dell'entità o le regole di interazione.

## FXML e CSS

Il file FXML descrive la gerarchia e il posizionamento dei componenti. Il foglio `game-view.css` definisce lo stile di:

- pannello dei dialoghi;
- nome dello speaker;
- testo delle battute;
- indicatore di interazione.

Questa separazione permette di modificare l'aspetto della schermata senza intervenire sulla logica del controller o sui sistemi del gioco.

## Separazione dal gameplay

Le classi della view leggono lo stato necessario alla rappresentazione, ma non modificano direttamente le regole del model.