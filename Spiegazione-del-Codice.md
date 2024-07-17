Il codice utilizza due librerie. In particolare la libreria CAN.h è stata modificata per supportare le librerie fornite da Adafruit sul CAN bus:
```
// Copyright (c) Sandeep Mistry. All rights reserved.
// Licensed under the MIT license. See LICENSE file in the project root for full license information.

#ifndef CAN_H
#define CAN_H

#if defined(ADAFRUIT_FEATHER_M4_CAN)
#include "CANSAME5x.h"
#elif defined(ARDUINO_ARCH_ESP32)
#include "ESP32SJA1000.h"
#else
#include "MCP2515.h"
#endif

#endif
```

in questo modo la libreria CAN.h reindirizza alla libreria CANSAME5x.h fornita da Adafruit.
Per quanto riguarda il main, tralasciando le stampe in seriale, la struttura è molto semplice.

```
// main.cpp
#include <Arduino.h>
#include <CANSAME5x.h>
#include "AMK.h"

CANSAME5x CAN;
amk_actual_values actual_values;
amk_setpoint_1 setpoints;
uint8_t tx_packet[8];

void set_values();

void setup()
{
    init_device();

    CAN.onReceive(receive_message);
}

void loop()
{
    set_values(); // set dei setpoint

    build_message(&setpoints, tx_packet);
    if (send_message(tx_packet, AMK_INVERTER_1_SETPOINTS_1) &&
        send_message(tx_packet, AMK_INVERTER_2_SETPOINTS_1))
    {
        Serial.printf("Done Sending!\n");
        delay(40);
    }
    else
    {
        Serial.printf("Error occurred while  sending!\n");
    }
}

...
```

Troviamo principalmente le funzionalità specificate all'inizio:
- ricezione tramite callback (ovvero ogni qualvolta arriva un messaggio CAN viene richiamata la funzione *receive_message*);
- invio all'interno del loop in cui vengono specificati il pacchetto da trasmettere e l'indirizzo del pacchetto;

