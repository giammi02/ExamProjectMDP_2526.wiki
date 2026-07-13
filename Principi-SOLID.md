I principi SOLID sono stati utilizzati ampiamente come criteri di progettazione. Si è provato tuttavia a non renderli meccaniche regole da applicare, ma ad utilizzarli con senso critico.

## Single Responsibility Principle

Il principio di singola responsabilità è rispettato attraverso la separazione dei principali sistemi di gioco. Gestori di movimento, interazioni, dialoghi, gestione dei mondi, salvataggio e rendering sono affidati a componenti differenti.

Allo stesso modoi i concetti "minimi" di dominio sono tutti divisi e hanno responsabilità univoche. Items, dialoghi, celle...

Anche la persistenza distingue coordinamento, mapping e accesso al file tramite `GameSaveService`, `GameSaveMapper` e `GameSaveRepository`.

Le classi con responsabilità più ampie sono `GameViewController` e `StandardWorldsBuilder`. Entrambe svolgono soprattutto un ruolo di coordinamento, quindi le loro operazioni rimangono concettualmente coese; potrebbero però diventare difficili da mantenere se aumentassero funzionalità e flussi gestiti, in tal caso in futuro andrebbero divise in più classi.

L'ottemperanza a questo principio è osservabile meglio nella sezione [[Responsabilità delle Classi](Responsabilita-delle-Classi)]

## Open/Closed Principle

Il principio Open/Closed è applicato in tutto il progetto, e in modo più evidente nei sistemi basati su composizione e contratti.

Le `Interaction` ad esempio, lavora attraverso `Condition` ed `Effect` senza conoscere le implementazioni concrete contenute nelle interazioni. Anche `StandardGameEngine` utilizza i contratti dei sistemi ricevuti tramite costruttore.

Lo stesso principio viene applicato a sistemi come:

- `MovementSystem`;
- `DialogueLineResolver`;
- `GameSaveRepository`;
- `GameConfigLoader`;
- `CellsGrid`;
- `EntityMap`.

Le classi che coordinano questi componenti lavorano quindi con i relativi contratti anziché con una sola implementazione possibile, rendendo l'estensione futura più semplice.

## Liskov Substitution Principle

Le implementazioni mantengono il significato stabilito dalle rispettive interfacce:

Ad esempio:

* `StandardMovementSystem` rispetta il contratto di `MovementSystem`;
* `FixedSizeInventory` applica le operazioni definite da `Inventory`;
* `StandardRegistry` garantisce il comportamento previsto da `Registry`;
* `GsonGameSaveRepository` implementa le operazioni di `GameSaveRepository`;
* gli state manager concreti rispettano i relativi contratti.

Le capability riducono inoltre il rischio di gerarchie scorrette: un'entità implementa soltanto i comportamenti che possiede realmente.

## Interface Segregation Principle

Le interfacce sono generalmente piccole e orientate a una singola capacità.

Ad esempio le entità possono implementare separatamente:

- `Named`, per possedere un nome;
- `Directionable`, per possedere un orientamento;
- `Interactable`, per esporre interazioni;
- `HasInventory`, per possedere un inventario.

In questo modo `Player`, `NPC` e `PortalEntity` dipendono soltanto dalle operazioni pertinenti al proprio ruolo.

Anche i contratti applicativi espongono API contenute. `Effect`, `Condition`, `MovementSystem`, `DialogueLineResolver` e `GameSaveService`, ad esempio, richiedono ai propri utilizzatori soltanto le operazioni necessarie.

## Dependency Inversion Principle

I componenti di alto livello e di basso livello dipendono dalle astrazioni. Esempi concreti sono:

`StandardGameEngine` dipende da:

* `MovementSystem`;
* `InteractionSystem`;
* `DialogueLineResolver`;
* `GameContext`, il quale contiene tutte astrazioni, eccetto il Player.

* `StandardGameSaveService` dipende da `GameSaveMapper` e `GameSaveRepository`, senza conoscere Gson o il percorso del file.

* Anche il bootstrap utilizza contratti come `ConfigCatalogBuilder` e `GameSaveRepository`, mantenendo separata la costruzione del gioco dai dettagli di caricamento.

La scelta delle implementazioni concrete è concentrata in `JavaFxGameApplicationFactory`. Questa classe rappresenta la composition root: costruisce gli oggetti e collega le dipendenze, lasciando gli altri componenti liberi dalla responsabilità di scegliere le proprie implementazioni.