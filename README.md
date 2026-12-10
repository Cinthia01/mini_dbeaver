# Mini_DBeaver

## Autoría / Integrante
* **Cinthia Guadalupe Trejo Moo**

## Descripción del Proyecto
Aplicación de escritorio desarrollada en **Java** utilizando **JavaFX** bajo el patrón arquitectónico **Modelo-Vista-Controlador (MVC)**. Permite establecer una conexión remota segura mediante un túnel **SSH** hacia un servidor **MariaDB**, consultar el catálogo de tablas del esquema `its5a`, replicarlas localmente en una base de datos **SQLite** (`local_db.db`) y ejecutar operaciones **CRUD** y consultas SQL personalizadas sobre los datos descargados.

## Estructura del Proyecto (MVC)
* **Modelo (`model`):**
  * `SSHTunnelServicio`: Gestión del túnel SSH con redirección de puertos locales.
  * `RemotoDbServicio`: Conexión JDBC a MariaDB y obtención de metadatos/tablas.
  * `LocalDbServicio`: Creación de tablas SQLite, replicación de registros y ejecución de sentencias SQL locales.
* **Vista (`resources/.../mini_dbeaver`):**
  * `LoginVista.fxml`: Formulario de credenciales SSH y MariaDB.
  * `TablasVista.fxml`: Listado de tablas remotas disponibles para descarga.
  * `CrudVista.fxml`: Visor tabular de registros locales y editor SQL.
  * `estilos.css`: Hoja de estilos con tema oscuro.
* **Controlador (`controllers`):**
  * `LoginController`, `TablasController` y `CrudController`: Coordinación de eventos de interfaz y ejecución en hilos secundarios (`ExecutorService`).

## Datos de Conexión (Servidor de Pruebas)
* **SSH:**
  * **Host:** `fi.jcaguilar.dev`
  * **Usuario:** `patito`
  * **Contraseña:** `FdI-its-5a$$`
* **MariaDB:**
  * **Host:** `localhost`
  * **Base de datos:** `its5a`
  * **Usuario:** `becario`
  * **Contraseña:** `FdI-its-5a`

## Capturas de Pantalla
La carpeta `Screenshots/` incluye las evidencias del funcionamiento de la aplicación (inicio de sesión, listado de tablas y consultas CRUD en SQLite).
