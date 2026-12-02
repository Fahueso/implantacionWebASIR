# Sistema de Archivos de WordPress

El sistema de archivos de WordPress es la estructura que contiene todos los elementos necesarios para el funcionamiento del CMS. Comprender su organización es crucial para realizar personalizaciones, solucionar problemas, actualizar y proteger el sitio de manera eficiente.

---

## 1. **Estructura Básica del Sistema de Archivos**

### 1.1 Qué trae la descarga

Al descomprimir WordPress, la estructura es esta:

```
/wordpress
├── wp-admin/
├── wp-content/
├── wp-includes/
├── index.php
├── wp-blog-header.php
├── wp-load.php
├── wp-settings.php
├── wp-config-sample.php
├── wp-login.php
├── wp-cron.php
├── xmlrpc.php
├── readme.html
├── license.txt
└── (otros: wp-activate.php, wp-signup.php, wp-comments-post.php, wp-mail.php...)
```

### 1.2 Qué se crea después

Estos archivos **no vienen en la descarga**, se generan durante el uso:

- **`wp-config.php`**: se crea en la instalación (o lo copias tú desde `wp-config-sample.php`).
- **`.htaccess`**: lo crea WordPress al guardar los enlaces permanentes (en Apache).
- **`wp-content/uploads/`**: se crea con la primera subida de archivos.
- **`wp-content/mu-plugins/`**: no existe por defecto; lo creas tú si lo necesitas.
- **`wp-content/languages/`**: aparece al instalar traducciones.

---

## 2. **Directorios Principales**

### 2.1 `/wp-admin`

- **Descripción:** Contiene los archivos del panel de administración de WordPress.
- **Funciones clave:**
  - Pantallas de gestión de contenido, usuarios y ajustes.
  - Los archivos de este directorio **no se modifican**: cada actualización del núcleo los sobrescribe.
- **Archivos importantes:**
  - `admin.php`: arranque común de las pantallas del panel.

### 2.2 `/wp-content`

- **Descripción:** Aquí se almacena todo el contenido personalizado del sitio. Es el único directorio pensado para tus cambios y **se conserva en las actualizaciones del núcleo**.
- **Subdirectorios clave:**
  - `/themes`: temas instalados.
  - `/plugins`: plugins instalados.
  - `/uploads`: imágenes, documentos y otros archivos subidos, organizados por año/mes.
  - `/mu-plugins`: plugins "must-use", que se cargan automáticamente y no se pueden desactivar desde el panel (hay que crear la carpeta).
  - `/languages`: archivos de traducción.
- **Archivos "drop-in" opcionales:** algunos plugins de caché o rendimiento colocan aquí archivos como `object-cache.php` o `advanced-cache.php`, que WordPress carga de forma especial.

### 2.3 `/wp-includes`

- **Descripción:** Contiene las librerías y clases del núcleo de WordPress.
- **Funciones clave:**
  - Consultas (`WP_Query`), usuarios, API REST, gestión de medios, etc.
  - No contiene configuración del sitio: la configuración está en `wp-config.php` y en la base de datos.
- **Archivos importantes:**
  - `functions.php`: funciones globales del núcleo. **No es el mismo archivo** que el `functions.php` de un tema.
  - `class-wp.php`: define la clase `WP`, que interpreta la URL de la petición y decide qué contenido mostrar.
- **No se modifica**: se sobrescribe en cada actualización.

---

## 3. **Archivos Clave en la Raíz**

### 3.1 Flujo de arranque

Cuando alguien visita una página, la carga sigue esta cadena:

```
index.php → wp-blog-header.php → wp-load.php → wp-config.php → wp-settings.php
```

### 3.2 `index.php`

- **Función:** Punto de entrada de las visitas al sitio. Carga `wp-blog-header.php`.
- **Nota:** No se modifica.

### 3.3 `wp-load.php`

- **Función:** Localiza `wp-config.php` (en la raíz o un nivel por encima) y carga `wp-settings.php`.

### 3.4 `wp-settings.php`

- **Función:** Arranca realmente WordPress: define constantes, carga el núcleo, los plugins y el tema.

### 3.5 `wp-config.php`

- Este fichero ya se estudió en el apartado anterior.

### 3.6 `.htaccess`

- Este fichero se verá en profundidad en el siguiente apartado.

### 3.7 Otros archivos de la raíz

- **`wp-login.php`**: página de inicio de sesión.
- **`wp-cron.php`**: ejecuta las tareas programadas, que se lanzan con las visitas al sitio.
- **`xmlrpc.php`**: API remota antigua. Si no la usas (aplicación móvil antigua, Jetpack...), conviene bloquearla porque es un objetivo habitual de ataques.
- **`readme.html` y `license.txt`**: revelan la versión; se pueden borrar (WordPress los recrea al actualizar).

---

## 4. **Qué ocurre al actualizar**

| Zona | En una actualización del núcleo |
|---|---|
| `wp-admin/`, `wp-includes/` y archivos de la raíz | **Se sobrescriben**: cualquier cambio manual se pierde |
| `wp-content/` (temas, plugins, uploads) | **Se conserva** (salvo los temas y plugins por defecto, que se actualizan) |
| `wp-config.php` | Se conserva |
| Base de datos | Se actualiza si hace falta |

Por eso las personalizaciones se hacen en `wp-content` (temas hijos, plugins propios, `mu-plugins`), nunca en el núcleo.

---
