# Requisitos de Calidad

## Atributos de calidad.

| Atributo de Calidad | En qué situación es importante este atributo de calidad  |
| ------------------- | ------------------ |
| **Interoperabilidad**   | El sistema debe poder interactuar con diferentes servicios de Ontologías y modelos analíticos sin cambios en el software, solo mediante cambios en la configuración                                                                                      |
| **Disponibilidad**      | El sistema debe estar disponible 7x24x365.    |
| **Seguridad**           | El sistema debe garantizar que todos los datos enviados y almacenados no sean adulterados o modificados. El sistema debe garantizar la confidencialidad de la información de los pacientes y no permitir la divulgación no autorizada de los mismos |
| **Escalabilidad** | Se espera que el sistema pueda iniciar operación con 1000 pacientes, y crezca en 10% mensual durante los siguientes 3 años |
| **Latencia** | Se espera que una vez el paciente envíe un diagnóstico automático, recibe los resultados en menos de 4 segundos |

***

## Especificaciones de escenarios de calidad.

### Disponibilidad
| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC1                                               |
| Version          | 2                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Interactuar con el sistema web       |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Acceso e interacción correcta con la aplicación.  |
| Medida respuesta | La aplicación deberá responder el 100% de las veces. |

| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC2                                               |
| Version          | 1                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Interactuar con el app móvil        |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Acceso e interacción correcta con la aplicación.  |
| Medida respuesta | La aplicación deberá responder el 100% de las veces. |

### Interoperabilidad
| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC3                                               |
| Version          | 2                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Consultar información a través del sistema web o aplicación móvil       |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Acceso correcto de la información que se ingresa desde otro punto del sistema en otra empresa adquirida.|
| Medida respuesta | Acceso correcto al 100% de la información ingresada desde otro punto del sistema en otra empresa o sede.|

| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC4                                               |
| Version          | 1                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Interactuar con diferentes servicios de Ontologías y modelos analíticos           |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Interacción correcta con sistemas externos|
| Medida respuesta | Esto debe suceder sin cambios en el software|

### Seguridad
| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC5                                               |
| Version          | 3                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Ingresar al sistema para consultar información clínica.|
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Garantizar que la información sea protegida e inalterada. |
| Medida respuesta | La información esta protegida e inalterada esto debe suceder el 100% de las veces. |

| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC6                                               |
| Version          | 2                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Ingresar al sistema para consultar información clínica.|
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Garantizar la confidencialidad de la información de los pacientes. |
| Medida respuesta | La información es confidencial y reservada al menos que se tenga autorización para divulgarla esto debe suceder el 100% de las veces. |


### Escalabilidad

| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC7                                               |
| Version          | 2                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Ingresar al sistema para registrar información clínica.|
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Soportar exitosamente el incremento de usuarios. |
| Medida respuesta | El funcionamiento de la aplicación no se degrada ni se ralentiza el tiempo de respuesta, debe suceder en menos de 4 segundos. |

| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC8                                               |
| Version          | 2                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Ingresar al sistema para registrar información clínica.|
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | El sistema deberá tener la capacidad de incrementar aproximadamente 3600 pacientes en un tiempo de 3 años. |
| Medida respuesta | El funcionamiento de la aplicación no se degrada ni se ralentiza el tiempo de respuesta, debe suceder en menos de 4 segundos. |

### Latencia

| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC9                                              |
| Versión          | 1                                                 |
| Fuente           | Paciente				                           |
| Estimulo         | Al solicitar el diagnostico automático de una consulta |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Recibir el diagnóstico del servicio de ontología |
| Medida respuesta | Esto debe suceder en menos de 4 segundos |


| Característica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC10                                               |
| Versión          | 1                                                 |
| Fuente           | Paciente				                           |
| Estimulo         | Al solicitar el diagnostico automático de una consulta |
| Artefacto        | Sistema                                           |
| Ambiente         | Bajo condiciones de alta demanda de consultas médicas                                 |
| Respuesta        | Recibir una notificación de demora, y posteriormente recibir el diagnóstico del servicio de ontología |
| Medida respuesta | Esto debe suceder en menos de 1 minuto |