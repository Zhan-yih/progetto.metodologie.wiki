
# Persistenza dei dati

## Introduzione
Una delle funzionalità principali del progetto è la possibilità di salvare e caricare una partita. La persistenza dei dati permette al giocatore di interrompere il gioco, per esempio prima di affrontare il boss, e di riprendere dallo stesso punto senza perdere i progressi

I pulsanti Salva e Carica del pannello a destra scrivono e leggono lo stato della partita in un file chiamato salvataggio.xml, che viene creato nella cartella da cui si avvia il gioco

## Formato utilizzato
Per la memorizzazione dei dati è stato scelto il formato XML. La scelta è dovuta alla sua leggibilità, che permette di aprire il file e capire cosa contiene, alla possibilità di rappresentare in modo chiaro strutture annidate come una partita con le sue stanze, e al fatto che non richiede librerie esterne: Java include già gli strumenti per usarlo

## Tecnologie utilizzate
Per gestire l'XML sono state usate le API standard del JDK:
* DOM per la scrittura: il programma costruisce l'albero del documento e lo scrive su file con un Transformer
* XPath per la lettura: invece di scorrere a mano tutto l'albero, il programma chiede direttamente i valori che servono, per esempio il nome del soldato o i punti vita del nemico di una stanza

## Classi che si occupano della persistenza
Tutte si trovano nel package persistence

### SalvataggioRepository
È un'interfaccia con due sole operazioni: salvare una partita e caricarla. È l'unica cosa del salvataggio che il resto del gioco conosce

### XmlSalvataggioRepository
È l'implementazione dell'interfaccia che usa l'XML. Per salvare, scrive il soldato con le sue armi e i suoi consumabili, le stanze esplorate, la stanza corrente e la mappa con gli oggetti, gli ostaggi e il nemico di ogni stanza. Per caricare, legge il file e ricostruisce un oggetto Partita completo

### LettoreXml
È una piccola classe di supporto che nasconde le chiamate XPath e offre metodi semplici per leggere un testo, un numero, un valore vero o falso o un elenco di nodi. In questo modo il codice che ricostruisce la partita resta leggibile e non è pieno di espressioni XPath

### ConvertitoreConsumabile
Nel file XML ogni consumabile è scritto con un tipo. Questa classe traduce il tipo nell'oggetto Java giusto e viceversa, e rifiuta i tipi sconosciuti

### SalvataggioException
È un'eccezione non controllata usata per segnalare qualsiasi problema: file inesistente, XML non valido o dati incoerenti. In questo modo il resto del gioco gestisce tutti gli errori di salvataggio allo stesso modo

## Struttura del file
Il documento ha come radice l'elemento partita e contiene quattro parti:
```xml
<partita stanzaCorrente="...">
  <soldato nome="..." punti="..." armaEquipaggiata="...">
    <armi> ... </armi>
    <consumabili> ... </consumabili>
  </soldato>
  <esplorate> ... </esplorate>
  <mappa>
    <stanza nome="..." descrizione="...">
      <armi> ... </armi>
      <consumabili> ... </consumabili>
      <ostaggi> ... </ostaggi>
      <nemico nome="..." punti="..." puntiMax="..." stordito="..." turniAccecato="...">
        <arma ... />
      </nemico>
    </stanza>
  </mappa>
</partita>
```
* soldato: nome, punti vita, armi, consumabili e indice dell'arma equipaggiata;
* esplorate: le stanze già visitate;
* stanzaCorrente: la stanza in cui si trova il soldato
* mappa: tutte le stanze, con gli oggetti rimasti, gli ostaggi e il nemico con il suo stato.

Non vengono salvati la posizione del soldato dentro la stanza e i proiettili in volo: dopo il caricamento il soldato riparte dall'ingresso della stanza con la vita e l'inventario che aveva

## Il caricamento
Per ricostruire una partita il gioco non può semplicemente scrivere i valori nei campi: deve rispettare le regole. Per questo Partita ha un secondo costruttore che accetta le stanze esplorate e la stanza corrente e controlla che siano validi: gli indici devono esistere e la stanza corrente non può essere già esplorata. Se qualcosa non va, viene lanciata un'eccezione che viene trasformata in SalvataggioException, e l'interfaccia mostra il motivo nel registro senza interrompere la partita

## Vantaggi della scelta
L'uso di XML con DOM e XPath ha permesso di ottenere:
* file facilmente leggibili e controllabili a mano
* nessuna dipendenza da librerie esterne
* un codice di lettura pulito grazie a LettoreXml
* la possibilità di estendere facilmente i dati salvati in futuro

## Sostituire l'XML
Poiché il resto del gioco dipende solo dall'interfaccia SalvataggioRepository, è possibile cambiare il formato di salvataggio, per esempio passando a un database con JPA, scrivendo una nuova classe che la implementa e cambiando una sola riga in RpgApplication. Il dominio e la grafica non devono cambiare
