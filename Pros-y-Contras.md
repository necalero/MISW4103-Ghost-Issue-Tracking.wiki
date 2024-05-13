# Kraken

**Pros:**

1. **Facilidad para seguir el modelo BDD:** Kraken facilita la adopción del enfoque de Desarrollo Guiado por Comportamiento (BDD, por sus siglas en inglés), lo que permite a los equipos describir el comportamiento esperado de una aplicación de forma más clara y concisa.

2. **Adopción del patrón Given, When, Then:** La estructura de Kraken sigue el patrón Given, When, Then, lo que hace que la redacción de escenarios de prueba sea intuitiva y comprensible para todos los miembros del equipo, incluso aquellos sin experiencia técnica profunda.

3. **Reutilización de pasos de prueba:** Debido a que los pasos de prueba se definen de manera clara, estos pueden ser fácilmente reutilizados en diferentes escenarios de prueba, lo que aumenta la eficiencia y la reutilización del código de prueba.

**Contras:**

1. **Dificultad en la configuración:** Configurar Kraken puede ser complicado y llevar tiempo, especialmente para aquellos nuevos en la herramienta o en la automatización de pruebas en general.

2. **Curva de aprendizaje pronunciada:** La curva de aprendizaje de Kraken puede ser empinada para los nuevos usuarios, lo que requiere una inversión significativa de tiempo y recursos para dominar completamente la herramienta.

3. **Limitaciones en la referencia de elementos de la página:** Kraken puede carecer de facilidades para referenciar elementos específicos de la página, lo que puede dificultar la escritura de pruebas precisas y mantenibles en ciertos casos.

4. **Falta de documentación detallada:** Debido a que Kraken es un proyecto más pequeño en comparación con otras herramientas de pruebas E2E, experimenta una falta de documentación exhaustiva, lo que puede dificultar la resolución de problemas y el aprendizaje autodidacta para los usuarios nuevos.


# Cypress 
Pros y contras de hacer pruebas con Cypress
Pros:
 * Facilidad de uso:
   * Documentación completa y accesible.
   * Sin necesidad de configuraciones complejas.
   * Acceso directo a elementos del DOM.
 * Enfoque en la experiencia del usuario:
   * Permite probar flujos de usuario completos (end-to-end).
   * Ofrece herramientas de depuración intuitivas.
   * Facilita la creación de escenarios complejos con librerías.
Contras:
 * Sensibilidad a cambios:
   * Las pruebas pueden fallar fácilmente si cambia la estructura del DOM.
   * Requiere un mantenimiento constante.
 * Limitaciones:
   * No permite pruebas en múltiples pestañas.
   * No es compatible con todas las plataformas (móviles).
   * Requiere inicio de sesión en cada prueba, lo que puede generar bloqueos.
En resumen
Cypress es una herramienta poderosa para realizar pruebas de UI, pero es importante considerar sus limitaciones antes de implementarla. Su facilidad de uso y enfoque en la experiencia del usuario la convierten en una opción atractiva, pero la sensibilidad a cambios y las limitaciones técnicas pueden ser un factor determinante.


# BackstopJS:
tutorial para correr en el proyecto backstop y cypress : https://github.com/necalero/MISW4103-Ghost-Issue-Tracking/blob/main/CYPRESS/CYPRESS_README.md

Pros:

Facilidad de uso: BackstopJS proporciona una interfaz de línea de comandos simple y fácil de entender, lo que facilita la configuración y ejecución de pruebas de regresión visual.
Configuración flexible: Permite a los usuarios configurar una variedad de opciones, como la configuración de escenarios de prueba, la configuración de reglas de tolerancia y la generación de informes personalizables.

Integración con herramientas de automatización: Puede ser fácilmente integrado en flujos de trabajo de CI/CD (Continuous Integration/Continuous Deployment) y sistemas de automatización de pruebas.
Capturas de pantalla automáticas: Genera automáticamente capturas de pantalla de las diferencias entre las versiones anteriores y actuales de una aplicación web.

Compatibilidad multiplataforma: Es compatible con múltiples sistemas operativos, lo que lo hace ideal para equipos con diferentes configuraciones de desarrollo.

Contras:

Dependencia de motor de renderizado: Las pruebas de regresión visual dependen del motor de renderizado utilizado, lo que puede resultar en diferencias sutiles entre las imágenes capturadas y las representaciones reales de la página web.

Configuración inicial: Configurar las pruebas puede llevar tiempo, especialmente para proyectos grandes o complejos.

Limitaciones de cobertura: Aunque es útil para detectar cambios visuales, BackstopJS no puede detectar todos los problemas funcionales o de usabilidad en una aplicación web.

# ResembleJS:

Pros:

Comparación de imágenes precisa: ResembleJS utiliza algoritmos avanzados para comparar imágenes, lo que proporciona resultados precisos incluso en casos de diferencias sutiles.
Bajo nivel de ruido: Tiende a producir menos "falsos positivos" en comparación con otras herramientas de comparación de imágenes, lo que significa que es menos probable que informe diferencias irrelevantes.

Ligero: Es una biblioteca JavaScript ligera que puede ser fácilmente integrada en proyectos existentes sin añadir una carga significativa al rendimiento.

Personalizable: Permite a los usuarios ajustar parámetros como el umbral de diferencia y el tamaño del área de interés para adaptarse a las necesidades específicas del proyecto.

Licencia de código abierto: ResembleJS está disponible bajo una licencia de código abierto, lo que permite su uso gratuito y su contribución por parte de la comunidad.

Contras:

Requiere conocimientos de programación: A diferencia de las herramientas de prueba con interfaz gráfica de usuario, ResembleJS requiere conocimientos básicos de programación para su integración y uso.

Dependencia de JavaScript: Al ejecutarse en el navegador, está sujeto a las limitaciones de seguridad del navegador y puede ser menos adecuado para pruebas automatizadas en entornos de servidor.

No es una solución completa: Aunque es excelente para la comparación de imágenes, ResembleJS no proporciona características adicionales como la gestión de pruebas, la generación de informes o la integración con flujos de trabajo de CI/CD.
