# Restricciones de negocio

| _**Restricción  de negocio 1 **_| |
| ----------------------------------------------------------------------------- | --- |
| **Descripción de la restricción** | Los médicos especialistas interactúan con el sistema únicamente a través de la aplicación Web.|
| **Usuario que expresa esta restricción**| Interesados|
| **Justificación para esta restricción**| Los médicos especialistas solo deben ingresar y actualizar información a través de la aplicación web.|
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Esta restricción debe quedar especificada correctamente en el manejo de roles dentro del sistema y no permitir que un usuario doctor ingrese al sistema por otro medio.|


***

| _**Restricción de negocio 2**_| | 
| ----------------------------------------------------------------------------- | --- |
| **Descripción de la restricción** | Los pacientes de DermoApp utilizan únicamente una aplicación móvil para acceder a los servicios de tele-consulta|
| **Usuario que expresa esta restricción**| Interesados|
| **Justificación para esta restricción** | La aplicación móvil debe ser utilizada únicamente por los usuarios para servicios de tele-consulta. |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Esta restricción puede afectar considerablemente al sistema, ya que la integración de otros sistemas, sin tener finalización del sistema principal, podría causar problemas al proyecto.|