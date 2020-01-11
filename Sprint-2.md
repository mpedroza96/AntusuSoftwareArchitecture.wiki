# ASRs
Para este Sprint, decidimos escoger los siguientes ASRs:

## Atender a 50% más de los usuarios en temporalidades de alta demanda
Se quiere poder atender a 50% más de usuarios<br>
Como Antusu<br>
Cuando un usuario comprador ingrese a la pagina principal<br>
Dado que mi sistema está sobrecargado<br>
Quiero poder atender las peticiones de los clientes<br>
Y debe suceder que la página pueda atender correctamente el 90% de las solicitudes.

## Recibir confirmación de soporte 
Se quiere poder enviar un mensaje al soporte<br>
Como Comprador<br>
Cuando se necesite resolver una duda puntual referente a una compra o devolución<br>
Dado que el sistema opera normalmente<br>
Quiero enviar una pregunta al servicio al cliente<br>
Y debe suceder que el cliente reciba una respuesta automática del sistema en un lapso máximo de 1 segundo.

# Implementación de las tácticas de desempeño
Para cumplir nuestros objetivos, decidimos implementar un balanceador de carga para los servicios de servicio al cliente, y el manejador de compras. La idea es que el balanceador de carga distribuya la carga del sistema, repartiéndolo en diferentes servidores, para así aumentar la latencia y la escalabilidad en los puntos críticos de la empresa, y con esto, permitir el cumplimiento de los ASRs propuestos.

# Pruebas de tácticas de desempeño 
Para el primer ASR, hicimos las pruebas de carga en nuestro aplicativo web, para encontrar su punto de fallo. Este fue el resultado obtenido:
![image](https://user-images.githubusercontent.com/47276563/66663274-050ed200-ec10-11e9-9b80-a3c4179a4485.png)<br>
La arquitectura que estamos implementando con el balanceador de carga, permite un pico máximo de 620 usuarios, justo antes de alcanzar el 10% de fallas en la recepción de solicitudes. Por lo tanto, dado que actualmente el pico de usuarios concurrentes es de 10, la propuesta cumple con el objetivo planteado.

Para el segundo ASR, hicimos las pruebas de carga para verificar la recepción de la confirmación y su tiempo de llegada. Este fue el resultado obtenido:<br>
![image](https://user-images.githubusercontent.com/47276563/66666541-718ccf80-ec16-11e9-8cb3-558c42c94b9a.png)<br>

La arquitectura que estamos implementando con el balanceador de carga, para una prueba de 350 peticiones, permite seguir enviando correctamente la confirmación de recepción del mensaje en un segundo. Sabemos que el sistema soporta casi 600 usuarios, sin embargo, en base en esta prueba, probamos que el sistema actual soporta una respuesta de menos de un segundo para un numero de usuarios menor a 328. Por lo tanto, como se explico anteriormente, dado que el pico de usuarios actuales es 10, consideramos que 328 mandando es un escenario tolerable para la empresa.(Se espera que no todos los usuarios usen el servicio al cliente, estimadamente un 50%)