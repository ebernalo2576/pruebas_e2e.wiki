# Pruebas Automatizadas equipo 7

## Listado de Funcionalidades:

- **Login**: Esta funcionalidad permite la autenticación de un usuario en Ghost Admin y es requerida para cualquier acción dentro de la aplicación

- **Post**: Esta funcionalidad permite la visualización, creación, modificación, eliminación y en general la administración de las Publicaciones o "Post" dentro de Ghost Admin, los cuales son contenido en texto e imágenes generados por un autor sobre un tema en particular orientado a una audiencia específica o bien para el público en general.

- **Tag**: Permite la visualización, creación, modificación, eliminación y en general la administración de las etiquetas o "Tags" asociados a un Post o Publicación dentro de Ghost

- **Página**: Esta funcionalidad permite la visualización, creación, modificación, eliminación y en general la administración de las Páginas o "Pages", las cuales son vistas adicionales personalizadas que pueden agregarse a un sitio en Ghost, las cuales se pueden acceder desde un menú superior en la página y que pueden mostrar otros posts o contenido en particular.

- **Miembros**: Esta funcionalidad permite la visualización, creación, modificación, eliminación y en general la administración de Miembros, los cuales son usuarios con acceso al contenido publicado en el Sitio generado por Ghost.


## Listado de Escenarios

### 1. Login
   - EP001 - Debería permitir iniciar sesión con un usuario existente

### 2. Post
   - EP002 - Debería permitir crear un post con un título y descripción aleatoria
   - EP003 - Debería mostrar los posts creados en la lista de posts
   - EP004 - Debería visualizar un post y validar título y contenido
   - EP005 - Debería permitir al usuario editar un post existente
   - EP006 - Debería permitir despublicar un post existente
   - EP007 - Debería permitir al usuario eliminar un post existente

### 3. Tag
   - EP008 - Debería permitir crear y visualizar un nuevo tag
   - EP009 - Debería permitir editar un tag existente
   - EP010 - Debería permitir eliminar un tag y verificar que ya no esté en la lista

### 4. Página
   - EP011 - Debería permitir crear y visualizar una nueva página
   - EP012 - Debería permitir ver una página existente en la lista de páginas
   - EP013 - Debería validar los detalles de una página existente
   - EP014 - Debería permitir al usuario editar una página existente
   - EP015 - Debería permitir despublicar una página existente
   - EP016 - Debería permitir eliminar una página existente

### 5. Miembro
   - EP017 - Debería permitir crear y visualizar un nuevo miembro
   - EP018 - Debería permitir ver la lista de miembros
   - EP019 - Debería permitir al usuario editar un miembro existente
   - EP020 - Debería permitir eliminar un miembro existente

---
