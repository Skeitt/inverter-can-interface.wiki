> [!IMPORTANT]  
> Durante la fase di testing è stata disconnessa una scheda dall'alimentazione (e quindi dal can bus) poichè danneggiata. Perciò sono presenti solamente le letture dell'inverter con NODE ADDRESS 1

Per quanto riguarda i test che sono stati effettuati sono principalmente 2:
- test sulla corretta ricezione del valore di velocità presente negli actual_values_1
- test sulla corretta ricezione del valore di temperatura dei motori presente negli actual_values_2

### 1. test sulla velocità del motore

Non disponendo di alimentazione HV non è stato possibile alimentare correttamente i motori. Per questo è stato utilizzato un avvitatore per far girare il motore e quindi effettuare delle letture tramite l'encoder.

![phon_test](https://github.com/Skeitt/inverter-can-interface/blob/main/img/avvitatore.png)

In questo caso sul file di log è possibile notare come siano registrati diversi valori:
- all'inizio si attesta sui 160/170 rpm
- dopodichè si stabilizza a 0 rpm (il motore non viene più ruotato)

```
Done Sending!
Received CAN packet from...0x283
AMK_Status: 53504
AMK_ActualVelocity: 168
AMK_TorqueCurrent: -0.052246
AMK_MagnetCurrent: 0.006531
Received CAN packet from...0x285
AMK_TempMotor: 34.000000
AMK_TempInverter: 30.600000
AMK_ErrorInfo: 0
AMK_TempIGBT: 30.600000
Sending packet to ...0x184
Sending packet to ...0x185
Done Sending!
Received CAN packet from...0x283
AMK_Status: 53504
AMK_ActualVelocity: 170
AMK_TorqueCurrent: 0.071838
AMK_MagnetCurrent: 0.019592
Received CAN packet from...0x285
AMK_TempMotor: 34.000000
AMK_TempInverter: 30.600000
AMK_ErrorInfo: 0
AMK_TempIGBT: 30.600000
Sending packet to ...0x184
Sending packet to ...0x185
Done Sending!
```

Verso fine file (le ultime letture) sono negative e questo è dato molto probabilmente da piccole vibrazioni del motore.

### 2. test sulla temperatura del motore

Anche in questo caso è stato utilizzato un phon da officina per scaldare il motore. Nel test precedente abbiamo visto come la temperatura del motore (che corrispondeva alla temperatura ambiente) era attorno ai 34 gradi. Con il phon si è riusciti a portare la temperatura a circa 40 gradi nella prima lettura e 45 nella seconda.

![phon_test](https://github.com/Skeitt/inverter-can-interface/blob/main/img/phon.jpeg)

Il log è il seguente:

```
Received CAN packet from...0x283
AMK_Status: 53504
AMK_ActualVelocity: 0
AMK_TorqueCurrent: -0.026123
AMK_MagnetCurrent: -0.045715
Received CAN packet from...0x285
AMK_TempMotor: 40.500000
AMK_TempInverter: 31.400000
AMK_ErrorInfo: 0
AMK_TempIGBT: 31.400000
Sending packet to ...0x184
Sending packet to ...0x185
Done Sending!
Received CAN packet from...0x283
AMK_Status: 53504
AMK_ActualVelocity: 0
AMK_TorqueCurrent: 0.019592
AMK_MagnetCurrent: -0.078369
Received CAN packet from...0x285
AMK_TempMotor: 40.500000
AMK_TempInverter: 31.400000
AMK_ErrorInfo: 0
AMK_TempIGBT: 31.400000
```

nella seconda lettura:
```
Received CAN packet from...0x283
AMK_Status: 53504
AMK_ActualVelocity: 0
AMK_TorqueCurrent: 0.006531
AMK_MagnetCurrent: -0.026123
Received CAN packet from...0x285
AMK_TempMotor: 45.200000
AMK_TempInverter: 31.600000
AMK_ErrorInfo: 0
AMK_TempIGBT: 31.600000
Sending packet to ...0x184
Sending packet to ...0x185
Done Sending!
Received CAN packet from...0x283
AMK_Status: 53504
AMK_ActualVelocity: 0
AMK_TorqueCurrent: -0.019592
AMK_MagnetCurrent: 0.000000
Received CAN packet from...0x285
AMK_TempMotor: 45.200000
AMK_TempInverter: 31.500000
AMK_ErrorInfo: 0
AMK_TempIGBT: 31.500000
```