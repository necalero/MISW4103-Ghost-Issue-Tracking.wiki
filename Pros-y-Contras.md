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


## Cypress 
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
