# Roles y Capacidades en WordPress

WordPress gestiona los permisos de los usuarios mediante un sistema de **roles y capacidades**. Esto permite controlar lo que cada usuario puede o no puede hacer dentro del sitio.

---

## 1. **¿Qué son los Roles en WordPress?**

Un **rol** en WordPress es un conjunto de permisos asignados a un usuario. Existen seis roles predeterminados:

### **1.1 Administrador**
- Control total sobre el sitio web.
- Puede instalar y eliminar plugins y temas.
- Gestiona usuarios y contenido.

### **1.2 Editor**
- Puede publicar, editar y eliminar cualquier entrada o página, incluso las de otros usuarios.
- Gestiona categorías y etiquetas.

### **1.3 Autor**
- Puede publicar, editar y eliminar sus propias entradas.
- No puede modificar el contenido de otros usuarios.

### **1.4 Colaborador**
- Puede escribir y editar sus propias entradas, pero no publicarlas.
- Sus entradas deben ser aprobadas por un Editor o Administrador.

### **1.5 Suscriptor**
- Puede leer contenido y gestionar su propio perfil.
- No puede escribir ni editar entradas.

### **1.6 Super Administrador (Multisitio)**
- En instalaciones de WordPress Multisitio, controla todos los sitios dentro de la red.

---

## 2. **¿Qué son las Capacidades en WordPress?**

Las **capacidades** son permisos individuales que determinan qué acciones puede realizar un usuario dentro de WordPress. Cada rol tiene asignadas diferentes capacidades.

Ejemplos de capacidades:
- `edit_posts`: Permite editar entradas.
- `publish_posts`: Permite publicar entradas.
- `delete_users`: Permite eliminar usuarios.
- `manage_options`: Permite cambiar configuraciones del sitio.

Se pueden modificar o agregar capacidades a los roles usando código o plugins.

---

## 3. **Cómo Gestionar Roles y Capacidades**

### 3.1 Cambiar el Rol de un Usuario
1. Ve a **Usuarios > Todos los usuarios** en el panel de administración.
2. Edita un usuario y selecciona un nuevo rol en "Perfil".
3. Guarda los cambios.

### 3.2 Modificar Roles con WP-CLI
- **Listar roles disponibles:**
  ```
  wp role list
  ```
- **Añadir una capacidad a un rol:**
  ```
  wp cap add editor delete_users
  ```
- **Eliminar una capacidad de un rol:**
  ```
  wp cap remove editor delete_users
  ```

### 3.3 Plugins para Gestionar Roles
- **User Role Editor**: Permite modificar y crear roles personalizados.
- **Members**: Añade un sistema de permisos más detallado.

---

## 4. **Mejores Prácticas en la Gestión de Roles**

1. **Usar el Principio de Menos Privilegios**: Asigna a los usuarios solo los permisos que necesiten.
2. **Evitar Dar Acceso de Administrador a Todos**: Limita el número de administradores en tu sitio.
3. **Revisar Roles Periódicamente**: Asegúrate de que los permisos sigan siendo adecuados.
4. **Usar Plugins para Control Avanzado**: En sitios grandes, puede ser útil configurar permisos personalizados. Ejemplo UserRoleEditor.



