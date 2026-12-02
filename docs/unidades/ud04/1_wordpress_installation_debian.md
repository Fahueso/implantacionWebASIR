# Tema 1. Instalación de WordPress en un servidor Debian

Instalación de WordPress sobre un servidor Debian con la pila **Apache + PHP + MySQL/MariaDB** ya instalada. Se incluyen además dos anexos con las alternativas habituales de desarrollo: **XAMPP** (local en Windows/Linux) y **Docker Compose** (entorno reproducible).

## 1. Preparativos iniciales

### 1.1 Verificación del entorno

Comprueba que los tres servicios están funcionando **antes** de tocar nada:

```bash
sudo systemctl status apache2     # Apache activo
php -v                            # versión de PHP y extensiones cargadas
sudo systemctl status mysql       # o "mariadb"; en MariaDB ambos nombres valen
```

Si alguno no está instalado, instálalo primero:

```bash
sudo apt update
sudo apt install apache2 php mysql-server   # en Debian, mysql-server = MariaDB
```

### 1.2 Paquetes y extensiones necesarios

WordPress necesita varias extensiones de PHP (acceso a MySQL, manipulación de imágenes, XML, compresión…). Instálalas junto con `unzip` y `curl`:

```bash
sudo apt update
sudo apt install -y \
  libapache2-mod-php php-mysql php-curl php-gd php-xml php-mbstring \
  php-zip php-intl php-imagick unzip curl
```

- `libapache2-mod-php` instala la versión de PHP por defecto del repositorio (8.2 en Debian 12). Si prefieres fijarla: `sudo apt install libapache2-mod-php8.2`.
- `php-imagick` es opcional (procesado avanzado de imágenes); si no está en tu repositorio puedes omitirlo sin problema.
- Opcional pero recomendable para rendimiento: `sudo apt install php-opcache && sudo phpenmod opcache`.

Comprueba que Apache ha cargado el módulo de PHP y reinícialo:

```bash
apache2ctl -M | grep php          # debe aparecer php_module (o php8.2_module)
sudo systemctl restart apache2
```

### 1.3 Creación de la base de datos

Con `sudo`, el usuario `root` de MariaDB entra por socket y **no pide contraseña**:

```bash
sudo mysql
```

```sql
-- 1) Base de datos con soporte completo de Unicode (emojis incluidos)
CREATE DATABASE wordpress
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

-- 2) Usuario dedicado, accesible solo desde el propio servidor
CREATE USER 'wordpressuser'@'localhost'
  IDENTIFIED BY 'TU_CLAVE_SEGURA';

-- 3) Permisos limitados a esta base de datos
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpressuser'@'localhost';

EXIT;
```

Comprobaciones útiles:

```bash
# ¿Puede el usuario conectarse con su contraseña?
mysql -u wordpressuser -p -e "SHOW DATABASES;"

# Cotejamiento real de la base de datos
mysql -u wordpressuser -p -e "SELECT @@character_set_database, @@collation_database;" wordpress
```

> **Detalles que suelen preguntarse en el examen**
> - `utf8mb4` es el juego de caracteres completo (4 bytes); el antiguo `utf8` de MySQL era en realidad `utf8mb3` y no admite emojis.
> - `FLUSH PRIVILEGES` **no es necesario** después de un `GRANT`: se aplica de inmediato. Solo hace falta si modificas las tablas de permisos con `INSERT`/`UPDATE` directos. Se mantiene en muchos apuntes por tradición.
> - En MySQL 8 puede aparecer el error `Plugin 'caching_sha2_password' cannot be loaded` si el cliente es antiguo; se resuelve con `ALTER USER 'wordpressuser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'TU_CLAVE_SEGURA';`.

### 1.4 ¿Por qué no usar el usuario `root` de MySQL?

Usar `root` para una aplicación como WordPress es un riesgo de seguridad importante:

