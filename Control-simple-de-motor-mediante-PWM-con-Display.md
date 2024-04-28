Sistema que permite controlar un motor DC mediante un potenciómetro leyendo el valor de este y convirtiéndolo en un valor PWM. Adicionalmente muestra en el display este valor.

<p align="center">
  <img src="https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/34e0f03e-db53-4bb3-ae87-8ddb269352cc">
</p>

La fuente externa alimenta tanto el motor, como arduino. Arduino alimenta a 5v el resto del circuito. El potenciómetro de la izquierda controla el contraste del LCD. Al de la derecha es el utilizado por Arduino como interfaz de usuario para identificar el PWM que queremos generar. Si el motor consume muy poco (<150mA), este se puede alimentad directamente de Arduino, sin utilizar la fuente externa, aunque es altamente recomendable utilizar una fuente externa para evitar posibles daños en el regulador de tensión del Arduino.

* [Código fuente](https://github.com/aalonsopuig/Arduino_Ejercicios/tree/main/Arduino_control_motor_PWM_Simple)
* [Simulación TinkerCad](https://www.tinkercad.com/things/7sXboqAGpC0-control-motor-con-pwm-lcd)
* [Vídeo explicativo corto](https://youtu.be/97mUTnVemPs)

![image](https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/c1128745-59a7-4d73-9e00-cb8a1f47ca35)