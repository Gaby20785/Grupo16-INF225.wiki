Como parte de esta iteración, se realizó una evaluación del código desarrollado durante los hitos anteriores, centrado principalmente en las funcionalidades asociadas a la historia de usuario **HU010: Asignación de roles y permisos**, historia que se utilizó como base para las pruebas.

En el hito 3 se testearon las funcionalidades de inicio de sesión y registro de usuarios, obteniendo en general los resultados esperados. Sin embargo, durante las pruebas del formulario de registro, se identificó un error crítico al intentar registrar un usuario con un correo ya existente en la base de datos. En lugar de manejarse adecuadamente, el sistema arrojaba un error fatal. 

A partir de lo anterior, se realizaron ajustes en el código para manejar correctamente este caso de error. El archivo modificado fue:

* crear_usuario.php

Una vez realizadas las modificaciones, se repitieron las pruebas, obteniendo resultados exitosos para todos los casos:

![Nuevos_Resultados](https://github.com/user-attachments/assets/8c4d4023-0a93-42af-a911-0802240eb214)

Tal como se detalla en el apartado de [Concerns](https://github.com/Gaby20785/Grupo16-INF225/wiki/Concerns), al analizar la arquitectura del sistema se detectaron vulnerabilidades importantes en cuanto a seguridad, especialmente en el manejo de contraseñas y consultas SQL. A partir de lo anterior, se realizaron modificaciones en el código, implementando password_hash para proteger las contraseñas y utilizando prepare() y bind_param() para prevenir inyecciones SQL. Los archivos modificados fueron: 

* editar_usuario.php
* administrador.php
* crear_usuario.php

Tras la evaluación, se concluyó que no es necesario modificar artefactos adicionales (como diagramas, modelo de dominio, etc.).
