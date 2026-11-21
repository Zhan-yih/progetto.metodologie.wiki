# Funzionalità

## Ambientazione
Breakout è un gioco d'azione in tempo reale ambientato in un complesso nemico diviso in cinque stanze: ingresso, armeria, infermeria, magazzino e prigione. Il giocatore controlla un soldato infiltrato che deve attraversare il complesso, eliminare chi lo difende e liberare gli ostaggi tenuti nella prigione

## Obiettivo del gioco
L'obiettivo è arrivare all'ultima stanza, sconfiggere il boss e liberare tutti e tre gli ostaggi. La partita si vince quando tutte le stanze sono state attraversate e non ci sono più ostaggi da liberare. Si perde se i punti vita del soldato arrivano a zero

## Personaggio principale
Il personaggio è un soldato con una barra della vita, visibile sopra di lui, che mostra i punti vita attuali e massimi. Si muove liberamente nella stanza con **WASD** o con le frecce, e mira con il mouse

## Combattimento
Il combattimento avviene in tempo reale:
* Si spara verso il mouse con il pulsante del mouse oppure tenendo premuto spazio
* Il proiettile parte verso il mouse. Se il nemico si trova sulla linea di tiro, il gioco decide con la precisione dell'arma se il colpo va a segno e quanti danni fa
* Ogni sparo consuma una munizione, anche se non colpisce nessuno. Finite le munizioni lo sparo non parte e nel registro compare il motivo
* Anche il nemico spara: ogni circa due secondi lancia un proiettile verso il soldato. Il proiettile è lento e si può schivare muovendosi
* Sopra il soldato e il nemico c'è una barra della vita con i punti vita

## Armi
Il soldato può raccogliere nelle stanze la pistola e il fucile d'assalto, ognuno con danno, precisione e munizioni diversi. Premendo 1, 2 o 3 si equipaggia la prima, la seconda o la terza arma dell'inventario. Il fucile da cecchino non si può raccogliere: è l'arma del boss della prigione

## Consumabili
I consumabili si usano con i tasti 4, 5 e 6, e ogni uso ha un'animazione:
* Kit medico: ripristina un certo numero di punti vita
* Granata flash: stordisce il nemico, e il suo prossimo attacco va a vuoto
* Granata fumogena: riduce la precisione dei colpi successivi del nemico
* Una granata usata quando in stanza non ci sono nemici viene sprecata

## Nemici
In ogni stanza, tranne l'ingresso, c'è un nemico armato. Nell'ultima stanza si trova il boss, con più punti vita e armato di fucile da cecchino. Finché il nemico è vivo, la porta verso la stanza successiva resta bloccata

## Esplorazione e porte
Le stanze sono collegate in sequenza da una porta sul lato destro:
* è rossa finché in stanza c'è un nemico o ci sono ostaggi da liberare
* diventa verde quando la stanza è libera, e per attraversarla basta camminarci contro
* al passaggio la nuova stanza compare con una breve dissolvenza
* Una volta usciti da una stanza non si può più tornare indietro

## Raccolta degli oggetti
Le armi e i consumabili si raccolgono avvicinandosi e premendo E. Gli oggetti che non vengono raccolti restano nella stanza

## Ostaggi
Nella prigione, dopo aver sconfitto il boss, ci si avvicina a ciascun ostaggio e si preme E. Parte un'animazione di liberazione, con un'onda verde. Solo quando sono stati liberati tutti gli ostaggi la porta finale si apre

## Inventario e registro
A destra c'è l'inventario, con le armi e i consumabili posseduti e il numero del tasto associato a ognuno. L'arma equipaggiata è indicata da un simbolo `>`. In basso c'è il registro, che elenca gli eventi del gioco: colpi, oggetti raccolti, ostaggi liberati e messaggi d'errore

## Salvataggio e caricamento
I pulsanti Salva e Carica scrivono e leggono lo stato della partita in un file XML. Vengono salvati la vita e l'inventario del soldato, le stanze esplorate, la stanza corrente e lo stato di oggetti, ostaggi e nemici. La posizione del soldato dentro la stanza e i proiettili in volo non vengono salvati

## Introduzione e fine partita
All'avvio compare una schermata con il titolo BREAKOUT e lo slogan "Elimina i nemici. Libera gli ostaggi.", che poi svanisce. Alla fine della partita un messaggio al centro dello schermo indica la*vittoria o la sconfitta

## Comandi
* WASD o frecce: muovere il soldato
* Mouse o SPAZIO: sparare verso il mouse
* E: raccogliere un oggetto o liberare un ostaggio
* 1, 2, 3: equipaggiare l'arma corrispondente
* 4, 5, 6: usare il consumabile corrispondente
* Pulsanti Salva e Carica: salvare e caricare la partita
