
# Architettura del progetto

## Struttura generale
Il progetto è organizzato cercando di separare la logica del gioco dalla parte grafica e dal salvataggio, seguendo i principi della programmazione orientata agli oggetti e una buona separazione delle responsabilità

Le macro-aree sono:
* model, che contiene le classi legate alle regole del gioco 
* service, che contiene la logica della partita e del combattimento
* persistence, che contiene il salvataggio e il caricamento in XML
* ui, che contiene le classi dell'interfaccia JavaFX e della visualizzazione
* app, che contiene le classi di avvio

Seguendo questa scelta, la parte grafica non contiene direttamente le regole del gioco, ma si appoggia alla logica già scritta e testata. Il codice risulta più ordinato e più semplice da modificare

## Package principale
Il package principale del progetto è it.unicam.cs.mpgc.rpg130680. Tutti i sotto-package che seguono si trovano al suo interno

## Package MODEL
Il package `model` contiene tutta la parte logica del gioco legata agli elementi che lo compongono ed è diviso in tre sotto-package

### model.entity
Contiene i personaggi: il giocatore, i nemici e gli ostaggi. Hanno in comune i punti vita e lo stato di vita, che sono definiti una volta sola in una classe astratta

### model.item
Contiene gli oggetti del gioco: le armi, che infliggono danno e hanno munizioni limitate, e i consumabili, che hanno un effetto quando vengono usati. Contiene anche la classe che gestisce gli oggetti portati dal soldato

### model.map
Contiene l'ambiente di gioco: le stanze e la mappa che le raccoglie in ordine. Ogni stanza ha un nome, una descrizione, gli oggetti a terra, gli ostaggi e al massimo un nemico.

## Package SERVICE
Il package service contiene la logica che fa funzionare il gioco. Qui ci sono la partita, che coordina soldato, mappa e stanza corrente; il combattimento, che calcola gli attacchi; e la costruzione della mappa iniziale con le cinque stanze. Contiene anche i tipi che descrivono lo stato del gioco: il risultato di un turno e lo stato della partita


## Package PERSISTENCE
Il package persistence contiene la parte relativa al salvataggio e al caricamento della partita in formato XML. È diviso in un'interfaccia, che dice cosa significa salvare e caricare, e nelle classi concrete che lo fanno con XML. Il resto del gioco conosce solo l'interfaccia

## Package UI
Il package ui contiene la parte relativa all'interfaccia grafica di JavaFX. Comprende:
* il controller, che è l'unico punto di contatto tra l'interfaccia e il gioco;
* la schermata di gioco, che assembla la finestra;
* la scena in tempo reale, che gestisce movimento, mira, proiettili, porte e animazioni;
* un'interfaccia delle azioni, che raggruppa quello che la scena può chiedere al gioco.

### ui.grafica
Contiene i disegni fatti con le forme di JavaFX: gli sprite di personaggi, armi e consumabili, gli sfondi delle stanze e la barra della vita

## Package APP
Contiene le classi che avviano il gioco e collegano tra loro le varie parti

## Classi principali

### Main e RpgApplication
Main è il punto di ingresso dell'applicazione e si occupa di avviare JavaFX. `RpgApplication` crea la partita, il combattimento, il repository XML e il controller, li collega alla schermata e mostra la finestra

### Personaggio
Classe astratta che rappresenta un personaggio generico. Gestisce i punti vita, il danno subito e lo stato di vita

### Soldato
Rappresenta il giocatore. Tiene le armi e i consumabili raccolti, sa quale arma è equipaggiata e sa usare un consumabile

### Nemico
Rappresenta un avversario con la sua arma. Può essere stordito dalla granata flash o accecato dalla granata fumogena

### Ostaggio
Rappresenta una persona da salvare e ricorda se è già stata liberata

### Arma
Rappresenta un'arma con danno, precisione e munizioni. Consuma una munizione a ogni sparo e dice se può ancora sparare

### Consumabile
Rappresenta un oggetto che si usa una volta sola. Ogni tipo definisce il proprio effetto: il kit medico cura il soldato, la granata flash stordisce il nemico e la fumogena ne riduce la precisione. Un consumabile dice anche se per essere usato ha bisogno di un nemico

### Stanza e Mappa
`Stanza` contiene gli oggetti, gli ostaggi e l'eventuale nemico di un ambiente. Mappa raccoglie le stanze in ordine e controlla che gli indici richiesti siano validi

### Partita
È il centro del gioco. Conosce il soldato, la mappa e la stanza corrente, e offre le azioni del giocatore: sparare, raccogliere un oggetto, liberare un ostaggio, usare un consumabile e attraversare la porta. Calcola anche lo stato della partita

### Combattimento
Calcola gli attacchi tra soldato e nemico: se il colpo va a segno, quanto danno fa e come lo stordimento o la fumogena modificano il risultato

### MappaIniziale
Costruisce le cinque stanze con i loro oggetti, il loro nemico e gli ostaggi, compreso il boss della prigione

### SalvataggioRepository e XmlSalvataggioRepository
L'interfaccia dice che una partita si può salvare e caricare; l'implementazione XML lo fa scrivendo il documento con DOM e leggendolo con XPath. LettoreXml nasconde le chiamate XPath e ConvertitoreConsumabile traduce il tipo di consumabile scritto nel file nell'oggetto giusto

### PartitaController
Riceve le azioni dell'utente, le gira a Partita e restituisce un messaggio da mostrare. Non usa JavaFX, quindi si può testare senza aprire la finestra

### SchermataGioco
Costruisce la finestra con la scena al centro, il pannello a destra, il registro in basso e i messaggi di inizio e di fine partita. Si aggiorna ogni volta che lo stato del gioco cambia

### ScenaAzione
Gestisce la parte in tempo reale: il movimento del soldato, la mira, i proiettili, il nemico che spara, le porte, gli oggetti da raccogliere e le animazioni. Per eseguire le azioni usa solo l'interfaccia AzioniScena

### Sprite, SfondoStanza, BarraVita
Disegnano con le forme di JavaFX i personaggi, gli oggetti, gli sfondi delle stanze e la barra della vita

## Considerazioni finali
Le responsabilità sono state distribuite tra più classi per evitare classi troppo grandi e difficili da mantenere. La scelta principale del progetto è stata mantenere separate le regole del gioco, la grafica e il salvataggio.
Questo ha permesso di scrivere test automatici per quasi tutta la logica e di cambiare l'interfaccia, da un gioco a turni a uno in tempo reale, senza riscrivere le regole