- **Exposición de privilegios.** Si un atacante consigue ejecutar SQL a través de una vulnerabilidad de WordPress o de un plugin, con `root` obtendría control sobre **todas** las bases de datos del servidor, incluida la posibilidad de leer o escribir archivos en disco.
- **Buenas prácticas de seguridad.** Un usuario con permisos limitados a su propia base de datos reduce drásticamente el impacto de una intrusión: el daño queda acotado y es reversible con una copia de seguridad.
- **Separación de responsabilidades.** Un usuario por aplicación facilita la gestión de permisos, la rotación de contraseñas y la auditoría de accesos.
- **Trazabilidad.** Los registros de conexiones y consultas identifican qué aplicación hizo qué.

En resumen: usuario dedicado, contraseña propia y permisos mínimos (`GRANT ALL` **solo** sobre `wordpress.*`, nunca `ON *.*`).

---

## 2. Descarga e instalación de WordPress

### 2.1 Descarga y colocación de los archivos

Trabaja en un directorio temporal y mueve el contenido después, para no dejar el sitio a medio escribir:

```bash
# 1) Descarga en /tmp (-L sigue redirecciones)
cd /tmp
curl -L -o latest.zip https://wordpress.org/latest.zip

# 2) Descomprime: crea la carpeta /tmp/wordpress
rm -rf /tmp/wordpress
unzip latest.zip

# 3) Elimina la página por defecto de Apache
#    (si no, Apache sirve index.html antes que index.php)
sudo rm -f /var/www/html/index.html

# 4) Copia TODO el contenido, incluidos los archivos ocultos (.htaccess)
sudo cp -a /tmp/wordpress/. /var/www/html/
```

> **Corrección importante:** `sudo mv wordpress/* /var/www/html/` **no** traslada los archivos ocultos, porque el glob `*` no los incluye. De ahí el clásico `.htaccess` que «desaparece» al copiar. Usa `cp -a origen/. destino/` (el `/.` al final significa «el contenido de», ocultos incluidos).

Para instalar una versión concreta en lugar de la última:

```bash
curl -L -o latest.zip https://wordpress.org/wordpress-6.7.1.zip
```

### 2.2 Configuración de permisos

Regla general: **directorios 755, archivos 644**, propietario `www-data` (el usuario con el que corre Apache). Nunca `777`.

