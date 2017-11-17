ASÏNCRONOS: No tienen señal de reloj.
sincronos: Tienen señal de reloj.
* Recuerdo sobre circuitos combinacionales: Serie de entradas y dependiendo de las entradas,se producen una salida.
* CS asíncronos: Se almacena el estado,en donde la salida ya no depende de las entradas,sino del instante de tiempo.
*para guardar ese instante de tiempo(es la variable **Q sub T)**,se usan los biestables.
****QsubT+incremento de T=f(EsubT,QsubT)***
* Para actualizar ese estado interno**(Q sub T)**,se utilizará **Q sub T+incremento de T**.
* Las entradas se representan por **E sub T**.
* La salida se representa por **S sub T**.La salida se representa por :**S sub T=f1(E sub T,Q sub T)**
## Para hacer un circuito secuencial asícrono debemos seguir estos pasos:
1. Especificaciones de funcionamiento.
2. Identificación de las variables E/S
3. Codificación de las variables E/S.
4. Diseño de la tabla de fases y simplificarla.
Se simplifica para saber si hay estados equivalentes.Si no hay se pasa directamente a la tabla de fusión.
5. Tabla de fusión y el diagrama de fusión.
Pero,para construir la tabla de fusión,primero hay que diseñar el diagrama de fusión.
Tabla de condición de fusión.
X* X* X X -
X  -  X - - 
-------------
X* X* X X -
Si cumple esa tabla se borra una de las filas que son fusionables.
6. Tabla de fusión codificada y el diagrama de transiciones.
7. Determinar el número de variables de internas.
8. Hacer la tabla de fusión codificada y completa.
9. Hacer la tabla de verdad y los circuitos combinacionales de E/S.
*Se hace la tabla de verdad con A,B,QT,QT+incrementoT,Salida L.
*Hacer el mapa de karnaugh  y las cominaciones que faltan de la tabla de verdad ponerlas con terminos independientes.Los 1's de QT+incrementoT son los que se ponen en la tabla de karnaugh.
10. Implementar el circuito.
