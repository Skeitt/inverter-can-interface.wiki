Il progetto deve rispettare delle specifiche:
- invio di 1 pacchetto ad ogni inverter circa ogni 50 ms ciclicamente. Il pacchetto contiene i setpoint di velocità di rotazione del motore e limitazioni di coppia (e alcuni bit di controllo)…
- ricezione ciclica di 2 pacchetti per ogni inverter ogni 50 ms che forniscono dati su Temperature motori, inverter, correnti, info su eventuali errori e velocità di rotazione dei motori.
- gestire la conversione da in invio (little endian -> big endian) e in ricezione (big endian -> little endian) dei vari pacchetti