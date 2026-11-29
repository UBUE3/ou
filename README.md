# Moto Intercom

App Android para hablar entre varios celulares sin internet, pensada para ir en moto con audífono o casco Bluetooth. Un celular espera llamadas, los otros lo llaman con el mismo PIN, y el anfitrión contesta o rechaza.

## Cómo abrirla

1. Abre la carpeta `MotoIntercom` con Android Studio (Ladybug o más nuevo).
2. Espera a que termine el Gradle Sync. Android Studio descarga todo lo que necesita.
3. Conecta un celular Android real (mínimo Android 8) y dale Run.
4. Repite en el segundo celular. Los emuladores no sirven para probar Nearby Connections.

## Instalarla sin Android Studio

El proyecto trae un flujo de GitHub que compila el APK solo, en la nube y gratis.

1. Crea una cuenta en github.com y un repositorio nuevo, privado.
2. Sube todo el contenido de la carpeta `MotoIntercom`, incluida la carpeta oculta `.github`.
3. Entra a la pestaña **Actions**, abre **Compilar APK** y espera unos 5 minutos. También lo puedes lanzar a mano con **Run workflow**.
4. Al terminar, baja el archivo `MotoIntercom-apk` de esa misma página, descomprímelo y abre `app-debug.apk` en el celular.
5. Android te pide permitir instalar apps desde esa fuente. Acepta solo para ese archivo.

## Cómo se usa

1. Conecta el audífono Bluetooth antes de empezar.
2. Los dos celulares ponen el mismo PIN.
3. Uno toca **Esperar llamadas (anfitrión)**.
4. El otro toca **Llamar al grupo**.
5. Al anfitrión le aparece la llamada con los botones **Contestar** y **Rechazar**. También sale en la notificación si la app está en segundo plano.
6. Con **Contestar llamadas automáticamente** el anfitrión no tiene que tocar nada, útil para ir manejando.

Hasta 4 pilotos. El anfitrión reenvía el audio de cada uno a los demás.

## Contestar llamadas automáticamente

En la pantalla principal está la tarjeta **Contestar llamadas automáticamente**.

- **Llamadas de WhatsApp**: la app lee la notificación de llamada entrante de WhatsApp y toca su botón Contestar por ti. Hay que darle **acceso a notificaciones** a Moto Intercom, la app te lleva a esa pantalla.
- **Llamadas normales del celular**: contesta con la función de Android para eso. Pide los permisos de teléfono la primera vez.
- Puedes escoger cuánto esperar antes de contestar: al instante, 2 o 5 segundos.
- En WhatsApp puedes limitarlo a ciertos contactos escribiendo sus nombres separados por coma. Vacío contesta a todos.
- Las videollamadas de WhatsApp no se contestan solas, para no prender la cámara.

Si el acceso a notificaciones sale bloqueado (en Android 13 o más pasa con apps instaladas por fuera de la tienda), entra a Ajustes > Aplicaciones > Moto Intercom, toca los tres puntos y elige **Permitir ajustes restringidos**.

## Archivos

| Archivo | Qué hace |
|---|---|
| `IntercomEngine.kt` | Conexión Nearby, captura y reproducción de audio, ruteo a Bluetooth |
| `IntercomService.kt` | Servicio en primer plano y notificación con Contestar y Rechazar |
| `MainActivity.kt` | Permisos y pantalla en Compose |
| `CallListenerService.kt` | Contesta las llamadas de WhatsApp leyendo su notificación |
| `PhoneCallReceiver.kt` | Contesta las llamadas normales del celular |
| `AutoAnswerSettings.kt` | Guarda los ajustes del contestador automático |
| `AndroidManifest.xml` | Permisos y declaración de servicios |

## Cambios respecto al borrador

- Se corrigió el nombre que se anuncia, que tenía un `\vert{}` que no compila. Ahora es `nombre|resumen del PIN`.
- El PIN ya no viaja en texto plano, solo un resumen.
- Estrategia `P2P_STAR` en vez de `P2P_CLUSTER`, que encaja con un anfitrión y varios que lo llaman.
- Cada piloto tiene su propio reproductor, antes el audio de varios se mezclaba mal en uno solo.
- El audio se manda en paquetes de 20 ms en vez del buffer entero.
- Servicio en primer plano, para que siga con la pantalla apagada. Ya no se detiene al cerrar la pantalla.
- Pantalla para contestar o rechazar llamadas, con el código de seguridad que Nearby muestra en los dos celulares.

## Límites

- Contestar WhatsApp depende de que WhatsApp siga mostrando el botón Contestar en su notificación. Si lo cambian, o el celular mata la app en segundo plano (pasa en algunos Xiaomi, Huawei y Samsung), deja de funcionar. Quita la optimización de batería para Moto Intercom. No lo pude probar con WhatsApp real, y con la pantalla bloqueada puede variar según el celular.
- Mientras estás en una llamada de WhatsApp o normal, el intercom y la llamada se pelean por el micrófono. Lo más seguro es silenciar el intercom durante la llamada.
- El filtro de contactos solo aplica a WhatsApp, las llamadas normales se contestan todas.
- El PIN sirve para separar grupos, no es una contraseña fuerte. Para verificar que es el celular correcto, compara el código de seguridad de la llamada entrante.
- El audio va sin comprimir (16 kHz, 16 bits). Si se entrecorta con varios pilotos, el siguiente paso es comprimir con Opus.
- No hay cancelación de eco propia, depende de la de Android (`VOICE_COMMUNICATION`).
- Este proyecto se escribió sin poder compilarlo ni probarlo en un celular, así que puede salir algún ajuste menor en el primer build.
