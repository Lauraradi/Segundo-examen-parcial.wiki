## Primera etapa

Se calculo el tiempo de llenado de los 2 tanques de 1000L partiendo de la suposición de que tenemos una motobomba de 4x4 pulgadas que bota 1640L/min, entonces, establecemos la ecuación donde Q representa el tiempo de llenado del tanque, V el volumen y t el tiempo:

Q=V/t  
Q=1000L/(1640L/min)  
Q=0,610 min  

Convertimos el Q en segundos de forma que:

Q=36,6 s, para que se llene cada tanque de 1000L.  

## Segunda etapa

A modo de solución para automatizar y controlar el proceso, primero encontramos una entrada análoga que corresponde a un pulsador, este se encarga de dar inicio al proceso que enciende las motobombas y abre la válvula, para el llenado de los tanques de 1000L. Luego, encontramos en cada tanque un sensor de ultrasonido que cuando complete los 1000L en cada uno apaga las motobombas y cierra las válvulas.

Ahora bien, procede a abrir la válvula que llena el tanque de mezcla de 2000L juntando el contenido de los dos tanques anteriores. A su vez, para indicar el llenado del tanque también se hace uso de un sensor de ultrasonido. Cuando la válvula se abre se depositan los 2000L en el mismo tiempo denotado anteriormente y se tiene un sensor ultrasonido que indica que el tanque se lleno.

Finalmente, se cierra la válvula, y se inicia con el proceso de mezcla que tarda 100 segundos. Al transcurrir este tiempo se detiene el proceso de mezcla y se abre la válvula para llenar los recipientes de detergente. Al ser un proceso que solo arroja 2000L por ciclo, se debe ejecutar 10 veces de forma cíclica, para completar los 20000L de detergente diario que debe producir.

Cabe resaltar que hay un botón adicional de emergencia para detener el proceso.

## Tercera etapa

Aquí se inicia con el diseño del proceso en Codesys, PLC y físico que se diagrama primero en Tinkercad y luego se trabaja con Arduino UNO. Todo el detalle de diseño de cada parte mencionada anteriormente está plasmada en paginas para cada uno. 

## Referencias

https://www.aguamarket.com/productos/productos.asp?producto=4923#:~:text=La%20motobomba%20posee%20alarma%20de,canastillo%20de%20filtro%20de%20succi%C3%B3n.&text=%2D%20Capacidad%20m%C3%A1xima%20de%20bombeo%3A%201.640%20lts%2Fmin.&text=%2D%20Paso%20S%C3%B3lidos%3A%20M%C3%A1ximo%20hasta%2030,%2D%20Largo%3A%20735%20mm.