le altre funzioni richiamate sono:
- *init_device()* che va ad inizializzare la scheda e le varie funzionalità (Seriale e CAN bus);
```
void init_device()
{
    Serial.begin(115200);
    
    pinMode(PIN_CAN_STANDBY, OUTPUT);
    digitalWrite(PIN_CAN_STANDBY, false); // turn off STANDBY
    pinMode(PIN_CAN_BOOSTEN, OUTPUT);
    digitalWrite(PIN_CAN_BOOSTEN, true); // turn on booster

    // avvia il can bus a 500kbps
    if (!CAN.begin(500E3))
    {
        Serial.printf("Starting CAN failed!\n");
        // se la comunicazione non avviene correttamente il led lampeggia
        while (1)
        {
            digitalWrite(LED_BUILTIN, HIGH);
            delay(200);
            digitalWrite(LED_BUILTIN, LOW);
            delay(200);
        }
    }
}
```
- *build_message()* che effettua una semplice conversione da big endian a little endian.
```
void build_message(amk_setpoint_1 *setpoint, uint8_t *buffer)
{
    buffer[0] = setpoint->amk_control & 0xFF;
    buffer[1] = (setpoint->amk_control >> 8) & 0xFF;
    buffer[2] = setpoint->amk_target_velocity & 0xFF;
    buffer[3] = (setpoint->amk_target_velocity >> 8) & 0xFF;
    buffer[4] = setpoint->amk_torque_limit_positive & 0xFF;
    buffer[5] = (setpoint->amk_torque_limit_positive >> 8) & 0xFF;
    buffer[6] = setpoint->amk_torque_limit_negative & 0xFF;
    buffer[7] = (setpoint->amk_torque_limit_negative >> 8) & 0xFF;
}
```
Il riferimento alla variabile setpoint è un riferimento alla seguente struct:
```
typedef struct
{
    uint16_t amk_control;
    int16_t amk_target_velocity;
    int16_t amk_torque_limit_positive;
    int16_t amk_torque_limit_negative;
} amk_setpoint_1;
```
che è stato costruito in base a ciò che si trova sul manuale:
![Setpoints](https://github.com/Skeitt/inverter-can-interface/blob/main/img/setpoints.png)
Mentre il buffer si riferisce ad un vettore da 8 Byte ed è l'effettivo pacchetto che verrà poi inviato. Ho scelto di creare un buffer perchè è più semplice da gestire.

- *set_values()* che va a settare il messaggio da inviare. In questa prima versione dello script il messaggio è sempre lo stesso e questa funzione in futuro dovrà dipendere da input esterni;

Analizziamo ora le funzioni di ricezione ed invio

### *receive_message()*

Prima di vedere la funzione è fondamentale capire a cosa ci si riferisce con amk_actual_values e amk_actual_values_1 o 2. Infatti i messaggi in ricezione definiti da AMK sono 2:
![Actual values 1](https://github.com/Skeitt/inverter-can-interface/blob/main/img/actual_values_1.png)
descritto nello struct 
```
typedef struct
{
    uint16_t amk_status;
    int16_t amk_actual_velocity;
    int16_t torque_current;
    int16_t magnetizing_current;
} amk_actual_values_1;
```
mentre
![Actual values 2](https://github.com/Skeitt/inverter-can-interface/blob/main/img/actual_values_2.png)
descritto nello struct
```
typedef struct
{
    int16_t amk_temp_motor;
    int16_t amk_temp_inverter;
    uint16_t amk_error_info;
    int16_t amk_temp_igbt;
} amk_actual_values_2;
```
Inoltre, sapendo che la funzione di ricezione non viene chiamata più volte contemporaneamente perchè i pacchetti in ricezione vengono messi in attesa, ho definito una union che memorizza o un elemento di tipo amk_actual_values_1 o 2.
```
typedef union
{
    amk_actual_values_1 actual_values_1;
    amk_actual_values_2 actual_values_2;
} amk_actual_values;
```
Questo è il tipo che verrà poi effettivamente utilizzato nel programma. In questo modo si va a ottimizzare di poco l'uso della memoria.
Quindi la funzione di ricezione:
```
void receive_message(int packetSize)
{
    // viene estratto l'ID del pacchetto
    long packet_ID = CAN.packetId();
    Serial.printf("Received CAN packet from...0x%X\n", packet_ID);

    // tramite l'ID del pacchetto viene definito anche se esso è di tipo 1 o di tipo 2
    bool is_actual_values_1 = (packet_ID == AMK_INVERTER_1_ACTUAL_VALUES_1 || packet_ID == AMK_INVERTER_2_ACTUAL_VALUES_1);

    if (CAN.available() >= packetSize)
    {
        // contestualmente alla lettura viene fatta anche la conversione
        // ogni volta che viene effettuata la CAN.read vengono restituiti 8 bit (1 Byte)
        // caso di pacchetto di tipo 1
        if (is_actual_values_1)
        {
            actual_values.actual_values_1.amk_status = CAN.read() | (CAN.read() << 8);
            actual_values.actual_values_1.amk_actual_velocity = CAN.read() | (CAN.read() << 8);
            actual_values.actual_values_1.torque_current = CAN.read() | (CAN.read() << 8);
            actual_values.actual_values_1.magnetizing_current = CAN.read() | (CAN.read() << 8);
        }
        // caso di pacchetto di tipo 2
        else
        {
            actual_values.actual_values_2.amk_temp_motor = CAN.read() | (CAN.read() << 8);
            actual_values.actual_values_2.amk_temp_inverter = CAN.read() | (CAN.read() << 8);
            actual_values.actual_values_2.amk_error_info = CAN.read() | (CAN.read() << 8);
            actual_values.actual_values_2.amk_temp_igbt = CAN.read() | (CAN.read() << 8);
        }
    }
    // se non viene riconosciuto l'id del pacchetto allora non è possibile effettuare la lettura
    else
    {
        Serial.println("Invalid packet size");
        return;
    }

    // effettua la semplice stampa nel monitor seriale dei valori
    process_actual_values(&actual_values, is_actual_values_1);
}
```

### *send_message(uint8_t\* message, const int address)*

La funzione restituisce un valore booleano che corrisponde alla corretta riuscita dell'invio:
- restituisce *true* nel caso di corretto invio;
- restituisce *false* nel caso in cui ci siano interruzioni durante l'invio (ad es. vengono inviati meno bit)
```
bool send_message(uint8_t *message, const int address)
{
    Serial.printf("Sending packet to ...0x%X\n", address);
    CAN.beginPacket(address);
    size_t bytesSent = CAN.write(message, 8);
    CAN.endPacket();
    // restituisce true solo se vengono inviati 8 Byte
    return (bytesSent == 8);
}
```