# Modelos de arquitectura

## Vista Funcional.

| Proyecto    | Elaboración | ID      | Version  | Modelo | Vista    |
| ----------- | -------- | ------- | ------ | ------ | ----------- |
| DermoApp  | Grupo 02 | DA-001 | 1.0    |  Funcional  | Componentes |

![Modelos DermoApp - Vistas of Funcional Horizontal drawio](https://user-images.githubusercontent.com/78925077/200213707-c2eac599-a348-4d24-9bbf-2b0c83ce9df9.png)

<hr>

## Vista Despliegue

| Proyecto    | Elaboración | ID      | Version  | Modelo | Vista    |
| ----------- | -------- | ------- | ------ | ------ | ----------- |
| DermoApp  | Grupo 02 | DA-002 | 1.0    |  Despliegue| Componentes |

![Modelos DermoApp - Vistas-Despliegue drawio](https://user-images.githubusercontent.com/78925077/200213757-70bdf1fe-7a02-4b8e-be30-fc0173d253c4.png)

<hr>

## Vista Información
| Proyecto    | Elaboración | ID      | Version  | Modelo | Vista    |
| ----------- | -------- | ------- | ------ | ------ | ----------- |
| DermoApp  | Grupo 02 | DA-003 | 1.0    |  Información| Componentes |

![Modelos DermoApp - Vistas-Información drawio](https://user-images.githubusercontent.com/78925077/200213878-929b0f8d-74ff-4297-942a-1f05d49d39c2.png)

<hr>

### Tácticas de arquitectura utilizadas para favorecer la disponibilidad.

* Arquitectura por Microservicios.
* Detección de fallas: Monitor Ping-Echo.
* Ocultar fallas: Cola de Mensajes.

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo para favorecer la disponibilidad.

* Arquitectura por microservicios: Al tener esta arquitectura se favorece la disponibilidad al poder continuar con un sistema operable aun cuando uno o varios microservicios no estén disponibles.
* Monitor(PING-Echo): Se hace uso de esta táctica de disponibilidad de detección de fallas por la comunicación con los microservicios se establece a través de un API Gateway Service, que permite enmascarar las fallas que ocurran con alguna de los componentes monitoreando los llamados a los microservicios.​
* Cola de mensajes: Por medio de este componente se espera poder ocultar las fallas de algún microservicio en caso de estar indisponible permitiendo que la cola se encargue de manejar los mensajes pendientes.
* El despliegue de cada Microservicio es independiente favoreciendo la disponibilidad.

### Tácticas de arquitectura utilizadas para favorecer la Escalabilidad.

* Arquitectura por Microservicios

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo para favorecer la Escalabilidad.

* Microservicios: Facilidad para crear y desechar instancias de los mismos