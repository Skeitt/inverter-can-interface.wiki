## Cos'è il CAN Bus

Il CAN bus (Controller Area Network) è un protocollo di comunicazione molto robusto utilizzato principalmente nei veicoli e nei sistemi industriali per permettere ai vari dispositivi di comunicare tra loro senza un entità centrale.

### Vantaggi del CAN bus

Il CAN bus ha diversi vantaggi:
- **Robustezza** poichè è stato sviluppato proprio per lavorare in ambienti difficili. 
Infatti è molto resistente ai disturbi elettromagnetici e garantisce una comunicazione più affidabile rispetto ad altri sistemi. 
In particolare vengono utilizzati 2 fili per la trasmissione dei dati con polarità opposta e quando si presenta un disturbo elettromagnetico si presenta su entrambi i fili: a questo punto il segnale ricevuto sarà la differenza tra i due segnali ed i rispettivi disturbi ma essendo i disturbi uguali il disturbo comune verrà annullato.
A volte i 2 fili vengono anche twistati garantendo un distirbo comune minore.
Inoltre in molti dei settori in cui viene utilizzato il CAN viene implementato anche lo shielding che permette assieme ad un buon grounding, di eliminare già in avvio i disturbi che arrivano dall'esterno.
Un'altro fattore di robustezza è il rilevamento degli errori che viene implementato. Il CRC (Cyclic Redundancy Check) è il principale meccanismo utilizzato in cui il trasmettitore, basandosi sul contenuto del pacchetto, genera un valore CRC che viene inserito nel pacchetto. Il ricevitore ha il compito di generare anch'esso un CRC in base al contenuto del pacchetto ricevuto e lo confronta con quello appena inviato. Se i valori del CRC non corrispondono allora viene rilevato un errore. Vengono implementati anche altri meccanismi come il Frame check in cui vengono controllati i bit di inizio e di fine frame, il Byte stuffing in cui il trasmettitore invia un bit opposto dopo 5 bit uguali consecutivi, il ricevitore lo ricnosce e lo rimnuove dal contenuto: se il numero di bit finale non corrisponde a quello standard allora viene rilevato un errore.
- **arbitraggio distribuito** evitando così di avere problemi nel caso in cui un solo dispositivo fallisca.
- **velocità elevate** fino a 1 Mbps che è molto elevato rispetto alle applicazioni automobilistiche o industriali. Basti pensare all'applicazione utilizzata in questo progetto in cui viene inviato un pacchetto con un contenuto da 8 byte (64 bit). Contando che un frame CAN utilizza altri bit per il rilevamento di errori, arbitraggio ed altri motivi si potrebbe concludere che un pacchetto abbia dimensione pari a 100 bit. Di conseguenza per trasmettere 100 bit il sistema impiegherà 0,0001 s = 100 µs.

### CAN Frame

Il frame CAN è il seguente

![CAN frame](https://github.com/Skeitt/inverter-can-interface/blob/main/img/CAN-full-frame.jpg)

### Motivazioni sull'utilizzo nel progetto

La motivazione principale per l'utilizzo del CAN bus nel progetto riguarda la struttura di rete presente nel veicolo. Il veicolo include numerosi dispositivi, come l'inverter, il pacco batteria, l'IMU (Unità di Misura Inerziale) e varie schede di comunicazione, che operano utilizzando il CAN bus. Utilizzare un unico bus di comunicazione per tutti questi dispositivi offre diversi vantaggi tra cui, dal mio punto di vista il più importante ovvero la semplicità del software utilizzato. Infatti utilizzare un unico CAN bus permette di definire librerie comuni a tutti i dispositivi che contengono ID dei pacchetti, vari messaggi di errore e nel caso di hardware simili anche operazioni di invio e ricezione standard.