```bash
sudo chown -R www-data:www-data /var/www/html/
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

Verificación:

```bash
sudo -u www-data test -r /var/www/html/index.php && echo "PHP legible por www-data"
ls -ld /var/www/html /var/www/html/wp-content
```

`wp-content/uploads` lo crea y gestiona WordPress durante la instalación; no hace falta crearlo a mano.

### 2.3 Configuración de `wp-config.php`

**1. Copia la plantilla:**

```bash
sudo cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
```

**2. Edita los datos de conexión:**

```bash
sudo nano /var/www/html/wp-config.php
```

```php
define( 'DB_NAME',     'wordpress' );
define( 'DB_USER',     'wordpressuser' );
define( 'DB_PASSWORD', 'TU_CLAVE_SEGURA' );
define( 'DB_HOST',     'localhost' );
define( 'DB_CHARSET',  'utf8mb4' );
define( 'DB_COLLATE',  '' );
```

`DB_HOST` es `localhost` porque la base de datos está en la misma máquina (MariaDB escucha en el socket Unix). Solo sería `127.0.0.1:3306` o una IP si el motor estuviera en otro servidor.

**3. Sustituye las claves de seguridad** (`AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY`, `AUTH_SALT`, `SECURE_AUTH_SALT`, `LOGGED_IN_SALT`, `NONCE_SALT`) por valores únicos. Genera un bloque nuevo en:

```
https://api.wordpress.org/secret-key/1.1/salt/
```

y pégalo completo en sustitución del bloque de ejemplo. Estas claves firman las cookies de sesión: si son públicas o iguales en varios sitios, cualquiera puede falsificar una sesión de administrador.

**4. Restringe el acceso al archivo**, porque contiene credenciales:

```bash
sudo chmod 640 /var/www/html/wp-config.php
```

Con propietario `www-data:www-data` y modo `640`, Apache puede leerlo y «otros» no. Opción más estricta (WordPress no podrá modificar su propia configuración):

```bash
sudo chown root:www-data /var/www/html/wp-config.php
sudo chmod 640 /var/www/html/wp-config.php
```

**5. (Opcional) Ajustes recomendados en producción.** Añade al final del archivo, antes de `/* That's all, stop editing! */`:

```php
// Desactiva el editor de archivos del panel (evita RCE vía admin comprometido)
define( 'DISALLOW_FILE_EDIT', true );
// Evita que se instalen temas/plugins desde el panel sin revisión
// define( 'DISALLOW_FILE_MODS', true );
// Fuerza conexiones directas al sistema de archivos (sin pedir FTP)
define( 'FS_METHOD', 'direct' );
// Depuración SOLO en desarrollo, nunca en producción
// define( 'WP_DEBUG', true );
// define( 'WP_DEBUG_LOG', true );
// define( 'WP_DEBUG_DISPLAY', false );
```

### 2.4 Habilitar `mod_rewrite` (enlaces permanentes)

Sin este paso, los enlaces permanentes del apartado 4.1 devolverán **404**.

**1. Activa el módulo:**

```bash
sudo a2enmod rewrite
```

**2. Permite el uso de `.htaccess`** en el directorio de WordPress. Debian trae `AllowOverride None` para `/var/www/` en `apache2.conf`, así que hay que abrir una excepción para `/var/www/html/`:

```bash
sudo nano /etc/apache2/conf-available/wordpress.conf
```

```apache
<Directory /var/www/html/>
    Options -Indexes
    AllowOverride All
    Require all granted
</Directory>
```

`Require all granted` es imprescindible si este bloque se aplica a un directorio que no esté ya autorizado; `Options -Indexes` evita que se pueda listar el contenido de carpetas sin `index`.

**3. Actívalo, comprueba la sintaxis y reinicia:**

```bash
sudo a2enconf wordpress
sudo apache2ctl configtest     # debe responder: Syntax OK
sudo systemctl restart apache2
```

**4. Verifica** que la directiva se ha aplicado:

```bash
apache2ctl -t -D DUMP_RUN_CFG | grep -A2 html
```

### 2.5 VirtualHost y `ServerName` (recomendado)

Servir el sitio con un dominio propio en lugar de con la IP evita problemas de redirecciones y de cookies, y es obligatorio si vas a usar HTTPS.

```bash
sudo nano /etc/apache2/sites-available/wordpress.conf
```

```apache
<VirtualHost *:80>
    ServerName TU_DOMINIO
    ServerAlias www.TU_DOMINIO
    DocumentRoot /var/www/html

    ErrorLog  ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined
</VirtualHost>
```

```bash
sudo a2ensite wordpress
sudo a2dissite 000-default      # opcional: desactiva el sitio por defecto
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Comprueba qué sitios y puertos está sirviendo Apache:

```bash
apache2ctl -S
```

> Si cambias el `DocumentRoot`, recuerda actualizar también la ruta de `<Directory>` del apartado 2.4.

---

## 3. Configuración en el navegador

**1.** Accede al servidor:

```
http://TU_DOMINIO
```

(o `http://192.168.1.50`, la IP del servidor).

**2.** Completa el asistente de instalación de WordPress:

- Selecciona el idioma.
  ![Paso 1 del asistente: selección del idioma de instalación](image.png)
- Introduce el título del sitio, el nombre de usuario administrador, una contraseña robusta y el correo electrónico.
  ![Paso 2 del asistente: datos del sitio y de la cuenta de administrador](image-1.png)
- Pulsa «Instalar WordPress».

