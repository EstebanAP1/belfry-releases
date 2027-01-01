# Husklo

[English](README.md)

Una terminal para Windows 11 hecha para trabajar con varias sesiones de Claude Code a la vez: una
barra lateral las agrupa por repo y dice cuál trabaja, cuál te espera y por qué. También es una
terminal normal para PowerShell y Git Bash. Se usa gratis; el código es privado, y este repositorio
tiene sus versiones firmadas. La interfaz está en inglés.

## Antes de empezar

- **Windows 11, Intel o AMD de 64 bits.** No hacen falta permisos de administrador.
- **Claude Code**, si quieres sus sesiones: en PowerShell, `irm https://claude.ai/install.ps1 | iex`,
  y luego ejecuta `claude` una vez e inicia sesión.
- **Smart App Control apagado.** Husklo no tiene certificado de editor de Windows, y
  [Smart App Control](https://support.microsoft.com/es-es/windows/smart-app-control-frequently-asked-questions-285ea03d-fa88-4d56-882e-6698afdb7003)
  bloquea esos programas sin permitir excepciones para uno solo. Míralo en Seguridad de Windows,
  Control de aplicaciones y navegador. Apagarlo baja la protección de todo el equipo, y solo las
  actualizaciones recientes de Windows permiten encenderlo otra vez sin reinstalar Windows. Si
  prefieres dejarlo encendido, Husklo no va a funcionar ahí.

Opcional: [Git](https://git-scm.com/downloads/win) (ramas, Changes y Git Bash),
[PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest) (descarga el `.msi`: con el de
Microsoft Store, Husklo no ve todo lo que corre una sesión) y [`gh`, de GitHub](https://cli.github.com)
(issues y pull requests en Pending work).

## Instalar

1. Descarga [husklo-setup.exe](https://github.com/EstebanAP1/husklo-releases/releases/latest/download/husklo-setup.exe)
   y ábrelo. Si el navegador lo retiene, elige conservarlo.
2. Windows dice «Windows protegió su PC», porque Husklo no tiene certificado de editor: elige Más
   información, Ejecutar de todas formas.
3. Elige Instalar.

Se instala solo para tu usuario. Abre **Husklo** desde el menú Inicio.

**Sin ese aviso, desde PowerShell:** ábrelo y pégalo todo:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $r = Invoke-RestMethod https://api.github.com/repos/EstebanAP1/husklo-releases/releases/latest
    $url = ($r.assets | Where-Object name -like 'husklo-*.zip').browser_download_url
    $zip = "$env:TEMP\husklo-$($r.tag_name)-windows-x64.zip"
    Invoke-WebRequest $url -OutFile $zip -UseBasicParsing
    $sha = -split [Text.Encoding]::ASCII.GetString((Invoke-WebRequest "$url.sha256" -UseBasicParsing).Content)
    if ((Get-FileHash $zip).Hash -ne $sha[0]) { throw 'La descarga llegó incompleta: pega todo otra vez.' }
    Expand-Archive $zip $env:TEMP -Force
    powershell -ExecutionPolicy Bypass -File "$($zip -replace '\.zip$')\install.ps1"
}
```

Descarga la última versión, comprueba que llegó completa y la instala igual. Windows no avisa porque
solo revisa lo que baja un navegador, no porque así sea más seguro.

## Primeros pasos

| Para | Teclas |
|---|---|
| Abrir una sesión en uno de tus repos | Ctrl+Shift+T |
| Lo mismo, con su propia rama y archivos (un worktree de git) | Alt+Enter ahí |
| Buscar una sesión, un repo o una acción | Ctrl+Shift+P |
| Ir a la siguiente sesión que te espera | Ctrl+Shift+J |
| Ver qué cambió una sesión en su repo | Ctrl+Shift+G |
| Buscar un archivo del repo, verlo y editarlo | Ctrl+Shift+E |
| Abrir un archivo que nombra una sesión, en su línea | Ctrl+clic en su ruta |
| Ver qué tiene corriendo, su contexto y su costo | Ctrl+Shift+O |
| Poner dos sesiones lado a lado | Ctrl+Shift+D |
| Cambiar los ajustes | Ctrl+, |
| Ver todo lo que hace Husklo | F1 |

La primera vez en una carpeta, Claude pregunta si confías en ella: respóndele en su pestaña.

**Tus carpetas.** Husklo empieza en tu carpeta de usuario y muestra los repos que encuentra ahí. Para decirle
dónde están los tuyos, pulsa Ctrl+Shift+T y elige «Look for repos in another folder…». En los ajustes
(Ctrl+,), Folders, están todas: dónde empiezan las pestañas nuevas, dónde se abre la sesión `control` y cada
carpeta con repos.

## Conviene saber

- **Se abre al iniciar sesión en Windows.** Para evitarlo: Ctrl+, , Open Windows Settings, Husklo.
- **Cerrar la ventana no termina tus sesiones.** Siguen corriendo, y el icono junto al reloj trae la
  ventana de vuelta. Para terminarlas, elige Quit Husklo en el menú de ese icono.
- **Tus sesiones de Claude se pueden usar desde el celular.** Husklo inicia cada una con
  [Remote Control](https://code.claude.com/docs/en/remote-control), de Claude Code, y abre una llamada
  `control` en cada arranque, salvo que ya haya una abierta en su carpeta. Aparecen en tu app de Claude: quien entre a tu cuenta de Claude puede
  ejecutar comandos en este equipo desde ellas, y lo que se dice en ellas pasa por Anthropic. Para
  apagarlo, abre los ajustes (Ctrl+,), Claude, y apaga Remote Control (un interruptor por cuenta): las sesiones que abras desde entonces no
  lo tienen, y las abiertas lo conservan hasta que las cierres. Claude Code tiene su propio ajuste para
  esto, y Husklo no lo cambia.
- **Puedes usar más de una cuenta de Claude.** Ajustes (Ctrl+,), Claude, "Add an account…": ponle un nombre e inicia
  sesión en el navegador (con la otra cuenta: cierra allí la primera, o usa una ventana privada). Desde entonces, la
  flecha junto a New session abre Claude con cualquiera de las dos. Cada una tiene sus límites y su propio interruptor
  de Remote Control, apagado hasta que lo enciendas. Al quitar una de la lista se queda su carpeta, `.claude-<nombre>`
  en tu carpeta de usuario, con su sesión iniciada: bórrala si no la quieres.
- **Los plugins de Claude están en los ajustes** (Ctrl+,), Plugins: cuáles tienes, en qué repos está activo cada uno, cuánto
  suma a cada sesión y qué ejecuta. También sus opciones, pero una contraseña o clave se escribe en Claude. Una sesión ya abierta sigue como estaba hasta que escribas `/reload-plugins` en ella.
- **Se actualiza solo.** Cuando hay una versión nueva aparece un botón al pie de la barra lateral; solo
  se instala si está firmada con la clave de Husklo. Avisa antes de reiniciar una sesión.
  Si la versión nueva no arranca, vuelve la anterior con tus pestañas.
- **Telemetría anónima.** Dónde falló, qué funciones se usan y la versión de Windows, con un número al
  azar para esta instalación, van a Sentry (un servicio de reporte de errores); nunca lo que escribes o
  ves, rutas, títulos ni nombres de repos. El primer arranque lo dice y deja apagarla, y
  Ctrl+, , Privacy and about, también.
- **Con la superposición de NVIDIA activa,** un cortafuegos puede mostrar que `husklo.exe` se conecta a
  `ocsp.digicert.com`. Es la biblioteca de captura de NVIDIA, que el controlador gráfico carga dentro de
  `husklo.exe`, comprobando un certificado. Esa petición no lleva nada de lo que escribes o ves.

## Si algo falla

- **Tenías belfry:** es este mismo programa, que se llama Husklo desde la versión 0.0.29. Pulsa su botón de
  actualizar o instala Husklo encima: tu configuración y tu historial vienen con él. Si el icono de la barra
  de tareas aún dice belfry, desánclalo y ancla Husklo.
- **«Windows protegió su PC»:** elige Más información, Ejecutar de todas formas, solo con el archivo
  que descargaste de esta página.
- **«Smart App Control bloqueó esta aplicación»:** mira Antes de empezar.
- **`claude` no se reconoce:** cierra y abre PowerShell después de instalar Claude Code; luego cierra
  Husklo con Quit Husklo (el icono junto al reloj) y ábrelo otra vez.
- **Tus repos no salen en la lista:** abre los ajustes (Ctrl+,), Folders, y elige «Add a folder…».

## Desinstalar

Elige Quit Husklo en el icono junto al reloj y luego Configuración de Windows, Aplicaciones,
Aplicaciones instaladas, Husklo, Desinstalar. Su configuración e historial quedan en
`%LOCALAPPDATA%\husklo`: borra también esa carpeta si no los quieres. Claude Code y sus conversaciones
quedan como estaban.

## Qué trae cada versión

`husklo-setup.exe`, para instalarlo, sin firma. Para el actualizador de Husklo, `husklo-vX.Y.Z-windows-x64.zip`,
su `.sha256` y un `.sig`: una firma ECDSA P-256 del SHA-256 del zip con la clave de Husklo, que el
actualizador comprueba con la clave pública que lleva dentro. El zip `belfry-…` es el mismo, para actualizar desde
el nombre anterior.
