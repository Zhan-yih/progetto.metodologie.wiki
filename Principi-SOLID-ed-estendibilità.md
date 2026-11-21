# Principi SOLID ed estendibilità

## Introduzione
Durante lo sviluppo si è cercato di seguire i principi SOLID per ottenere un codice ordinato e facile da estendere. La scelta principale è stata separare le regole del gioco dalla grafica e dal salvataggio

## Single Responsibility Principle 
Ogni classe ha un solo compito: Partita coordina il gioco, Combattimento calcola gli attacchi, XmlSalvataggioRepository gestisce l'XML, PartitaController collega interfaccia e gioco, ScenaAzione gestisce la scena

## Open Closed Principle 
Il gioco è aperto alle estensioni ma chiuso alle modifiche: un nuovo consumabile si aggiunge con una nuova sottoclasse di Consumabile, senza cambiare Partita. Armi, nemici e stanze sono dati in MappaIniziale

## Liskov Substitution Principle
Soldato, Nemico e Ostaggio possono essere usati come Personaggio senza alterare il comportamento del programma

## Interface Segregation Principle 
Le interfacce sono piccole e mirate: SalvataggioRepository ha solo salva e carica, e AzioniScena contiene solo le azioni che la scena può chiedere

## Dependency Inversion Principle 
Il gioco dipende da astrazioni: Combattimento riceve la fonte del caso come IntSupplier, l'interfaccia grafica usa SalvataggioRepository, e la scena usa AzioniScena. Le classi concrete vengono collegate solo in RpgApplication.

## Come estendere il gioco
* Nuova arma, nemico o stanza: si aggiungono in MappaIniziale
* Nuovo consumabile: una nuova sottoclasse di Consumabile, un caso in ConvertitoreConsumabile per il salvataggio e lo sprite
* Altro tipo di salvataggio: una nuova classe che implementa SalvataggioRepository e una riga da cambiare in RpgApplication.
* Altra interfaccia: si riusano Partita e PartitaController, perché il dominio non dipende da JavaFX