**3.** Si en lugar del asistente aparece la pantalla «Ya has instalado WordPress» o la web por defecto de Apache, revisa la sección 6 (Solución de problemas).

> **Recomendación:** no uses `admin` como nombre de usuario (es el primero que prueban los ataques de fuerza bruta) y guarda la contraseña en un gestor de contraseñas.

---

## 4. Post-instalación

### 4.1 Configuración básica

- Inicia sesión en `http://TU_DOMINIO/wp-admin` con las credenciales creadas en el asistente.
  ![Formulario de acceso al panel de administración](image-2.png)
- Ajusta los **enlaces permanentes** en *Ajustes > Enlaces permanentes*. La opción «Nombre de la entrada» es la más habitual; requiere `mod_rewrite` (apartado 2.4). Si al guardar no se puede escribir `.htaccess`, WordPress te mostrará las reglas para pegarlas a mano.
  ![Ajustes > Enlaces permanentes con la estructura /entrada/ seleccionada](image-3.png)
- Revisa *Ajustes > Generales* (zona horaria, formato de fecha, visibilidad en buscadores) y *Ajustes > Comentarios*.
- Instala los plugins imprescindibles desde *Plugins > Añadir nuevo*.
  ![Pantalla de plugins con el buscador de plugins nuevos](image-4.png)
- Crea la estructura de menús, borra la entrada y la página de ejemplo, y elimina los temas que no uses.

### 4.2 Seguridad

**1. Archivos que revelan la versión instalada.** Bórralos y/o bloquéalos desde Apache:

```bash
sudo rm -f /var/www/html/readme.html /var/www/html/license.txt
```

WordPress los vuelve a crear en cada actualización del núcleo, así que además conviene bloquearlos a nivel de servidor:

```apache
# /etc/apache2/conf-available/wordpress-hardening.conf
<FilesMatch "^(wp-config\.php|readme\.html|license\.txt|xmlrpc\.php)$">
    Require all denied
</FilesMatch>
```

```bash
sudo a2enconf wordpress-hardening && sudo apache2ctl configtest && sudo systemctl reload apache2
```

Bloquear `xmlrpc.php` es buena idea salvo que uses la app móvil de WordPress o Jetpack.

**2. HTTPS (imprescindible en producción).** Con un dominio público apuntando al servidor:

```bash
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache
```

Certbot instala el certificado, crea el VirtualHost `:443` y configura la renovación automática (`systemctl list-timers | grep certbot`). Después, actualiza las URL del sitio en *Ajustes > Generales* a `https://` para evitar redirecciones y contenido mixto.

**3. Actualizaciones y plugins.**

- Mantén el núcleo, los temas y los plugins actualizados (*Escritorio > Actualizaciones*).
- Instala un plugin de seguridad (Wordfence, Solid Security) y otro de copias de seguridad.
- Limita los intentos de acceso y activa la autenticación en dos pasos para el administrador.
- Elimina los plugins y temas que no estés usando: el código desactivado también se puede explotar.

**4. Endurecimiento adicional (opcional).** Cabeceras de seguridad con `mod_headers`:

```apache
<IfModule mod_headers.c>
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
</IfModule>
```

### 4.3 Copias de seguridad

Una copia de seguridad de WordPress son **dos** cosas: la base de datos y los archivos (`wp-content`, sobre todo subidas y configuración de plugins). Opciones:

- **Plugin:** UpdraftPlus o Duplicator, con envío a almacenamiento externo (S3, Drive, FTP).
- **Script propio** con `mysqldump` + `tar`, guardando fuera del servidor:

