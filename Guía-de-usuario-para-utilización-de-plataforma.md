# Guía de usuario.

## Objetivo del proyecto
Dermoapp es una solución de telemedicina creada para poder dar acceso a consultas dermatológicas a personas que residen en zonas de difícil acceso y que por ende no pueden acceder a estos servicios. Esta solución estará compuesta de 2 componentes, un componente web para los médicos y un componente móvil para los pacientes.

## Usuarios del sistema

> ### Médico, usuario con acceso a la aplicación web, el médico puede:
* Registrarse en la plataforma.
* Observar los casos médicos creados dentro de la plataforma.
* Seleccionar y dar un diagnóstico sobre el caso medico evaluado.
* Gestionar su agenda.
* Visualizar las historias clínicas de los pacientes.
> ### Paciente, usuario con acceso a la aplicación móvil, el paciente puede:
* Registrarse en la plataforma.
* Registrar casos médicos relacionados con dermatología.
* Seleccionar una consulta normal o automática.
* Aceptar el diagnostico proporcionado con el médico para crear una cita médica.
* Crear un perfil dermatológico.
* Recibir notificaciones del estado de su cita médica.

# Componente web
### Registro de usuario
Para realizar el registro de usuario se podrá acceder desde la URL de registro o desde la vista de login por medio del botón de “Regístrate”.
Para realizar el registro se debe acceder al formulario donde encontrara los siguientes campos:
* Nombre: Nombre de usuario de la persona que se está registrando.
* Correo: Correo electrónico del usuario.
* Nacionalidad: País del que es nacional el usuario a registrarse.
* Contraseña: Campo de contraseña que usara el usuario para ingresar a la plataforma.
* Confirmar contraseña: Campo para confirmar la contraseña, debe ser igual al campo anterior.

