### Se consideraron los siguientes endpoints:
* Inicio de sesión (login.php)
* Creación de usuarios (crear_usuario.php)

Estos endpoints están relacionados con las historias de usuario H0003: Usuarios y HU010: Asignación de roles y permisos.

### Y se diseñaron los siguientes pasos de prueba:

![image](https://github.com/user-attachments/assets/30de7689-e882-4a8e-85de-5ce3a229b41a)

_Nota: No se incluyeron casos frontera (por ejemplo: contraseñas extremadamente largas o campos vacíos). Esto se debe a que se decidió controlar los límites de entrada mediante validaciones en el formulario HTML, lo que evita que se envíen datos fuera del rango esperado al servidor._

### Los propósitos de cada prueba son: 
1. Verificar que un usuario con credenciales correctas pueda iniciar sesión satisfactoriamente.
2. Validar que el sistema no permita el acceso si la contraseña no coincide, aunque el correo exista.
3. Confirmar que el sistema rechaza intentos de inicio de sesión con correos no registrados.
4. Comprobar que se pueda registrar un usuario nuevo con datos válidos.
5. Asegurar que el sistema impida registrar un usuario con un correo ya existente.

### Luego de implementar las pruebas en python se obtuvo los siguientes resultados: 

![image](https://github.com/user-attachments/assets/9b38eca9-9c51-4379-ae7c-67e55f381b51)
 