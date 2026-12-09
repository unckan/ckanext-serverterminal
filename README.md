# CKAN Server Terminal

Extensión de CKAN con herramientas de administración del servidor para usuarios
sysadmin. Agrega la página `/admin/server-terminal`, también disponible como una
pestaña del panel de administración.



- **Logs**: muestra las últimas líneas de los archivos de log configurados. Es
  de solo lectura.
- **Comandos CKAN**: ejecuta subcomandos de `ckan` incluidos en una lista
  permitida, por ejemplo `search-index rebuild`.
- **Servicios**: muestra el estado de los programas de Supervisor y permite
  reiniciarlos. La sección aparece solo si se configura.
- **Historial**: guarda los últimos comandos y reinicios, junto con el usuario,
  el host y la salida.

No es una terminal completa: solo se pueden ejecutar los comandos y servicios
permitidos.

## Requisitos

- CKAN 2.10 o posterior. Las pruebas de integración continua se ejecutan con
  CKAN 2.11 y 2.12.1.
- Para usar **Servicios**, se necesita [Supervisor](http://supervisord.org/) y
  el usuario que ejecuta CKAN debe poder usar `supervisorctl`.

## Instalación

```bash
pip install -e /path/to/ckanext-serverterminal
```

Agregar `serverterminal` a `ckan.plugins` y reiniciar CKAN:

```ini
ckan.plugins = ... serverterminal
```

## Configuración

Todas las opciones son opcionales:

- `ckanext.serverterminal.log_paths` (`/var/log/supervisor/*.log`): archivos
  de log que se pueden consultar. Acepta rutas o patrones glob separados por
  comas.
- `ckanext.serverterminal.ckan_commands` (lista de comandos de CKAN core):
  subcomandos de `ckan` permitidos, separados por comas. Al definir esta opción
  se reemplaza la lista predeterminada.
- `ckanext.serverterminal.services` (vacío): programas de Supervisor que se
  pueden reiniciar, separados por espacios. Si queda vacío, no se muestra la
  sección **Servicios**.
- `ckanext.serverterminal.command_timeout` (`1800`): límite de tiempo de cada
  ejecución, en segundos.
- `ckanext.serverterminal.runs_dir`
  (`<ckan.storage_path>/serverterminal/runs`): directorio donde se guardan el
  comando, la salida y el resultado de cada ejecución.
- `ckanext.serverterminal.supervisor_config`
  (`/etc/supervisor/supervisord.conf`): archivo de configuración que se pasa a
  `supervisorctl`.

### Comandos CKAN permitidos

Cada entrada permite ejecutar ese subcomando con cualquier argumento u opción.
Por ejemplo, permitir `jobs list` también permite `jobs list default`. También
se permite agregar `--help` al comienzo de una entrada permitida (`jobs
--help`).

La lista predeterminada contiene solo comandos de mantenimiento y de consulta
de CKAN core, por lo que funciona en cualquier instancia:

```text
search-index check, search-index list-orphans, search-index list-unindexed,
search-index clear-orphans, search-index rebuild, search-index show,
jobs list, jobs show, jobs cancel, jobs test,
sysadmin list, db version, plugin-info
```

Los comandos de otras extensiones no se permiten hasta agregarlos. Por ejemplo,
para una instancia con XLoader y tracking:

```ini
ckanext.serverterminal.ckan_commands =
    search-index rebuild, search-index check, jobs list, jobs show, jobs cancel,
    sysadmin list, db version, plugin-info,
    xloader status, xloader submit, tracking update
```

Antes de agregar un comando, revisar sus opciones con `ckan <subcommand>
--help` y verificar que no otorgue más permisos que los disponibles desde la
interfaz web. No agregar comandos que:

- ejecuten código: `shell`;
- modifiquen la configuración: `config-tool`;
- escriban archivos: `generate`, `sass`, `asset`, `translation`;
- eliminen datos en bloque: `db clean`, `db downgrade`, `search-index clear` o
  `db pending-migrations` (incluye `--apply`);
- no terminen: `jobs worker`, `run`.

### Servicios

Los nombres de los programas dependen de cada instalación. Por ejemplo, si
Supervisor tiene los programas `ckan`, `ckan-worker` y `yacron`:

```ini
ckanext.serverterminal.services = ckan ckan-worker yacron
```

Al reiniciar el programa del servidor web de CKAN, el portal puede quedar
inaccesible durante unos segundos. El reinicio termina y queda registrado en el
historial.

## Seguridad

- Solo los usuarios sysadmin pueden acceder a la página; los demás reciben un
  error 403.
- Los comandos **nunca se ejecutan mediante un shell**: se pasan como una lista
  de argumentos. Por eso, `&&`, `;`, `|`, `>` y `$(...)` no pueden encadenar
  comandos y se rechazan con un mensaje claro.
- Siempre se ejecuta el comando `ckan` de la instancia activa con su archivo de
  configuración (`ckan -c <config>`). El usuario solo indica los argumentos y
  no puede cambiar el programa ni el archivo de configuración.
- Solo se ejecutan los subcomandos y servicios permitidos.
- Se ejecuta un comando CKAN por vez en cada host y cada ejecución tiene un
  límite de tiempo.
- Las solicitudes del navegador necesitan el token CSRF de CKAN. Las solicitudes
  autenticadas con un token de API no lo necesitan, igual que en CKAN core.
- Cada ejecución se registra en el log de CKAN con el usuario y se conserva en
  el historial (las últimas 50 ejecuciones).
- Los comandos se ejecutan con el mismo usuario del sistema que ejecuta CKAN.
  Se recomienda ejecutar CKAN con un usuario que no sea root.
- Los logs pueden contener información sensible, como errores y URLs internas.
  Configurar solo los archivos que necesitan consultar los sysadmin.

## Varias instancias CKAN

Si CKAN se ejecuta en varios hosts (por ejemplo, contenedores o servidores
detrás de un balanceador), cada solicitud puede ser atendida por uno distinto.
Los logs, comandos y servicios corresponden siempre al host que atendió la
solicitud. La página muestra el nombre de ese host y el historial indica dónde
se ejecutó cada tarea.

- Configurar `ckanext.serverterminal.runs_dir` en un directorio compartido entre
  los hosts. El valor predeterminado, dentro de `ckan.storage_path`, suele ser
  compartido. Así, todos pueden consultar el historial y la salida de cada
  ejecución.
- El estado de una ejecución en curso solo se puede consultar desde el host que
  la inició. En los demás hosts aparece como **Unknown**.
- Reiniciar un servicio solo lo reinicia en el host que atendió la solicitud.

## Ejecución de comandos

Cada ejecución inicia un proceso independiente
(`python -m ckanext.serverterminal.runner <folder>`) y guarda su comando,
salida y código de salida en un directorio propio. El proceso sigue activo si se
reinicia el servidor web de CKAN.

## Desarrollo

Las pruebas se ejecutan dentro de un entorno de desarrollo de CKAN:

```bash
pytest --ckan-ini=test.ini
```

Para actualizar las traducciones:

```bash
python setup.py extract_messages
python setup.py update_catalog -l es
python setup.py compile_catalog
```
