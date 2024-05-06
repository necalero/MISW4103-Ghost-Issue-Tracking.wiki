

# Escenarios de prueba

### 1. Validar filtros de autores

Este test verifica la funcionalidad del filtro de autores en la página de publicaciones.

**Given:** Usuario entra a Ghost
**When:** Usuario visita la página de publicaciones y abre el menú del filtro de autores  
**Then:** El filtro debería mostrar "Todos los autores" como opción.

### 2. Validar Ordenar por Recientes

Este test valida las opciones de ordenamiento por recientes en la página de publicaciones.

**Given:** Usuario entra a Ghost 
**When:** Usuario visita la página de publicaciones y abre el menú del filtro reciente  
**Then:** El filtro debería mostrar las siguientes opciones:
- Más reciente
- Más antiguo
- Recientemente actualizado
- Tasa de apertura

### 3. Validar filtros de acceso

Este test verifica las opciones de filtro de acceso en la página de publicaciones.

**Given:** Usuario está conectado  
**When:** Usuario visita la página de publicaciones y abre el menú del filtro de acceso  
**Then:** El filtro debería mostrar las siguientes opciones:
- Todo el acceso
- Público
- Solo miembros
- Solo miembros pagos

### 4. Validar filtros de miembros

Este test valida las opciones de filtro de miembros en la página de publicaciones.

**Given:** Usuario está conectado  
**When:** Usuario visita la página de publicaciones y abre el menú del filtro de miembros  
**Then:** El filtro debería mostrar las siguientes opciones:
- Todas las entradas
- Entradas en borrador
- Entradas publicadas
- Entradas programadas
- Entradas destacadas

### 5. Crear nueva etiqueta

Este test demuestra la creación de una nueva etiqueta con un nombre dado.

**Given:** Usuario está conectado  
**When:** Usuario visita la página de creación de nueva etiqueta y llena el campo de nombre de la etiqueta  
**Then:** La nueva etiqueta con el nombre dado debería ser creada.

### 6. Validar etiqueta creada

Este test verifica si la etiqueta recién creada se muestra en la página de publicación de entradas.

**Given:** Usuario está conectado  
**When:** Usuario visita la página de publicaciones y abre el menú del filtro de etiquetas  
**Then:** El filtro debería mostrar la etiqueta recién creada.

### 7. Crear nueva página con dominio diferente

Este test simula la creación de una nueva página con una URL personalizada y contenido.

**Given:** Usuario está conectado  
**When:** Usuario visita el editor de nueva página, ingresa un título y contenido, y establece una URL personalizada  
**Then:** La nueva página debería ser creada con el título, contenido y URL especificados.

### 8. Crear nueva página y mostrar vista previa

Este test demuestra la creación de una nueva página y visualización de su vista previa.

**Given:** Usuario está conectado  
**When:** Usuario visita el editor de nueva página, ingresa un título y contenido, y hace clic en el botón "Vista previa"  
**Then:** La vista previa de la página debería ser mostrada.

### 9. Crear nuevo miembro

Este test muestra la creación de un nuevo miembro en la aplicación Ghost.

**Given:** Usuario está conectado  
**When:** Usuario visita la página de creación de nuevo miembro e ingresa un nombre y dirección de correo electrónico  
**Then:** El nuevo miembro con el nombre y correo electrónico especificados debería ser creado.

### 10. Crear nueva página

Este test describe los pasos para crear una nueva página con un título y contenido.

**Given:** Usuario está conectado  
**When:** Usuario visita el editor de nueva página, ingresa un título y contenido, y hace clic en "Publicar"  
**Then:** La nueva página debería ser creada y publicada.

### 11. Crear miembro ya existente

Este test muestra que se impide la creación de un miembro ya existente en la aplicación Ghost.

**Given:** Usuario está conectado  
**When:** Usuario visita la página de creación de nuevo miembro e ingresa un nombre y dirección de correo electrónico de un usuario que ya existe en el sistema. 
**Then:** El nuevo miembro con el nombre y correo electrónico especificados debería ser creado.

### 12. Validar búsqueda de posts por título (Validate Post Search by Title)
**Given** El usuario está logueado en la aplicación.
**When** El usuario visita la página de búsqueda de posts y realiza una búsqueda por título.
**Then** Deberían mostrarse los posts que coincidan con el término de búsqueda en el título.
### 13. Validar búsqueda de posts por estado "Borrador" (Validar búsqueda de entradas por estado Borrador)

**Given**: El usuario está autenticado en la aplicación.

**When**: El usuario visita la página de búsqueda de entradas y realiza una búsqueda por estado "Borrador".

**Then**: Deben mostrarse las entradas que coincidan con el término de búsqueda en el estado "Borrador".

### 14. Validar búsqueda de posts por estado "Programado" (Validar búsqueda de entradas por estado Programado)

**Given**: El usuario está autenticado en la aplicación.

**When**: El usuario visita la página de búsqueda de entradas y realiza una búsqueda por estado "Programado".

**Then**: Deben mostrarse las entradas que coincidan con el término de búsqueda en el estado "Programado".

### 15. Validar búsqueda de posts por estado "Publicado" (Validar búsqueda de entradas por estado Publicado)

**Given**: El usuario está autenticado en la aplicación.

**When**: El usuario visita la página de búsqueda de entradas y realiza una búsqueda por estado "Publicado".

**Then**: Deben mostrarse las entradas que coincidan con el término de búsqueda en el estado "Publicado".

### 16. Validar filtros recientes en las páginas (Validar filtros recientes en las páginas)

**Given**: El usuario está autenticado.

**When**: El usuario visita la página de entradas publicadas y abre el menú de filtro reciente.

**Then**: El filtro debería mostrar las siguientes opciones:
1. Más recientes
2. Más antiguas
3. Recientemente actualizadas

### 17. Validar filtros de acceso (Validar filtros de acceso)

Este test verifica las opciones de filtro de acceso en las páginas.

**Given**: El usuario está autenticado.

**When**: El usuario visita la sección de páginas y abre el menú de filtro de acceso.

**Then**: El filtro debería mostrar las siguientes opciones:
1. Todos los accesos
2. Público
3. Solo miembros
4. Solo miembros pagados

### 18. Validar filtros de estado de página (Validar filtros de estado de página)

Este test valida las opciones de filtro de estado de la página en las páginas.

**Given**: El usuario está autenticado.

**When**: El usuario visita la sección de páginas y abre el menú de filtro de estado de la página.

**Then**: El filtro debería mostrar las siguientes opciones:
1. Todas las entradas
2. Entradas de borrador
3. Entradas publicadas
4. Entradas programadas
5. Entradas destacadas

### 19. Crear nueva entrada y publicarla (Crear nueva entrada y publicarla)

Este test simula la creación de una nueva entrada y su publicación.

**Given**: El usuario está autenticado.

**When**: El usuario visita el editor de nuevas entradas, ingresa un título y contenido.

**Then**: El usuario publica la entrada.

### 20. Eliminar una entrada (Eliminar una entrada)

Este test simula la eliminación de una entrada.

**Given**: El usuario está autenticado.

**When**: El usuario visita la sección de entradas.

**Then**: El usuario elimina una entrada.

### 21. Crear nueva entrada y programarla (Crear nueva entrada y programarla)

Este test simula la creación de una nueva entrada y su programación.

**Given**: El usuario está autenticado.

**When**: El usuario visita el editor de nuevas entradas, ingresa un título y contenido.

**Then**: El usuario programa la entrada.