# ECHOES: The Anomaly Hunter - Documentazione di Progetto

Questa Wiki documenta l'architettura, le scelte progettuali e le funzionalità del GDR "ECHOES", sviluppato per l'esame di Metodologie di Programmazione (AA 2025/26).

## 1. Funzionalità Implementate
L'applicazione offre un'esperienza GDR completa con le seguenti funzionalità:
* **Esplorazione e Interazione**: Navigazione in "Settori" (stanze) contenenti minacce (Anomalie) e oggetti collezionabili.
* **Sistema di Combattimento Tattico a Turni**: Gestito da un manager dedicato, con calcolo dei danni, contrattacchi e gestione dinamica dei Punti Vita (HP) ed Energia.
* **Sistema di Inventario e Looting**: Raccolta di oggetti dai settori esplorati e loro utilizzo sul personaggio.
* **Interfaccia Grafica (GUI)**: Un'interfaccia JavaFX reattiva che espone le scelte tramite pulsanti, rendendo l'esperienza utente fluida.
* **Persistenza dei Dati**: Salvataggio e caricamento dello stato del giocatore tramite serializzazione in formato JSON.

---

## 2. Architettura, Classi e Responsabilità Individuate
Il progetto si fonda sul pattern architetturale **MVC (Model-View-Controller)** per separare nettamente le logiche. Ogni classe è stata progettata nel rispetto del **Single Responsibility Principle (SRP)**.

### Interfacce Sviluppate
Applicando l'**Interface Segregation Principle (ISP)**, le abilità delle entità sono state separate in interfacce atomiche:
* `GameEntity`: Identifica un'entità di gioco dotata di nome e descrizione.
* `Damageable`: Assegnata a chi può subire danni e curarsi (gestione degli HP).
* `Attacker`: Assegnata a chi possiede statistiche offensive e può infliggere danni.
* `UsableItem`: Definisce il pattern Strategy per gli oggetti consumabili.
* `GameView`: Astrae la responsabilità dell'Input/Output dell'utente.
* `SaveRepository`: Astrae la responsabilità di salvare e caricare i dati.

### Classi Sviluppate (Model)
* `AbstractCombatant`: Classe astratta. **Responsabilità:** Mantenere e gestire unicamente le statistiche vitali e offensive (HP, AttackPower) di chi combatte, evitando duplicazione di codice.
* `Hunter`: Estensione per il giocatore. **Responsabilità:** Gestire le peculiarità del personaggio (Punti Energia) e possedere l'inventario.
* `Anomaly`: Estensione per i nemici. **Responsabilità:** Mantenere i dettagli specifici della minaccia (Threat Level).
* `Inventory`: **Responsabilità:** Memorizzare, aggiungere e rimuovere in sicurezza gli oggetti posseduti dal giocatore (Composizione su Ereditarietà).
* `Sector`: **Responsabilità:** Mantenere lo stato dell'area (presenza del nemico e loot disponibile). Non conosce nulla delle regole di combattimento.
* `CombatManager`: **Responsabilità:** Risolvere le interazioni offensive tra due entità (`Attacker` e `Damageable`), calcolando i danni e aggiornando gli HP.
* `Medkit`: Implementazione di `UsableItem`. **Responsabilità:** Definire la specifica logica di cura quando l'oggetto viene usato.

### Classi Sviluppate (View e Controller)
* `GameController`: **Responsabilità:** Funge da collante. Riceve le richieste, interroga il `Sector`, gestisce il looting verso l'`Inventory` e invoca il `CombatManager`.
* `GUIView`: **Responsabilità:** Gestire il disegno dei componenti grafici JavaFX e intercettare i click dell'utente, sincronizzandoli con il thread principale.
* `CLIView`: (Mantenuta per estendibilità testuale). **Responsabilità:** Gestire l'I/O tramite console.
* `JavaFXApp` / `Main`: **Responsabilità:** Composition Root. Inizializzano i componenti, li collegano e avviano il Game Loop.

---

## 3. Organizzazione dei Dati e Persistenza
Per garantire la persistenza dei dati isolando il core del gioco, è stato implementato il **Repository Pattern**.

* **Data Transfer Object (DTO)**: I dati vivi del gioco non vengono salvati direttamente. È stata creata la classe `GameState`, che ha la singola responsabilità di "fotografare" e raggruppare i dati da persistere (es. lo stato dell'Hunter).
* **Serializzazione**: La persistenza concreta è garantita dalla classe `JsonSaveRepository`, che implementa l'interfaccia `SaveRepository`. Questa classe sfrutta la libreria esterna **Gson** per tradurre in formato JSON il `GameState` e salvarlo su file locale (`savegame.json`).

---

## 4. Estendibilità e Integrazione di Nuove Funzionalità
L'infrastruttura del software è stata concepita rispettando l'**Open/Closed Principle (OCP)** e il **Dependency Inversion Principle (DIP)** per facilitare l'aggiunta di funzionalità in release future:

* **Nuove tipologie di Oggetti**: Grazie al Pattern Strategy (`UsableItem`), è possibile implementare nuove classi (es. `EnergyPotion`, `Grenade`) contenenti la propria logica nel metodo `use()`. Il resto del codice funzionerà automaticamente senza modifiche.
* **Nuovi Nemici**: Basterà creare nuove classi che estendono `AbstractCombatant` o implementano interfacce personalizzate.
* **Nuove meccaniche di Combattimento**: Le formule per danni critici, schivate o resistenze elementali possono essere integrate estendendo o modificando unicamente la classe esterna `CombatManager`, senza inquinare il codice delle entità (`Hunter` o `Anomaly`).
* **Integrazione di Nuove Piattaforme**: L'interfaccia `GameView` assicura che il Controller non sappia nulla di come avvenga il rendering. Si potrebbero sviluppare una `AndroidView` o una `WebView` senza dover toccare il Model o il Controller.
* **Supporto Database**: Creando una classe `SqlSaveRepository` che implementa `SaveRepository`, si può migrare il salvataggio da file JSON a un Database Relazionale, semplicemente iniettando la nuova classe nel `Main`.

---

## 5. Dichiarazione di uso di strumenti di AI e scopo
Nella realizzazione di questo progetto sono stati utilizzati strumenti di Intelligenza Artificiale (LLM - Large Language Models) come supporto didattico e architetturale, nel rispetto delle metodologie di sviluppo software:
* **Brainstorming Architetturale**: Utilizzo per il confronto sulle migliori pratiche di applicazione dei pattern architetturali (MVC) e design pattern (Strategy, Repository) in relazione ai requisiti del progetto.
* **Configurazione Ambiente**: Supporto nella stesura corretta del file `build.gradle` per assicurare la perfetta integrazione tra il building di JavaFX e l'esecuzione tramite i due task richiesti dal docente (`./gradlew build` e `./gradlew run`).
* **Stile e Sintassi**: Supporto per la formattazione rigorosa della documentazione Javadoc in lingua inglese, garantendo la coerenza dello stile del codice in tutti i package.
Le decisioni progettuali, l'identificazione delle responsabilità, l'organizzazione logica e le fasi di testing JUnit sono state interamente guidate e supervisionate dallo studente.