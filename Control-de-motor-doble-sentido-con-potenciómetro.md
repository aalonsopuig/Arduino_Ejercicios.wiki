**<u>Objetivo</u>**

Mover un motor DC a ambos sentidos utilizando un potenciómetro para controlar velocidad de giro y sentido.

Para poder alimentar al motor con el control de una placa Arduino, se utilizará el driver de motores L293D

<p align="center">
  <img src="https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/853db931-482a-4394-a6b2-3cc8da2e6677">
</p>


* [Código fuente](https://github.com/aalonsopuig/Arduino_Ejercicios/tree/main/Arduino_control_de_motor_doble_sentido_con_potenciometro)
* [Simulación TinkerCad](https://www.tinkercad.com/things/eWT9Y2Z9fH7-control-de-motor-doble-sentido-con-potenciometro)
<BR><BR>

**<u>Material necesario</u>**

<p align="center">
  <img width="640" src="https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/ae29f677-5c33-4c4d-808e-7cc0da79c9a5">
</p>


**<u>Esquema de montaje</u>**

El circuito integrado L293D tiene un modo específico de conectar los pines para controlar motores DC que se muestra a continuación (configuración de la izquierda con cuatro diodos de flyback), donde VCC1 = 5v y VCC2 es la alimentación del motor (VCC1<=VCC2 <=36v). Pondremos 6v:

<p align="center">
  <img width="460" src="https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/af221c5a-2bc1-433a-8eec-deeeee8fb1ff">
</p>

Basado en el esquema anterior de montaje del driver L293D, montaremos el siguiente circuito para el control del motor DC desde un Arduino en función del valor del potenciómetro. No pondremos diodos de flyback porque el L293D los lleva implementados internamente:

<p align="center">
  <img src="https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/52b435ce-c00c-4f4c-9a4d-117867fa99f6">
</p>

El circuito tiene una alimentación de 5v (procedente del Arduino) y una alimentación de 6 voltios procedente de una fuente de alimentación externa para alimentar el motor.

Se muestran dos canales de osciloscopio en el circuito en los que se puede ver el ancho de pulso PWM que alimenta cada uno de los terminales del motor.

