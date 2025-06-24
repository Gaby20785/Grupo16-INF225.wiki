## Sección seleccionada
Se decidió analizar todos los archivos relacionados con la página de inicio, los cuales corresponden a:
* init.html
* login.php
* styles-init.css
* scripts.js

## Justificación:
Se consideró a la página de inicio como una sección relevante del proyecto debido a que es el primer punto de contacto del usuario con el sistema, permitiendo que los usuarios ingresen a su cuenta y restringiendo las partes del sistema a las que pueden acceder dependiendo de su tipo de rol, lo que resulta fundamental para la navegación y seguridad del sistema. Adicionalmente, estos archivos han sido modificados en múltiples ocasiones por distintos integrantes del equipo, lo que hace que su mantenibilidad sea especialmente importante para evitar errores o inconsistencias futuras.

## Análisis de SonarCloud
Al analizar los archivos seleccionados con SonarCloud se obtuvieron los siguientes resultados:
![image](https://github.com/user-attachments/assets/7cfc873e-1236-4a30-9251-196f5c08a2b5)

## Quality Issues
Al ingresar a la sección de issues se encontraron los siguientes quality issues:
![image](https://github.com/user-attachments/assets/d0afa2e2-808e-4d48-9df7-f7a4d0d65039)
Se seleccionaron el primer y el último issue debido a su severidad: alta en mantenibilidad y media en confiabilidad, respectivamente.

### Issue 1: Paréntesis innecesarios en require_once
![image](https://github.com/user-attachments/assets/2eb906b5-1270-4cb2-bb5b-8de63ef37455)

**Descripción:** Se utilizó la instrucción require_once() con paréntesis, lo cual no es necesario y puede reducir la legibilidad del código.

**Impacto:** Maintainability

**Severidad:** Alta

**Archivo afectado:** login.php

**Recomendación de SonarCloud:** Eliminar los paréntesis de "require_once".

![image](https://github.com/user-attachments/assets/4e8e0139-e7d1-4175-a32d-a51d3305a683)

**Acción tomada**: Se decidió aplicar la recomendación, ya que la corrección era simple y rápida, y la severidad del impacto en la mantenibilidad era alta. Esto mejora la claridad del código y previene comportamientos inesperados o errores sutiles.

![image](https://github.com/user-attachments/assets/941d8ba0-4b87-4663-b522-c8839562d89c)


### Issue 2: Propiedad CSS duplicada border-radius

![image](https://github.com/user-attachments/assets/882dd907-2651-4aee-9e27-d0bbe574dba2)

**Descripción:** Se declaró border-radius dos veces para el mismo selector, lo que causa ambigüedad sobre qué valor prevalece.

**Impacto:** Reliability

**Severidad:** Media

**Archivo afectado:** styles-init.css

**Recomendación de SonarCloud:** Eliminar la propiedad duplicada “border-radius”.

![image](https://github.com/user-attachments/assets/94b7ce7b-40a7-4d67-99ae-21ea162544c8)
![image](https://github.com/user-attachments/assets/6a433128-0012-47bc-8e65-ff6f3197203a)

**Acción tomada**: Se decidió aplicar la recomendación ya que la corrección era simple y rápida, y la severidad del impacto en la confiabilidad era media. De esta forma se asegura la consistencia en el diseño, evitando comportamientos inesperados.
![image](https://github.com/user-attachments/assets/4b8bb17b-40b1-4385-a30f-93831fc0480d)


### Otro Quality Issue Resuelto

![image](https://github.com/user-attachments/assets/7c5c1455-df15-44bb-a625-aa62b03044c3)

Además de los dos quality issues principales seleccionados, se resolvió otro problema identificado durante la inspección de código, con un impacto bajo en la mantenibilidad, el cambio realizado fue:

* Se eliminó una etiqueta de cierre ?> innecesaria en un archivo PHP, siguiendo buenas prácticas para evitar errores de salida no deseada.

![image](https://github.com/user-attachments/assets/1a67b771-18f2-40de-b20f-7bafb166f5af)


## Nuevo Análisis de SonarCloud
Al analizar los archivos seleccionados con SonarCloud, luego de haber realizado los cambios en el código, se obtuvieron los siguientes resultados:
![image](https://github.com/user-attachments/assets/680bab8c-877d-4012-9d2e-9e6ec7493ab6)
![image](https://github.com/user-attachments/assets/c05cd6b8-e5a4-4053-aeca-689dff46840a)