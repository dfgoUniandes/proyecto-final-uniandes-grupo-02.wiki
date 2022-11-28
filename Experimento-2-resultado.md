## Propósito del experimento.
Comprobar y verificar el funcionamiento de una cola de mensajes es una forma de comunicación asíncrona de servicio a servicio que se usa en arquitecturas de microservicios.

![image](https://user-images.githubusercontent.com/78925077/204166248-512a20a5-5d14-4269-a986-52b13a8c23f5.png)

![image](https://user-images.githubusercontent.com/78925077/204166283-f72d98bc-7884-4e40-a05c-7c5da3d98d6e.png)

![image](https://user-images.githubusercontent.com/78925077/204166294-dfa6d397-d2c3-4bc2-afc2-e0bdd39f70be.png)

![image](https://user-images.githubusercontent.com/78925077/204166309-9fa907b1-e2e6-4bc0-87d3-d7b0274db69f.png)

## Hallazgos Encontrados
* Todo funcionó de acuerdo a lo esperado. El servicio Pub-Sub de GCP se logró configurar sin problemas gracias a que el proveedor de nube ofrece una amplia documentación acerca de este servicio. 
* Se realizaron pruebas de retención de elementos en la cola de mensajería para probar su comportamiento y simular caídas en microservicios. Todo funcionó acorde a lo esperado.

## Conclusiones
* El servicio de Pub-Sub de GCP es suficiente para implementar la cola de mensajes de nuestra arquitectura.
* No se requiere realizar cambios en nuestra arquitectura propuesta, no se requiere agregar o modificar componentes, no se requiere agregar o modificar conectores propuestos.