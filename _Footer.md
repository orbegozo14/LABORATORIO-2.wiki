                SUPERPOSICIÒN, TEOREMA DE THEVENIN Y TEOREMA DE MAXIMA TRASNFERENCIA DE POTENCIA CIRCUITOS DE PRIMER ORDEN RC 
                                                         Nicolas Orbegozo Verdugo
 




 

ALCANCE DE LA PRACTICA


Las ecuaciones de Kirchhoff y la ley de Ohm permiten analizar un circuito sin alterar su configuración original.
Dentro de las herramientas matemáticas que se utilizan para reducir las cuentas dentro de un circuito complejo, se encuentra el teorema de superposición, el cual establece que la tensión entre los extremos (o la corriente a través) de un elemento en un circuito lineal es la suma algebraica de tensiones o corrientes a través de ese elemento debido a que cada fuente independiente actúa sola, es importante tener en cuenta que este teorema, El principio de superposición ayuda a analizar un circuito con más de una fuente independiente mediante el cálculo de la contribución de cada una de las fuentes independientes por separado[1]

Para el circuito 1 se logra evidenciar principalmente un circuito conformado por 8 resistencias y 2 fuentes de voltaje (fig.1), se prosiguió a realizar la reducción máxima del circuito uno a través del Teorema de la Superposición apagando una de las fuentes y viendo la contribución de cada uno de los componentes a través del método de mallas. Dos para concluir esta parte del laboratorio, se hizo énfasis en las corrientes y voltajes del circuito; a su vez de, la potencia absorbida y suministrada.
El segundo circuito propuesto consta de una red más extensa, compuesta por 9 resistencias y una única fuente de voltaje (fig. 2), en la cual se pretende reducir lo máximo posible el circuito; considerando la utilidad que tendría reducir un circuito complejo a nivel industrial o en algún proyecto tanto en términos de costos como la eficiencia dado que se optimiza la cantidad de componentes en un circuito complejo. Se procede a realizar las ecuaciones que permiten la reducción (ecuación 1) [2] con el fin de obtener una resistencia equivalente a las 9  y un voltaje equivalente denominadas  (Resistencia de Thévenin y Voltaje de Thévenin), el teorema de Thévenin y Máxima Transferencia de Potencia nos ayudan a realizar ello, a partir de dos puntos de diferencia de potencial en el elemento RL.  Para concluir, se hizo un análisis del circuito con el fin de determinar las potencias en diferentes valores de carga RL, además de la máxima potencia transferida.
Por último, se implementó un circuito RC (resistencia – capacitor). Para esto, se tuvieron en cuenta los conceptos de capacitor; Un capacitor es un dispositivo que en medio de sus dos placas almacena la carga de energía cuando fluye una corriente eléctrica. Al aplicársele una fuente de alimentación de corriente continua se comporta de una manera especial. Cuando el interruptor se cierra, la corriente I aumenta bruscamente a su valor máximo como un cortocircuito) y tiene el valor de I = E / R en este instante el capacitor actúa como si no existiera momentáneamente en este circuito RC), y poco a poco esta corriente va disminuyendo hasta tener un valor de cero. El voltaje en el capacitor no varía instantáneamente y sube desde 0 voltios hasta E voltios (E es el valor de la fuente de corriente directa conectado en serie con R y C). para comprender mejor el comportamiento es necesario   hacer uso del conocimiento previo de ecuaciones diferenciales y además evidenciar el comportamiento grafico del capacitor en un circuito (V vs t)
Se consolidaron los resultados sobre los circuitos tanto de manera teórica, como de manera simulada y física experimental. Este laboratorio permitió aprendizaje sobre circuitos  y de sus distintos componentes , a través de herramientas de simulación y graficas se logra comparar la teoría con la realidad.


PROCEDIMIENTO


Circuito 1 
  
