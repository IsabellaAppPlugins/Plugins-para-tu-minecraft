# WorldCopies

WorldCopies es un plugin que estoy desarrollando para servidores de
Minecraft con Paper 1.21.10.

La idea del proyecto es reunir varias herramientas que faciliten la
administración de un servidor. En lugar de tener que instalar diferentes
plugins para cada cosa, WorldCopies incorpora funciones para crear
mundos, proteger zonas, copiar construcciones, configurar portales y
administrar algunos elementos del servidor.

## ¿Qué se puede hacer con el plugin?

### Crear mundos

Se pueden crear mundos directamente desde el servidor y elegir el tipo
de generación.

Tipos disponibles:

-   Normal
-   Plano
-   Amplificado
-   Islas
-   Nether
-   End
-   Superbiomas

Ejemplos:

``` mcfunction
/crearworld Survival normal
/crearworld Lobby plano
/crearworld Eventos islas
```

Para entrar a un mundo:

``` mcfunction
/worldtp Survival
```

### ChunkCopies

Esta es una de las funciones del plugin.

Permite registrar modificaciones de bloques y utilizarlas como patrones
para repetir construcciones en otros chunks del mismo mundo.

Se puede activar, desactivar o consultar su estado:

``` mcfunction
/chuncopies Survival activar
/chuncopies Survival desactivar
/chuncopies Survival estado
```

### Protección de zonas

También incluye una herramienta para seleccionar y proteger áreas del
mapa.

Primero se obtiene el hacha de selección:

``` mcfunction
/wctool
```

Con ella se marcan dos posiciones:

-   Clic izquierdo para la primera esquina.
-   Clic derecho para la segunda.

Después se crea la protección:

``` mcfunction
/worldprotect crear Spawn
```

Otros comandos:

``` mcfunction
/worldprotect lista
/worldprotect quitar Spawn
```

### Edición de construcciones

El plugin tiene herramientas para modificar áreas seleccionadas sin
tener que cambiar cada bloque manualmente.

Estos son los comandos disponibles:

``` mcfunction
/wcedit set <bloque>
/wcedit replace <origen> <destino>
/wcedit walls <bloque>
/wcedit copy
/wcedit cut
/wcedit paste
/wcedit undo
```

Por ejemplo, para rellenar una selección con piedra:

``` mcfunction
/wcedit set minecraft:stone
```

También se pueden copiar construcciones y pegarlas en otra ubicación. El
límite de las operaciones de edición y copia es de 50.000 bloques.

### Portales entre mundos

Otra función es la posibilidad de conectar portales con diferentes
mundos.

Para configurarlos:

``` mcfunction
/portalwand
```

Se utiliza el hacha que entrega el comando para seleccionar el portal y
después se establece el destino:

``` mcfunction
/tpworldportal world
```

En este caso, el destino es el mundo llamado `world`.

### Lobby

También se puede establecer un punto de lobby para que los jugadores
puedan regresar a una ubicación determinada.

``` mcfunction
/lobby set
```

Para regresar:

``` mcfunction
/lobby
```

### Administración de plugins

Incluye comandos para consultar y gestionar los plugins que se quieren
mantener bloqueados en el servidor.

``` mcfunction
/prohibirplugins estado
/prohibirplugins admin
/prohibirplugins prohibir <plugin>
/prohibirplugins permitir <plugin>
```

### Administración de datapacks

También permite gestionar los datapacks disponibles:

``` mcfunction
/prohibirdatapack estado
/prohibirdatapack admin
/prohibirdatapack prohibir <id>
/prohibirdatapack permitir <id>
```

## Permisos

Estos son los permisos principales:

  -----------------------------------------------------------------------
  Permiso                             Función
  ----------------------------------- -----------------------------------
  `worldcopies.admin`                 Administración general.

  `worldcopies.edit`                  Herramientas de edición.

  `worldcopies.bypass`                Ignorar las protecciones de
                                      regiones.

  `worldcopies.nocopy`                Evitar registrar las modificaciones
                                      del jugador en ChunkCopies.
  -----------------------------------------------------------------------

Por defecto, los permisos administrativos están destinados a operadores.

## Instalación

1.  Descarga el archivo `.jar`.
2.  Colócalo dentro de la carpeta `plugins` del servidor.
3.  Inicia o reinicia el servidor.
4.  Comprueba que el plugin se haya cargado correctamente.

**Versión objetivo:** Paper 1.21.10.

## Archivos del plugin

Dentro de la carpeta de datos se guardan archivos utilizados para
conservar la información:

-   `config.yml`
-   `regions.yml`
-   `copies.yml`
-   `portals.yml`

## Sobre WorldCopies

Este es un proyecto que quiero seguir mejorando. La intención es ir
añadiendo funciones, corregir errores y hacer que las herramientas sean
cada vez más cómodas de utilizar.

Todavía hay cosas que probar y mejorar, así que cualquier sugerencia o
reporte de errores será bienvenido.

Gracias por pasarte por el proyecto y probar WorldCopies.
