# Requisitos de Calidad

## Atributos de calidad.

| Atributo de Calidad | En qué situación es importante este atributo de calidad  |
| ------------------- | ------------------ |
| **Interoperabilidad**   | El sistema debe poder interactuar con diferentes servicios de Ontologías y modelos analíticos sin cambios en el software, solo mediante cambios en la configuración                                                                                      |
| **Disponibilidad**      | El sistema debe estar disponible 7x24x365.    |
| **Seguridad**           | El sistema debe garantizar que todos los datos enviados y almacenados no sean adulterados o modificados. El sistema debe garantizar la confidencialidad de la información de los pacientes y no permitir la divulgación no autorizada de los mismos |
| **Escalabilidad** ||
| **Latencia** ||

***

## Especificaciones de escenarios de calidad.
### Disponibilidad
| Caracteristica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC1                                               |
| Version          | 1                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Interactuar con el sistema web o app móvil        |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Acceso e interacción correcta con la aplicación.  |
| Medida respuesta | El sistema deberá responder el 100% de las veces. |

### Interoperabilidad
| Caracteristica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC2                                               |
| Version          | 1                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Interactuar con el sistema web o app móvil        |
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Acceso correcto de la información que se ingresa desde otro punto del sistema en otra empresa adquirida.|
| Medida respuesta | Acceso correcto al 100% de la información ingresada desde otro punto del sistema en otra empresa o sede.|

### Seguridad
| Caracteristica   | Descripción | 
| ---------------- | ------------------------------------------------- |
| ID               | EC3                                               |
| Version          | 1                                                 |
| Fuente           | Usuario del sistema                               |
| Estimulo         | Ingresar al sistema para consultar información clínica.|
| Artefacto        | Sistema                                           |
| Ambiente         | Operación normal                                  |
| Respuesta        | Garantizar que la información no pueda ser adulterada y/o modificada, así mismo garantizar la confidencialidad de la información de los pacientes y no permitir la divulgación no autorizada de los mismos. |
| Medida respuesta | La información no puede ser modificada, debe ser confidencial y no puede ser compartida sin autorización. |

### Escalabilidad

### Latencia