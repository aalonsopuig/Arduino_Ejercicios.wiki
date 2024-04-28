Este ejemplo lee tres valores analógicos de tres potenciómetros y genera tres señales PWM para controlar la intensidad de los canales R(Red/rojo), G(Green/verde) y B(Blue/azul) de un led multicolor. 

<p align="center">
  <img src="https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/307664ba-f6ea-4a7c-8e57-1c4174a92946">
</p>


Utilizamos la función map para convertir la señal analógica de 10 bits en una de pwm de 8 bits:

```c++
IntenR = map(analogRead(pot1),0,1023,0,255);
IntenG = map(analogRead(pot2),0,1023,0,255);
IntenB = map(analogRead(pot3),0,1023,0,255);
```

* [Código fuente](https://github.com/aalonsopuig/Arduino_Ejercicios/tree/main/Arduino_LED_RGB_variable)
* [Simulación TinkerCad](https://www.tinkercad.com/things/f6wgzFWe1Yb-arduino-led-rgb-variable)
* [Vídeo explicativo corto](https://youtube.com/shorts/53BZk5XmW8s?feature=share)

![image](https://github.com/aalonsopuig/Arduino_Ejercicios/assets/57196844/dbee30bc-ebb0-4ac4-9e4a-ca481d578754)

