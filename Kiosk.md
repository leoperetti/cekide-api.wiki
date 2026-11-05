## Kiosk: registro de asistencia desde un dispositivo compartido

Kiosk permite utilizar una tablet fija en el gimnasio para registrar la asistencia de los alumnos **sin que cada uno tenga que iniciar sesión**. El dispositivo utiliza su propia sesión para enviar los registros.

### Funcionamiento

1. **Configuración y activación:** el personal configura el kiosco y lo activa mediante un código.
2. **Sesión temporal:** una vez activado, el dispositivo utiliza un token con una vigencia de **12 horas**.
3. **Registro de asistencia:** durante ese período, los alumnos pueden registrar su asistencia desde la tablet. Cada registro queda asociado al kiosco que lo generó.
4. **Vencimiento o revocación:** al vencer el token, el dispositivo necesita una nueva sesión para seguir operando. También se puede revocar su sesión si se pierde o deja de utilizarse.

### Entidades relacionadas

- **`KioskSession.cs`** representa el ciclo de vida de la sesión del kiosco: activación, vigencia temporal y revocación.
- **`Attendance.cs`** contempla las asistencias registradas desde un kiosco, permitiendo identificar su origen.

> La sesión pertenece al dispositivo, no al alumno. Esto evita que cada alumno deba iniciar sesión en una tablet compartida y permite mantener la trazabilidad de las asistencias.