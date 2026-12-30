---
title: "Mi agente no veía mis facturas: así le di acceso copiando iCloud Drive a Google Drive"
date: 2026-12-29T19:06:00+01:00
draft: false
description: "Cómo uso rclone y launchd en macOS para copiar cada día mi carpeta de facturas de iCloud Drive a Google Drive, donde mi agente personal sí puede consultarla, sin instalar Google Drive para ordenadores."
tags:
  - macos
  - automatizacion
  - rclone
  - icloud-drive
  - google-drive
  - agente-personal
categories:
  - Tecnología
summary: "Mis facturas viven en iCloud Drive, pero mi agente personal trabaja con mi Google Drive conectado. Así monté una copia diaria y unidireccional con rclone y launchd para que pueda consultarlas sin darle acceso a todo mi iCloud ni instalar otra aplicación residente en el Mac."
---

Mis facturas, entre otros documentos, viven en iCloud Drive. Es donde las guardo, donde las consulto desde el Mac y el iPhone y donde quiero que sigan estando.

El problema apareció con mi agente personal: trabaja con mi Google Drive conectado, pero no ve esa carpeta de iCloud. Cada vez que necesitaba que revisara una factura, tenía que buscarla yo, descargarla y pasársela. Delegar el trabajo y seguir haciendo de mensajero, un sinsentido.

No quería mover mi archivo principal a Google, ni darle acceso a todo mi iCloud, ni instalar otra aplicación residente en el Mac. Quería algo más limpio: que solo la carpeta que necesito que consulte apareciera también en Google Drive.

Así que monté una copia diaria y unidireccional de iCloud Drive a Google Drive con `rclone` y `launchd`: el año en curso y el anterior, sin tocar el original. No es sincronización en tiempo real, y no pretende serlo. Es justo lo que necesitaba.

## Por qué `rclone` y por qué `copy`

La solución fácil era instalar Google Drive para ordenadores en el Mac. Pero no quiero otra aplicación residente en segundo plano, montando unidades virtuales en el Finder y sincronizando cosas que no le he pedido. En el pasado ya tuve instalado OneDrive y no era algo que quisiera repetir.

`rclone` es software libre, funciona desde la Terminal y hace justo lo contrario: se ejecuta cuando toca, copia lo nuevo o modificado y se cierra. Sin proceso propio viviendo en mi Mac.

Y uso `copy`, no `sync`. La diferencia importa: `sync` convierte el destino en un espejo del origen, borrando en Google Drive lo que ya no esté en iCloud. `copy` añade y actualiza, pero no borra nada en el destino. Si un día elimino una factura por error en iCloud, la copia de Drive seguirá ahí.

Eso sí, no hay que venderlo como copia de seguridad con historial: si modifico o corrompo un archivo en el origen, la siguiente ejecución puede propagar esa versión. Es una réplica unidireccional muy útil, no una máquina del tiempo.

También decidí el alcance: el año en curso y el anterior. El anterior cubre las facturas de diciembre que guardo tarde, y no subo a Drive todo mi histórico solo porque sí. Como `copy` no borra, los años viejos se irán acumulando en Drive; de vez en cuando tocará revisar qué sigue haciendo falta ahí.

## Instalar `rclone` y crear mi propio acceso a Google

Con Homebrew es un comando:

```bash
brew install rclone
rclone version
command -v rclone
```

Quédate con la ruta que devuelva el último comando. En mi Mac con M1 es `/opt/homebrew/bin/rclone`, y la necesitarás en el script.

Al configurar `rclone` con Google Drive aparece el primer obstáculo: el `client_id` compartido de `rclone` está siendo retirado, así que merece la pena crear uno propio y gratuito en Google Cloud. Es la parte más pesada del montaje, pero se hace una vez:

1. En Google Cloud Console, crea un proyecto nuevo.
2. En **APIs y servicios → Biblioteca**, habilita **Google Drive API**.
3. En **Google Auth Platform**, empieza la configuración: nombre de la app, tu correo de asistencia y público **Usuarios externos**.
4. En **Acceso a datos**, añade los permisos de Drive que pide `rclone`.
5. En **Información de marca**, rellena página principal, enlace a tu política de privacidad y dominio autorizado. Deja el logotipo vacío: subir uno obliga a enviar la app a verificación de Google, y para uso personal no hace falta.
6. En **Público**, añade tu correo como usuario de prueba y pulsa **Publicar app**. Debe quedar **En producción**.
7. En **Clientes → Crear cliente**, crea un cliente de tipo **App de escritorio** y guarda tu `client_id` y tu `client_secret`.

