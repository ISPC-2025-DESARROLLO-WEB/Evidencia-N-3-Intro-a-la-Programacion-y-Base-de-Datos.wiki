# Documentación de Diseño
* La base de datos implementa la gestión de usuarios. Cada usuario tiene los siguientes atributos (id_usuario, nombre, email, contraseña, rol).
* La tabla **Usuario** almacena los datos de cada usuario, los cuales se guardan en los siguientes atributos (id_usuario, nombre, email, contraseña, rol).

![Imagen de Diagrama entidad Relacion](https://github.com/ISPC-2025-DESARROLLO-WEB/Evidencia-N-3-Intro-a-la-Programacion-y-Base-de-Datos/blob/develop/Archivos/img/Diagrama%20Entidad-Relacion.png)

## Entidades y Atributos 
### Entidad Usuario
Tiene los siguientes atributos:
* Id_usuario (clave primaria, indicado por el ovalo negro)
* Nombre
* Email
* Contraseña
* Rol 
### Sistema_de_Usuarios
* No tiene atributos.
* Su función es servir como contenedor único que agrupa a todos los usuarios. 
Relación 
* Entre Usuario y Sistema_de_Usuario
* Tipo de relación: N:1
> *  Un usuario pertenece a un único Sistema_De_Usuarios.
> *  Un Sistema_De_Usuarios puede tener muchos usuarios. 

