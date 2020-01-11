# Cambios en la arquitectura

Para este Sprint, el objetivo era cumplir con unos estandares de seguridad y disponibilidad en la arquitectura sugerida. Asi pues, en el contexto de la confidencialidad de datos, decidimos terserizar el servicio de seguridad en el log in y creacion del usuario usando la tecnologia Auth0. Esta decision surge a causa de la alta calidad de servicio que presta esta entidad externa y de el alto nivel de seguridad que afirman tener. Por otro lado para asegurar la integridad de datos sensibles como el medio de pago de los clientes, proponemos el uso de un hash que permita validar si los datos de la base de datos se guardaron correctamente y no fueron modificados. Por ultimo, para validad la disponibilidad que proponemos en los ASRs, decidimos implementar un blanceador de carga, un monitor y un escalamiento horizontal del servidor de compras usando AWS. El monitor evalua el porcentaje de uso del CPU del servidor e indica, cuando este supera el 80%, el lanzamiento de otro servidor duplicado realizando asi el escalamiento horizonatal y validando la disponibilidad. 

## Cambios en los diagramas:

**Diagrama de despliegue:**
![image](https://user-images.githubusercontent.com/47084369/68494441-6ed4c880-021c-11ea-9e94-95948deb78cf.png)

**Diagrama componentes:**
![image](https://user-images.githubusercontent.com/47084369/68494586-aa6f9280-021c-11ea-869c-125ead115870.png)


# Analisis de resultados

Los resultados fueron bastante buenos, logramos implementar lo mencionado anteriormente y validamos la implementacion de la disponibilidad en AWS mediante pruebas de carga que provoquen un aumento en el uso del CPU del servidor y comprobando el lanzamiento de la instancia duplicada. 

# Pruebas de los ASR

**Pagina principal:**
![image](https://user-images.githubusercontent.com/47084369/68493740-046f5880-021b-11ea-9d62-0e45c933ab3a.png)

**Verificacion del log in con AUTH0:**
![image](https://user-images.githubusercontent.com/47084369/68493827-3680ba80-021b-11ea-98e6-5e7440189eeb.png)

**Verficiacion del ASR de integridad:**
![image](https://user-images.githubusercontent.com/47084369/68493981-91b2ad00-021b-11ea-8ac8-61476c42d165.png)

**Verificacion del escalamiento horizontal:**
![image](https://user-images.githubusercontent.com/47084369/68494123-db02fc80-021b-11ea-986f-6282c9ec99d9.png)
