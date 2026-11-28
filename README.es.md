# Golem

Golem es un servidor MCP que le da a Claude ojos y manos en una máquina Windows remota: ejecutar PowerShell, leer y escribir ficheros, hacer capturas de pantalla y manejar servicios.

[English](README.md) · [Deutsch](README.de.md)

Está hecho para quien da soporte o mantiene aplicaciones Windows en máquinas que son de otra persona, con su permiso. Lo habitual es que el cliente te mande un ID de AnyDesk y hagas el trabajo a mano. Con Golem el cliente arranca un agente pequeño y te manda una línea, y Claude trabaja en esa máquina con sus propias herramientas mientras cada llamada queda escrita en un registro.

## Cómo funciona

Golem tiene dos piezas.

| Pieza | Dónde corre | Qué es |
|---|---|---|
| El agente, `golem.exe` | En la máquina en la que quieres trabajar | Un solo fichero que se copia y se lanza. No se instala nada. Es gratuito |
| El cliente, `golem-client.exe` | En tu máquina, junto a Claude | Un servidor MCP local, por stdio. Las herramientas que actúan necesitan licencia |

1. Instala el cliente. El instalador registra el servidor MCP `golem` en Claude Desktop, Claude Code, Cursor, Codex y OpenCode, y no toca lo que ya tuvieras registrado.
2. En la otra máquina, alguien arranca el agente con un doble clic. El agente imprime una línea `golem_connect` y la copia al portapapeles.
3. Pega esa línea en el chat. Claude se conecta y recibe las herramientas de esa máquina.

El token de esa línea cambia en cada arranque, y el agente se apaga solo a los 30 minutos sin peticiones.

## Qué puede hacer Claude en la máquina remota

| Grupo | Herramientas |
|---|---|
| Mirar | `host_info`, `file_info`, `read_file`, `tail`, `list_processes`, `list_monitors`, `screenshot`, `list_com` |
| Actuar | `run_powershell`, `write_file`, `service`, `start_process`, `kill_process`, `register_dll`, `snapshot`, `reattach_console` |
| Trabajos largos | `wait`, `jobs`, `kill_job` |
| Ventanas del escritorio | `ui_windows`, `ui_controls`, `ui_screenshot`, `ui_set_text`, `ui_click`, `ui_keys`, `ui_focus`, `ui_wait` |
| Conexión y ficheros, en el cliente | `golem_connect`, `golem_disconnect`, `golem_status`, `golem_tools`, `golem_call`, `golem_push`, `golem_pull` |

El agente publica además dos clases de herramientas que son tuyas:

- Cada fichero `.ps1` que dejes en `scripts\`, junto al agente, pasa a ser una herramienta.
- Los servidores MCP que ya haya en la máquina remota. Se declaran en `golem.mcp.json` y el agente los arranca y publica sus herramientas con un prefijo.

Una llamada nunca se queda bloqueada mucho tiempo. Pasados 45 segundos vuelve como "pending" y se retoma con una segunda llamada, porque un cliente MCP que se cansa de esperar reinicia el servidor y se pierden todas las conexiones.

## Instalación

| Pieza | Para quién | Dónde |
|---|---|---|
| Cliente | Tú, en la máquina con Claude | [Instalación](https://irwinrodriguez.dev/docs/golem/installation/) |
| Kit del servidor | Un técnico o un administrador, en un servidor o en un PC | [Kit del servidor](https://irwinrodriguez.dev/docs/golem/server-kit/) |
| Golem Assist | La persona que pide ayuda: una ventana y un número de doce cifras | [Golem Assist](https://irwinrodriguez.dev/assist/) |

Todas las descargas están en la [ficha del producto](https://irwinrodriguez.dev/products/golem/), firmadas y con su SHA-256. [Primeros pasos](https://irwinrodriguez.dev/docs/golem/quickstart/) lleva desde cero hasta la primera conexión.

El instalador escribe la entrada MCP por ti. Si prefieres hacerlo a mano, este es el bloque. El instalador también lo deja en `mcp-golem.json`, en la carpeta donde instala.

```json
{
  "mcpServers": {
    "golem": {
      "command": "C:\\Users\\<tu-usuario>\\AppData\\Local\\Golem\\golem-client.exe",
      "args": ["proxy"]
    }
  }
}
```

## Evaluación y licencia

Golem no tiene periodo de prueba. Sin licencia, el cliente arranca en modo de evaluación, con las herramientas que miran y una conexión a la vez, y no pide registro. Las herramientas que actúan contestan que hace falta licencia y no hacen nada.

La licencia es un pago único por el puesto del técnico que se conecta. El agente no lleva licencia: cópialo en todas las máquinas que necesites. Los precios están en la [página de precios](https://irwinrodriguez.dev/pricing/) y el detalle en [Licencias](https://irwinrodriguez.dev/docs/golem/licensing/).

## Qué protege a la máquina remota

- El token es nuevo en cada arranque y no se lee de ningún fichero. Una línea vieja no vale.
- La conexión va por TLS con un certificado hecho para ese arranque, y la línea lleva su huella para que el cliente la fije. Una máquina detrás de un router puede usar un túnel de Cloudflare.
- El agente no es un servicio ni arranca con Windows. Se apaga cuando deja de usarse.
- `--read-only` arranca un agente que solo mira.
- `golem-audit.log` recibe una línea por llamada y por fichero movido, sin tokens.

Golem es para máquinas en las que tienes permiso para trabajar. Sus [condiciones específicas](https://irwinrodriguez.dev/golem-terms/) tratan el consentimiento, los usos prohibidos y los datos.

## Servidores sin nadie delante

El Guardián viene con la licencia Golem Empresa. Es un servicio de Windows en el servidor que no escucha nada de fuera mientras nadie lo necesita. Cuando llama un técnico con una credencial válida, abre una sesión normal de Golem solo para ese técnico y la cierra al terminar. Está explicado en [Guardián](https://irwinrodriguez.dev/docs/golem/guardian/).

## Requisitos

Windows en las dos máquinas. El cliente funciona con Claude Desktop, Claude Code, Cursor, Codex y OpenCode.

## Documentación

La [documentación](https://irwinrodriguez.dev/docs/golem/) está en la web, en español, inglés y alemán.

## Sobre este repositorio

Este repositorio contiene la descripción pública de Golem. El código fuente no está publicado. Para preguntas y avisos de fallos, abre una incidencia aquí o escribe a soporte@irwinrodriguez.dev.

Golem lo hace Irwin Rodríguez, [irwinrodriguez.dev](https://irwinrodriguez.dev/).
