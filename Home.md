# Funcionalidades bajo prueba

1. Ver lista de publicaciones
2. Crear etiqueta
3. Crear página
4. Crear miembro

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