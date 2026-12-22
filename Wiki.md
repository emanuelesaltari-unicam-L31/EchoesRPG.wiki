# ECHOES: The Anomaly Hunter — Documentazione di Progetto

Documentazione tecnica e architetturale del GDR a turni **"ECHOES: The Anomaly Hunter"**, sviluppato per l'esame di **Metodologie di Programmazione (AA 2025/26)** — Università di Camerino.

**Studente:** Emanuele Saltari — **Matricola:** `123061`

---

## Indice

1. [Funzionalità Implementate](#1-funzionalità-implementate)
2. [Architettura MVC e Flusso dei Dati](#2-architettura-mvc-e-flusso-dei-dati)
3. [Catalogo di Interfacce e Classi](#3-catalogo-di-interfacce-e-classi)
   - [3.1 Interfacce e Contratti](#31-interfacce-e-contratti)
   - [3.2 Model — Gestione Sessione](#32-model--gestione-sessione)
   - [3.3 Model — Entità di Dominio](#33-model--entità-di-dominio)
   - [3.4 Model — Persistenza](#34-model--persistenza)
   - [3.5 Controller](#35-controller)
   - [3.6 View](#36-view)
   - [3.7 Entry Point (Composition Root)](#37-entry-point-composition-root)
4. [Organizzazione dei Dati e Persistenza](#4-organizzazione-dei-dati-e-persistenza)
5. [Estendibilità e Principi SOLID](#5-estendibilità-e-principi-solid)
6. [Portabilità, Build System e Testing Automatizzato](#6-portabilità-build-system-e-testing-automatizzato)
7. [Dichiarazione di uso di strumenti di AI](#7-dichiarazione-di-uso-di-strumenti-di-ai)

---

## 1. Funzionalità Implementate

| Area Funzionale | Descrizione |
| :--- | :--- |
| **Esplorazione di Settori** | Navigazione e ispezione di *Settori* contenenti minacce ostili (*Anomalie*) e oggetti raccoglibili (*Loot*). |
| **Combattimento Tattico a Turni** | Risoluzione dei turni tramite `CombatManager`, con attacco del giocatore, contrattacco automatico dell'Anomalia se sopravvive, aggiornamento dinamico di HP/Energia e transizione allo stato di sconfitta. |
| **Inventario e Looting** | Raccolta degli oggetti dal settore corrente verso l'`Inventory` del giocatore e utilizzo consumabile (es. `Medkit`) con rimozione automatica dopo l'uso. |
| **Interfaccia Grafica (`GUIView`)** | Applicazione JavaFX *event-driven* con HUD in tempo reale (HP, barra vita, Energia, Settore, stato minaccia), console log sci-fi, pannello Inventario interattivo e barra azioni dinamica in base a `GameStatus`. |
| **Interfaccia Console (`CLIView`)** | Interfaccia testuale completamente intercambiabile che condivide lo stesso `GameModel` e lo stesso `GameController`. |
| **Salvataggio e Caricamento JSON** | Persistenza completa della sessione (`Hunter`, inventario con oggetti polimorfici e `Sector` corrente) su file `savegame.json` con fallback sicuro in caso di file assente o non valido. |

---

## 2. Architettura MVC e Flusso dei Dati

Il progetto implementa il pattern architetturale **Model-View-Controller (MVC)** integrato con il pattern **Observer**, mantenendo dipendenze unidirezionali pulite e rispettando i principi **SOLID**.

```mermaid
flowchart TD
    User["Utente"] --> View["View (GUIView / CLIView)"]
    View -->|"Invoca azioni (Controller)"| Ctrl["Controller (GameController)"]
    Ctrl <-->|"Salva / Carica (GameState)"| Repo["SaveRepository (model.persistence)"]
    Ctrl -->|"Operazioni di dominio"| Model["Model (GameModel + Entità)"]
    Model -->|"Notifiche Observer (GameModelListener)"| View
```

### Panoramica dei Layer

| Layer | Package | Dipende da | Ruolo Architetturale |
| :--- | :--- | :--- | :--- |
| **Model** | `model`, `model.*` | *Nessun altro layer* | *Single Source of Truth*: mantiene stato, entità, regole di dominio, persistenza e notifica gli osservatori. |
| **View** | `view` | `model` (sola lettura), `controller` (interfaccia) | Osserva il `GameModel`, aggiorna l'interfaccia utente e inoltra gli intenti dell'utente al `Controller`. |
| **Controller** | `controller` | `model`, `view` (interfaccia) | Collega la triade MVC, traduce gli input utente in comandi sul `GameModel` e coordina `SaveRepository`. |
| **Bootstrap** | *(package root)* | `model`, `view`, `controller` | *Composition Root* (`Main`, `JavaFXApp`): istanzia, collega i componenti e avvia `controller.startGame()`. |

---

## 3. Catalogo di Interfacce e Classi

Package base: `it.unicam.cs.mpgc.rpg123061`

### 3.1 Interfacce e Contratti

Applicando **Interface Segregation Principle (ISP)** e **Dependency Inversion Principle (DIP)**, ogni comportamento è espresso mediante un'interfaccia atomica:

| Interfaccia | Package | Pattern / Principio | Responsabilità |
| :--- | :--- | :--- | :--- |
| `GameEntity` | `model.core` | ISP | Identifica qualsiasi entità di gioco tramite nome e descrizione. |
| `Damageable` | `model.core` | ISP | Definisce gestione salute (`currentHp`, `maxHp`, `takeDamage`, `heal`, `isAlive`). |
| `Attacker` | `model.core` | ISP | Definisce capacità offensiva (`getAttackPower`) separata dalla vulnerabilità ai danni. |
| `UsableItem` | `model.items` | Strategy, OCP | Estende `GameEntity`; definisce l'effetto applicabile a un `AbstractCombatant` tramite `use()`. |
| `GameModelListener` | `model` | Observer, DIP | Contratto per reagire alle mutazioni di stato (`onModelChanged`) e ai log di dominio (`onMessageLogged`). |
| `SaveRepository` | `model.persistence` | Repository, DIP | Astrae le operazioni di salvataggio e caricamento (`save`, `load`) dallo storage concreto. |
| `Controller` | `controller` | MVC, DIP | Espone alle View le azioni invocabili dall'utente disaccoppiandole da `GameController`. |
| `GameView` | `view` | MVC, Observer | Estende `GameModelListener`; definisce il contratto UI (`setController`, `start`, `displayMessage`, `displayError`). |

### 3.2 Model — Gestione Sessione

| Classe / Enum | Package | Tipo | Responsabilità |
| :--- | :--- | :--- | :--- |
| `GameModel` | `model` | Classe (Facade) | Gestisce l'intero stato di gioco (`Hunter`, `Sector`, `CombatManager`, `GameStatus`), esegue le regole di dominio (nuova partita, caricamento stato, esplorazione, combattimento, loot, uso oggetti, fuga) e notifica i `GameModelListener`. |
| `GameStatus` | `model` | Enum | Rappresenta gli stati del ciclo di vita della sessione (`MAIN_MENU`, `EXPLORING`, `GAME_OVER_FLED`, `GAME_OVER_DEFEATED`) usati dalle View per il rendering contestuale. |

### 3.3 Model — Entità di Dominio

| Classe | Package | Gerarchia / Tipo | Responsabilità |
| :--- | :--- | :--- | :--- |
| `AbstractCombatant` | `model.characters` | Classe astratta (`GameEntity`, `Damageable`, `Attacker`) | Gestisce lo stato vitale e le statistiche di base comuni a tutti i combattenti, evitando duplicazione di codice. |
| `Hunter` | `model.characters` | Estende `AbstractCombatant` | Rappresenta il giocatore; gestisce i Punti Energia (`energyPoints`) e incapsula l'`Inventory`. |
| `Anomaly` | `model.characters` | Estende `AbstractCombatant` | Rappresenta un nemico; aggiunge la classificazione del livello di minaccia (`threatLevel`). |
| `CombatManager` | `model.combat` | Classe di servizio | Esegue gli attacchi tra `Attacker` e `Damageable`, calcola il danno, aggiorna gli HP del bersaglio e restituisce il danno inflitto. |
| `Sector` | `model.exploration` | Implementa `GameEntity` | Modella un'area esplorabile contenente un'eventuale `Anomaly` (gestita con `Optional`) e una lista di loot (esposta con copia difensiva). |
| `Inventory` | `model.items` | Classe contenitore | Incapsula la gestione degli oggetti del personaggio (aggiunta, rimozione, lettura tramite copia difensiva), favorendo la composizione sull'ereditarietà. |
| `Medkit` | `model.items` | Implementa `UsableItem` | Implementazione concreta di oggetto curativo che ripristina un quantitativo definito di HP sul bersaglio vivo. |

### 3.4 Model — Persistenza

| Classe | Package | Pattern | Responsabilità |
| :--- | :--- | :--- | :--- |
| `GameState` | `model.persistence` | DTO | Fotografa lo stato serializzabile della partita (`Hunter` + `Sector` corrente), isolando gli oggetti vivi dalla persistenza. |
| `JsonSaveRepository` | `model.persistence` | Repository (`SaveRepository`) | Implementa salvataggio e caricamento su file JSON tramite **Gson** configurato con pretty-printing e supporto polimorfico. |
| `UsableItemTypeAdapter` | `model.persistence` | Adapter (`JsonSerializer`, `JsonDeserializer`) | Gestisce serializzazione e deserializzazione polimorfica delle implementazioni di `UsableItem` dentro inventari e settori. |

### 3.5 Controller

| Classe | Package | Implementa | Responsabilità |
| :--- | :--- | :--- | :--- |
| `GameController` | `controller` | `Controller` | Collega Model e View nel costruttore (binding del controller e registrazione Observer), inoltra le azioni utente al `GameModel` e coordina salvataggio/caricamento con `SaveRepository` gestendo errori I/O e fallback. |

### 3.6 View

| Classe | Package | Implementa | Responsabilità |
| :--- | :--- | :--- | :--- |
| `GUIView` | `view` | `GameView` | Interfaccia grafica JavaFX *event-driven*: costruisce `Stage` e layout (HUD, `ProgressBar`, log, `ListView` inventario, pulsanti dinamici), aggiorna la UI sul JavaFX Application Thread e invoca direttamente i metodi del `Controller`. |
| `CLIView` | `view` | `GameView` | Interfaccia console testuale: osserva `GameModel`, visualizza stato e menu testuali e inoltra le scelte al `Controller` (con `Scanner` iniettabile per il testing). |

### 3.7 Entry Point (Composition Root)

| Classe | Package | Tipo | Responsabilità |
| :--- | :--- | :--- | :--- |
| `JavaFXApp` | *(root)* | Estende `javafx.application.Application` | Avvio in modalità grafica: istanzia `GameModel`, `JsonSaveRepository`, `GUIView` e `GameController` e invoca `controller.startGame()`. |
| `Main` | *(root)* | Entry point console | Avvio in modalità testuale: istanzia `GameModel`, `JsonSaveRepository`, `CLIView` e `GameController` e invoca `controller.startGame()`. |

---

## 4. Organizzazione dei Dati e Persistenza

Il sottosistema di persistenza (`model.persistence`) separa nettamente il modello di dominio dal formato di archiviazione:

1. **Snapshot del Dominio (`GameState`)**: `GameModel.createSnapshot()` produce un DTO contenente il `Hunter` (statistiche e `Inventory`) e il `Sector` corrente (inclusa l'eventuale `Anomaly` danneggiata/sconfitta e il loot rimanente). Al caricamento, `GameModel.loadFromState(GameState)` ripristina la sessione, mantenendo compatibilità retroattiva anche con salvataggi privi di `Sector`.
2. **Persistenza Disaccoppiata (`SaveRepository` / `JsonSaveRepository`)**: `GameController` dipende esclusivamente dall'interfaccia `SaveRepository`, iniettata dal Composition Root. `JsonSaveRepository` traduce il DTO da/verso JSON su `savegame.json` tramite **Gson**.
3. **Polimorfismo in JSON (`UsableItemTypeAdapter`)**: Poiché `Inventory` e `Sector` contengono riferimenti all'interfaccia `UsableItem`, l'adattatore salva un wrapper `{ "type": "<classe>", "data": { ... } }` consentendo a Gson di ricostruire correttamente qualsiasi implementazione concreta (es. `Medkit`) senza errori di istanziazione.

---

## 5. Estendibilità e Principi SOLID

| Scenario di Estensione | Principio / Pattern | Modalità di Integrazione |
| :--- | :--- | :--- |
| **Nuovi oggetti consumabili** (es. `EnergyCell`, `Grenade`) | OCP, Strategy (`UsableItem`) | Implementare `UsableItem` definendo `use()`; compatibilità automatica sia in `GameModel` sia in JSON grazie a `UsableItemTypeAdapter`. |
| **Nuovi nemici o personaggi** | LSP, ISP (`AbstractCombatant`, `Attacker`, `Damageable`) | Estendere `AbstractCombatant` o comporre le interfacce di `model.core` (es. ostacoli distruttibili solo `Damageable`). |
| **Nuove regole di combattimento** (critici, difesa, schivate) | SRP, DIP (`CombatManager`) | Estendere o sostituire `CombatManager` e iniettarlo nel costruttore `GameModel(CombatManager)` senza toccare le entità. |
| **Nuove interfacce utente** (Web, Mobile, 2D) | DIP, MVC, Observer (`GameView`, `Controller`) | Implementare `GameView` osservando `GameModel` e invocando `Controller`, senza modificare Model o Controller. |
| **Nuovi backend di salvataggio** (SQL, Cloud, XML) | DIP, Repository (`SaveRepository`) | Implementare `SaveRepository` e iniettare la nuova classe in `Main` / `JavaFXApp`. |

---

## 6. Portabilità, Build System e Testing Automatizzato

### Indipendenza dalla versione di Java SDK

Il progetto è configurato per compilare ed essere eseguito su qualsiasi sistema operativo (**Windows**, **macOS Intel/Apple Silicon**, **Linux x64/ARM64**) indipendentemente dalla versione del JDK installata localmente:

| Meccanismo Gradle | File Coinvolti | Funzione |
| :--- | :--- | :--- |
| **Gradle Wrapper** | `gradlew`, `gradlew.bat`, `gradle/wrapper/*` | Garantisce Gradle `8.14` senza installazione locale (con `LF` e permesso eseguibile `100755` per macOS/Linux in `.gitattributes`). |
| **Java 17 Toolchain + Foojay Resolver** | `settings.gradle`, `build.gradle`, `gradle.properties` | Impone **JDK 17** e encoding `UTF-8` per compilazione, test ed esecuzione, scaricando automaticamente JDK 17 se assente in locale. |
| **Daemon JVM Auto-Provisioning** | `gradle/gradle-daemon-jvm.properties` | Vincola anche il Gradle Daemon a Java 17 con URL Foojay pre-risolti per tutte le piattaforme, garantendo compatibilità anche con launcher su Java 8 o JDK recenti. |
| **OpenJFX Gradle Plugin** | `build.gradle` | Scarica automaticamente da Maven Central i moduli **JavaFX 17** specifici per sistema operativo e architettura. |

### Comandi Principali

*(Su Windows sostituire `./gradlew` con `.\gradlew.bat`)*

| Comando | Azione |
| :--- | :--- |
| `./gradlew build` | Compila il progetto ed esegue l'intera suite di test JUnit 5 (zero warning di deprecazione). |
| `./gradlew run` | Avvia l'applicazione in modalità grafica JavaFX (`JavaFXApp`). |
| `./gradlew runCli` | Avvia l'applicazione in modalità console (`Main`). |

### Suite di Test Automatizzati (JUnit 5 — 21 Test)

| Suite di Test | Layer | N. Test | Copertura |
| :--- | :--- | :---: | :--- |
| `GameModelTest` | Model | 6 | Stato iniziale, avvio partita, notifiche Observer, combattimento e sconfitta, looting/uso oggetti, fuga. |
| `CombatManagerTest` | Model (`combat`) | 2 | Calcolo riduzione HP e gestione della morte a 0 HP. |
| `SectorTest` | Model (`exploration`) | 2 | Gestione `Optional<Anomaly>` e aggiunta/rimozione loot. |
| `InventoryTest` | Model (`items`) | 3 | Aggiunta oggetti, cura tramite `Medkit` e limite massimo HP. |
| `JsonSaveRepositoryTest` | Model (`persistence`) | 2 | Salvataggio/caricamento JSON di `Hunter`, `Sector` e `UsableItem` polimorfici. |
| `GameControllerTest` | Controller | 5 | Wiring MVC, `startGame`, delega azioni, round-trip salvataggio/caricamento e fallback su errore. |
| `CLIViewTest` | View | 1 | Test end-to-end del ciclo MVC su console con input simulato e verifica salvataggio su disco. |

---

## 7. Dichiarazione di uso di strumenti di AI

Nella realizzazione di questo progetto sono stati utilizzati strumenti di Intelligenza Artificiale (LLM - Large Language Models) come supporto didattico e architetturale, nel rispetto delle metodologie di sviluppo software:

* **Progettazione e Refactoring Architetturale**: Confronto sulle migliori pratiche per strutturare in modo rigoroso il pattern **MVC** con **Observer**, **Strategy** e **Repository**, eliminando accoppiamenti tra UI e logica di dominio.
* **Configurazione Ambiente e Portabilità**: Supporto nella configurazione di Gradle (`build.gradle`, `settings.gradle`, Java Toolchains, Foojay Resolver, Daemon JVM auto-provisioning e integrazione OpenJFX) per garantire portabilità cross-platform tramite `./gradlew build`, `./gradlew run` e `./gradlew runCli`.
* **Documentazione e Testing**: Supporto per la formattazione coerente della documentazione Javadoc in lingua inglese, dell'aggiornamento di `README.md`/Wiki e dell'impostazione delle suite di test JUnit 5.

Le decisioni progettuali, la verifica delle responsabilità delle classi, l'organizzazione logica e la validazione finale del software sono state guidate e supervisionate dallo studente.
