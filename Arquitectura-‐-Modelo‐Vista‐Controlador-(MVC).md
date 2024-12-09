1. Modelo
•	Clases Java: Representan los datos y la lógica de negocio de la aplicación. 
o	Vehiculo.java: Contiene la información de los vehículos (modelo, matrícula, estado, etc.).
o	Usuario.java: Contiene la información de los usuarios (nombre, contraseña, rol, etc.).
o	SolicitudVehiculo.java: Representa una solicitud de préstamo de vehículo.
o	ConexionDB.java: Maneja la conexión a la base de datos.
2. Vista
•	Páginas JSP: Se encargan de mostrar la información al usuario y capturar los datos de entrada. 
o	index.jsp: Página de inicio de sesión.
o	registro.jsp: Página de registro de usuarios.
o	portal.jsp: Página principal del portal, con opciones para solicitar vehículos, consultar disponibilidad, etc.
o	gestion_vehiculos.jsp: Página para la gestión de vehículos (solo para administradores).
o	agregar_vehiculo.jsp: Formulario para agregar un nuevo vehículo.
o	editar_vehiculo.jsp: Formulario para editar un vehículo existente.
o	eliminar_vehiculo.jsp: Página para eliminar un vehículo.
o	solicitud.jsp: Formulario para solicitar un vehículo.
o	disponibilidad.jsp: Página para consultar la disponibilidad de vehículos.
o	historial_solicitudes.jsp: Página para ver el historial de solicitudes de un usuario.

3. Controlador
•	Servlets: Reciben las solicitudes del usuario, procesan los datos y envían la respuesta a la vista correspondiente. 
o	LoginServlet: Maneja el inicio de sesión de usuarios.
o	RegistroServlet: Maneja el registro de nuevos usuarios.
o	CerrarSesionServlet: Cierra la sesión del usuario.
o	AgregarVehiculoServlet: Procesa la solicitud de agregar un nuevo vehículo.
o	GestionVehiculosServlet: Obtiene la lista de vehículos y la envía a gestion_vehiculos.jsp.
o	SolicitarVehiculoServlet: Procesa la solicitud de préstamo de un vehículo.
o	DisponibilidadServlet: Obtiene la lista de vehículos disponibles y la envía a disponibilidad.jsp.
o	ListaSolicitudesServlet: Obtiene la lista de solicitudes de un usuario y la envía a historial_solicitudes.jsp.