El paso 6 no es opcional. Yo dejé la app en modo de prueba y casi me cuesta la automatización: en ese modo, la autorización caduca a los siete días y la copia empieza a fallar en silencio. Para poder publicarla tuve que crear antes una página de privacidad en mi web, que no tenía. Y ojo con el orden: si autorizaste `rclone` estando la app en prueba, publicar no alarga esa autorización. Hay que renovarla después con `rclone config reconnect gdrive:`, respondiendo `y` cuando pregunte si quieres sustituir el token.

Y una advertencia de seguridad: no compartas tu configuración de `rclone` ni capturas donde se vean el secreto o el token. Ahí dentro queda la autorización para acceder a tu Drive.

## Conectar `rclone` con Google Drive

Con el `client_id` y el `client_secret` a mano:

```bash
rclone config
```

En el asistente: `n` para un remoto nuevo, nombre `gdrive`, almacenamiento `drive`, pega tu `client_id` y tu `client_secret`, elige el alcance `1`, deja vacía la cuenta de servicio, responde `n` a la configuración avanzada e `y` a la configuración automática para autorizar en el navegador. Al final, `n` a unidad compartida.

Aquí conviene ser honesto con el alcance: la opción `1` concede a `rclone` acceso completo a tu Google Drive, no solo a la carpeta `Facturas`. Es lo que yo uso, porque la autorización vive en mi Mac y es mi propio cliente, pero no es un permiso de mínimos. La alternativa `drive.file` limita el acceso a lo que la propia app crea o abre, con la contrapartida de que `rclone` no vería carpetas ya existentes en Drive creadas por otros medios. Si eso te encaja, es la opción más prudente.

## Preparar la carpeta en iCloud Drive

En macOS, iCloud Drive vive en una ruta poco amable:

```text
~/Library/Mobile Documents/com~apple~CloudDocs/Documents/Facturas
```

En mi caso, dentro hay una carpeta por año. Y aquí una cuestión importante: ver la carpeta en Finder no significa que los archivos estén en tu Mac. Al comprobarlo, mi carpeta de 2025 tenía 50 archivos pero ocupaba **8 KB** en disco. Eran marcadores de iCloud, no los PDF de verdad.

La solución es marcar la carpeta en Finder como **Mantener descargado** y esperar a que baje todo. En mi caso pasó de 8 KB a 14 MB reales. Puedes comprobarlo con:

```bash
du -sh "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Documents/Facturas/2025"
find "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Documents/Facturas/2025" -type f | wc -l
```

Si el tamaño no cuadra con lo que esperas, no sigas: estarías automatizando la copia de unos marcadores.

## Probar en seco antes de automatizar

Antes de programar nada, la regla de oro con `rclone` es un `--dry-run`: simula la copia y te enseña qué haría, sin tocar un archivo.

```bash
rclone copy "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Documents/Facturas/2026" "gdrive:Facturas/2026" --dry-run -P
```

Si la lista es la que esperas y no hay errores de ruta, ya puedes automatizar con confianza. Y si quieres verificar después que origen y destino coinciden:

```bash
rclone check "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Documents/Facturas/2026" "gdrive:Facturas/2026" --one-way
```

## El script: año en curso y anterior, sin tocarlo cada enero

Mi primera versión apuntaba solo a la carpeta del año en curso. Funcionaba, pero me obligaba a editarla cada cambio de año, justo el tipo de mantenimiento que se olvida. La versión que uso calcula los años sola:

```bash
cat <<'EOF' > "$HOME/sync_facturas.sh"
#!/bin/bash
set -uo pipefail

RCLONE="/opt/homebrew/bin/rclone"
BASE="$HOME/Library/Mobile Documents/com~apple~CloudDocs/Documents/Facturas"
CURRENT_YEAR="$(date +%Y)"
PREVIOUS_YEAR="$((CURRENT_YEAR - 1))"
STATUS=0

echo "[$(date '+%Y-%m-%d %H:%M:%S')] Inicio de la copia de facturas"

for YEAR in "$PREVIOUS_YEAR" "$CURRENT_YEAR"; do
  SOURCE="$BASE/$YEAR"

  if [[ ! -d "$SOURCE" ]]; then
    echo "Aviso: no existe $SOURCE; lo salto."
    continue
  fi

  echo "Copiando Facturas/$YEAR..."
  if ! "$RCLONE" copy "$SOURCE" "gdrive:Facturas/$YEAR"; then
    echo "Error al copiar Facturas/$YEAR" >&2
    STATUS=1
  fi
done

echo "[$(date '+%Y-%m-%d %H:%M:%S')] Fin de la copia (estado: $STATUS)"
exit "$STATUS"
EOF

chmod +x "$HOME/sync_facturas.sh"
bash -n "$HOME/sync_facturas.sh" && "$HOME/sync_facturas.sh"
echo "Código de salida: $?"
```

