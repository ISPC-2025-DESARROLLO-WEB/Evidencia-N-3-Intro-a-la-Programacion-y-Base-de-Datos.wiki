# Diseño del Diagrama de Clase 
![Diseño del diagrama de clase](https://github.com/ISPC-2025-DESARROLLO-WEB/Evidencia-N-3-Intro-a-la-Programacion-y-Base-de-Datos/blob/develop/Archivos/img/Diagrama%20de%20Clase.png)
## Descripción del Diagrama:
El diagrama de clases se compone de dos clases principales:

### Clase **Usuario**:

La cual contiene los siguientes **atributos**:
* idUsuario: Int -> El cual es un identificador único para diferenciarse entre ellos.
* nombre: String -> Nombre del usuario.
* email: String -> Correo electrónico del usuario.
* contraseña -> Contraseña de acceso.
* rol: String -> Rol que va a ocupar cada usuario (“Administrador” o “Estándar”).

Y contiene el siguiente **método**:

➢ ver_datos(): String -> Retorna la información del usuario en formato de texto.

### Clase **Sistema_De_Usuarios**:

La cual contiene el siguiente **atributo**:

* usuarios: List -> Lista de objetos **Usuario** registrados en el sistema.

Y contiene los siguientes **métodos**:

* registrar_usuario(id_usuario, nombre, email, contraseña, rol) -> Registra un nuevo usuario en el sistema y devuelve un mensaje de confirmación.
* iniciar_sesion(email, contraseña) -> Verifica si los datos ingresados son válidos. Devuelve el objeto usuario si es correcto.
* mostrar_usuarios() -> Devuelve la lista de usuarios registrados en forma de texto.
* cambiar_rol(id_usuario, nuevo_rol): String -> Cambia el rol de un usuario en específico y devuelve un mensaje de confirmación.
* eliminar_usuario(id_usuario): String -> Elimina un usuario del sistema a partir de su ID y devuelve un mensaje de confirmación.
* menu_interno(usuario) -> Muestra un menú de opciones disponible según el rol del usuario.

### **Relación entre clases:**
Composición 1 a N (Uno a Muchos).

La clase Sistema_De_Usuarios está compuesta por varios objetos de la clase Usuario, lo cual indica que si el sistema se elimina, también se eliminan los usuarios que están en ella. Presenta una cardinalidad de (uno a muchos) debido a que varios usuarios pueden interactuar con un solo sistema, y un sistema puede ser interactuado por varios usuarios.
