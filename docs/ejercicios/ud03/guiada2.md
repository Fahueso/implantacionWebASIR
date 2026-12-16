# Práctica guiada paso a paso: CRUD de una protectora

## Parte 1 · La base de datos

### Paso 1 · Crear la base de datos

```sql
CREATE DATABASE IF NOT EXISTS protectora
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

**Comprueba:** `SHOW DATABASES;` muestra `protectora`.

### Paso 2 · Crear el usuario de la aplicación

```sql
CREATE USER IF NOT EXISTS 'app_protectora'@'localhost' IDENTIFIED BY 'password_seguro';
GRANT SELECT, INSERT, UPDATE, DELETE ON protectora.* TO 'app_protectora'@'localhost';
FLUSH PRIVILEGES;
```

**Comprueba:** entra con `mariadb -u app_protectora -p protectora` y escribe `SHOW TABLES;` (aún vacío, pero sin error).

### Paso 3 · Crear la tabla

```sql
USE protectora;

CREATE TABLE animales (
    id      INT AUTO_INCREMENT PRIMARY KEY,
    nombre  VARCHAR(50) NOT NULL,
    especie VARCHAR(30) NOT NULL,
    edad    INT         NOT NULL,
    chip    CHAR(15)    NOT NULL UNIQUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Comprueba:** `DESCRIBE animales;` muestra las cinco columnas y `chip` como clave `UNI`.

### Paso 4 · Insertar datos de prueba

```sql
INSERT INTO animales (nombre, especie, edad, chip) VALUES
    ('Toby',  'Perro',  3, '941000000000001'),
    ('Misi',  'Gato',   2, '941000000000002'),
    ('Ñoqui', 'Conejo', 1, '941000000000003'),
    ('Luna',  'Perro',  7, '941000000000004'),
    ('Simón', 'Gato',  10, '941000000000005');

SELECT * FROM animales;
```

**Comprueba:** salen 5 filas, y «Ñoqui» y «Simón» se ven bien.

## Parte 2 · La conexión

Al terminar: `conexion.php`. Todos los ficheros van en `/var/www/html/protectora/`.

### Paso 5 · Crear `conexion.php` con try / catch

```php
<?php

mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

function conexion()
{
    try {

        $conexion = mysqli_connect(
            "localhost",
            "app_protectora",
            "password_seguro",
            "protectora"
        );

        mysqli_set_charset($conexion, "utf8mb4");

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

**Comprueba:** `http://localhost/protectora/prueba.php` muestra «¡Conectado!». Cambia la contraseña por `mala_clave` y recarga: verás el mensaje genérico, y el detalle con `sudo tail -n 5 /var/log/apache2/error.log`. Restaura la contraseña y borra `prueba.php`.

### Paso 7 · La función `h()` y la lista de especies

Al final de `conexion.php`, antes de `?>`:

```php
function h($texto)
{
    return htmlspecialchars((string) $texto, ENT_QUOTES, "UTF-8");
}

// Especies admitidas en los formularios
$especies = ["Perro", "Gato", "Conejo", "Otro"];
```

`h()` impide que un nombre con `<script>` se ejecute en el navegador (XSS). `$especies` la usarán el alta y la edición.

## Parte 3 · La portada con el listado

Al terminar: `index.php`. El listado es una lista de nombres; cada nombre lleva a la ficha del animal.

### Paso 8 · `index.php` mínimo: ¿llegan los datos?

```php
<?php

require_once "conexion.php";

$conexion = conexion();

$sql = "SELECT id, nombre, especie FROM animales ORDER BY nombre";

$resultado = mysqli_query($conexion, $sql);

echo "Filas encontradas: " . mysqli_num_rows($resultado);

mysqli_free_result($resultado);
mysqli_close($conexion);

?>
```

**Comprueba:** «Filas encontradas: 5».

### Paso 9 · Convertirlo en una lista HTML

Sustituye desde el `echo` hasta el final:

```php
?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Protectora de animales</title>
</head>

<body>

<h1>Protectora de animales</h1>

<p><a href="insertar.php">Registrar un animal</a></p>

<ul>
    <?php while ($fila = mysqli_fetch_assoc($resultado)) { ?>
        <li>
            <a href="ficha.php?id=<?= h($fila["id"]) ?>"><?= h($fila["nombre"]) ?></a>
            (<?= h($fila["especie"]) ?>)
        </li>
    <?php } ?>
</ul>

</body>
</html>
<?php

mysqli_free_result($resultado);
mysqli_close($conexion);

?>
```

**Comprueba:** salen Luna, Misi, Ñoqui, Simón y Toby, cada uno con su enlace (la ficha aún no existe).

### Paso 10 · Avisar si no hay datos

Envuelve la lista:

```php
<?php if (mysqli_num_rows($resultado) === 0) { ?>

    <p>No se han encontrado animales.</p>

<?php } else { ?>

    <ul>
        <!-- ... la lista del paso 9 ... -->
    </ul>

<?php } ?>
```

**Comprueba:** ejecuta `DELETE FROM animales;` y recarga: aparece el aviso. Inserta un animal llamado `<script>alert(1)</script>`: debe verse como texto. Vuelve a ejecutar el `DELETE` e inserta los datos del paso 4.

### Paso 11 · El último ingreso

En el PHP de arriba, debajo de `$conexion = conexion();`:

```php
$ultimo = mysqli_fetch_assoc(
    mysqli_query($conexion, "SELECT nombre FROM animales ORDER BY id DESC LIMIT 1")
);
```

Y en el HTML, debajo del enlace «Registrar un animal»:

```php
<?php if ($ultimo) { ?>
    <p>Último ingreso: <?= h($ultimo["nombre"]) ?></p>
<?php } ?>
```

**Comprueba:** con los datos iniciales sale «Último ingreso: Simón». Si la tabla está vacía, `$ultimo` es `null` y no se muestra nada.

## Parte 4 · Dar de alta

Al terminar: `insertar.php`.

### Paso 12 · El formulario, en un fichero que se envía a sí mismo

```php
<?php

require_once "conexion.php";

$nombre  = "";
$especie = "";
$edad    = "";
$chip    = "";

$errores = [];
$mensaje = "";

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Registrar un animal</title>
</head>

<body>

<h1>Registrar un animal</h1>

<form method="POST" action="insertar.php">

    <fieldset>
        <legend>Datos del animal</legend>

        Nombre:
        <input type="text" name="nombre" value="<?= h($nombre) ?>" maxlength="50">

        Especie:
        <select name="especie">
            <option value="">Elige una especie</option>
            <?php foreach ($especies as $opcion) { ?>
                <option value="<?= h($opcion) ?>" <?php if ($opcion === $especie) { echo "selected"; } ?>><?= h($opcion) ?></option>
            <?php } ?>
        </select>

        Edad (años):
        <input type="text" name="edad" value="<?= h($edad) ?>">
    </fieldset>

    <fieldset>
        <legend>Identificación</legend>

        Número de chip:
        <input type="text" name="chip" value="<?= h($chip) ?>" maxlength="15">
    </fieldset>

    <p><input type="submit" value="Guardar"></p>

</form>

<p><a href="index.php">Volver al listado</a></p>

</body>
</html>
```

**Comprueba:** la página se abre con el formulario vacío y el desplegable muestra las cuatro especies.

### Paso 13 · Recoger los datos y comprobar que llegan

Justo después de `$mensaje = "";`:

```php
if ($_SERVER["REQUEST_METHOD"] === "POST") {

    $nombre  = trim($_POST["nombre"] ?? "");
    $especie = trim($_POST["especie"] ?? "");
    $edad    = trim($_POST["edad"] ?? "");
    $chip    = trim($_POST["chip"] ?? "");

    echo "<p>" . h($nombre) . " - " . h($especie) . " - " . h($edad) . " - " . h($chip) . "</p>";

}
```

**Comprueba:** al guardar ves tus datos y el formulario los conserva.

### Paso 14 · Validar en el servidor

Sustituye el `echo` por las validaciones:

```php
    if ($nombre === "") {
        $errores[] = "El nombre es obligatorio.";
    } elseif (mb_strlen($nombre) > 50) {
        $errores[] = "El nombre no puede superar los 50 caracteres.";
    }

    if (!in_array($especie, $especies, true)) {
        $errores[] = "Elige una especie de la lista.";
    }

    $edad_num = filter_var($edad, FILTER_VALIDATE_INT);

    if ($edad_num === false || $edad_num < 0 || $edad_num > 30) {
        $errores[] = "La edad debe ser un número entero entre 0 y 30.";
    }

    if (!ctype_digit($chip) || strlen($chip) !== 15) {
        $errores[] = "El chip debe tener 15 dígitos.";
    }
```

Y en el HTML, antes del `<form>`:

```php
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
```

**Comprueba:** el formulario vacío muestra los cuatro errores a la vez. Una edad `0` es válida: por eso se compara con `=== false`.

### Paso 15 · Insertar con sentencia preparada

Dentro del `if` del `POST`, después de las validaciones:

```php
    if (count($errores) === 0) {

        $conexion = conexion();

        $stmt = mysqli_prepare(
            $conexion,
            "INSERT INTO animales (nombre, especie, edad, chip) VALUES (?, ?, ?, ?)"
        );

        mysqli_stmt_bind_param($stmt, "ssis", $nombre, $especie, $edad_num, $chip);

        mysqli_stmt_execute($stmt);

        $id = mysqli_stmt_insert_id($stmt);

        $mensaje = "Animal registrado correctamente (ID " . $id . ").";

        $nombre  = "";
        $especie = "";
        $edad    = "";
        $chip    = "";

        mysqli_stmt_close($stmt);
        mysqli_close($conexion);

    }
```

**Comprueba:** registra a `O'Brien`, gato, `0` años, chip `941000000000006`. Sale el mensaje verde y aparece en la portada.

### Paso 16 · Controlar el chip repetido con try / catch

Sustituye desde `mysqli_stmt_execute($stmt);` hasta `$chip    = "";` por:

```php
        try {

            mysqli_stmt_execute($stmt);

            $id = mysqli_stmt_insert_id($stmt);

            $mensaje = "Animal registrado correctamente (ID " . $id . ").";

            $nombre  = "";
            $especie = "";
            $edad    = "";
            $chip    = "";

        } catch (mysqli_sql_exception $e) {

            if ($e->getCode() === 1062) {

                $errores[] = "Ya existe un animal con ese número de chip.";

            } else {

                error_log("Error al insertar animal: " . $e->getMessage());
                $errores[] = "No se pudo guardar el animal. Inténtalo de nuevo.";

            }

        }
```

**Comprueba:** registra otro animal con el chip de Toby: sale el aviso y el formulario conserva los datos. El código `1062` significa valor duplicado en una columna `UNIQUE`.

## Parte 5 · La ficha

Al terminar: `ficha.php`.

### Paso 17 · Coger el id y leer el registro

```php
<?php

require_once "conexion.php";

$error  = "";
$animal = null;

$id = filter_var($_GET["id"] ?? "", FILTER_VALIDATE_INT);

if ($id === false || $id < 1) {

    $error = "Identificador no válido.";

} else {

    $conexion = conexion();

    $stmt = mysqli_prepare(
        $conexion,
        "SELECT nombre, especie, edad, chip FROM animales WHERE id = ?"
    );

    mysqli_stmt_bind_param($stmt, "i", $id);
    mysqli_stmt_execute($stmt);

    $resultado = mysqli_stmt_get_result($stmt);
    $animal    = mysqli_fetch_assoc($resultado);

    mysqli_free_result($resultado);
    mysqli_stmt_close($stmt);
    mysqli_close($conexion);

    if (!$animal) {
        $error = "El animal solicitado no existe.";
    }

}

?>
```

**Comprueba:** añade temporalmente al final `<?= h($error) ?>` y abre `ficha.php?id=abc` y `ficha.php?id=999`: cada uno muestra su aviso.

### Paso 18 · Mostrar la ficha

Debajo del bloque PHP:

```php
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Ficha del animal</title>
</head>

<body>

<h1>Ficha del animal</h1>

<?php if ($error !== "") { ?>

    <p style="color: red;"><?= h($error) ?></p>

<?php } else { ?>

    <table border="1">
        <tr>
            <th>Nombre</th>
            <td><?= h($animal["nombre"]) ?></td>
        </tr>
        <tr>
            <th>Especie</th>
            <td><?= h($animal["especie"]) ?></td>
        </tr>
        <tr>
            <th>Edad</th>
            <td><?= h($animal["edad"]) ?></td>
        </tr>
        <tr>
            <th>Chip</th>
            <td><?= h($animal["chip"]) ?></td>
        </tr>
    </table>

    <p><a href="editar.php?id=<?= h($id) ?>">Editar</a></p>

    <form method="POST" action="eliminar.php">
        <input type="hidden" name="id" value="<?= h($id) ?>">
        <input type="submit" value="Eliminar">
    </form>

<?php } ?>

<p><a href="index.php">Volver al listado</a></p>

</body>
</html>
```

**Comprueba:** al pulsar un nombre en la portada se abre su ficha. «Editar» y «Eliminar» todavía dan 404.

## Parte 6 · Editar

Al terminar: `editar.php`.

### Paso 19 · Cargar los datos

```php
<?php

require_once "conexion.php";

// En el primer acceso el id viene por la URL; al guardar, por el campo oculto
$id = filter_var($_GET["id"] ?? $_POST["id"] ?? "", FILTER_VALIDATE_INT);

$error   = "";
$mensaje = "";
$errores = [];

$nombre  = "";
$especie = "";
$edad    = "";
$chip    = "";

if ($id === false || $id < 1) {

    $error = "Identificador no válido.";

} else {

    $conexion = conexion();

    $stmt = mysqli_prepare(
        $conexion,
        "SELECT nombre, especie, edad, chip FROM animales WHERE id = ?"
    );

    mysqli_stmt_bind_param($stmt, "i", $id);
    mysqli_stmt_execute($stmt);

    $resultado = mysqli_stmt_get_result($stmt);
    $animal    = mysqli_fetch_assoc($resultado);

    mysqli_free_result($resultado);
    mysqli_stmt_close($stmt);
    mysqli_close($conexion);

    if (!$animal) {

        $error = "El animal solicitado no existe.";

    } else {

        $nombre  = $animal["nombre"];
        $especie = $animal["especie"];
        $edad    = $animal["edad"];
        $chip    = $animal["chip"];

    }

}

?>
```

**Comprueba:** añade temporalmente al final `<?= h($nombre) ?>` y abre `editar.php` con el id de Misi: verás su nombre.

### Paso 20 · El formulario en forma de tabla

Debajo del bloque PHP:

```php
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Editar animal</title>
</head>

<body>

<h1>Editar animal</h1>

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

        <table border="1">
            <tr>
                <th>Nombre</th>
                <td><input type="text" name="nombre" value="<?= h($nombre) ?>" maxlength="50"></td>
            </tr>
            <tr>
                <th>Especie</th>
                <td>
                    <select name="especie">
                        <option value="">Elige una especie</option>
                        <?php foreach ($especies as $opcion) { ?>
                            <option value="<?= h($opcion) ?>" <?php if ($opcion === $especie) { echo "selected"; } ?>><?= h($opcion) ?></option>
                        <?php } ?>
                    </select>
                </td>
            </tr>
            <tr>
                <th>Edad</th>
                <td><input type="text" name="edad" value="<?= h($edad) ?>"></td>
            </tr>
            <tr>
                <th>Chip</th>
                <td><input type="text" name="chip" value="<?= h($chip) ?>" maxlength="15"></td>
            </tr>
        </table>

        <p><input type="submit" value="Actualizar"></p>

    </form>

    <p><a href="ficha.php?id=<?= h($id) ?>">Volver a la ficha</a></p>

<?php } ?>

<p><a href="index.php">Volver al listado</a></p>

</body>
</html>
```

**Comprueba:** «Editar» en la ficha de Misi abre sus datos, con «Gato» seleccionado.

### Paso 21 · Guardar: el UPDATE, en el mismo fichero

En el bloque PHP, cambia la línea `} else {` que va justo después del error «Identificador no válido.» por esta rama `POST` seguida de `} else {`:

```php
} elseif ($_SERVER["REQUEST_METHOD"] === "POST") {

    // ---------- Guardar los cambios ----------
    $nombre  = trim($_POST["nombre"] ?? "");
    $especie = trim($_POST["especie"] ?? "");
    $edad    = trim($_POST["edad"] ?? "");
    $chip    = trim($_POST["chip"] ?? "");

    if ($nombre === "") {
        $errores[] = "El nombre es obligatorio.";
    } elseif (mb_strlen($nombre) > 50) {
        $errores[] = "El nombre no puede superar los 50 caracteres.";
    }

    if (!in_array($especie, $especies, true)) {
        $errores[] = "Elige una especie de la lista.";
    }

    $edad_num = filter_var($edad, FILTER_VALIDATE_INT);

    if ($edad_num === false || $edad_num < 0 || $edad_num > 30) {
        $errores[] = "La edad debe ser un número entero entre 0 y 30.";
    }

    if (!ctype_digit($chip) || strlen($chip) !== 15) {
        $errores[] = "El chip debe tener 15 dígitos.";
    }

    if (count($errores) === 0) {

        $conexion = conexion();

        $stmt = mysqli_prepare(
            $conexion,
            "UPDATE animales
             SET nombre = ?, especie = ?, edad = ?, chip = ?
             WHERE id = ?"
        );

        mysqli_stmt_bind_param($stmt, "ssisi", $nombre, $especie, $edad_num, $chip, $id);

        try {

            mysqli_stmt_execute($stmt);

            $mensaje = (mysqli_stmt_affected_rows($stmt) > 0)
                ? "Animal actualizado correctamente."
                : "No se han producido cambios.";

        } catch (mysqli_sql_exception $e) {

            if ($e->getCode() === 1062) {

                $errores[] = "Ya existe un animal con ese número de chip.";

            } else {

                error_log("Error al actualizar animal: " . $e->getMessage());
                $errores[] = "No se pudo actualizar el animal. Inténtalo de nuevo.";

            }

        }

        mysqli_stmt_close($stmt);
        mysqli_close($conexion);

    }

} else {
```

**Comprueba** las cinco pruebas de la edición:

| Prueba | Debe pasar |
| --- | --- |
| Guardar sin tocar nada | «No se han producido cambios.» |
| Cambiar la edad de Toby a 4 | Mensaje de actualizado y cambio visible en la ficha |
| Borrar el nombre y guardar | Un error y nada guardado |
| Poner a Toby el chip de Misi | Aviso de chip repetido |
| Cambiar el `hidden` a `999` (F12) y guardar | «No se han producido cambios.»; no se crea nada |

`affected_rows` devuelve 0 tanto si el registro no existe como si los valores son idénticos.

## Parte 7 · Eliminar

Al terminar: `eliminar.php`. La confirmación es una pantalla propia, sin JavaScript.

### Paso 22 · Solo POST y pantalla de confirmación

```php
<?php

require_once "conexion.php";

$error   = "";
$mensaje = "";
$animal  = null;

if ($_SERVER["REQUEST_METHOD"] !== "POST") {

    $error = "Para eliminar un animal usa el botón de su ficha.";

} else {

    $id = filter_var($_POST["id"] ?? "", FILTER_VALIDATE_INT);

    if ($id === false || $id < 1) {

        $error = "Identificador no válido.";

    } else {

        // ---------- Pedir confirmación ----------
        $conexion = conexion();

        $stmt = mysqli_prepare($conexion, "SELECT nombre, especie FROM animales WHERE id = ?");

        mysqli_stmt_bind_param($stmt, "i", $id);
        mysqli_stmt_execute($stmt);

        $resultado = mysqli_stmt_get_result($stmt);
        $animal    = mysqli_fetch_assoc($resultado);

        mysqli_free_result($resultado);
        mysqli_stmt_close($stmt);
        mysqli_close($conexion);

        if (!$animal) {
            $error = "No existe ningún animal con ese identificador.";
        }

    }

}

?>
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>Eliminar animal</title>
</head>

<body>

<h1>Eliminar animal</h1>

<?php if ($animal) { ?>

    <p>¿Seguro que quieres eliminar a <?= h($animal["nombre"]) ?> (<?= h($animal["especie"]) ?>)?</p>

    <form method="POST" action="eliminar.php">
        <input type="hidden" name="id" value="<?= h($id) ?>">
        <input type="submit" name="confirmar" value="Sí, eliminar">
        <a href="ficha.php?id=<?= h($id) ?>">Cancelar</a>
    </form>

<?php } ?>

<?php if ($mensaje !== "") { ?>
    <p style="color: green;"><?= h($mensaje) ?></p>
<?php } ?>

<?php if ($error !== "") { ?>
    <p style="color: red;"><?= h($error) ?></p>
<?php } ?>

<p><a href="index.php">Volver al listado</a></p>

</body>
</html>
```

**Comprueba:** «Eliminar» en una ficha muestra la pregunta y el animal sigue en la base de datos. «Cancelar» vuelve a la ficha.

### Paso 23 · El DELETE, solo si se ha confirmado

En el bloque PHP, justo antes del `} else {` que precede a «Pedir confirmación», añade esta rama:

```php
    } elseif (isset($_POST["confirmar"])) {

        // ---------- Confirmado: borrar ----------
        $conexion = conexion();

        $stmt = mysqli_prepare($conexion, "DELETE FROM animales WHERE id = ?");

        mysqli_stmt_bind_param($stmt, "i", $id);

        try {

            mysqli_stmt_execute($stmt);

            if (mysqli_stmt_affected_rows($stmt) > 0) {
                $mensaje = "Animal eliminado correctamente.";
            } else {
                $error = "No existe ningún animal con ese identificador.";
            }

        } catch (mysqli_sql_exception $e) {

            error_log("Error al eliminar animal: " . $e->getMessage());
            $error = "No se pudo eliminar el animal.";

        }

        mysqli_stmt_close($stmt);
        mysqli_close($conexion);
```

**Comprueba:**

- Al confirmar, el animal desaparece de la portada.
- `eliminar.php?id=1` escrito en la barra no borra nada.
- Con la confirmación abierta en dos pestañas, la segunda avisa de que no existe.

## Parte 8 · Búsqueda y orden

Al terminar: `index.php` completo.

### Paso 24 · Buscar por nombre

En `index.php`, sustituye las líneas `$sql = ...` y `$resultado = mysqli_query($conexion, $sql);` por:

```php
$busqueda = trim($_GET["buscar"] ?? "");

// Los comodines van en el VALOR, no en la consulta
$patron = "%" . $busqueda . "%";

$stmt = mysqli_prepare(
    $conexion,
    "SELECT id, nombre, especie
     FROM animales
     WHERE nombre LIKE ?
     ORDER BY nombre"
);

mysqli_stmt_bind_param($stmt, "s", $patron);
mysqli_stmt_execute($stmt);

$resultado = mysqli_stmt_get_result($stmt);
```

En el HTML, antes del listado:

```php
<form method="GET" action="index.php">
    Nombre:
    <input type="text" name="buscar" value="<?= h($busqueda) ?>">
    <input type="submit" value="Buscar">
    <a href="index.php">Ver todos</a>
</form>
```

Y al final, antes de `mysqli_close($conexion);`:

```php
mysqli_stmt_close($stmt);
```

**Comprueba:** `Lu` encuentra a Luna; el campo vacío muestra todos; `' OR '1'='1` no devuelve ningún animal.

### Paso 25 · Ordenar con lista blanca

Debajo de `$patron`:

```php
$columnas_permitidas = ["id", "nombre", "especie", "edad"];
$orden = $_GET["orden"] ?? "nombre";

if (!in_array($orden, $columnas_permitidas, true)) {
    $orden = "nombre";
}
```

En la consulta, cambia la última línea por:

```php
     ORDER BY " . $orden
```

Y en el HTML, debajo del formulario:

```php
<p>
    Ordenar por:
    <a href="index.php?orden=nombre">Nombre</a> |
    <a href="index.php?orden=especie">Especie</a> |
    <a href="index.php?orden=edad">Edad</a>
</p>
```

**Comprueba:** por edad, con los datos iniciales, salen Ñoqui, Misi, Toby, Luna y Simón. `?orden=nombre;DROP TABLE animales` no tiene efecto.

Un `?` no sirve para nombres de columna; concatenar `$orden` es seguro porque solo puede valer uno de los textos de la lista.

## Estructura final

```
protectora/
├── conexion.php
├── index.php
├── insertar.php
├── ficha.php
├── editar.php
└── eliminar.php
```
