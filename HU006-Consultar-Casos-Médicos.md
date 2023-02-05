## HU006 Consultar Casos Médicos

| **Identificador**       | **HU006**                                                                                                                           |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Nombre                  | Consultar Casos Médicos                                                                                                               |
| Descripción             | Como médico quiero consultar los casos médicos para conocer el caso del paciente y poder generar un diagnóstico. |
| Criterios de Aceptación | \*  Al iniciar la aplicación, debe dirigir al usuario a la vista de inicio de sesión |
|                         | \*  La vista de inicio de sesión debe tener los campos de entrada de "Usuario" y "Contraseña" |
|                         | \*  Los campos de entrada de "Usuario" y "Contraseña" deben ser alfanuméricos y aceptar máximo 50 caracteres |
|                         | \*  La vista de inicio de sesión debe tener los botones de "Iniciar Sesión" y "Registrar Nuevo Medico" |
|                         | \*  Al presionar "Iniciar Sesión" y en caso de que las credenciales de "Usuario" y "Contraseña" sean correctas, la aplicación debe dirigir al usuario a la vista de home |
|                         | \*  Al presionar "Iniciar Sesión" y en caso de que las credenciales de "Usuario" y "Contraseña" no sean correctas, la aplicación debe mostrar un mensaje de "Usuario y/o contraseña inválidos" |
|                         | \*  Al presionar "Registrar Nuevo Medico" la aplicación debe dirigirse a la vista de registro de médicos |
|                         | \*  La vista de registro de médicos debe tener los campos Nombre, Fecha de Nacimiento, Nacionalidad, Email, Password|
|                         | \*  La vista de registro de médicos debe tener un campo para adjuntar la imagen de la licencia medica como un documento PDF. |
|                         | \*  Los campos Nombre, Email y Password deben ser alfanuméricos y aceptar máximo 50 caracteres |
|                         | \*  El campo Fecha de Nacimiento debe tener el formato de fecha de acuerdo al idioma seleccionado, Ex: yyyy-mm-dd para Colombia y mm-dd-yyyy para USA |
|                         | \*  El campo Nacionalidad debe seleccionarse a partir de una lista desplegable con el listado de países |
|                         | \*  La licencia médica se debe adjuntar en formato PDF, en caso de adjuntar un archivo con un formato diferente se debe mostrar un mensaje de que "El archivo es invalido" |
|                         | \*  La vista de registro de médicos debe tener un botón de Registrar Medico |
|                         | \*  Todos los campos de la vista de registro son Obligatorios, si al presionar el botón de "Registrar Medico" algún campo se encuentra vacío se debe mostrar un mensaje de que se requiere información en ese campo |
|                         | \*  Si al presionar "Registrar Medico" toda la información se encuentra diligenciada correctamente, debe aparecer un mensaje de "Medico Registrado Correctamente", y luego de esto se la aplicación debe regresar a la vista de "Inicio de Sesión" |
| Mockups                 | ![image](https://user-images.githubusercontent.com/78934628/204111878-3f1fd240-a928-4bb8-905f-6f5488be30d1.png) |
| Mockups                 | ![image](https://user-images.githubusercontent.com/78934628/204111886-ac355a0d-633d-45c0-b8aa-871a16409628.png) |
| Mockups                 | ![image](https://user-images.githubusercontent.com/78934628/204111893-ad2fdd8f-355d-49e5-b88b-202e8a151176.png) |
| Autor | Diego Garcia |