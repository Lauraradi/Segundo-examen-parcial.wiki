## Definición de las variables

**Stop:** Detiene el programa  
**Start:** Inicia el programa  
**Mb1 y Mb2:** Motobombas  
**S1, S2 Y S3:** Sensores (Leds)  
**T1, T2 Y T3:** Tanques  
**Mezcladora**  
**V1, V2 Y V3:** Válvulas  
**TON:** Temporizadores  

## Código de la solución

<img width="167" alt="Imagen1" src="https://user-images.githubusercontent.com/51141370/162216535-ef303382-e982-4c76-aa33-505007603dec.png">

## Descripción del programa

**Paso 1:** Se inicia el programa con Start haciendo que ambas motobombas inicien su funcionamiento

<img width="442" alt="Imagen2" src="https://user-images.githubusercontent.com/51141370/162218755-754eb399-963a-4c24-a4e4-27b08b8134d0.png">

**Paso 2:** se llama a las motobombas, luego, con un temporizador se calcula el tiempo que dura el llenado del tanque y se encienden los encienden los sensores (leds) cuando este termina

<img width="442" alt="Imagen3" src="https://user-images.githubusercontent.com/51141370/162221503-c11bbf34-53b2-4260-8893-aec3b4aecd81.png">

**Paso 3:** cuando los leds se encienden se usa un temporizador, para que apenas los leds detecten el nivel se proceda a cambiar el color del tanque, este cambio dura 2 segundos

<img width="442" alt="Imagen4" src="https://user-images.githubusercontent.com/51141370/162221813-480c6362-94aa-4c22-b353-ac08717ebe53.png">

**Paso 4:** se llama a los tanques llenos, para luego usar un temporizador para abrir las válvulas en el momento indicado

<img width="442" alt="Imagen5" src="https://user-images.githubusercontent.com/51141370/162222062-6784abdf-ac09-48a0-92c1-816e6dfd1716.png">

**Paso 5:** se procede a apagar la motobomba y los sensores, ya que las válvulas se abrieron y los tanques se están desocupando

<img width="442" alt="Imagen6" src="https://user-images.githubusercontent.com/51141370/162222202-d2a90fe1-2016-4679-9a3d-fb418708cb17.png">

**Paso 6:** se usa un temporizador simulando el tiempo de llenado del tanque 3 (mezcladora) y se enciende el led que indica que está lleno

<img width="442" alt="Imagen7" src="https://user-images.githubusercontent.com/51141370/162223436-b0375a5c-dfdc-4c7d-8d10-f172cbc2d01b.png">

**Paso 7:** se detecta que los tanques 1 y 2 están vacíos, por lo que cambian nuevamente de color

<img width="442" alt="Imagen8" src="https://user-images.githubusercontent.com/51141370/162223637-36cca808-3925-4ab7-a50f-497b38e31d9d.png">

**Paso 8:** por medio del sensor 3 se sabe que el tanque 3 llego a su limite de capacidad, por lo que se procede a cerrar las válvulas 1 y 2

<img width="442" alt="Imagen9" src="https://user-images.githubusercontent.com/51141370/162223829-0e269bde-60dd-4082-b6c8-084307a861de.png">

**Paso 9:** con el sensor se sabe que se lleno el tanque, por lo que se usa un temporizador y se hace el cambio de color

<img width="442" alt="Imagen10" src="https://user-images.githubusercontent.com/51141370/162223978-540dfe31-43cb-4121-8ab0-6a320e6ee9d3.png">

**Paso 10:** se llama al tanque 3, se usa un temporizador con el fin de esperar unos segundos, luego se prende la mezcladora y se apaga el sensor del tanque

<img width="442" alt="Imagen11" src="https://user-images.githubusercontent.com/51141370/162224218-4b28cd1f-e3d0-4520-afd6-d0af4086cc2f.png">

**Paso 11:** la mezcladora inicia su trabajo, el cual se controla con un temporizador que al trascurrir 100 segundos procede a abrir la válvula 3

<img width="442" alt="Imagen12" src="https://user-images.githubusercontent.com/51141370/162224417-7de605ea-7859-4fda-bd4d-026702cfc73e.png">

**Paso 12:** tan pronto se abre la válvula final, se procede a apagar la mezcladora, el sensor y el tanque vuelve al estado vacío 

<img width="442" alt="Imagen13" src="https://user-images.githubusercontent.com/51141370/162224633-e7c9ead0-8891-46fb-8746-0192e9eb1a55.png">

## Diseño del programa

<img width="442" alt="Imagen14" src="https://user-images.githubusercontent.com/51141370/162224759-19df05bf-92c0-43ad-86d1-3fb527d091d8.png">