![image](https://user-images.githubusercontent.com/78925077/224560836-c92d0c95-e61b-424f-9f86-86efac88af6b.png)

El botón de “REGISTRARSE” estará bloqueado hasta que el usuario complete correctamente el formulario.

### Login – Inicio de sesión

Para realizar el inicio de sesión a la plataforma se puede acceder desde cualquier navegador a la página de login y desde esta encontrará el formulario de inicio de sesión.

Para iniciar sesión debe acceder al formulario donde encontrara los siguientes campos:

* Usuario: Nombre de usuario que tiene la persona dentro de la plataforma.
* Contraseña: Contraseña creada por el usuario en el registro de la plataforma.

![image](https://user-images.githubusercontent.com/78925077/224561134-9bab7d0a-92aa-4283-bc1f-c2518c11dfb5.png)

Al digitar los datos requeridos se debe hacer clic en el botón “INICIAR SESIÓN”.

### Home – Pantalla de inicio

Al realizar el inicio de sesión correctamente se presentara la pantalla de home, desde esta pantalla se observa el menú lateral y una explicación del concepto de DermoApp.

![image](https://user-images.githubusercontent.com/78925077/205190820-24cde919-380d-4618-9a57-d1e0292c65ed.png)

El menú lateral está compuesto por los siguientes ítems:
* Inicio
* Casos médicos
* Reportes
* Cambiar idioma
* Cerrar sesión

### Casos médicos

Para acceder a los casos médicos se podrá hacer desde el botón “Casos médicos” del menú lateral o desde el botón “VER CASOS MÉDICOS” de la descripción de la pantalla de inicio.

![image](https://user-images.githubusercontent.com/78925077/224563267-2ca833dc-0c89-4369-adc4-de09941f646f.png)

Se listarán los casos médicos con el nombre del paciente, la descripción del caso y el botón de seleccionar para que se pueda observar el caso en específico.

### Detalle de consulta

Para acceder a esta vista de detalle de la consulta se debe dar clic en el botón de “SELECCIONAR” del listado de los casos médicos.

![image](https://user-images.githubusercontent.com/78925077/224563189-924fda07-deab-4a98-996b-300ed87d245e.png)

Al ingresar se observan los siguientes campos:

* Tipo de lesión
* Forma de lesión
* Numero de lesiones
* Distribución
* Botón de fotos

Además se presentan 2 botones, el primero de “CANCELAR” para regresar al listado de casos y el segundo de “ACEPTAR CASO” para que el médico tome el caso y pueda realizar un diagnóstico.

### Crear diagnóstico 

Para crear un diagnóstico el medico deberá darle clic al botón de “ACEPTAR CASO”, luego de esto se desplegará el formulario para emitir el diagnóstico.

![image](https://user-images.githubusercontent.com/78925077/205191119-5194aa50-c03e-4851-af76-09a747fab326.png)

El médico diligenciará el formato y enviara el diagnostico dando clic en el botón “ENVIAR DIAGNÓSTICO”.

### Historias clínicas

Para acceder a las historias clínicas se debe hacer clic en el botón “Historias Clínicas” del menú lateral.

![image](https://user-images.githubusercontent.com/78925077/224563555-3bd7ed8a-3f56-4f47-a524-342d51f05d42.png)

Desde esta vista el médico tendrá acceso a las historias clínicas de los pacientes registrados en la plataforma.

### Detalle de historias clínicas

Para acceder al detalle de la historia clínica de un paciente se debe dar clic en el botón de “VER DETALLE” del listado de historias clínicas.

![image](https://user-images.githubusercontent.com/78925077/205191369-cbdf6ebd-17f6-4c19-89a5-06c8757573c2.png)

En el detalle de las historias clínicas se observara la información relévate del paciente, fecha de la última actualización y un listado de las consultas generadas por el paciente.

### Reportes

Para ingresar a los reportes se debe dar clic al botón “Reportes” del menú lateral.

![image](https://user-images.githubusercontent.com/78925077/205191436-04f8aafc-4df2-4cdf-b44f-d66d8dc1577e.png)

Desde la vista de reportes el medico podrá filtrar por paciente y fecha para buscar la información necesaria.

# Componente móvil
### Registro de usuario
Para realizar el registro de usuario se podrá acceder desde la vista de login por medio del botón de “Regístrate”.
Para realizar el registro se debe acceder al formulario donde encontrara los siguientes campos:
* Correo: Correo electrónico del usuario.
* Nombre: Nombre de usuario de la persona que se está registrando.
* Edad: Edad del usuario.
* Lugar de residencia: Ciudad o municipio de residencia.
* Contraseña: Campo de contraseña que usara el usuario para ingresar a la plataforma.
* Confirmar contraseña: Campo para confirmar la contraseña, debe ser igual al campo anterior.
* Crear perfil dermatológico: Desde esta opción se podrá crear el perfil dermatológico de del usuario.

![image](https://user-images.githubusercontent.com/78925077/205191659-8a63e717-11f9-448e-a85d-82f11e214bb9.png)

El botón de “REGISTRARSE” estará bloqueado hasta que el usuario complete correctamente el formulario.

## Perfil dermatológico

Para acceder al perfil dermatológico se debe dar clic en el botón “Crear perfil dermatológico” de la vista de registro.

![image](https://user-images.githubusercontent.com/78925077/205191739-117a3941-763e-42c4-a161-afcba2e1a599.png)

En el perfil dermatológico se pueden completar a partir de unas preguntas, luego de completar el perfil el botón “Crear perfil dermatológico” se activará para poder registrar el perfil.

### Home – Página de inicio

Para acceder al home del componente móvil se debe acceder desde el login.

![image](https://user-images.githubusercontent.com/78925077/205191798-8b4483b4-ce0c-4543-a9f6-67ba2f0650de.png)

Desde el home se puede ver una descripción del aplicativo el menú de hamburguesa y el botón de “Crear consulta”. 

### Crear consulta

Para crear la consulta se debe dar clic en el botón “Crear consulta” de la vista de home.

![image](https://user-images.githubusercontent.com/78925077/205191893-8f878b3e-a369-4908-9f3b-eca0199da3e5.png)

Desde crear la consulta la persona podrá registrar su caso médico completando el formulario, al terminar el formulario el botón de “Crear consulta” se habilitará para que el usuario pueda dejar registrada su consulta.

### Listado de consultas

Para acceder al listado de consultas se accede desde el botón de “Consultas” del menú lateral.

![image](https://user-images.githubusercontent.com/78925077/205191989-e78ebfcc-88f8-46f2-9763-72342569ac6c.png)

En el listado de consultas se observa en forma de lista infinita con el nombre de la consulta.

### Detalle de consultas

Para acceder al detalle de la consulta se accede por medio de un clic sobre el nombre de la consulta.

![image](https://user-images.githubusercontent.com/78925077/205192049-5373199e-0ae8-41a4-886f-56f0f444c9c5.png)

Desde el detalle de la consulta se puede ver la información de la consulta y en caso de requerir una actualización el usuario podrá cambiar la información y actualizarla por medio del botón “Guardar cambios”.
