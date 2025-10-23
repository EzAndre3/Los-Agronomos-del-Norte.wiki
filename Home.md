# AWAQ
## Los Agrónomos del Norte Wiki

**Home**
Esta app es para celulares Android y ayuda a los agricultores a guardar y reportar datos del campo de manera fácil usando un formulario. En el formulario puedes tomar fotos, agregar ubicación y funciona aunque no haya internet. Los reportes se envían con un botón tienes que estar conectado al internet.

**Arquitectura**
* La app está hecha en Android usando Kotlin y Jetpack Compose.
* Cuando llenas un reporte, la app lo guarda primero en tu teléfono local usando Room.
* Hay una función por botón (WorkManager) que manda tus datos al servidor cuando tienes señal.
* Las fotos y reportes siempre se guardan aunque estés sin conexión y luego se envían con el botón.
* La ubicación se obtiene automáticamente con el GPS.
* Cuando tienes internet en la pantalla inicial te muestra tu ubicacion y te da algunos datos utiles como, temperatura, humedad, viento, etc. .

**Diagrama De Funcionalidad Principal**
* [Pantalla Registro] -> [Llenas credenciales y datos personales] -> [Validación de creación de credenciales en Base de datos] -> [Pantalla Inicio de Sesión] -> [Agregas Credenciales creadas] -> [Validación de existencia de credenciales] -> [Guarda token de usuario] -> [Pantalla Dashboard] -> [Pantalla Formulario] -> [Llenas datos en formulario] -> [Agregas imagen cámara/galería] -> [Agrega Formulario a Room] -> [Pantalla Dashboard] -> [Presiona botón de Sync] -> [Verifica formularios no sincronizados] -> [Envía formularios no sincronizados uno a uno] -> [Cada formulario valida la respuesta de el endpoint] -> [Bloquea formularios sincronizados]

**Modelo de datos de formulario**
id | cultivo | FechaSiembra | Humedad | MetodoHumedad | PH | MetodoPH | AlturaPlanta | MetodoAltura | estadoFenologico | DensidadDeFollaje | ColorFollaje | EstadoFollaje | Observaciones | FechaRegistrto | HoraRegistro | Estado | location_label | Imagen

**Sincronización y funcionamiento sin internet**
* Lo que registres se guarda primero en el local de tu celular.
* La app manda tus reportes al servidor cuando ve que tienes internet.
* Si falla al enviar, la app detiene el proceso de sincronización de los registros, bloquea los que si puedo enviar y mantiene los que no se pudieron enviar.

**Seguridad**
* Nadie puede ver tus datos si no forma parte del proyecto y tiene permiso.
* Los reportes están protegidos por un token, tanto en tu teléfono como cuando se envían.
* La base de datos esta protegida por un auth para que no cualquiera pueda usar las endpoints.

**Permisos Android**
* Solo se pide tu ubicación si vas a hacer un reporte que la necesita.
* No requiere permisos de galería ni de cámara por que solo tiene acceso a la imagen que seleccionas en la galería o que tomas com la cámara después de darle aceptar.

**Mejoras y próximos pasos**
Chat de Inteligencia Artificial para diagnostico agrónomo.
Opción para agregar foto de perfil.
Comunicación entre la app y los sensores IoT.
Notificaciones push para alertas de mal clima.
Pantalla de Comunidad para poder hablar con otros agrónomos y pedir consejos.