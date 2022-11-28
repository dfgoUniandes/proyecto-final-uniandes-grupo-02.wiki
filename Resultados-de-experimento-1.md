# Resultados - Experimento 1 - Disponibilidad

## Propósito del experimento.
Comprobar y verificar el funcionamiento de la táctica de arquitectura para la detección de fallas, Monitor; enfocada en disponibilidad de la comunicación asíncrona.

![image](https://user-images.githubusercontent.com/78925077/202936186-f35daab0-6cb5-4004-9a7c-0256d16d6d88.png)

![image](https://user-images.githubusercontent.com/78925077/202936197-0896450d-380b-4cbd-aabd-c96bacc358a6.png)

![image](https://user-images.githubusercontent.com/78925077/202936279-58f459e5-d46e-4d9e-aa5f-6d7b172d3aaf.png)

![image](https://user-images.githubusercontent.com/78925077/202936304-ec7ca84b-f158-4c64-9520-1d9b22c4ad4d.png)

![image](https://user-images.githubusercontent.com/78925077/202936319-0ea6cbfb-d506-4304-852e-a048748b8fe7.png)

![image](https://user-images.githubusercontent.com/78925077/202936409-54a96c6a-53a6-40d0-b46c-ab635c643d2b.png)

![image](https://user-images.githubusercontent.com/78925077/202936420-89672a06-4126-4c73-86a7-35bf6cff9fea.png)

![image](https://user-images.githubusercontent.com/78925077/202936438-34491f60-3856-4f8d-bb6e-bcc176bf54b3.png)


## Hallazgos Encontrados

Durante la ejecución del experimento no hubo contratiempos. La nube de GCP cuenta con una amplia documentación de los servicios provistos lo cual nos sirvió para realizar las configuraciones del API Gateway, instancias de Kubernetes, configuraciones necesarias para las imágenes de Docker.

## Conclusiones del Experimento

* Se realizó la configuración del API Gateway para que funcionara como monitor. 
* Se logró verificar el estado de salud de las instancias de microservicios desplegadas en kubernetes.
* No se requiere hacer ajustes en la arquitectura propuesta, no es necesario agregar o modificar los componentes propuestos, tampoco es necesario agregar o modificar conectores entre componentes.