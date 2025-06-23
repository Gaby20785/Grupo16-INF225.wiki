## Nueva escala de Story Points:
* 1 punto: Tarea trivial, sin lógica.
* 2 puntos: Tarea simple, mínima lógica o visual.
* 3 puntos: Ligeramente más compleja que la anterior.
* 5 puntos: Complejidad baja-media; ya implica varios pasos o componentes.
* 8 puntos: Complejidad media-alta; lógica clara pero con riesgos o validaciones.
* 13 puntos: Alta complejidad, múltiples módulos, validaciones, coordinación.
* 15 puntos: Muy compleja, incluye sincronización, tiempo real, integraciones y riesgo elevado.

## Reestimación de las Historias de Usuario

### HU009: Interfaz intuitiva para usuarios no técnicos
* **Estimación:** 3.
* **Justificación:** Es una tarea con baja lógica, pero con implicaciones de experiencia de usuario que requieren algo de análisis visual y claridad de diseño.
* **Cambio de escala:** De 3 a 3 puntos.
* **Justificación del cambio:** Se mantiene el mismo valor porque el nuevo punto 3 refleja correctamente una tarea con mínima lógica pero con decisiones de diseño.
* **Análisis de precisión:** Fue bien estimada. Las decisiones se basan más en UX que en complejidad técnica. No hay cambios sustanciales en percepción de esfuerzo.

### HU010: Asignación de roles y permisos
* **Estimación:** 8.
* **Justificación:** Requiere lógica de backend, validaciones, protección de rutas, feedback visual, pruebas. Es funcionalidad clave pero modular.
* **Cambio de escala:** De 9 a 8.
* **Justificación del cambio:** Se ajusta mejor al punto medio-alto. No alcanza 13, ya que muchas partes ya están hechas y la lógica es clara.
* **Análisis de precisión:** En Hito 2 fue ligeramente sobreestimada. El avance práctico (más del 60% implementado) demuestra que no requería tanto como se pensó.

### HU011: Edición colaborativa de boletines
* **Estimación:** 15.
* **Justificación:** Requiere sincronización en tiempo real, detección de conflictos, registro de cambios, interfaz reactiva. Alta dificultad técnica.
* **Cambio de escala:** De 10 a 15.
* **Justificación del cambio:** Se eleva al máximo de la nueva escala, ya que es claramente la historia más compleja, con retos de concurrencia y colaboración simultánea.
* **Análisis de precisión:** En Hito 2 fue subestimada. No se había considerado el impacto de la sincronización real. Este cambio es fundamental para planificar correctamente.

### HU012: Accesibilidad para personas con discapacidad
* **Estimación:** 5.
* **Justificación:** La tarea tiene impacto visual, técnico y de estándares, pero puede apoyarse en frameworks y ajustes globales para cumplir criterios WCAG.
* **Cambio de escala:** De 7 a 5.
* **Justificación del cambio:** La nueva escala permite ubicarla mejor en un punto medio. No es trivial, pero tampoco involucra lógica o integraciones avanzadas.
* **Análisis de precisión:** Originalmente se sobreestimó. La realidad es que muchos elementos se automatizan y la personalización es moderada.

### HU013: Modo de colaboración con control de versiones
* **Estimación:** 13.
* **Justificación:** Manejo de versiones requiere persistencia, almacenamiento de históricos, restauración y visualización del historial. Lógica importante aunque no tiempo real.
* **Cambio de escala:** De 8 a 13.
* **Justificación del cambio:** En esta nueva escala se puede distinguir entre una complejidad media (8) y una alta como esta. No llega al nivel de sincronización en vivo, pero sí es técnicamente demandante.
* **Análisis de precisión:** En Hito 2 se subestimó. La lógica de versiones y recuperación suele ser más difícil de lo que parece por depender de control de cambios estructurado.

### HU014: Editor para la creación de boletines
* **Estimación:** 6.
* **Justificación:** Ya casi implementado. Incluyó integración de editor visual, guardado, exportación a PDF, pruebas. Complejidad técnica media.
* **Cambio de escala:** De 5 a 6.
* **Justificación del cambio:** Aunque no hay un punto 6 en la escala original, se ubica entre el 5 (media) y el 8 (media-alta), por lo tanto se usa como punto intermedio justificado.
* **Análisis de precisión:** La estimación anterior fue acertada. Se agrega un punto intermedio (6) por claridad. El esfuerzo fue real, pero manejable.