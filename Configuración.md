# Configuración del producto
La aplicación utiliza un archivo de configuración (config.properties) para almacenar las propiedades de conexión a la base de datos. 
Este archivo se encuentra en la ruta /src/conf/config.properties dentro del proyecto.

## Configuración del archivo
### Configuración de la base de datos

db.url=jdbc:mysql://localhost:3306/usuariosdb

Nombre de usuario de la base de datos
db.user=root

Contraseña del usuario de la base de datos
db.password=

> db.user: Nombre de usuario de la base de datos (root).
<br>
> db.password: Contraseña del usuario de la base de datos (vacía en este caso).

# Configuración de los requerimientos

* Servidor de aplicaciones: Apache Tomcat 9.0.96 o superior.
* Servidor de bases de datos: MySQL 5.7 o superior.
* Versión de Java: JDK 8 o superior.
* Librerías:
* Conector JDBC de MySQL (por ejemplo, mysql-connector-j-8.0.33.jar).
* Librerías JSTL (jstl.jar y standard.jar).