![image](https://user-images.githubusercontent.com/129318833/228857987-d181a3ed-a5b2-435e-a124-f61fd22113b7.png)

Circuito #1
En el circuito 1, para encontrar las corrientes y los voltajes en cada uno de los elementos resistivos por medio de el teorema de superposición se debe utilizar el mismo circuito, pero con una fuente a la vez, en este caso, con la fuente 1 (10 V) y la fuente 2 (8 V).
Primero, se utiliza la fuente de 10 V y por medio del método de Mallas se puede encontrar la corriente en las resistencias y a través de todo el circuito, para este caso, existen 3 mallas en el circuito y las ecuaciones de cada una son las siguientes:


Para Malla 1:  10 V = I1(9,1KΩ) - I2(3KΩ) – I3(5,1kΩ) (1)


Para malla 2:  0 V = I2(11,2KΩ) – I1(3KΩ) – I3(6,2kΩ) (2)


Para malla 3: 0 V = I3(35,4KΩ) – I1(5,1KΩ) – I2(6,2KΩ) (3)


Como existen 3 ecuaciones y 3 incógnitas (I1, I2, I3) se realiza una matriz con el fin de encontrar los valores que satisfacen las 3 ecuaciones, en este caso, los valores son:


I1= 1,4563 mA


I2= 5,6057 x 10^-4 A


I3= 3,0798 x 10^-4 A


Por otro lado, se pueden encontrar las corrientes que pasan por R3, R5 y R6 de la siguiente forma:


Para corriente en R3 (I6): I1-I2= 1,4563 mA-5,6057 x 10^-4 A= 8,9573 x 10^-4 A


Para corriente en R5 (I4): I1-I3= 1,4563 mA -3,0798 x 10^-4 A= 1,14832 mA


Para corriente en R6 (I5): I3-I2= 3,0798 x 10^-4 A- 5,6057 x 10^-4 A = -2,5259 x 10^-4


De modo tal que utilizando la fuente de voltaje de 10 V únicamente, las corrientes en todo el circuito son:


I1: 1,4563 mA


I2: 5,6057 x 10^-4 A


I3: 3,0798 x 10^-4 A


I4: 1,14832 mA

I5: -2,5259 x 10^-4


I6: 8,9573 x 10^-4 A


Segundo, se utiliza la fuente de 8 V y por medio del método de Mallas se puede encontrar la corriente en las resistencias y a través de todo el circuito, para este caso, existen 3 mallas en el circuito y las ecuaciones de cada una son las siguientes:


Para Malla 1:  0 V = I1(9,1KΩ) - I2(3KΩ) – I3(5,1kΩ) (4)


Para malla 2:  8 V = I2(11,2KΩ) – I1(3KΩ) – I3(6,2kΩ) (5)


Para malla 3: 0 V = I3(35,4KΩ) – I1(5,1KΩ) – I2(6,2KΩ) (6)


Como existen 3 ecuaciones y 3 incógnitas (I1, I2, I3) se realiza una matriz con el fin de encontrar los valores que satisfacen las 3 ecuaciones, en este caso, los valores son:


I1= 4,4846 x 10^-4 A


I2= 9,6360 x 10^-4 A


I3= 2,3338 x 10^-4 A


Por otro lado, se pueden encontrar las corrientes que pasan por R3, R5 y R6 de la siguiente forma:


Para corriente en R3 (I6): I1-I2= 4,4846 x 10^-4 A -9,6360 x 10^-4 A = 5,1514 x 10^-4 A


Para corriente en R5 (I4): I1-I3= 4,4846 x 10^-4 A -2,3338 x 10^-4 A = 2,131 10^-4 A


Para corriente en R6 (I5): I3-I2= 2,3338 x 10^-4 A - 9,6360 x 10^-4 A= -7,3022 x 10^-4 A


De modo tal que utilizando la fuente de voltaje de 8 V únicamente, las corrientes en todo el circuito son:


I1: 4,4846 x 10^-4 A


I2: 9,6360 x 10^-4 A


I3: 2,3338 x 10^-4 A


I6: -5,1514 x 10^-4 A


I4: 2,131 10^-4 A



I5: -7,3022 x 10^-4 A



Tercero, se deben sumar las corrientes obtenidas con cada fuente:


I1 = 1,4563 mA + 4,4846 x 10^-4 A = 1,9047 mA


I2 = 5,6057 x 10^-4 A + 9,6360 x 10^-4 A = 1,5242 mA


I3 = 3,0798 x 10^-4 A + 2,3338 x 10^-4 A = 5,4136 x 10^-4 A


I4 = 1,14832 mA + 2,131 x 10^-4 A = 1,36142 mA


I5 = -2,5259 x 10^-4 + (-7,3022 x 10^-4 A) = -9,8281 x 10^-4 A


I6 = 8,9573 x 10^-4 A + (-5,1514 x 10^-4 A) = 3,8459 x 10^-4 A



Ahora, para encontrar el voltaje en cada resistor se debe utilizar la ley de ohm que nos dice que el voltaje en un resistor es igual a la multiplicación entre su resistencia y la corriente que pasa por este, es decir:
Entonces:


Para R1: 1,9048 mA x 1 kohm = 1,9048 V


Para R2: 1,5242 mA x 2 Kohm = 3,0484 V


Para R3: 3,8459 x 10^-4 A x 3Kohm = 1,16 V 


Para R5: 1,36142 mA x 5,1kohm = 6,94 V


Para R6: 9,8281 x 10^-4 A x 6,2kohm = 6,093 V


Para R7: 5,4136 x 10^-4 A x 6,8kohm = 3,68 V


Para R8: 5,4136 x 10^-4 A x 8,2kohm = 4,44 V


Para R9: 5,4136 x 10^-4 A x 9,1kohm = 4,92 V




Por simulacion: 


![image](https://user-images.githubusercontent.com/129318833/228858690-10d6e9d1-377d-4b8d-b5f4-f6ac7f3fd57c.png)


Circuito simulado correspondiente al circuito 1 

Circuito 2


![image](https://user-images.githubusercontent.com/129318833/228858875-d6d2eff4-c368-4075-b48b-b100167dccfa.png)

Circuito experimental 


![image](https://user-images.githubusercontent.com/129318833/228859264-f2e2a4fb-29b6-46a8-8c4f-7c9d123ee6ea.png)

![image](https://user-images.githubusercontent.com/129318833/228859390-4c2de111-3103-4a9d-8bba-3b32196e07d1.png)


Fig 4 representación de resistencia y terminales a analizar 

Teniendo en cuenta la teoría de Thévenin primer lugar, para encontrar el circuito equivalente, es necesario determinar la resistencia de Thévenin (Figura 16). Esta es la resistencia equivalente entre las terminales a y b cuando las fuentes independientes se encuentran apagadas (es decir que las fuentes pasan a ser corto circuito y la resistencia de carga se retira para dejar esta sección como circuito abierto).



En serie 
R_eq= R_1+R_2+R_3…R_n.  Ec(1)
En paralelo
                                      R_eq=(R_1 〖*R〗_2)/(R_1 〖+ R〗_2 ) 


                       ecuación 2 resistencias en paraleló  
 
Se aplica la ley de Ohm con el fin de despejar y hallar la corriente 
V=I*R
                                    ecuación 3 ley de ohm
I=V/R

![image](https://user-images.githubusercontent.com/129318833/228859755-21bd1d45-555f-4dc9-a0e6-bc643bdcb896.png)


Fig 5 circuito OC 


Aplicando las ecuaciones 1 y 2 en las resistencias tanto en serie como paralelo. 

![image](https://user-images.githubusercontent.com/129318833/228859946-6b838b62-0854-4cb6-a832-a9a1b1a0ae02.png)


Fig 6 circuitos equivalente R_eq-R_th

Observando la dirección del flujo de corriente, se determina que en los elementos resistivos R4 y R6 no existe tal, ya que se encuentran dispuestos como circuito abierto. Así, el voltaje entre las terminales a y b es el mismo que el de R5 (Figura 19).

![image](https://user-images.githubusercontent.com/129318833/228860118-19ab0789-faa8-47c8-a449-446ceda94305.png)


Fig. 7 Aplicando las ecuaciones 1 y 2 en las resistencias restantes se obtiene que 

![image](https://user-images.githubusercontent.com/129318833/228860243-63f68a56-21dd-44a9-a15a-2bb55d981861.png)


Fig 8 circuito R equivalente 


Aplicando Ley de Ohm para encontrar la corriente del circuit, partiendo de la reducción equivalente, se obtiene el siguiente resultado:

                 I=  (25 V)/10.9633=2.28 mA
                 V=0.2698mA*5.1kΩ=1.31 V_th


El equivalente de Thévenin para el circuito dos estaría representado de la siguiente manera


![image](https://user-images.githubusercontent.com/129318833/228866497-9743a2f3-69e4-45e8-9c60-c1ad5b889d1a.png)


Fig. 5 equivalente de Thévenin


Para finalizar se procede a calcular la máxima transferencia en R_eq-R_th Aplicando la ecuación:

R_L=R_thτ


                      Pmax=(V^2 th)/(4R_th )
                              Ecuación 4
                   〖1.31〗^2/(4*(13.62))=0.036 W


Por simulación:

![image](https://user-images.githubusercontent.com/129318833/228867479-e21528b6-2c27-43b4-9a97-8ee835d9024e.png)


 Fig. 9 Simulación voltaje de Thévenin 


![image](https://user-images.githubusercontent.com/129318833/228867798-f57e3518-7836-4652-afcf-1d74f44a8b81.png)


Fig. 10 Simulación resistencia de Thévenin 


![image](https://user-images.githubusercontent.com/129318833/228868174-a8a60a2e-240f-43d3-973c-9eade3ffa095.png)


Circuito 2 montado experimentalmente


Circuito 3

![image](https://user-images.githubusercontent.com/129318833/228868376-74a1ae9d-9efe-444c-9439-1cea15449fc2.png)

Circuito #3
Aplicando la ley de ohm, se establece una relación corriente-tensión en un capacitor, como se había mencionado en la teoría existe una relación 
i=C dv/dt

Entonces la ecuación diferencial que describe la respuesta natural del circuito RC esta dada por: aplicando LKC en el nodo a 

dv/dt+V/47=0

La solución a la ecuación diferencial de primer orden de un circuito RC 


V(t)=V_0 e^(-t/) τ


V(t)=10e^(-t/) 47 V


Teniendo en cuenta que τ= RC

![image](https://user-images.githubusercontent.com/129318833/228869123-738f6dfd-ea17-4df4-a846-a9fa63420cd5.png)


Circuito #3 montado experimentalmente 


CONLUSIONES Y RETOS 

![image](https://user-images.githubusercontent.com/129318833/228884137-c66f3733-42f0-4cf6-957e-089806bdc1e1.png)


Tabla 1 voltajes en las resistencias correspondientes al circuito 1


![image](https://user-images.githubusercontent.com/129318833/228884311-581f98c2-04c6-4871-bb60-47fb017f075e.png)


Tabla 2 corrientes correspondientes al circuito 1 

Circuito 2

![image](https://user-images.githubusercontent.com/129318833/228884538-97ec14b7-87ac-44da-8152-2b6ae949044d.png)


Tablas correspondientes al Vth Y Rth del circuito 2


Circuito 3


![image](https://user-images.githubusercontent.com/129318833/228878510-c95b7203-f270-451d-bab4-4ecdc9b03594.png)


Grafica ( v vs t) descarga del capacitor


Se logra evidenciar un comportamiento exponencial en la descarga del capacitor 

De los 3 experimentos realizados, es posible deducir que los siguientes aspectos en la medición y en el cálculo del error:
Los valores teóricos y estimados experimentalmente no presentan un error considerable, este error se puede deber a condiciones del ambiente la altura y la humedad del ambiente interfieren eléctricamente en un dispositivo bajo condiciones ideales, la tolerancia de las resistencias también era importante a la hora de comparar los resultados, en este caso se trabajo bajo condiciones experimentales de ± 5% por lo que observando los valores se podría llegar a disminuir más el error%, por ultimo la tensión proporcionada por la fuente no era exacta, variaba con respecto al tiempo y se necesitaba de estar ajustando paulatinamente para mantenerla fija por lo que esto pudo interferir considerablemente en el resultado


REFERENCIAS 
[1] https://media.utp.edu.co/ingenieria-fisica/archivos/Practica_5Gen.pdf


[2] https://media.utp.edu.co/ingenieria-fisica/archivos/Practica_5Gen.pdf


[3] https://www.studocu.com/co/document/universidad-de-la-salle-colombia/fisica-ii/circuito-rc-fisica-ii/7937413










 





