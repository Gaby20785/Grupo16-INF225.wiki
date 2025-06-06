_**Concern 1: Seguridad de la Información**_

* **Impacto en atributos de calidad:** Seguridad.

* **Explicación:** El cliente requiere que la información manejada por el sistema esté protegida contra accesos no autorizados y posibles vulnerabilidades. Es esencial asegurar que solo usuarios autorizados, como especialistas o administradores, puedan editar, publicar o eliminar los boletines.

* **Impacto en decisiones de arquitectura:** Se hace necesario implementar mecanismos de autenticación y autorización robustos, así como conexiones seguras (HTTPS) para la transmisión de datos. También se debe proteger el sistema contra ataques comunes como inyecciones SQL y XSS mediante validación y sanitización de entradas. Estas decisiones influyen directamente en el diseño del backend, la configuración del servidor web y la elección de frameworks.

* **Análisis del diseño actual:** El sistema utiliza XAMPP con Apache y MySQL, pero no se especifica el uso de medidas avanzadas de seguridad. Se ha implementado control de sesión para cada tipo de usuario, pero aún no se aplican políticas estrictas de validación ni protección activa frente a ataques comunes. Tampoco se aplican cifrados para archivos o formularios sensibles.

**Trade-offs y riesgos:**

* **Trade-off:** La inclusión de capas adicionales de seguridad puede aumentar la complejidad del desarrollo y tener un impacto leve en el rendimiento.

* **Riesgo:** La falta de controles adecuados podría permitir que usuarios no autorizados accedan o alteren boletines, afectando la credibilidad del sistema o provocando filtraciones de información.

***

_**Concern 2: Escalabilidad y Mantenibilidad**_

* **Impacto en atributos de calidad:** Escalabilidad y mantenibilidad.

* **Explicación:** El sistema debe poder adaptarse a un aumento en el número de usuarios, además de facilitar la evolución tecnológica y corrección de errores a largo plazo. La mantenibilidad permite modificar funcionalidades sin afectar al resto del sistema, y la escalabilidad permite responder eficientemente ante mayor demanda.

* **Impacto en decisiones de arquitectura:** Es necesario diseñar una arquitectura modular que permita añadir o sustituir componentes sin impacto generalizado. También debe separarse la lógica de presentación, negocio y datos para aislar responsabilidades y facilitar futuras actualizaciones.

* **Análisis del diseño actual:** En el repositorio no se detallan prácticas ni patrones arquitectónicos claros (como MVC o arquitectura en capas) que ayuden a mantener y escalar el sistema. La documentación técnica también es limitada.

**Trade-offs y riesgos:**

* **Trade-off:** Invertir en una arquitectura escalable y mantenible desde el inicio puede requerir mayor tiempo y esfuerzo inicial.

* **Riesgo:** Si no se atienden estos aspectos, el sistema podría volverse rígido y difícil de evolucionar, acumulando deuda técnica con el tiempo, lo que limitaría su crecimiento y sostenibilidad.

***

_**Concern 3: Usabilidad y Experiencia del Usuario**_

* **Impacto en atributos de calidad:** Usabilidad y eficiencia.

* **Explicación:** El sistema será utilizado por especialistas/editores que no necesariamente tienen experiencia técnica, por lo que es esencial que las interfaces de edición, carga y consulta de boletines sean claras, intuitivas y funcionales. Una buena experiencia de usuario facilita la adopción del sistema y reduce errores.

* **Impacto en decisiones de arquitectura:** El diseño debe priorizar interfaces intuitivas, accesibles y compatibles con múltiples dispositivos. Además, los flujos de navegación deben optimizarse para minimizar la carga cognitiva. Esto influye en la estructura del frontend, la elección de frameworks visuales, y la interacción con la lógica del sistema.

* **Análisis del diseño actual:** El sistema utiliza TinyMCE para facilitar la edición de boletines y se han incorporado plantillas HTML para cada categoría. Sin embargo, aún no se han realizado pruebas de usabilidad con usuarios reales, ni se ha garantizado aún la accesibilidad.

**Trade-offs y riesgos:**

* **Trade-off:** Diseñar una interfaz intuitiva y accesible puede consumir más recursos en etapas tempranas del desarrollo.

* **Riesgo:** Si se descuida la usabilidad, el sistema puede volverse confuso para los usuarios finales, aumentando la probabilidad de errores, reduciendo la eficiencia y dificultando su adopción.

***

_**Conclusión de los Trade-offs y Riesgos Potenciales**_

* **Seguridad vs. Rendimiento y Simplicidad:** Implementar mecanismos de seguridad robustos (como cifrado, control de accesos por rol, validación exhaustiva) puede generar una carga adicional en el rendimiento del sistema, además de aumentar la complejidad del desarrollo. Si se prioriza la seguridad sin una planificación adecuada, puede ralentizar los ciclos de desarrollo y complicar la depuración.

* **Escalabilidad y Mantenibilidad vs. Tiempo de Desarrollo:** Adoptar una arquitectura modular y desacoplada (por capas o siguiendo patrones como MVC) favorece la evolución y mantenimiento del sistema, pero requiere más esfuerzo de diseño y tiempo en las primeras etapas del proyecto. Esto puede entrar en conflicto con deadlines ajustados o entregas incrementales frecuentes exigidas en proyectos ágiles.

* **Usabilidad vs. Recursos de Desarrollo:** Diseñar interfaces altamente usables implica realizar pruebas con usuarios, iterar sobre prototipos y aplicar buenas prácticas de UX/UI, lo que puede implicar un mayor consumo de tiempo y recursos. En entornos con recursos limitados, enfocarse excesivamente en la experiencia del usuario podría desviar esfuerzos de funcionalidades core del sistema.

* **Mantenibilidad vs. Acoplamiento Tecnológico:** El uso de herramientas como XAMPP y tecnologías particulares puede facilitar el desarrollo inicial (por familiaridad o simplicidad), pero si no se abstrae adecuadamente la lógica del negocio, puede generar un acoplamiento fuerte con la plataforma y dificultar futuras migraciones o escalabilidad a entornos más robustos.