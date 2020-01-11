# Cambios en la arquitectura

Para este Sprint, dado que el grupo fue dividido, nos dedicamos a dos de los 4 subdominios que proponemos para la arquitectura de software para la empresa de Antüsü. Se realizaron varios cambios estructurales en la arquitectura propuesta lo cual se puede reflejar en los diagramas y se explicará a continuación. En primer lugar, fue necesario separar los microservicios en dos instancias individuales, esto con el objetivo de favorecer la mantenibilidad de la arquitectura y la organización como tal de los componentes que la conforman. Así pues quedo el microservicio encargado de administrar la información del cliente en una instancia separada del microservicio encargado de administrar los elementos del catálogo. Cabe resaltar que dada esta separación se decidió usar 2 bases de datos, una para cada microservicio; de esta forma los datos del cliente estarán guardados en una base de datos relacional y el manejo del catálogo será mediante una base de datos documental, ya que esta favorece el desempeño.  Adicionalmente usamos el uso de la tecnología de Kong para establecer una comunicación y conexión en los dos microservicios que separamos, esto nuevamente con el fin de favorecer la mantenibilidad de la arquitectura al agregar un nuevo microservicio o modificar uno ya existente. Por último, usamos Auth0 para distinguir los roles de los usuarios y permitir acceso a la modificación del catalogo en dado caso que el usuario sea autenticado como un proveedor. Esta opción no estará habilitada para los usuarios ingresados con el rol de cliente. Cabe resaltar que seguimos usando las tácticas implementadas en el Sprint pasado, como lo son el escalamiento horizontal para el servidor del microservicio del catálogo y el generador de hash/encriptación en los datos sensibles de compra. 

## Cambios en los diagramas:
![image](https://user-images.githubusercontent.com/47276563/70058137-61f18d80-15ac-11ea-8cb5-cf3504e8dd29.png)


![image](https://user-images.githubusercontent.com/47276563/70057539-52257980-15ab-11ea-9df3-32e24f580a8e.png)

## Evidencia ASR
### Latencia
**Prueba antes**
![WhatsApp Image 2019-12-03 at 9 15 26 AM](https://user-images.githubusercontent.com/47276563/70059384-af6efa00-15ae-11ea-9ac4-da43dbfede03.jpeg)<br>
En la imagen se observa en rendimiento normal a la hora de realizar la petición a la página de catálogo antes de haberla modificado.

**Prueba después**
![WhatsApp Image 2019-12-03 at 9 14 53 AM](https://user-images.githubusercontent.com/47276563/70059256-759df380-15ae-11ea-973b-4b3acd7ae987.jpeg)<br>
Por otro lado, en está imagen se muestra el rendimiento después de haber cargado la página del catálogo después de realizar la modificación.
En comparación con la anterior, se observa que tiene un mejor rendimiento la segunda, al haber aplicado el ASR del 'Top 3'. Finalmente se observa que al tener un promedio de 0.775 segundos para la carga del catálogo, se cumple con el nuevo ASR de desempeño.

### Mantenibilidad

Para la prueba de mantenibilidad, se evidencia el registro de los servicios como rutas dentro del API gateway.

**Datos Compra**
![WhatsApp Image 2019-12-02 at 10 15 09 PM](https://user-images.githubusercontent.com/47276563/70066918-78ebac00-15bb-11ea-810f-68c700c6afa9.jpeg)

**Catalogo**
![WhatsApp Image 2019-12-02 at 10 20 08 PM](https://user-images.githubusercontent.com/47276563/70067016-a7698700-15bb-11ea-895d-3202cb025ef6.jpeg)

## Justificación de bases de datos
Como nuestro mayor interés en latencia recae sobre la carga del catálogo, la aplicación de una base de datos documental es una buena idea. Este microservicio tiene una base de datos documental propia para evitar así un cuello de botella con peticiones ajenas al mismo. Para el servicio de datos de compra, basta con una base de datos relacional, ya que está tiene que ser consistente y bastante segura.

## Impacto de las soluciones ofrecidas
En primer lugar, al hacer uso de una base de datos por cada microservicio, gracias a la teoría, sabemos que todos los atributos de calidad vistos en clase se ven beneficiados. Adicionalmente, el uso de una base de datos documental, para nuestro microservicio más critico en cuanto a desempeño, impacta de mejor manera el mismo.
Por otro lado, hacer uso de Kong para la comunicación entre micro servicios, afecta negativamente la latencia. Sin embargo, es mínimo el retraso nuevo, y la mantenibilidad que proporciona es bastante útil, haciendo referencia al patrón de 'Service Registry'.