```bash
#!/usr/bin/env bash
# /usr/local/bin/backup-wordpress.sh
set -euo pipefail
FECHA=$(date +%F)
DESTINO=/var/backups/wordpress
mkdir -p "$DESTINO"

# Base de datos (credenciales en /root/.my.cnf, con permisos 600)
mysqldump --defaults-extra-file=/root/.my.cnf --single-transaction \
  --routines --triggers wordpress | gzip > "$DESTINO/db-$FECHA.sql.gz"

# Archivos
tar czf "$DESTINO/files-$FECHA.tar.gz" -C /var/www/html .

# Conserva 14 días
find "$DESTINO" -type f -mtime +14 -delete
```

```bash
sudo chmod +x /usr/local/bin/backup-wordpress.sh
```

Y prográmalo con `cron` (`sudo crontab -e`), por ejemplo a las 03:30:

```
30 3 * * * /usr/local/bin/backup-wordpress.sh >> /var/log/backup-wordpress.log 2>&1
```

> Una copia de seguridad **no está hecha hasta que la has restaurado** en un entorno de pruebas. Hazlo al menos una vez.

### 4.4 Mantenimiento y actualizaciones

- **Actualizar el núcleo por SSH** (evita depender del FTP y del panel):

```bash
sudo -u www-data wp core update --path=/var/www/html       # si tienes WP-CLI
sudo apt update && sudo apt upgrade                          # sistema y PHP
```

- **Instalar WP-CLI** (opcional pero muy útil para tareas y scripts):

```bash
curl -L -o /tmp/wp-cli.phar https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
chmod +x /tmp/wp-cli.phar
sudo mv /tmp/wp-cli.phar /usr/local/bin/wp
sudo -u www-data wp --info --path=/var/www/html
```

- Revisa los logs con cierta frecuencia:

```bash
sudo tail -f /var/log/apache2/wordpress_error.log
```

- Antes de cada actualización mayor: copia de seguridad y prueba en un entorno de staging (puedes montarlo con Docker, apartado 8).

---

## 5. Verificación final (checklist)

Recorre esta lista al terminar; detecta el 90 % de los fallos típicos:

| # | Comprobación | Comando / acción | Resultado esperado |
|---|---|---|---|
| 1 | Apache sirve el sitio | `curl -I http://TU_DOMINIO` | `HTTP/1.1 200` o `301` |
| 2 | No se ve la página de Apache | abrir en navegador | asistente o portada de WordPress |
| 3 | `wp-config.php` no accesible | `curl -sI http://TU_DOMINIO/wp-config.php \| head -1` | `403 Forbidden` |
| 4 | Conexión a BD correcta | `mysql -u wordpressuser -p -e "USE wordpress;"` | sin errores |
| 5 | Enlaces permanentes | crear una entrada y abrirla | carga sin 404 |
| 6 | Subidas funcionan | subir una imagen | se guarda en `wp-content/uploads` |
| 7 | Permisos correctos | `sudo find /var/www/html -user root` | no devuelve nada |
| 8 | Sin errores de PHP | `sudo tail -50 /var/log/apache2/error.log` | sin `PHP Fatal error` |
| 9 | HTTPS activo | `curl -I https://TU_DOMINIO` | `200` y certificado válido |

---

## 6. Solución de problemas

