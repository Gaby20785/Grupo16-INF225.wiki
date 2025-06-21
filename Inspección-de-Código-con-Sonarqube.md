# Inspección de Código con Sonarqube

## Sección seleccionada
Se decidió analizar todos los archivos relacionados con la página de inicio, los cuales corresponen a:
* init.html
* login.php
* styles-init.css
* scripts.js

## Justificación:
Se consideró a la página de inicio como una sección relevante del proyecto debido a que es el primer punto de contacto del usuario con el sistema, permitiendo que los usuarios ingresen a su cuenta y restringiendo las partes del sistema a las que pueden acceder dependiendo de su tipo de rol, lo que resulta fundamental para la navegación y seguridad del sistema. Adicionalmente, estos arhcivos han sido modificados en múltiples ocasiones por distintos integrantes del equipo, lo que hace que su mantenibilidad sea especialmente importante para evitar errores o inconsistencias futuras.

## Análisis de SonarCloud
Al analizar los archivos seleccionados con SonarCloud se obtuvieron los siguientes resultados:
![image](https://github.com/user-attachments/assets/7cfc873e-1236-4a30-9251-196f5c08a2b5)

## Quality Issues
Al ingresar a la sección de issues se encontraron los siguientes quality issues:
![image](https://github.com/user-attachments/assets/d0afa2e2-808e-4d48-9df7-f7a4d0d65039)
Se seleccionaron los dos primeros issues por su impacto en la calidad del código.

### Issue 1: Paréntesis innecesarios en require_once
![image](https://github.com/user-attachments/assets/2eb906b5-1270-4cb2-bb5b-8de63ef37455)

**Descripción:** Se utilizó la instrucción require_once() con paréntesis, lo cual no es necesario y puede reducir la legibilidad del código.

**Impacto:** Mantenibilidad

**Severidad:** Alta

**Archivo afectado:** login.php

**Recomendación de SonarCloud:** Remove the parentheses from this "require_once" call.

![image](https://github.com/user-attachments/assets/4e8e0139-e7d1-4175-a32d-a51d3305a683)

**Acción tomada**: Se decidió aplicar la recomendación ya que la corrección era simple y rápida, y la severidad del impacto en la mantenibilidad era alta. Esto mejora la claridad del código y previene comportamientos inesperados o errores sutiles.

### Issue 2: Uso de require_once en lugar de namespaces (use)
![image](https://github.com/user-attachments/assets/a8499cee-eb6f-4ddf-9e16-1eb865639ad0)

**Descripción:** Se utilizó require_once para importar dependencias en lugar del mecanismo de namespaces con use, que permite organizar el código de forma más estructurada, evitando conflictos y mejorando la escalabilidad del sistema.

**Impacto:** Mantenibilidad

**Severidad:** Medio

**Archivo afectado:** login.php

**Recomendación de SonarCloud:** Replace "require_once" with namespace import mechanism through the "use" keyword.

![image](https://github.com/user-attachments/assets/fe3460e2-ffa3-4f51-b3d8-4f8621be5ecf)

**Acción tomada**: Si bien el impacto en la mantenibilidad es considerado medio, se optó por no aplicar esta recomendación debido a que el proyecto no utiliza Composer ni un sistema de autoloading. Para usar namespaces sería necesario reorganizar por completo la estructura del código, lo cual no es viable en esta etapa final del proyecto.

### Otros Quality Issues Resueltos

![image](https://github.com/user-attachments/assets/0eed2d33-df00-499d-ab32-826e36e6ee04)

Además de los dos quality issues principales seleccionados, se resolvieron otros dos problemas menores identificados durante la inspección de código:

* Se eliminó una etiqueta de cierre ?> innecesaria en un archivo PHP, siguiendo buenas prácticas para evitar errores de salida no deseada.
* Se corrigió una declaración duplicada de la propiedad border-radius en la hoja de estilos styles-init.css, lo que mejora la claridad del código y previene posibles inconsistencias en el diseño.