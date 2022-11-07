# Modelos de arquitectura

## Vista Funcional.

| Proyecto    | Elaboración | ID      | Version  | Modelo | Vista    |
| ----------- | -------- | ------- | ------ | ------ | ----------- |
| DermoApp  | Grupo 02 | DA-001 | 1.0    |  Funcional  | Componentes |

![Modelos DermoApp - Vistas of Funcional Horizontal drawio](https://user-images.githubusercontent.com/78925077/200206334-11e86db5-d38c-41c2-9929-e1e6a6c8560c.png)

### Tácticas de arquitectura utilizadas para favorecer la disponibilidad.

* Arquitectura por Microservicios.
* Detección de fallas:  Monitor.
* Ocultar fallas: Cola de Mensajes.

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo para favorecer la disponibilidad.

* Arquitectura por microservicios: Al tener esta arquitectura se favorece la disponibilidad al poder continuar con un sistema operable aun cuando uno o varios microservicios no estén disponibles.
* Monitor: Por medio del componente monitor se espera detectar cuando un microservicio este presentando fallas por medio de la táctica de ping - echo.
* Cola de mensajes: Por medio de este componente se espera poder ocultar las fallas de algún microservicio en caso de estar indisponible permitiendo que la cola se encargue de manejar los mensajes pendientes.

### Tácticas de arquitectura utilizadas para favorecer la Escalabilidad.

* Arquitectura por Microservicios

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo para favorecer la Escalabilidad.

* Microservicios: Facilidad para crear y desechar instancias de los mismos

<hr>

## Vista Despliegue
![Modelos DermoApp - Vistas-Despliegue drawio](https://user-images.githubusercontent.com/78925077/200206350-7b8c194d-a193-4f1e-83fb-ca926a09237b.png)


## Vista Información
![Modelos DermoApp - Vistas-Información drawio](https://user-images.githubusercontent.com/78925077/200206362-b724d74a-df0b-48e7-a0ce-f51dde2b2259.png)
