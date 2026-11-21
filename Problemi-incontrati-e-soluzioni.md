# Problemi incontrati e soluzioni

Durante lo sviluppo del progetto sono stati incontrati diversi problemi 

## Da gioco a turni a gioco in tempo reale
Nelle prime fasi di sviluppo avevo fatto un gioco a turni con un pulsante . Ma non era il gioco che volevo, e ho deciso di passare all'azione in tempo reale. Grazie alla separazione tra dominio e grafica il cambiamento è stato contenuto: al dominio sono stati aggiunti spara, sparaAlVuoto e turnoNemico, le regole sono rimaste testate, e la parte grafica è stata riscritta senza toccare il resto. Il combattimento a turni è rimasto nel dominio

## Salvare e ripristinare lo stato
Si è reso necessario un secondo costruttore di Partita che accetta le stanze esplorate e la stanza corrente e controlla che siano validi. Un errore iniziale è stato scrivere nell'XML un Optional al posto dell'indice della stanza: si è risolto aggiungendo un getter dedicato. Gli errori di lettura vengono raccolti in un'unica SalvataggioException

## Sparare senza munizioni
Con zero munizioni lo sparo non faceva niente ma non segnalava errore, quindi il proiettile partiva comunque. Ora Partita lancia un'eccezione e la scena parte solo se il gioco accetta l'azione. Per lo stesso motivo i proiettili del nemico spariscono se il nemico muore, così non producono messaggi d'errore fuori luogo

## I tasti attivavano i pulsanti
Premendo SPAZIO o le frecce si attivavano per sbaglio i pulsanti in primo piano. Si è risolto con un event filter sulla scena che consuma i tasti di gioco
