# belfry

[English](README.md)

Una terminal para Windows 11 hecha para trabajar con varias sesiones de Claude Code a la vez: una
barra lateral las agrupa por repo y dice cuál trabaja, cuál te espera y por qué. También es una
terminal normal para PowerShell y Git Bash. Se usa gratis; el código es privado, y este repositorio
tiene sus versiones firmadas. La interfaz está en inglés.

## Antes de empezar

- **Windows 11, Intel o AMD de 64 bits.** No hacen falta permisos de administrador.
- **Claude Code**, si quieres sus sesiones: en PowerShell, `irm https://claude.ai/install.ps1 | iex`,
  y luego ejecuta `claude` una vez e inicia sesión.
- **Smart App Control apagado.** belfry no tiene certificado de editor de Windows, y
  [Smart App Control](https://support.microsoft.com/es-es/windows/smart-app-control-frequently-asked-questions-285ea03d-fa88-4d56-882e-6698afdb7003)
  bloquea esos programas sin permitir excepciones para uno solo. Míralo en Seguridad de Windows,
  Control de aplicaciones y navegador. Apagarlo baja la protección de todo el equipo, y solo las
  actualizaciones recientes de Windows permiten encenderlo otra vez sin reinstalar Windows. Si
  prefieres dejarlo encendido, belfry no va a funcionar ahí.

Opcional: [Git](https://git-scm.com/downloads/win) (ramas, Changes y Git Bash),
[PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest) (descarga el `.msi`: con el de
Microsoft Store, belfry no ve todo lo que corre una sesión) y [`gh`, de GitHub](https://cli.github.com)
(issues y pull requests en Pending work).

## Instalar

Abre PowerShell, cambia `$HOME` por la carpeta donde están tus repos y pégalo todo:

```powershell
& {
    $repos = "$HOME"   # por ejemplo "C:\codigo"

    $ErrorActionPreference = 'Stop'
    $r = Invoke-RestMethod https://api.github.com/repos/EstebanAP1/belfry-releases/releases/latest
    $url = ($r.assets | Where-Object name -like '*.zip').browser_download_url
    $zip = "$env:TEMP\belfry-$($r.tag_name)-windows-x64.zip"
    Invoke-WebRequest $url -OutFile $zip -UseBasicParsing
    $sha = -split [Text.Encoding]::ASCII.GetString((Invoke-WebRequest "$url.sha256" -UseBasicParsing).Content)
    if ((Get-FileHash $zip).Hash -ne $sha[0]) { throw 'La descarga llegó incompleta: pega todo otra vez.' }
    Expand-Archive $zip $env:TEMP -Force
    powershell -ExecutionPolicy Bypass -File "$($zip -replace '\.zip$')\install.ps1" -StartIn ($repos -replace '(?<=[^:])\\$')
}
```

Descarga la última versión, comprueba que llegó completa y la instala solo para tu usuario. Abre
**belfry** desde el menú Inicio.

**A mano:** descarga el `.zip` de la [última versión](https://github.com/EstebanAP1/belfry-releases/releases/latest).
Clic derecho, Propiedades, marca **Desbloquear**, Aceptar. Descomprímelo, abre una terminal en esa
carpeta y ejecuta `powershell -ExecutionPolicy Bypass -File install.ps1 -StartIn "C:\codigo"`.

## Primeros pasos

| Para | Teclas |
|---|---|
| Abrir una sesión en uno de tus repos | Ctrl+Shift+T |
| Buscar una sesión, un repo o una acción | Ctrl+Shift+P |
| Ir a la siguiente sesión que te espera | Ctrl+Shift+J |
| Ver qué cambió una sesión en su repo | Ctrl+Shift+G |
| Ver qué tiene corriendo, su contexto y su costo | Ctrl+Shift+O |
| Poner dos sesiones lado a lado | Ctrl+Shift+D |
| Ver todo lo que hace belfry | F1 |

La primera vez en una carpeta, Claude pregunta si confías en ella: respóndele en su pestaña.

## Conviene saber

- **Se abre al iniciar sesión en Windows.** Para evitarlo: Configuración de Windows, Aplicaciones,
  Inicio, belfry.
- **Cerrar la ventana no termina tus sesiones.** Siguen corriendo, y el icono junto al reloj trae la
  ventana de vuelta. Para terminarlas, elige Quit belfry en el menú de ese icono.
- **Tus sesiones de Claude se pueden usar desde el celular.** belfry inicia cada una con
  [Remote Control](https://code.claude.com/docs/en/remote-control), de Claude Code, y abre una llamada
  `control` en cada arranque. Aparecen en tu app de Claude: quien entre a tu cuenta de Claude puede
  ejecutar comandos en este equipo desde ellas, y lo que se dice en ellas pasa por Anthropic. Para
  apagarlo, pulsa Ctrl+Shift+P, elige Open the settings file, pon `"remote_control": false` y
  guarda; luego elige Quit belfry en el icono junto al reloj y ábrelo otra vez (cerrar la ventana no
  basta). Claude Code tiene su propio ajuste para esto, y belfry no lo cambia.
- **Se actualiza solo.** Cuando hay una versión nueva aparece un botón al pie de la barra lateral; solo
  se instala si está firmada con la clave de belfry. Avisa antes de reiniciar una sesión.
- **Telemetría anónima.** Dónde falló, qué funciones se usan y la versión de Windows, con un número al
  azar para esta instalación, van a Sentry (un servicio de reporte de errores); nunca lo que escribes o
  ves, rutas, títulos ni nombres de repos. El primer arranque lo dice y deja apagarla, y
  Ctrl+Shift+P, Turn off anonymous telemetry, también.

## Si algo falla

- **«Windows protegió su PC»:** elige Más información, Ejecutar de todas formas, solo con el archivo
  que descargaste de esta página. Sale cuando el `.zip` no se desbloqueó.
- **«Smart App Control bloqueó esta aplicación»:** mira Antes de empezar.
- **`claude` no se reconoce:** cierra y abre PowerShell después de instalar Claude Code; luego cierra
  belfry con Quit belfry (el icono junto al reloj) y ábrelo otra vez.
- **Tus repos no salen en la lista:** ejecuta otra vez el instalador con su carpeta en `-StartIn`.

## Desinstalar

Elige Quit belfry en el icono junto al reloj y luego, en PowerShell:

```powershell
Remove-Item -Recurse "$env:LOCALAPPDATA\Programs\belfry"
Remove-Item "$([Environment]::GetFolderPath('Programs'))\belfry.lnk"
Remove-Item "$([Environment]::GetFolderPath('Startup'))\belfry.lnk"
Remove-Item -Recurse HKCU:\Software\Classes\AppUserModelId\belfry.terminal
Remove-Item -Recurse "$env:LOCALAPPDATA\belfry"   # su configuración e historial; omítela para conservarlos
```

Claude Code y sus conversaciones quedan como estaban.

## Qué trae cada versión

`belfry-vX.Y.Z-windows-x64.zip`, su `.sha256` y un `.sig`: una firma ECDSA P-256 del SHA-256 del zip con
la clave de belfry, que el actualizador comprueba con la clave pública que lleva dentro.