| Síntoma | Causa habitual | Solución |
|---|---|---|
| «Error al establecer una conexión con la base de datos» | Credenciales erróneas en `wp-config.php`, servicio parado o `DB_HOST` incorrecto | Revisa `DB_NAME`/`DB_USER`/`DB_PASSWORD`; `sudo systemctl status mysql`; prueba `mysql -u wordpressuser -p` |
| Se ve la página por defecto de Apache | Existe `/var/www/html/index.html` | `sudo rm /var/www/html/index.html` |
| Error 404 en entradas y páginas | `mod_rewrite` desactivado, `.htaccess` ausente o `AllowOverride None` | Apartado 2.4 completo; comprueba que `.htaccess` existe y es legible por `www-data` |
| Error 500 (pantalla en blanco o error del servidor) | Error de sintaxis PHP, permisos, extensión que falta o plugin incompatible | `sudo tail -f /var/log/apache2/error.log`; activa `WP_DEBUG`; renombra `wp-content/plugins` para descartar plugins |
| Pantalla blanca sin mensaje | Errores de PHP ocultos | `define('WP_DEBUG', true); define('WP_DEBUG_DISPLAY', false); define('WP_DEBUG_LOG', true);` y lee `wp-content/debug.log` |
| «No se pudo crear el directorio» al instalar un plugin/tema | Permisos o propietario incorrectos, o `FS_METHOD` mal configurado | Reaplica `chown -R www-data:www-data`; usa `define('FS_METHOD','direct')` |
| Tras subir archivos por SFTP no se puede actualizar | Los archivos nuevos son de tu usuario, no de `www-data` | `sudo chown -R www-data:www-data /var/www/html/` |
| «Demasiadas redirecciones» | `siteurl`/`home` con dominio o esquema incorrectos, HTTPS mal configurado | Corrige la tabla `wp_options` (`siteurl`, `home`) o las constantes `WP_HOME`/`WP_SITEURL` |
| Fallan las subidas de archivos grandes | `upload_max_filesize` / `post_max_size` bajos | Ajusta `/etc/php/*/apache2/php.ini` y reinicia Apache |
| El panel va lentísimo | Sin caché ni OPcache, hosting insuficiente | Plugin de caché (W3TC, WP Super Cache), `php-opcache`, revisa el uso de CPU/RAM |
| No llega el correo de recuperación de contraseña | Servidor sin MTA o puerto 25 bloqueado | Instala `msmtp`/`postfix` o usa un plugin SMTP (WP Mail SMTP) |

---

## 7. Anexo A. Despliegue en XAMPP (entorno local)

XAMPP es la forma más rápida de tener un WordPress local para practicar. **No está pensado para producción**: no endurece permisos, no configura TLS y expone phpMyAdmin.

### 7.1 Preparar el entorno

