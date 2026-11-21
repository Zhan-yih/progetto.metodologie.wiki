# Interfaccia grafica

## Introduzione
L'interfaccia grafica è stata sviluppata con JavaFX e si trova nei package ui e ui.grafica. Non contiene le regole del gioco, che restano nel dominio: la grafica mostra lo stato della partita e raccoglie gli input del giocatore. Non usa immagini, perché ogni elemento è disegnato con le forme di JavaFX

## Classe SchermataGioco
È la finestra principale. Mette insieme la scena di gioco al centro, il pannello a destra con i pulsanti Salva e Carica, i comandi e l'inventario, il registro degli eventi in basso e i messaggi di inizio e di fine partita. Si aggiorna ogni volta che lo stato del gioco cambia

## Classe ScenaAzione
Gestisce la parte in tempo reale: il movimento del soldato, la mira con il mouse, i proiettili, il nemico che spara, le porte, gli oggetti da raccogliere e le animazioni. Un ciclo di gioco aggiorna la scena a ogni fotogramma, così la velocità non dipende dalla potenza del computer

## Collegamento con il gioco
La scena non conosce il controller, ma solo l'interfaccia AzioniScena, che elenca ciò che può chiedere. PartitaControllerbfa da unico punto di contatto con `Partita` e non usa JavaFX, quindi si può testare senza aprire la finestra

## Classi di disegno
Il package `ui.grafica` contiene Sprite e BarraVita 

## Gestione degli input
I tasti vengono letti con un filtro sugli eventi della scena: WASD o frecce per muoversi, SPAZIO o mouse per sparare, E per interagire, 1-3 per le armi e 4-6 per i consumabili. La gestione degli input è separata dalle regole del gioco

## Animazioni
Sono realizzate con le transizioni di JavaFX: introduzione del gioco, dissolvenza tra le stanze, liberazione degli ostaggi e uso dei consumabili
