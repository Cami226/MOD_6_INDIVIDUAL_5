
# MOD_6_INDIVIDUAL_5



M6_AE5_ABP-Ejercicio individual[Actividad Evaluada]

Ejercicio individual
Objetivo

Desarrollar un cliente REST que consuma datos de una API protegida con JWT, demostrando dominio tanto del consumo de servicios REST como del uso de tokens de autenticación.


Descripción

El estudiante deberá construir una pequeña aplicación Spring Boot con las siguientes características:

Autenticación inicial:
Hacer una petición POST a un endpoint de login de una API REST (puede ser un microservicio propio o provisto por el docente), enviando usuario y contraseña.

Obtención y manejo del token JWT:
Al autenticarse exitosamente, debe capturar el token JWT recibido en la respuesta.

Consumo protegido:
Utilizando RestTemplate, deberá hacer una nueva petición GET a un endpoint protegido (por ejemplo /perfil o /productos), enviando el token JWT en la cabecera Authorization.

Visualización de datos:
Mostrar en consola o en una vista HTML los datos obtenidos desde el servicio externo.


Entrega

Archivo zip o enlace a Github con el código.
Duración: 1 jornada de clases.
Ejecución: Individual.
