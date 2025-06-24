# Prueba 1: Inicio de Sesión

## Justificación: 
El inicio de sesión es una funcionalidad crítica del sistema, ya que todos los usuarios deben pasar por este punto para acceder a sus secciones correspondientes. Si esta operación se vuelve lenta o falla bajo carga, el sistema completo se vuelve inaccesible.

## Plan de pruebas:
**Número de usuarios(Threads):** 100

**Ramp-up period:** 20 segundos.

**Endpoint probado:** login.php

**Resultado esperado:** Respuesta en menos de 1 segundo para cada usuario.

La solicitud se realizó con los siguientes datos:

![image](https://github.com/user-attachments/assets/f1ae8861-27d8-4a1f-9409-9f6ec4ee6b22)

## Resultados obtenidos: 
![image](https://github.com/user-attachments/assets/b84533b2-8d9d-401c-8316-26640cc282fe)
![image](https://github.com/user-attachments/assets/38ed8aaa-b320-43eb-a3ac-320abc4e6403)

## Análisis de los Resultados
El sistema respondió exitosamente a una carga de 100 usuarios concurrentes con tiempos muy por debajo del umbral aceptable (1 segundo), mostrando un buen rendimiento en condiciones normales. El tiempo promedio de respuesta fue de 70 ms lo que refleja un buen diseño del backend y una base de datos que responde de manera eficiente a las solicitudes del sistema. Adicionalmnete se incrementó de forma progresiva la cantidad de usuarios en las pruebas para identificar el punto de quiebre, como resultado se obtuvo que con alrededor de 2500 usuarios simulados en 20 segundos se comienza a obtener una tasa de error creciente, lo cual es esperable, ya que no se cuenta con una infraestructura de alto rendimiento ni balanceadores de carga.

# Prueba 2: Creación de Usuarios

## Justificación: 
El sistema permite que administradores creen nuevos usuarios. Esta prueba evalúa si el sistema mantiene la estabilidad cuando se realizan muchas solicitudes de creación al mismo tiempo, lo cual es importante para escalabilidad.

## Plan de pruebas:
**Número de usuarios(Threads):** 50

**Ramp-up period:** 20 segundos.

**Endpoint probado:** crear_usuario.php

**Resultado esperado:** Respuesta en menos de 1 segundo para cada usuario.

La solicitud se realizó con los siguientes datos:
![image](https://github.com/user-attachments/assets/e7ef8785-0516-4567-941e-f1b56fc341a4)

## Resultados obtenidos: 
![image](https://github.com/user-attachments/assets/10a38406-63d0-4f30-984b-fd68b4231fc8)
![image](https://github.com/user-attachments/assets/cca0a754-6129-4f26-bd8f-0c4ecb168810)

## Análisis de los Resultados:
El sistema respondió exitosamente al registro de 50 usuarios en un tiempo de 20 segundos, obteniéndose un tiempo de respuesta promedio de 90ms y un máximo de 109 ms. Estos resultados reflejan un buen desempeño del sistema, ya que la operación implica escritura en la base de datos y aun así el tiempo de respuesta se mantuvo muy por debajo del umbral previamente definido. La prueba demuestra que el servidor y la lógica backend están correctamente optimizados para esta operación, permitiendo una alta concurrencia sin pérdida de estabilidad ni incremento significativo en los tiempos de respuesta.

# Prueba 3: Edición de Boletines

## Justificación:
La edición de boletines es una funcionalidad crítica del sistema, ya que los editores utilizan esta función con frecuencia. Es necesario evaluar si es posible que múltiples usuarios editen boletines simultáneamente sin que el sistema falle o se degrade el rendimiento.

## Plan de pruebas:
**Número de usuarios(Threads):** 30

**Ramp-up period:** 20 segundos.

**Endpoint probado:** editar.php

**Resultado esperado:** Respuesta en menos de 1 segundo para cada usuario.

La solicitud se realizó con los siguientes datos:
![image](https://github.com/user-attachments/assets/9f5af09d-c5e6-4eb5-b4ba-f02d13ae6e82)


## Resultados obtenidos: 
![image](https://github.com/user-attachments/assets/78ac1701-d375-4d1d-b263-cfee61717f9c)
![image](https://github.com/user-attachments/assets/b949afde-1eba-4092-ba05-09305030dccc)

## Análisis de los Resultados
El sistema respondió exitosamente a la edición de boletines por 30 usuarios en un tiempo de 20 segundos, obteniéndose como resultado un tiempo de respuesta promedio de 40 ms y un máximo de 62 ms. Estos valores indican que el endpoint guardar.php tiene un buen rendimiento y es eficiente bajo condiciones de carga moderada, respondiendo muy por debajo del umbral esperado de 1 segundo. Esto sugiere que el sistema maneja correctamente las solicitudes simultáneas de escritura, al menos cuando la cantidad de usuarios no alcanza niveles extremos.