Tres detalles que me importan: si la carpeta del año nuevo aún no existe —cada 1 de enero—, la salta sin fallar; si un año da error, intenta el otro igualmente; y el código de salida refleja el fallo, para que quede constancia en el registro.

En mi primera ejecución subió los 50 archivos de 2025 y revisó los 59 de 2026 en 27 segundos. Las siguientes, sin nada nuevo que subir, tardan unos 3 segundos.

## Automatizarlo con `launchd`

Para que corra solo cada día uso `launchd`, el sistema nativo de macOS, en lugar de `cron`. La razón es práctica: si a las 20:00 el Mac está en reposo, `cron` se salta la tarea; `launchd` ejecuta la tarea de calendario perdida cuando el Mac despierta.

La tarea es un archivo `.plist` en `~/Library/LaunchAgents`. La mía se llama `com.user.rclone.facturas` —nombre genérico que dejé tal cual porque funcionaba—:

```bash
mkdir -p "$HOME/Library/LaunchAgents" "$HOME/Library/Logs"

cat << EOF > "$HOME/Library/LaunchAgents/com.user.rclone.facturas.plist"
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.user.rclone.facturas</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/bash</string>
    <string>$HOME/sync_facturas.sh</string>
  </array>
  <key>StartCalendarInterval</key>
  <dict>
    <key>Hour</key>
    <integer>20</integer>
    <key>Minute</key>
    <integer>0</integer>
  </dict>
  <key>StandardOutPath</key>
  <string>$HOME/Library/Logs/rclone-facturas.log</string>
  <key>StandardErrorPath</key>
  <string>$HOME/Library/Logs/rclone-facturas.err.log</string>
</dict>
</plist>
EOF
```

Un detalle que corregí sobre la marcha: al principio los registros iban a `/tmp`, que macOS limpia, sobre todo al reiniciar. Justo cuando necesitas mirar un error, el registro ya no está. En `~/Library/Logs` sobreviven.

Para activarla, primero valida el archivo y después cárgala en tu sesión:

```bash
plutil -lint "$HOME/Library/LaunchAgents/com.user.rclone.facturas.plist"
launchctl bootstrap gui/$(id -u) "$HOME/Library/LaunchAgents/com.user.rclone.facturas.plist"
```

Si cambias el `.plist` después, hay que descargarla y volver a cargarla para que `launchd` lea la nueva versión:

```bash
launchctl bootout gui/$(id -u)/com.user.rclone.facturas
launchctl bootstrap gui/$(id -u) "$HOME/Library/LaunchAgents/com.user.rclone.facturas.plist"
```

## Chuleta de mantenimiento

```bash
# Ver el estado de la tarea
launchctl print gui/$(id -u)/com.user.rclone.facturas

# Forzar una ejecución sin esperar a las 20:00
launchctl kickstart gui/$(id -u)/com.user.rclone.facturas

# Revisar la última ejecución y los errores
tail -n 50 "$HOME/Library/Logs/rclone-facturas.log"
tail -n 50 "$HOME/Library/Logs/rclone-facturas.err.log"

# Renovar la autorización si Google la revoca o caduca
rclone config reconnect gdrive:

# Desactivar la tarea
launchctl bootout gui/$(id -u)/com.user.rclone.facturas
```

## Conclusión

Ahora mi agente ve mis facturas sin que yo tenga que hacer de mensajero. El original sigue viviendo en iCloud Drive, Google Drive recibe una copia diaria a las 20:00 del año en curso y el anterior, y ninguna aplicación nueva se ha quedado residente en mi Mac.

No es sincronización en tiempo real ni un sistema de versiones. Es una réplica unidireccional, deliberadamente aburrida, que tarda unos 3 segundos cuando no hay nada nuevo.

Si lo montas, quédate con las tres claves que casi me la juegan a mí: una carpeta de iCloud puede parecer completa y ser solo marcadores; una app de Google en modo de prueba caduca a los siete días sin avisar; y unos registros en `/tmp` desaparecen justo cuando necesitas leerlos. Ninguna da error el primer día. Todas se pagan después.

La automatización buena no es la que funciona el día que la montas. Es la que sigue funcionando cuando ya te has olvidado de ella.
