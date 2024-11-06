## Lista de funcionalidades

|Funcionalidad       | Descripción    |
|------------------- |----------------|
|Administrar tags |Permite crear, modificar y eliminar etiquetas que se pueden asociar a las publicaciones. Las etiquetas ayudan a categorizar y organizar el contenido y publicaciones en Ghost.    |
|Administrar miembros|Permite gestionar los miembros del sitio, incluyendo suscripciones, acceso a contenido exclusivo, y envío de notificaciones por correo.  |
|Administrar posts| Permite crear, editar, publicar y eliminar artículos o publicaciones en el blog. Incluye funcionalidades para añadir imágenes, etiquetas y controlar el acceso al contenido. |
|Registro usuario (Staff)|Proceso de creación de usuario (Staff) en Ghost. Los usuarios pueden tener diferentes roles, como Contributor, Author, Editor, o Administrator, cada uno con diferentes niveles de acceso y permisos dentro de la plataforma. |
|Administrar páginas|Permite a los administradores crear, editar y eliminar páginas estáticas dentro del sitio, como la página "Acerca de",  "Contacto", entre otras. |



***
## Escenarios de Prueba
|Identificador|Funcionalidad       | Escenarios     |
|-|------------------- |----------------|
|EP-01|Administrar tags | Crear tag con nombre y descripción | 
|EP-02|Administrar tags | Crear tag con descripción mayor a 500 caractéres | 
|EP-03|Administrar miembros | Crear miembro con nombre y correo  | 
|EP-04|Administrar miembros | Editar el nombre, correo, descripción y label de un miembro  | 
|EP-05|Administrar posts | Crear post con titulo, descripción y una imagen | 
|EP-06|Administrar posts | Eliminar un post y visualizar pantalla de confirmación |
|EP-07|Registro usuario (Staff) | Registro exitoso de un usuario con rol “Author” | 
|EP-08|Registro usuario (Staff) | Fallo en el registro por correo electrónico inválido | 
|EP-09|Administrar páginas | Creación y publicación exitosa de una nueva página | 
|EP-10|Administrar páginas | Fallo en la creación de una página sin título | 