1. Descarga e instala XAMPP desde [apachefriends.org](https://www.apachefriends.org/).
2. Inicia **Apache** y **MySQL** desde el Panel de Control.
3. Comprueba que ambos están en verde; si Apache no arranca, revisa el puerto 80 (lo ocupan IIS, Skype o un Apache del sistema).

### 7.2 Crear la base de datos

1. Entra en `http://localhost/phpmyadmin`.
2. Crea la base de datos `wordpress` con cotejamiento `utf8mb4_unicode_ci`.
3. **Crea un usuario dedicado** (`wpuser` / contraseña propia) con todos los privilegios sobre `wordpress`. Aunque en local puedas usar `root` sin contraseña, crear el usuario te obliga a practicar el mismo flujo que en el servidor y te evita sorpresas al migrar.

### 7.3 Instalar WordPress

1. Descarga `latest.zip` desde [wordpress.org](https://wordpress.org/download/) y descomprímelo.
2. Copia la carpeta a `htdocs`:
   - Windows: `C:\xampp\htdocs\wordpress`
   - Linux/macOS: `/opt/lampp/htdocs/wordpress`
3. Abre `http://localhost/wordpress`.
4. Completa el asistente con:

| Campo | Valor |
|---|---|
| Nombre de la base de datos | `wordpress` |
| Usuario | `wpuser` (o `root` si optaste por la vía rápida) |
| Contraseña | la que hayas definido (en blanco si usas `root` por defecto) |
| Servidor de la base de datos | `localhost` |

5. Pulsa «Instalar WordPress».

### 7.4 Ajustes específicos de XAMPP que suelen dar problemas

- **`localhost` vs `127.0.0.1`.** PHP en XAMPP usa el socket de MySQL; si obtienes un error de conexión con `localhost`, prueba con `127.0.0.1:3306`.
- **Enlaces permanentes.** Si activas «Nombre de la entrada» y obtienes 404, comprueba que XAMPP carga `mod_rewrite` (lo hace por defecto) y que tu `httpd.conf` tiene `AllowOverride All` sobre `htdocs`.
- **Límites de subida.** Edita `C:\xampp\php\php.ini`:

```ini
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 120
memory_limit = 256M
```

- **Migrar de XAMPP a producción.** El punto delicado es que la base de datos contiene rutas absolutas (`http://localhost/wordpress`). Antes de subirla, haz un *search-replace* de la URL:

```bash
# Opción 1: WP-CLI sobre el dump importado
wp search-replace 'http://localhost/wordpress' 'https://TU_DOMINIO' --all-tables

# Opción 2: plugin Duplicator / All-in-One WP Migration (exporta un único archivo)
```

- **Exportar/importar.** En phpMyAdmin, *Exportar* elige SQL; con bases grandes aumenta antes `max_execution_time` y usa el formato `gzip`.
- **Usuarios y contraseñas.** Para asignar contraseña a `root` en MySQL local: `mysqladmin -u root -p password` (con contraseña actual en blanco). Hazlo si tu equipo no es de uso exclusivo.

---

## 8. Anexo B. Despliegue con Docker Compose

Docker Compose permite levantar WordPress + base de datos en un solo comando, de forma reproducible y desechable: ideal para pruebas, staging y formación.

> **Nota:** hoy se usa `docker compose` (v2, con espacio). El antiguo `docker-compose` está en desuso.

### 8.1 Crear el archivo `.env`

Las contraseñas se definen **una sola vez** y las leen tanto WordPress como MySQL, de modo que no puedan desincronizarse:

```env
DB_NAME=wordpress
DB_USER=wordpress
DB_PASSWORD=CAMBIA_ESTA_CLAVE
DB_ROOT_PASSWORD=CAMBIA_ESTA_OTRA_CLAVE
```

Si usas Git, añade `.env` al `.gitignore` (y no lo subas nunca al repositorio):

```bash
echo ".env" >> .gitignore
```

### 8.2 Crear `docker-compose.yml`

```yaml
services:
  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      # "$$" escapa el $ para que lo interprete el contenedor, no Compose
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-u", "root", "-p$$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 10

  wordpress:
    image: wordpress:6.7-php8.2-apache     # fija la versión, no uses "latest" en serio
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy        # espera a que MySQL responda
    ports:
      - "8088:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: ${DB_USER}
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_DB_NAME: ${DB_NAME}
    volumes:
      - wordpress_data:/var/www/html

volumes:
  db_data:
  wordpress_data:
```

**Por qué cada pieza:**

- **`healthcheck` + `condition: service_healthy`.** `depends_on` a secas solo espera a que el contenedor *arranque*, no a que MySQL esté listo para aceptar conexiones. Sin el healthcheck, la primera instalación puede fallar con «Error establishing a database connection».
- **`6.7-php8.2-apache`.** Fijar etiqueta evita que un `docker compose pull` cambie la versión de PHP/WordPress de tu entorno sin avisar.
- **Volúmenes.** `db_data` guarda la base de datos y `wordpress_data` todo `/var/www/html` (núcleo, temas, plugins y subidas). Si no montas el volumen de WordPress, cada vez que se recree el contenedor pierdes el sitio.
- **Puerto `8088`.** Se publica en el host para no chocar con un Apache local en el 80.

### 8.3 Arrancar

```bash
mkdir -p ~/wordpress-docker && cd ~/wordpress-docker
# coloca aquí .env y docker-compose.yml
docker compose up -d
docker compose ps          # ambos servicios deben estar "running"/"healthy"
docker compose logs -f wordpress
```

### 8.4 Acceder y terminar la instalación

1. Abre `http://localhost:8088`.
2. Completa el asistente (la base de datos ya existe y ya tiene su usuario: **no** hay que crearlos a mano).

### 8.5 Detener, reiniciar y destruir

- Detener y eliminar los contenedores, **conservando los datos** en los volúmenes:

```bash
docker compose down
```

- Volver a arrancar:

```bash
docker compose up -d
```

- Eliminar también los datos (base de datos y archivos). **Acción irreversible**:

```bash
docker compose down -v
```

- Copia de seguridad rápida desde el contenedor:

```bash
docker compose exec db sh -c 'exec mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' > backup.sql
```

> **Aviso importante:** si cambias las contraseñas del `.env` **después** del primer arranque, la base de datos ya creada conservará las antiguas (las variables `MYSQL_*` solo se aplican al inicializar el volumen vacío). Para empezar de cero, `docker compose down -v` y vuelve a levantarlo.

### 8.6 Notas para un despliegue real con Docker

- Añade un *reverse proxy* (Traefik, Caddy o Nginx) delante para gestionar TLS; entonces necesitarás `WORDPRESS_CONFIG_EXTRA` para indicar `WP_HOME`/`WP_SITEURL` y, si hay proxy, `X-Forwarded-Proto`.
- Limita los recursos (`deploy.resources.limits`) y ajusta los límites de PHP con un `php.ini` propio montado en el contenedor.
- En producción, guarda `.env` en un gestor de secretos, no en un archivo plano del repositorio.

---

## 9. Chuleta de comandos

```bash
# Servicios
sudo systemctl status apache2 mysql
sudo systemctl restart apache2
sudo apache2ctl configtest

# Base de datos
sudo mysql
mysql -u wordpressuser -p -e "SHOW DATABASES;"

# Archivos y permisos
sudo cp -a /tmp/wordpress/. /var/www/html/
sudo chown -R www-data:www-data /var/www/html/
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
sudo chmod 640 /var/www/html/wp-config.php

# Apache: módulos y configuración
sudo a2enmod rewrite
sudo a2enconf wordpress
sudo a2ensite wordpress
apache2ctl -S

# Logs
sudo tail -f /var/log/apache2/error.log
sudo tail -f /var/log/apache2/wordpress_error.log

# HTTPS
sudo certbot --apache

# Docker
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down        # conserva datos
docker compose down -v     # destruye datos
```

## 10. Ejercicios propuestos

1. Instala WordPress en Debian 12 usando `utf8mb4_unicode_ci` y un usuario de base de datos sin privilegios fuera de `wordpress.*`. Documenta con `\s` o `SHOW GRANTS` los privilegios efectivos.
2. Rompe a propósito algo (`AllowOverride None`, contraseña incorrecta en `wp-config.php`, borrado de `.htaccess`) y diagnostícalo a partir del `error.log`. Anota el síntoma, la causa y la solución.
3. Configura un VirtualHost con dominio local (`/etc/hosts` + `ServerName`) y activa HTTPS con un certificado autofirmado primero y con Let's Encrypt después.
4. Programa el script del apartado 4.3 con `cron` y **restaura** la copia en un contenedor Docker limpio para comprobar que funciona.
5. Levanta el mismo sitio con Docker Compose en el puerto 8088 y compáralo con la instalación nativa: tamaño en disco, tiempo de puesta en marcha, facilidad de destruir y recrear.

---

**Cambios principales respecto a la versión anterior:** `mv wordpress/*` sustituido por `cp -a` (archivos ocultos), `curl -L` y trabajo en `/tmp`, `Require all granted` y `Options -Indexes` en el conf de Apache, contraseñas de ejemplo sin `ñ`, aclaración de que `FLUSH PRIVILEGES` no es necesario tras un `GRANT`, `chmod 640` justificado, nuevo apartado de VirtualHost, checklist de verificación, tabla de troubleshooting, sección de mantenimiento con WP-CLI, XAMPP ampliado (usuario dedicado, límites de PHP, migración con search-replace) y Docker corregido con healthcheck y versión fijada.

¿Quieres que lo guarde como nota en la app para poder seguir editándolo, o prefieres que prepare ya el tema 2 con el mismo formato y estilo?