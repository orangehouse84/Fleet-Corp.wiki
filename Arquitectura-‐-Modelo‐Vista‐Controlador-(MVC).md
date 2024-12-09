# # 1. Modelo
> ### Clases Java: Representan los datos y la lógica de negocio de la aplicación. 
* Vehiculo.java: Contiene la información de los vehículos (modelo, matrícula, estado, etc.).
* Usuario.java: Contiene la información de los usuarios (nombre, contraseña, rol, etc.).
* SolicitudVehiculo.java: Representa una solicitud de préstamo de vehículo.
* ConexionDB.java: Maneja la conexión a la base de datos.

# # 2. Vista
> ### Páginas JSP: Se encargan de mostrar la información al usuario y capturar los datos de entrada. 
* index.jsp: Página de inicio de sesión.
* registro.jsp: Página de registro de usuarios.
* portal.jsp: Página principal del portal, con opciones para solicitar vehículos, consultar disponibilidad, etc.
* gestion_vehiculos.jsp: Página para la gestión de vehículos (solo para administradores).
* agregar_vehiculo.jsp: Formulario para agregar un nuevo vehículo.
* editar_vehiculo.jsp: Formulario para editar un vehículo existente.
* eliminar_vehiculo.jsp: Página para eliminar un vehículo.
* solicitud.jsp: Formulario para solicitar un vehículo.
* disponibilidad.jsp: Página para consultar la disponibilidad de vehículos.
* historial_solicitudes.jsp: Página para ver el historial de solicitudes de un usuario.

# # 3. Controlador
> ### Servlets: Reciben las solicitudes del usuario, procesan los datos y envían la respuesta a la vista correspondiente. 
* LoginServlet: Maneja el inicio de sesión de usuarios.
* RegistroServlet: Maneja el registro de nuevos usuarios.
* CerrarSesionServlet: Cierra la sesión del usuario.
* AgregarVehiculoServlet: Procesa la solicitud de agregar un nuevo vehículo.
* GestionVehiculosServlet: Obtiene la lista de vehículos y la envía a gestion_vehiculos.jsp.
* SolicitarVehiculoServlet: Procesa la solicitud de préstamo de un vehículo.
* DisponibilidadServlet: Obtiene la lista de vehículos disponibles y la envía a disponibilidad.jsp.
* ListaSolicitudesServlet: Obtiene la lista de solicitudes de un usuario y la envía a historial_solicitudes.jsp.



