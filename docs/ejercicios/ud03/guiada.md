# Parte 1 · La base de datos

### Paso 1 · Crear la base de datos

```sql
CREATE DATABASE IF NOT EXISTS videojuegos
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

**Comprueba:** `SHOW DATABASES;` muestra `videojuegos`.

### Paso 2 · Crear el usuario de la aplicación

```sql
CREATE USER IF NOT EXISTS 'app_web'@'localhost' IDENTIFIED BY 'password_seguro';
GRANT SELECT, INSERT, UPDATE, DELETE ON videojuegos.* TO 'app_web'@'localhost';
FLUSH PRIVILEGES;
```

**Comprueba:** entra con ese usuario: `mariadb -u app_web -p videojuegos` y escribe `SHOW TABLES;` (aún vacío, pero sin error).

> El usuario solo puede leer y escribir datos, no cambiar la estructura. Es la cuenta que usará PHP [1].

### Paso 3 · Crear la tabla

```sql
USE videojuegos;

CREATE TABLE videojuegos (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    titulo     VARCHAR(100) NOT NULL,
    genero     VARCHAR(50)  NOT NULL,
    plataforma VARCHAR(50)  NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Comprueba:** `DESCRIBE videojuegos;` muestra las cuatro columnas y `id` como `auto_increment`.

### Paso 4 · Insertar datos de prueba

```sql
INSERT INTO videojuegos (titulo, genero, plataforma) VALUES
    ('Minecraft',       'Sandbox',    'PC'),
    ('FIFA 25',         'Deportes',   'PlayStation'),
    ('Mario Kart',      'Carreras',   'Nintendo'),
    ('Pokémon Espada',  'RPG',        'Nintendo'),
    ('Los Sims 4',      'Simulación', 'PC');

SELECT * FROM videojuegos;
```

**Comprueba:** salen 5 filas y «Pokémon»/«Simulación» se ven con sus tildes. Esa fila es tu test permanente del juego de caracteres.

---

# Parte 2 · La conexión

*Al terminar: `conexion.php`.*

### Paso 5 · Crear `conexion.php` con `try / catch`

```php
<?php

mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

function conexion()
{
    try {

        $conexion = mysqli_connect(
            "localhost",
            "app_web",
            "password_seguro",
            "videojuegos"
        );

    } catch (mysqli_sql_exception $e) {

        error_log("Error de conexión: " . $e->getMessage());

        http_response_code(500);
        die("Error interno: no se pudo conectar con la base de datos.");

    }

    return $conexion;
}

?>
```

### Paso 6 · Probar la conexión (fichero temporal)

Crea `prueba.php`:

```php
<?php

require_once "conexion.php";

$conexion = conexion();

echo "¡Conectado!";

mysqli_close($conexion);

?>
```

**Comprueba:** al abrir `http://localhost/videojuegos/prueba.php` aparece «¡Conectado!».

**Comprueba también el error:** cambia la contraseña por `mala_clave`, recarga y verás la pantalla genérica «Error interno…». El detalle está en el log: `sudo tail -n 5 /var/log/apache2/error.log`. **Vuelve a poner la contraseña buena y borra `prueba.php`.**

### Paso 7 · Añadir el juego de caracteres y la función `h()`

Dentro de `conexion.php`, después de `mysqli_connect(...)` y **antes** del `catch`:

```php
        mysqli_set_charset($conexion, "utf8mb4");
```

Y al final del fichero, antes de `?>`:

```php
function h($texto)
{
    return htmlspecialchars((string) $texto, ENT_QUOTES, "UTF-8");
}
```

**Comprueba:** `conexion.php` sigue sin dar error al cargarse (ábrelo con `prueba.php` recreado o, simplemente, compruébalo en el paso 9).

> `h()` convierte `<`, `>`, `&`, `"` y `'` en entidades inocuas. Es lo que impide que un título con `<script>` se ejecute en el navegador de todos los usuarios (XSS) [2].

---

# Parte 3 · El listado

*Al terminar: `conexion.php`, `index.php`, `listar.php`.*

### Paso 8 · `listar.php` mínimo: ¿llegan los datos?

```php
<?php

require_once "conexion.php";

$conexion = conexion();

$sql = "SELECT id, titulo, genero, plataforma FROM videojuegos ORDER BY titulo";

$resultado = mysqli_query($conexion, $sql);

echo "Filas encontradas: " . mysqli_num_rows($resultado);

mysqli_free_result($resultado);
mysqli_close($conexion);

?>
```

**Comprueba:** «Filas encontradas: 5».

### Paso 9 · Convertirlo en tabla HTML

Sustituye el `echo` por el volcado de filas:

```php
?>
<table border="1">

    <tr>
        <th>ID</th>
        <th>Título</th>
        <th>Género</th>
        <th>Plataforma</th>
    </tr>

    <?php while ($fila = mysqli_fetch_assoc($resultado)) { ?>

        <tr>
            <td><?= h($fila["id"]) ?></td>
            <td><?= h($fila["titulo"]) ?></td>
            <td><?= h($fila["genero"]) ?></td>
            <td><?= h($fila["plataforma"]) ?></td>
        </tr>

    <?php } ?>

</table>
```

**Comprueba:** ves una tabla con las 5 filas ordenadas por título.

> `mysqli_fetch_assoc()` devuelve **una** fila por llamada y `null` cuando no quedan; por eso el `while` termina solo, sin contador.

### Paso 10 · Escapar y avisar si no hay datos

1. Todo dato que viene de la BD va dentro de `h(...)` (ya está en el paso 9).
2. Envuelve la tabla:

```php
<?php if (mysqli_num_rows($resultado) === 0) { ?>

    <p>No hay videojuegos registrados.</p>

<?php } else { ?>

    <table border="1">
        <!-- ... la tabla del paso 9 ... -->
    </table>

<?php } ?>
```

**Comprueba:** en phpMyAdmin/MariaDB ejecuta `DELETE FROM videojuegos;`, recarga `listar.php` → mensaje informativo. Vuelve a insertar los datos del Paso 4.

**Comprueba el escapado:** inserta un videojuego con título `<script>alert(1)</script>`. En el listado debe **verse el texto**, no saltar ninguna ventana.

### Paso 11 · Página principal `index.php`

```php
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Gestión de Videojuegos</title>
</head>

<body>

<h1>Gestión de videojuegos</h1>

<ul>

    <li><a href="listar.php">Listar videojuegos</a></li>
    <li><a href="insertar.php">Añadir videojuego</a></li>

</ul>

</body>
</html>
```

**Comprueba:** desde `index.php` llegas al listado. (`insertar.php` dará 404: es el siguiente paso.)


---

# Parte 4 · Dar de alta

*Al terminar: `insertar.php`.*

### Paso 12 · `insertar.php`: el formulario, en un fichero que se envía a sí mismo

Crea `insertar.php`:

```php
<?php

require_once "conexion.php";

$titulo     = "";
$genero     = "";
$plataforma = "";

// Aquí iremos acumulando lo que tengamos que contar al usuario
$errores = [];
$mensaje = "";

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Nuevo videojuego</title>
</head>

<body>

<h1>Nuevo videojuego</h1>

<form method="POST" action="insertar.php">

    <p>
        Título<br>
        <input type="text" name="titulo" value="<?= h($titulo) ?>" maxlength="100">
    </p>

    <p>
        Género<br>
        <input type="text" name="genero" value="<?= h($genero) ?>" maxlength="50">
    </p>

    <p>
        Plataforma<br>
        <input type="text" name="plataforma" value="<?= h($plataforma) ?>" maxlength="50">
    </p>

    <input type="submit" value="Guardar">

</form>

<p><a href="listar.php">Ver el listado</a></p>

</body>
</html>
```

**Comprueba:** la página se abre por GET, el formulario está vacío y «Guardar» **se recarga a sí misma** (`action="insertar.php"`). Todavía no pasa nada con los datos.

> Fíjate en el `action`: apunta al propio fichero. Es el patrón de «un único fichero para formulario y proceso» del apartado 5.8 de los apuntes.

### Paso 13 · Recoger los datos y comprobar que llegan

Justo después de `$mensaje = "";`:

```php
if ($_SERVER["REQUEST_METHOD"] === "POST") {

    $titulo     = $_POST["titulo"] ?? "";
    $genero     = $_POST["genero"] ?? "";
    $plataforma = $_POST["plataforma"] ?? "";

    echo "<p>Título: " . h($titulo) . "</p>";
    echo "<p>Género: " . h($genero) . "</p>";
    echo "<p>Plataforma: " . h($plataforma) . "</p>";

}
```

**Comprueba:** al guardar ves tu texto encima del formulario, con tildes correctas.

**Comprueba también:** abre `insertar.php` directamente en la barra de direcciones → no sale ningún aviso, porque la condición `$_SERVER["REQUEST_METHOD"] === "POST"` es falsa. El `?? ""` evita el *Warning: Undefined array key* cuando la clave no existe [2].

### Paso 14 · Insertar con sentencia preparada

Sustituye los tres `echo` por:

```php
    $conexion = conexion();

    $stmt = mysqli_prepare(
        $conexion,
        "INSERT INTO videojuegos (titulo, genero, plataforma) VALUES (?, ?, ?)"
    );

    mysqli_stmt_bind_param($stmt, "sss", $titulo, $genero, $plataforma);

    mysqli_stmt_execute($stmt);

    $id = mysqli_stmt_insert_id($stmt);

    mysqli_stmt_close($stmt);
    mysqli_close($conexion);

    $mensaje = "Videojuego añadido correctamente (ID " . $id . ").";

    // Dejamos el formulario limpio para la siguiente alta
    $titulo     = "";
    $genero     = "";
    $plataforma = "";
```

Y en el HTML, antes del `<form>`:

```php
<?php if ($mensaje !== "") { ?>
    <p style="color: green;"><?= h($mensaje) ?></p>
<?php } ?>
```

**Comprueba:** añade «Hollow Knight / Metroidvania / PC» → el mensaje verde aparece **en la misma página**, el formulario se vacía y el juego ya está en `listar.php`.

**Comprueba la comilla:** añade `O'Brien` como título. Se guarda sin romper nada: los datos viajan aparte de la sentencia [3].

### Paso 15 · Proteger el fallo con `try / catch`

```php
    try {

        mysqli_stmt_execute($stmt);

        $id = mysqli_stmt_insert_id($stmt);

        mysqli_stmt_close($stmt);
        mysqli_close($conexion);

        $mensaje = "Videojuego añadido correctamente (ID " . $id . ").";

        $titulo     = "";
        $genero     = "";
        $plataforma = "";

    } catch (mysqli_sql_exception $e) {

        error_log("Error al insertar videojuego: " . $e->getMessage());

        mysqli_stmt_close($stmt);
        mysqli_close($conexion);

        $errores[] = "No se pudo guardar el videojuego. Inténtalo de nuevo.";

    }
```

**Comprueba:** sube temporalmente `maxlength="100"` a `500` y pega un título de 200 caracteres → «No se pudo guardar el videojuego.» en la página y el detalle *Data too long…* en `sudo tail /var/log/apache2/error.log`. Devuelve el `maxlength` a 100.

> El `if (mysqli_stmt_execute($stmt)) { ... } else { ... }` de muchos tutoriales ya no sirve: con el modo estricto del Paso 5 el fallo **lanza excepción** y el `else` es código muerto [3].

### Paso 16 · Validar en el servidor y mostrar los errores en la misma página

Añade la validación antes de la inserción, y deja la inserción condicionada. Este es el fichero completo:

```php
<?php

require_once "conexion.php";

$titulo     = "";
$genero     = "";
$plataforma = "";

$errores = [];
$mensaje = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {

    // ---------- 1) Recogida y limpieza ----------
    $titulo     = trim($_POST["titulo"] ?? "");
    $genero     = trim($_POST["genero"] ?? "");
    $plataforma = trim($_POST["plataforma"] ?? "");

    // ---------- 2) Validación ----------
    if ($titulo === "") {
        $errores[] = "El título es obligatorio.";
    } elseif (mb_strlen($titulo) > 100) {
        $errores[] = "El título no puede superar los 100 caracteres.";
    }

    if ($genero === "") {
        $errores[] = "El género es obligatorio.";
    } elseif (mb_strlen($genero) > 50) {
        $errores[] = "El género no puede superar los 50 caracteres.";
    }

    if ($plataforma === "") {
        $errores[] = "La plataforma es obligatoria.";
    } elseif (mb_strlen($plataforma) > 50) {
        $errores[] = "La plataforma no puede superar los 50 caracteres.";
    }

    // ---------- 3) Inserción solo si todo es correcto ----------
    if (count($errores) === 0) {

        $conexion = conexion();

        $stmt = mysqli_prepare(
            $conexion,
            "INSERT INTO videojuegos (titulo, genero, plataforma) VALUES (?, ?, ?)"
        );

        mysqli_stmt_bind_param($stmt, "sss", $titulo, $genero, $plataforma);

        try {

            mysqli_stmt_execute($stmt);

            $id = mysqli_stmt_insert_id($stmt);

            mysqli_stmt_close($stmt);
            mysqli_close($conexion);

            $mensaje = "Videojuego añadido correctamente (ID " . $id . ").";

            $titulo     = "";
            $genero     = "";
            $plataforma = "";

        } catch (mysqli_sql_exception $e) {

            error_log("Error al insertar videojuego: " . $e->getMessage());

            mysqli_stmt_close($stmt);
            mysqli_close($conexion);

            $errores[] = "No se pudo guardar el videojuego. Inténtalo de nuevo.";

        }

    }

}

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Nuevo videojuego</title>
</head>

<body>

<h1>Nuevo videojuego</h1>

<?php if ($mensaje !== "") { ?>
    <p style="color: green;"><?= h($mensaje) ?></p>
<?php } ?>

<?php if (count($errores) > 0) { ?>
    <ul style="color: red;">
        <?php foreach ($errores as $error) { ?>
            <li><?= h($error) ?></li>
        <?php } ?>
    </ul>
<?php } ?>

<form method="POST" action="insertar.php">

    <p>
        Título<br>
        <input type="text" name="titulo" value="<?= h($titulo) ?>" maxlength="100">
    </p>

    <p>
        Género<br>
        <input type="text" name="genero" value="<?= h($genero) ?>" maxlength="50">
    </p>

    <p>
        Plataforma<br>
        <input type="text" name="plataforma" value="<?= h($plataforma) ?>" maxlength="50">
    </p>

    <input type="submit" value="Guardar">

</form>

<p><a href="listar.php">Ver el listado</a></p>

</body>
</html>
```

**Comprueba:** envía el formulario vacío → los tres errores a la vez, encima del formulario. Escribe «Zelda» sin género → un solo error **y el título sigue escrito** en su `input`.

> Aquí los errores son una variable local del fichero: no hay `session_start()`, ni `$_SESSION`, ni `header()`. La «vuelta al formulario» es simplemente que el formulario está en la misma página.

---

# Parte 5 · Acciones en la tabla

*Al terminar: `listar.php` completo.*

### Paso 17 · `listar.php` con las columnas «Editar» y «Eliminar»

```php
<?php

require_once "conexion.php";

$conexion = conexion();

$sql = "SELECT id, titulo, genero, plataforma FROM videojuegos ORDER BY titulo";

$resultado = mysqli_query($conexion, $sql);

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Listado</title>
</head>

<body>

<h1>Listado de videojuegos</h1>

<p><a href="insertar.php">Añadir videojuego</a> | <a href="index.php">Inicio</a></p>

<?php if (mysqli_num_rows($resultado) === 0) { ?>

    <p>No hay videojuegos registrados.</p>

<?php } else { ?>

    <table border="1">

        <tr>
            <th>ID</th>
            <th>Título</th>
            <th>Género</th>
            <th>Plataforma</th>
            <th>Editar</th>
            <th>Eliminar</th>
        </tr>

        <?php while ($fila = mysqli_fetch_assoc($resultado)) { ?>

            <tr>
                <td><?= h($fila["id"]) ?></td>
                <td><?= h($fila["titulo"]) ?></td>
                <td><?= h($fila["genero"]) ?></td>
                <td><?= h($fila["plataforma"]) ?></td>
                <td>
                    <a href="editar.php?id=<?= h($fila["id"]) ?>">Editar</a>
                </td>
                <td>
                    <form method="POST" action="eliminar.php"
                          onsubmit="return confirm('¿Desea eliminar este videojuego?');">

                        <input type="hidden" name="id" value="<?= h($fila["id"]) ?>">
                        <input type="submit" value="Eliminar">

                    </form>
                </td>
            </tr>

        <?php } ?>

    </table>

<?php } ?>

</body>
</html>
<?php

mysqli_free_result($resultado);
mysqli_close($conexion);

?>
```

**Comprueba:** las tres columnas de datos y los botones «Editar» / «Eliminar» aparecen en cada fila. «Editar» da 404 (aún no existe el fichero) y «Eliminar» tampoco hace nada todavía.


---

# Parte 6 · Editar

*Al terminar: `editar.php`. **Borra `actualizar.php`** si ya lo habías creado.*

### Paso 18 · `editar.php`: coger el `id` y leer el registro

```php
<?php

require_once "conexion.php";

// En el primer acceso el id viene por la URL; al guardar, por el campo oculto
$id = filter_var($_GET["id"] ?? $_POST["id"] ?? "", FILTER_VALIDATE_INT);

$error   = "";
$mensaje = "";
$errores = [];

$titulo     = "";
$genero     = "";
$plataforma = "";

if ($id === false || $id < 1) {

    $error = "Identificador no válido.";

} else {

    $conexion = conexion();

    $stmt = mysqli_prepare(
        $conexion,
        "SELECT titulo, genero, plataforma FROM videojuegos WHERE id = ?"
    );

    mysqli_stmt_bind_param($stmt, "i", $id);
    mysqli_stmt_execute($stmt);

    $resultado = mysqli_stmt_get_result($stmt);
    $juego     = mysqli_fetch_assoc($resultado);

    mysqli_free_result($resultado);
    mysqli_stmt_close($stmt);
    mysqli_close($conexion);

    if (!$juego) {

        $error = "El videojuego solicitado no existe.";

    } else {

        $titulo     = $juego["titulo"];
        $genero     = $juego["genero"];
        $plataforma = $juego["plataforma"];

    }

}

?>
```

**Comprueba:** añade temporalmente al final `<?= "Cargado: " . h($titulo) ?>` y abre `editar.php?id=2` → verás el título real. Con `id=abc` o `id=999` no se carga ningún título.

> Dos detalles: `filter_var(..., FILTER_VALIDATE_INT)` porque un id no numérico se convertiría en `0` sin avisar [4]; y `$_GET["id"] ?? $_POST["id"]` porque el id llega por sitios distintos según se entre o se guarde.

### Paso 19 · El formulario, con los datos dentro

Añade la plantilla HTML (y quita la línea de prueba del paso 19):

```php
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Editar videojuego</title>
</head>

<body>

<h1>Editar videojuego</h1>

<?php if ($error !== "") { ?>

    <p style="color: red;"><?= h($error) ?></p>

<?php } else { ?>

    <?php if ($mensaje !== "") { ?>
        <p style="color: green;"><?= h($mensaje) ?></p>
    <?php } ?>

    <?php if (count($errores) > 0) { ?>
        <ul style="color: red;">
            <?php foreach ($errores as $error_form) { ?>
                <li><?= h($error_form) ?></li>
            <?php } ?>
        </ul>
    <?php } ?>

    <form method="POST" action="editar.php">

        <input type="hidden" name="id" value="<?= h($id) ?>">

        <p>
            Título<br>
            <input type="text" name="titulo" value="<?= h($titulo) ?>" maxlength="100">
        </p>

        <p>
            Género<br>
            <input type="text" name="genero" value="<?= h($genero) ?>" maxlength="50">
        </p>

        <p>
            Plataforma<br>
            <input type="text" name="plataforma" value="<?= h($plataforma) ?>" maxlength="50">
        </p>

        <input type="submit" value="Actualizar">

    </form>

<?php } ?>

<p><a href="listar.php">Volver al listado</a></p>

</body>
</html>
```

**Comprueba:** desde el listado, «Editar» en «Mario Kart» abre el formulario **con sus datos**. `editar.php?id=999` muestra el aviso y el enlace de vuelta.

> El bucle interno usa `$error_form` para no pisar la variable `$error`, que decide qué bloque se muestra.

### Paso 20· Guardar: el `UPDATE`, también en el mismo fichero

Añade la rama POST en el bloque PHP. Así queda `editar.php` completo:

```php
<?php

require_once "conexion.php";

$id = filter_var($_GET["id"] ?? $_POST["id"] ?? "", FILTER_VALIDATE_INT);

$error   = "";
$mensaje = "";
$errores = [];

$titulo     = "";
$genero     = "";
$plataforma = "";

if ($id === false || $id < 1) {

    $error = "Identificador no válido.";

} elseif ($_SERVER["REQUEST_METHOD"] === "POST") {

    // ---------- 1) Guardar los cambios ----------
    $titulo     = trim($_POST["titulo"] ?? "");
    $genero     = trim($_POST["genero"] ?? "");
    $plataforma = trim($_POST["plataforma"] ?? "");

    if ($titulo === "") {
        $errores[] = "El título es obligatorio.";
    } elseif (mb_strlen($titulo) > 100) {
        $errores[] = "El título no puede superar los 100 caracteres.";
    }

    if ($genero === "") {
        $errores[] = "El género es obligatorio.";
    } elseif (mb_strlen($genero) > 50) {
        $errores[] = "El género no puede superar los 50 caracteres.";
    }

    if ($plataforma === "") {
        $errores[] = "La plataforma es obligatoria.";
    } elseif (mb_strlen($plataforma) > 50) {
        $errores[] = "La plataforma no puede superar los 50 caracteres.";
    }

    if (count($errores) === 0) {

        $conexion = conexion();

        $stmt = mysqli_prepare(
            $conexion,
            "UPDATE videojuegos
             SET titulo = ?,
                 genero = ?,
                 plataforma = ?
             WHERE id = ?"
        );

        mysqli_stmt_bind_param($stmt, "sssi", $titulo, $genero, $plataforma, $id);

        try {

            mysqli_stmt_execute($stmt);

            $filas = mysqli_stmt_affected_rows($stmt);

            mysqli_stmt_close($stmt);
            mysqli_close($conexion);

            $mensaje = ($filas > 0)
                ? "Videojuego actualizado correctamente."
                : "No se han producido cambios.";

        } catch (mysqli_sql_exception $e) {

            error_log("Error al actualizar videojuego: " . $e->getMessage());

            mysqli_stmt_close($stmt);
            mysqli_close($conexion);

            $errores[] = "No se pudo actualizar el videojuego. Inténtalo de nuevo.";

        }

    }

} else {

    // ---------- 2) Primera carga: leer el registro ----------
    $conexion = conexion();

    $stmt = mysqli_prepare(
        $conexion,
        "SELECT titulo, genero, plataforma FROM videojuegos WHERE id = ?"
    );

    mysqli_stmt_bind_param($stmt, "i", $id);
    mysqli_stmt_execute($stmt);

    $resultado = mysqli_stmt_get_result($stmt);
    $juego     = mysqli_fetch_assoc($resultado);

    mysqli_free_result($resultado);
    mysqli_stmt_close($stmt);
    mysqli_close($conexion);

    if (!$juego) {

        $error = "El videojuego solicitado no existe.";

    } else {

        $titulo     = $juego["titulo"];
        $genero     = $juego["genero"];
        $plataforma = $juego["plataforma"];

    }

}

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Editar videojuego</title>
</head>

<body>

<h1>Editar videojuego</h1>

<?php if ($error !== "") { ?>

    <p style="color: red;"><?= h($error) ?></p>

<?php } else { ?>

    <?php if ($mensaje !== "") { ?>
        <p style="color: green;"><?= h($mensaje) ?></p>
    <?php } ?>

    <?php if (count($errores) > 0) { ?>
        <ul style="color: red;">
            <?php foreach ($errores as $error_form) { ?>
                <li><?= h($error_form) ?></li>
            <?php } ?>
        </ul>
    <?php } ?>

    <form method="POST" action="editar.php">

        <input type="hidden" name="id" value="<?= h($id) ?>">

        <p>
            Título<br>
            <input type="text" name="titulo" value="<?= h($titulo) ?>" maxlength="100">
        </p>

        <p>
            Género<br>
            <input type="text" name="genero" value="<?= h($genero) ?>" maxlength="50">
        </p>

        <p>
            Plataforma<br>
            <input type="text" name="plataforma" value="<?= h($plataforma) ?>" maxlength="50">
        </p>

        <input type="submit" value="Actualizar">

    </form>

<?php } ?>

<p><a href="listar.php">Volver al listado</a></p>

</body>
</html>
```

Los tipos `"sssi"` siguen el orden de los `?`: título, género, plataforma (texto) e id (entero) [4].

**Comprueba:** cambia la plataforma de «Mario Kart» a `Switch` → el mensaje verde aparece encima del formulario, ya con el valor nuevo, y el cambio se ve en `listar.php`.

### Paso 21 · Las cuatro pruebas de la edición

| Prueba | Debe pasar |
|---|---|
| Guardar sin tocar nada | «No se han producido cambios.» |
| Borrar el título y guardar | Un error, el resto de campos rellenos y **nada guardado** |
| `editar.php?id=abc` | «Identificador no válido.» + enlace al listado |
| Cambiar el `hidden` a `id=999` con las DevTools y guardar | «El videojuego solicitado no existe.» o «No se han producido cambios.»; nunca se crea un registro |

> `affected_rows` devuelve `0` tanto si el registro no existe como si los valores son idénticos, así que ese `0` nunca se traduce como «no existe» [4].

---

# Parte 7 · Eliminar

*Al terminar: `eliminar.php`.*

### Paso 22 · `eliminar.php`: solo POST, `DELETE` y mensaje en la misma página

```php
<?php

require_once "conexion.php";

$error   = "";
$mensaje = "";

if ($_SERVER["REQUEST_METHOD"] !== "POST") {

    $error = "Para eliminar un videojuego usa el botón del listado.";

} else {

    $id = filter_var($_POST["id"] ?? "", FILTER_VALIDATE_INT);

    if ($id === false || $id < 1) {

        $error = "Identificador no válido.";

    } else {

        $conexion = conexion();

        $stmt = mysqli_prepare($conexion, "DELETE FROM videojuegos WHERE id = ?");

        mysqli_stmt_bind_param($stmt, "i", $id);

        try {

            mysqli_stmt_execute($stmt);

            if (mysqli_stmt_affected_rows($stmt) > 0) {
                $mensaje = "Videojuego eliminado correctamente.";
            } else {
                $error = "No existe ningún videojuego con ese identificador.";
            }

        } catch (mysqli_sql_exception $e) {

            error_log("Error al eliminar videojuego: " . $e->getMessage());

            $error = "No se pudo eliminar el videojuego.";

        }

        mysqli_stmt_close($stmt);
        mysqli_close($conexion);

    }

}

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Eliminar videojuego</title>
</head>

<body>

<h1>Eliminar videojuego</h1>

<?php if ($mensaje !== "") { ?>
    <p style="color: green;"><?= h($mensaje) ?></p>
<?php } ?>

<?php if ($error !== "") { ?>
    <p style="color: red;"><?= h($error) ?></p>
<?php } ?>

<p><a href="listar.php">Volver al listado</a></p>

</body>
</html>
```

**Comprueba:** elimina un videojuego → «Videojuego eliminado correctamente.» en la misma página y la fila ya no aparece en el listado.

> En `DELETE`, `affected_rows` sí es fiable: cuenta las filas realmente borradas, así que un `0` significa de verdad que ese id no existía [4].

### Paso 23 · Las pruebas del borrado

1. `eliminar.php?id=1` escrito a mano en la barra → **no borra**: «Para eliminar un videojuego usa el botón del listado.»
2. Elimina dos veces el mismo registro (recarga el listado y fuerza ese id) → «No existe ningún videojuego con ese identificador.»



**Estructura final:**

```text
videojuegos/
├── conexion.php
├── index.php
├── listar.php
├── insertar.php
├── editar.php
└── eliminar.php
```

