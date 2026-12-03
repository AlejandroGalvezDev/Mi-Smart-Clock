En el firmware oficial del **Xiaomi Mi Smart Clock (modelo X04G)** no es posible cambiar Google Assistant por otro asistente, ya que utiliza una versión cerrada de Android Things (CastOS). Sin embargo, la comunidad ha logrado desbloquear el dispositivo aprovechando una vulnerabilidad de su procesador **MediaTek MT8167S** para instalar un Android ligero (como LineageOS) y sustituir Google Assistant por alternativas como **Home Assistant (Assist)** o **Amazon Alexa**.

### Limitaciones de hardware a tener en cuenta

Antes de modificarlo, ten presente que el reloj cuenta con **1 GB de RAM y 4 GB de almacenamiento interno (eMMC)**. Esto impide ejecutar versiones completas y modernas de Android con servicios de Google (GApps). Las modificaciones funcionales suelen consistir en ROMs muy recortadas dedicadas a una sola tarea, como ejecutar un panel de domótica o un satélite de voz ligero.

### Proceso general para cambiar el firmware y el asistente

1. **Conectar el reloj en modo BROM:** Requiere cable micro-USB de datos.
Desconecta el reloj de la corriente y conéctalo a un ordenador usando un cable micro-USB con transferencia de datos (el mismo puerto que usa para la alimentación) mientras mantienes pulsados los botones de volumen para forzar el modo de arranque de bajo nivel de MediaTek.
*Verificación:* El administrador de dispositivos de tu PC (o `lsusb` en Linux) detecta un dispositivo MediaTek Preloader o MediaTek USB Port.


2. **Respaldar la memoria y desbloquear el bootloader:** Herramienta: mtkclient.
Utiliza la herramienta de código abierto `mtkclient` desde un PC (preferiblemente en Linux para evitar conflictos de drivers) para volcar todas las particiones originales a tu disco duro y, posteriormente, desbloquear el gestor de arranque.
*Verificación:* Dispones de los archivos de respaldo guardados en tu equipo y `mtkclient` confirma que el bootloader está desbloqueado.


3. **Flashear un firmware alternativo ligero:** Android / LineageOS sin GApps.
Instala una imagen de sistema compatible compilada por la comunidad para el modelo `X04G` (o imágenes GSI ligeras adaptadas al chipset `MT8167S` sin servicios de Google para no saturar los 4 GB de almacenamiento).
*Verificación:* Al reiniciar, el dispositivo arranca en la interfaz estándar de Android en lugar de la pantalla de configuración de Google Home.


4. **Instalar y configurar el nuevo asistente:** Home Assistant o Alexa.
Instala mediante ADB el ecosistema que prefieras: para control local sin la nube de Google, la opción más extendida es **Home Assistant Companion** junto con **View Assist** o un cliente de voz local; si buscas un asistente comercial, puedes instalar una versión ligera de la app de **Amazon Alexa**.
*Verificación:* La nueva aplicación se inicia automáticamente y el micrófono responde a los comandos de voz configurados.


---

### Dónde buscar los archivos y guías actualizadas

Para encontrar los archivos exactos y el estado actual de los controladores (especialmente audio, micrófonos y pantalla táctil), consulta estas fuentes usando los términos clave indicados:

* **GitHub (`bkerler/mtkclient`):** Repositorio oficial de la herramienta necesaria para explotar el chip MediaTek MT8167S, hacer copias de seguridad y desbloquear el bootloader.
* **Foros de XDA Developers:** Busca hilos con los términos `Mi Smart Clock X04G`, `X04G unlock` o `MT8167S LineageOS`. Parte del desarrollo se comparte con los modelos de **Lenovo Smart Clock** que usan el mismo procesador.
* **Comunidad de Home Assistant:** Busca guías sobre **View Assist** y **Fully Kiosk Browser** en relojes inteligentes modificados; es el caso de uso más documentado para reemplazar a Google Assistant en este dispositivo.


Sí es posible sustituir el sistema, pero no hay un firmware alternativo conocido que simplemente cambie Google Assistant por otro asistente manteniendo intactas todas las funciones del reloj.

El Mi Smart Clock usa un MediaTek MT8167 con 1 GB de RAM. Hay herramientas comunitarias para el modelo global X04G y una guía de XDA que muestra cómo instalar una imagen GSI de LineageOS 20; eso reemplaza Android, pero no implica que el asistente funcione automáticamente ni garantiza pantalla, audio, Wi‑Fi o micrófonos.  La opción más realista para evitar Google Assistant es instalar un sistema alternativo y usar una aplicación propia o un cliente conectado a Home Assistant; un usuario documentó un montaje con LineageOS 13 y una app ligera que se comunica con Home Assistant mediante WebSockets. [github](https://github.com/octathorp/x04g_tools)

Ten en cuenta que modificar particiones o firmware puede dejar el dispositivo inutilizable y que las herramientas citadas están mantenidas por la comunidad, no por Xiaomi. Los repositorios sobre convertir el modelo chino LX04 a X04G se refieren a otra variante y no deben tratarse como instrucciones para el Mi Smart Clock global. [github](https://github.com/kstarock/Xiaomi-Smart-clock-lx04-global-conversion)

Esto es lo que he encontrado en foros, GitHub y documentación de proyectos. **No he conseguido localizar ningún vídeo de YouTube específico** sobre este reloj. Los buscadores solo me devolvieron foros y guías escritas. El único vídeo enlazado en el hilo principal es un tutorial genérico para instalar Google Play en LineageOS, que no es específico del reloj y que, según el usuario que lo probó, no le funcionó.

## Respuesta corta

Dentro del firmware original no hay forma de cambiar el asistente. Lo que hace la comunidad es **sustituir todo el sistema por LineageOS 20 (Android 13)** y, desde ahí, usar otro asistente. En ese proceso Google Assistant desaparece.

## Cómo se hace

- El dispositivo es un reloj Android Go 10 con dos variantes: la LX04 para China y la X04G para el resto del mundo. Tu Mi Smart Clock europeo es la X04G, la más sencilla de convertir.
- La herramienta clave es **mtkclient**. Sirve para hacer copia de seguridad y flashear el reloj, y la guía insiste en hacer el backup antes de nada.
- El proceso resumido es:
  - Entrar en modo bootrom con VOL+ pulsado al conectar el USB.
  - Hacer backup completo.
  - Desbloquear el bootloader con `python mtk.py da seccfg unlock`.
  - Flashear con fastboot las imágenes `super`, `vbmeta` y `boot` de LineageOS.
- Hay una guía paso a paso en el hilo de Home Assistant. Incluye backup, desbloqueo, flasheo, instalación de Fully Kiosk por ADB y los comandos exactos.
- Las referencias técnicas que citan estas guías son el hilo de XDA "Xiaomi Mi Smart Clock - Development guide, GSI" y el repositorio `octathorp/x04g_tools`.

## ¿Qué asistente puedes usar después?

- **View Assist + VACA (Companion App)**: es el objetivo que se marca la guía de View Assist para este reloj, con LineageOS y la app VACA instalada por ADB. Es un asistente de voz local integrado con Home Assistant. Un usuario del hilo cuenta que lo usa también como micrófono Wyoming y para reproducir música.
- **HassMic**: otra app Android para voz con Home Assistant, mencionada en el mismo hilo.
- **Fully Kiosk + Home Assistant**: para usarlo como panel de dashboard.
- **Google Assistant**: no lo han conseguido recuperar. Un usuario intentó instalar MindTheGapps en Lineage 20 y, tras reiniciar, las apps de Google no aparecían. No encontré a nadie que lo haya resuelto.

## Problemas conocidos

- **Wi-Fi**: varios usuarios tuvieron que configurar el router en WPA2 puro, sin WPA2/WPA3, y a algunos no les parece aceptable.
- **fastboot**: un usuario solo podía flashear una imagen antes de que fastboot dejara de responder, y lo resolvió flasheando boot.img en último lugar. Otro lo confirmó.
- **Alimentación**: si lo alimentas solo por el USB del PC puedes tener reinicios o bucles de arranque. Se recomienda un cargador de 5V/2A.
- **Arranque lento**: tarda unos 5-6 minutos en el primer arranque. La guía de View Assist propone un módulo de Magisk para reducir a la mitad el tiempo de la animación de arranque.
- **Botón mute**: en LineageOS actúa como botón de encendido y un usuario no consigue remapearlo.
- **Enlaces rotos**: algunos archivos de las guías ya no estaban disponibles y un usuario los encontró en archive.org. Descarga y guarda todo antes de empezar.
- **Estabilidad**: uno de los usuarios se encuentra el Wi-Fi apagado cada 2-3 días.
- **Riesgo general**: un resumen de un artículo sobre el tema advierte de que explotar el bootrom con MTKClient puede brickear el dispositivo si el flasheo falla o el firmware no es compatible. Además perderías la garantía.

## Contexto que puede ayudarte a decidir

Google ha fijado una fecha para el final de Assistant en estos dispositivos: retirará Google Assistant en dispositivos del hogar el 2 de agosto de 2027. Gemini para el hogar ya está llegando a algunos dispositivos de terceros, pero los casos documentados son de Lenovo e Insignia. No encontré confirmación de que el Mi Smart Clock vaya a recibirlo, así que quizá se quede sin asistente oficial en menos de un año. Eso es un buen argumento para migrar.

## Dónde mirar a continuación

- Hilo de Home Assistant: "Hack Mi Smart Clock to display lovelace ui" (la guía completa está en la página 2).
- Guía de View Assist para el Xiaomi Smart Clock.
- GitHub `octathorp/x04g_tools`, `Informatic/xiaomi-x04g-research` y `AyraHikari/xiaomi-x04g-lx04`.
- En YouTube, prueba a buscar "Xiaomi Smart Clock X04G LineageOS" o "mtkclient MT8167".

¿Quieres usarlo como asistente de voz local con Home Assistant o solo como panel de dashboard? Según eso te oriento mejor sobre qué instalar tras el flasheo.


Ninguna de las opciones tiene una confirmación documentada de Spotify funcionando en este reloj. Lo que he encontrado es lo siguiente.

**Firmware original (Google Assistant).** No ejecuta Spotify como aplicación. Lo reproduce mediante streaming: el fabricante anuncia que funciona con YouTube Music y Spotify, y que además admite Chromecast. Lo normal es enviarle la música desde el móvil. Hay un caso en el foro de Spotify de un usuario cuyo reloj dejó de reproducir música enviada desde Spotify tras actualizar la app en diciembre de 2023. Cuando termine el soporte de Assistant, previsto para agosto de 2027, es probable que esta vía pierda utilidad, aunque eso es una deducción mía.

**LineageOS 20 sin Google Play.** Es la única opción donde puedes instalar apps, pero con matices:
- Google Play no funciona. Un usuario no logró que aparecieran las apps de Google tras instalar MindTheGapps. Otro comenta que al abrir un enlace de Play Store aparece "no app can handle this link". Por tanto, Spotify habría que instalarlo con su APK.
- Instalar APKs por ADB sí funciona: un usuario instaló la app de Home Assistant así y lo describe como mucho más fácil. Otro usa F-Droid para instalar la app de Home Assistant.
- Un usuario de la comunidad de Spotify dice que instaló el APK de Spotify por ADB en un dispositivo con LineageOS y que le funciona sin limitaciones notables. Es otro dispositivo, así que no prueba nada sobre este reloj.
- La memoria es un límite. Un usuario del hilo de Home Assistant comentó que parecía haber poca memoria, por lo que no podrían ejecutarse muchas apps.

**View Assist / VACA y Home Assistant.** Son un asistente de voz y un panel, no un reproductor de Spotify. Un usuario dice que el reloj funciona muy bien reproduciendo música con VACA. No especifica de qué servicio, así que no puedo afirmar que sea Spotify.

Mi conclusión es que Spotify en LineageOS es plausible mediante APK, pero no está verificado en este reloj, y para tu uso necesitarías probarlo después de flashear. Si te interesa más la música que la domótica, la ruta de bajo riesgo es no flashear y seguir usando Spotify por Chromecast mientras dure Assistant.

¿Qué uso le darías principalmente: reproducir música o controlar la casa?


Para ese uso, flashear el reloj te da menos de lo que tiene hoy el firmware original, salvo que ya tengas Home Assistant o quieras montarlo.

## Con el firmware original

Es lo que mejor encaja con tu lista: música por Chromecast o Spotify, resultados deportivos, definiciones, noticias y podcasts, todo por voz y sin configurar nada. Su problema es el futuro, no el presente. Google retirará Assistant en estos dispositivos el 2 de agosto de 2027, y no encontré confirmación de que el Mi Smart Clock vaya a recibir Gemini. Los casos documentados son de Lenovo e Insignia.

## Con LineageOS + View Assist

Puede hacer búsquedas web, pero no es un asistente completo de serie. Lo que he encontrado es lo siguiente:

- **Home Assistant Assist** es un asistente pensado para el control del hogar. Según su blog, trabaja con una lista predeterminada de comandos de domótica, y las preguntas abiertas requieren integrar un modelo de lenguaje (LLM), ya sea en la nube o local.
- Con un LLM sí se pueden hacer búsquedas. Un usuario usa la integración `llm-intents` y cuenta que aporta herramientas extra a Assist, entre ellas búsqueda web, búsqueda de lugares y previsión meteorológica. Ese mismo usuario dice que puede reproducir música con búsqueda enteramente por voz. No indica con qué servicio.
- Hay un coste real. Home Assistant admite que usar un LLM para respuestas de voz es caro o terriblemente lento, según el modelo y dónde se ejecute. En el hilo de ese usuario también hay quien se queja de que su agente tarda más de 30 segundos en dar una respuesta incorrecta a preguntas que debería resolver Assist directamente.
- Necesitas una instalación de Home Assistant funcionando. El reloj solo sería el micrófono y la pantalla.

No he encontrado nada que confirme lo bien que responde este montaje a preguntas concretas como los resultados de F1 o el horario de partidos de tenis. Eso depende del modelo y de la búsqueda web que uses.

## Mi valoración

- Si quieres que funcione ya y sin esfuerzo, conserva el firmware original y úsalo mientras Assistant siga activo.
- Si te atrae montar tu propio asistente y ya usas o quieres usar Home Assistant, el flasheo tiene sentido. Prepárate para dedicarle tiempo, y para respuestas más lentas y menos fiables al principio.
- Para música, ninguna de las dos rutas la da resuelta con Spotify. En LineageOS sería instalar el APK a mano, sin comprobar que funcione en este hardware, y el control por voz no sería nativo.

Si decides seguir por el camino de Home Assistant, puedo detallarte cómo configurar la búsqueda web y la reproducción de música por voz.

Para instalar un firmware alternativo en el **Mi Smart Clock global (X04G)** se usa la herramienta `mtkclient` desde un PC con Linux, tras hacer una copia completa de la memoria interna. El procedimiento modifica particiones del sistema y puede dejar el reloj sin arranque si falla, por lo que el respaldo completo es imprescindible. 

## Antes de empezar

- Confirma que tienes la variante **global X04G**, no la china **LX04**: las particiones y el proceso no son compatibles entre ambas. 
- Usa un PC Linux con `mtkclient`, `lpunpack`, `lpmake` y `simg2img`; el repositorio oficial de desarrollo indica que sus utilidades son solo para Linux. 
- Consigue un cable micro-USB de datos fiable, una fuente estable de 5 V/2 A y espacio para el volcado completo de la flash. 
- No uses el firmware del “Smart Weather Clock SD Pro” ni el de otros relojes: es hardware distinto. [github](https://github.com/michaeldale/smartclock-oss/releases/tag/v0.1.1)

## 1. Haz el respaldo completo

1. Instala `mtkclient` siguiendo su documentación.
2. Apaga el reloj.
3. Ejecuta el comando de lectura y, cuando `mtkclient` lo pida, mantén pulsado **VOL+** mientras conectas el reloj al PC.
4. Vuelca todas las particiones:

```bash
sudo python mtkclient/mtk rl dump
```

5. Guarda el directorio `dump/` en varios sitios, incluido el `boot.img`, `super.img`, `vendor.img` y las particiones de arranque. Este volcado es la única vía de recuperación completa si el reloj queda en bootloop. 

## 2. Desbloquea el bootloader

Con el reloj conectado en modo MediaTek y **VOL+** mantenido, ejecuta:

```bash
sudo python mtkclient/mtk da seccfg unlock
```

Esto desbloquea el bootloader mediante `mtkclient`. El proyecto de investigación del X04G documenta este paso y advierte de que el firmware original no ofrece depuración ni extensibilidad normales. 

## 3. Elige el firmware alternativo

Tienes dos rutas principales:

| Opción | Qué obtienes | Riesgo / limitación |
|---|---|---|
| **GSI LineageOS 20 preparada para X04G** | Android más moderno, launcher estándar y posibilidad de instalar apps | Arranque lento, asistente no incluido, puede requerir ajustes de pantalla/audio.  |
| **ROM LX04 / Xiao AI** | Sistema chino con Xiao AI en lugar de Google Assistant | No es una mejora para uso en español; puede tener limitaciones y no es reversible sin el volcado completo.  |
| **Firmware original modificado** | Quita Google Assistant y añade un launcher, conservando mejor la base del sistema | Requiere comprender imágenes `super.img` y `vendor.img`.  |

Para reemplazar Google Assistant, la vía más práctica es una **GSI con launcher estándar**, no instalar la ROM china. El autor de la guía indica que se puede eliminar Google Assistant de la imagen original y añadir un launcher, o instalar una GSI compatible con Treble. 

## 4. Instala una GSI LineageOS 20

El hilo de XDA publica una imagen preparada con LineageOS 20 y una guía específica:

- Imagen: `a64_bvS-vndklite` de Andy Yan, adaptada para el X04G.
- Guía oficial del proceso: `x04g_tools/howtos/FlashCustomImages.md`.
- La imagen incluye un `boot.img` modificado y un `vendor.img` con correcciones para arranque, ADB y audio; el botón de silencio queda mapeado como botón de encendido. 

El flujo general es:

1. Descarga la imagen GSI preparada para X04G y verifica su procedencia antes de flashearla.
2. Sigue exactamente `FlashCustomImages.md` para preparar y escribir las particiones necesarias con `mtkclient`.
3. No flashees una GSI arbitraria sin leer la guía de compatibilidad: el reloj tiene solo 1 GB de RAM y una pantalla de 4 pulgadas. 
4. Tras el primer arranque, completa la configuración; el asistente puede aparecer cortado en la primera pantalla, pero se puede desplazar hacia abajo. 
5. Instala las apps que quieras mediante APK o desde una tienda alternativa. Para permisos de root, la guía indica instalar el APK de Magisk. 

## 5. Si solo quieres quitar Google Assistant

No necesitas necesariamente cambiar a LineageOS. Con el `super.img` original puedes:

- Extraerlo con `lpunpack`.
- Eliminar o desactivar los componentes de Google Assistant.
- Añadir un launcher estándar.
- Reconstruir la imagen con `lpmake`.
- Reflashearla con `mtkclient`.

El repositorio `x04g_tools` incluye guías para trabajar con la imagen `super` y comprobar la compatibilidad de GSIs.  Esta opción conserva más componentes originales, pero sigue requiriendo el respaldo previo y puede afectar a funciones de voz, pantalla o audio. 

## 6. Recuperación

Si el reloj no arranca, vuelve a conectarlo con **VOL+** y restaura el volcado completo:

```bash
sudo python mtkclient/mtk w <partición> <archivo.img>
```

O restaura todas las particiones desde tu copia `dump/`. El hilo de XDA subraya que la única forma fiable de recuperar un LX04 o un X04G convertido a LX04 es restaurar una imagen completa creada con `mtkclient`. 

## Precauciones importantes

- Haz el respaldo **antes** de desbloquear o escribir cualquier partición. 
- Mantén el reloj alimentado durante todo el flasheo; una interrupción puede corromper la flash. [github](https://github.com/octathorp/x04g_tools)
- No mezcles instrucciones de LX04 y X04G: sus esquemas de partición difieren. 
- La GSI LineageOS 20 desactiva SELinux en el `boot.img` proporcionado, lo que reduce el aislamiento de seguridad del sistema; úsalo solo si aceptas ese compromiso. 
- Tras instalar una GSI, Google Assistant no estará garantizado ni configurado; para un asistente alternativo necesitarás una app compatible o integración con Home Assistant.


Para volcar la memoria completa del **Mi Smart Clock (X04G)** necesitas un ordenador con **Linux** (Ubuntu, Debian o un USB Live; en Windows los drivers USB suelen fallar durante la detección BROM), un **cable micro-USB con transferencia de datos** (el incluido en la caja o muchos cables de cargador solo llevan corriente) y al menos **6 GB de espacio libre** en disco.

### 1. Instalar dependencias y `mtkclient`

Abre una terminal en Linux y ejecuta estos bloques en orden para preparar el entorno y evitar que el sistema bloquee el puerto USB del reloj:

1. **Instalar paquetes base del sistema:**
```bash
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip libusb-1.0-0

```


2. **Descargar `mtkclient` e instalarlo en un entorno virtual:**
```bash
git clone https://github.com/bkerler/mtkclient.git
cd mtkclient
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install .

```


3. **Configurar permisos USB y detener `ModemManager`:**
El servicio `ModemManager` de Linux intercepta los puertos serie de MediaTek e interrumpe la conexión; es imprescindible detenerlo antes de conectar el reloj.
```bash
sudo cp mtkclient/Setup/Linux/*.rules /etc/udev/rules.d/
sudo udevadm control -R
sudo udevadm trigger
sudo systemctl stop ModemManager

```



---

### 2. Extraer el respaldo completo (eMMC)

1. **Crear la carpeta de destino y poner `mtkclient` a la escucha:**
```bash
mkdir -p ~/respaldo_x04g
python3 mtk.py rl ~/respaldo_x04g

```


La terminal mostrará el mensaje `Waiting for PreLoader VCOM...` esperando a que conectes el dispositivo.
2. **Conectar el Mi Smart Clock en modo BROM:**
* Desconecta el reloj de la corriente por completo.
* Mantén pulsados los botones de **Subir volumen + Bajar volumen** a la vez.
* Sin soltar los botones, conecta el cable micro-USB al ordenador.
* Cuando la terminal detecte el chip `MT8167` y empiece a cargar el exploit (a los 2 o 3 segundos), suelta los botones.


3. **Esperar a que finalice el volcado:**
La lectura de los 4 GB por USB 2.0 tardará entre **5 y 15 minutos**. No muevas ni desconectes el cable hasta que el comando termine y te devuelva el control de la terminal.

---

### 3. Verificar las particiones críticas

Comprueba dentro de `~/respaldo_x04g` que se hayan generado archivos `.bin` sin errores y que no falten estas particiones esenciales:

* **`preloader` y `lk`:** Encargadas del arranque inicial y el *bootloader*.
* **`nvram` y `nvdata`:** Almacenan las direcciones MAC de Wi-Fi/Bluetooth y datos únicos de fábrica; si se corrompen sin respaldo, perderás la conectividad inalámbrica de forma permanente.
* **`boot`, `recovery`, `system` y `vendor`:** El núcleo y el sistema operativo original por si necesitas restaurar el reloj.

Comprime la carpeta `~/respaldo_x04g` y guárdala en una ubicación externa segura antes de desbloquear el *bootloader* o flashear cualquier imagen.


Para instalar un sistema alternativo en el **Mi Smart Clock (X04G)** tras desbloquear el *bootloader*, necesitas imágenes compiladas sin servicios de Google (**Vanilla**) que respeten el límite de **4 GB de almacenamiento interno**. Como el gestor de arranque original (`lk`) de este modelo suele tener restringido el modo `fastboot`, el método más fiable es escribir las particiones directamente en modo BROM utilizando `mtkclient`.

### Archivos necesarios antes de empezar

* **Imagen del sistema (`system.img`):** Una ROM específica para el modelo `X04G` o una imagen **GSI** ligera (como LineageOS GSI o AOSP GSI *Vanilla*). Antes de descargarla, confirma en el hilo de **XDA Developers para el Mi Smart Clock (`X04G`)** la arquitectura exacta que requiere tu compilación (si utiliza capa de compatibilidad de 32 bits `arm` o `arm64`, y formato `A-only` / `system-as-root`).
* **Imagen `vbmeta` con verificación desactivada (`vbmeta_disabled.img`):** Necesaria para deshabilitar *Android Verified Boot* (AVB) y evitar que el reloj rechace el arranque al detectar un sistema no firmado por Xiaomi. Puedes descargarla del mismo hilo de la ROM o generarla con la herramienta oficial `avbtool` de Android.
* **Carpeta de respaldo intacta (`~/respaldo_x04g`):** Los archivos `.bin` extraídos en el paso anterior, imprescindibles tanto para comprobar tamaños como para restaurar el reloj si la ROM elegida no arranca.

### Pasos para flashear la ROM o GSI con `mtkclient`

1. **Descomprimir y verificar el tamaño de la imagen en tu PC:**
Crea una carpeta de trabajo, descomprime la imagen del sistema (si viene en formato `.xz`) y comprueba que su tamaño sea igual o inferior al de tu respaldo original:
```bash
mkdir -p ~/flasheo_x04g
xz -d -k ruta/a/tu_imagen_gsi.img.xz -c > ~/flasheo_x04g/system.img
ls -lh ~/flasheo_x04g/system.img ~/respaldo_x04g/system.bin

```


*Verificación:* El tamaño listado para `system.img` es menor o igual que el de `system.bin`.
2. **Preparar `mtkclient` y detener `ModemManager`:**
Asegúrate de que el servicio de módems de Linux no interfiera con el puerto USB antes de iniciar la escritura:
```bash
sudo systemctl stop ModemManager
cd ~/mtkclient
source venv/bin/activate

```


*Verificación:* La terminal muestra el prefijo `(venv)` activo y no devuelve errores al detener el servicio.
3. **Escribir `vbmeta` y `system` en modo BROM:**
Lanza el comando de escritura (`w`) indicando las particiones separadas por comas y sus respectivos archivos en el mismo orden. Con el reloj desconectado, mantén pulsados **Subir volumen + Bajar volumen** y conecta el cable micro-USB al ordenador hasta que detecte el chip `MT8167`:
```bash
python3 mtk.py w vbmeta,system ~/flasheo_x04g/vbmeta_disabled.img,~/flasheo_x04g/system.img

```


*Verificación:* Ambas barras de progreso llegan al 100 % y `mtkclient` finaliza sin errores de escritura.
4. **Formatear las particiones de datos de usuario:**
Al sustituir Android Things por Android estándar, los datos previos provocan un bucle de reinicio. Borra `userdata` y `cache` antes de encender el reloj por primera vez:
```bash
python3 mtk.py e userdata,cache

```


*Verificación:* La terminal confirma que el borrado de ambas particiones se ha completado con éxito.
5. **Reiniciar el reloj y completar el primer arranque:**
Desconecta el cable USB, espera 5 segundos y vuelve a conectarlo sin pulsar ningún botón. El primer inicio tras formatear `userdata` suele tardar entre **3 y 5 minutos**.
*Verificación:* En pantalla aparece la animación de arranque de la nueva ROM y, transcurridos unos minutos, se carga el escritorio o el asistente inicial de Android.

---

### Si el reloj no arranca o tiene fallos de hardware

* **Bucle de reinicio (*bootloop*):** Si tras 5 minutos no pasa del logotipo inicial, desconéctalo y revisa en el hilo de XDA del `X04G` si esa GSI requiere flashear también un `boot.img` modificado (con el kernel parcheado para *system-as-root*) o si elegiste una arquitectura distinta a la que soporta el `vendor` original.
* **Pantalla girada o sin audio:** En algunas GSI genéricas es necesario instalar un paquete *overlay* específico del `X04G` o ajustar la rotación de pantalla mediante comandos `adb` tras el primer arranque.

Para que Android funcione con soltura en el **1 GB de RAM** del Mi Smart Clock (X04G), el objetivo por ADB es eliminar las animaciones gráficas, restringir los procesos en segundo plano, inhabilitar servicios de telefonía o impresión que el reloj no utiliza y fijar la pantalla en modo horizontal siempre encendida.

Antes de empezar, activa las **Opciones para desarrolladores** en el reloj (pulsando 7 veces sobre *Número de compilación* en *Ajustes > Información del dispositivo*), habilita la **Depuración por USB** y conéctalo al ordenador por micro-USB.

### Pasos de optimización mediante ADB

1. **Comprobar que el ordenador reconoce el reloj:**
Abre una terminal en tu PC y verifica la conexión aceptando el aviso de huella RSA que aparecerá en la pantalla del reloj:
```bash
adb devices

```


*Verificación:* La terminal devuelve el identificador del dispositivo seguido de la palabra `device` (no `unauthorized` ni `offline`).
2. **Desactivar todas las animaciones y desenfoques de ventana:**
La GPU del procesador MT8167S consume memoria y ciclos de CPU renderizando transiciones y transparencias. Ejecuta estos comandos para que los menús abran de forma instantánea:
```bash
adb shell settings put global window_animation_scale 0
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
adb shell settings put global disable_window_blurs 1

```


*Verificación:* Al abrir o cerrar *Ajustes* en el reloj, la ventana aparece al instante sin efecto de fundido ni deslizamiento.
3. **Limitar los procesos en caché y los escaneos en segundo plano:**
Evita que Android intente mantener varias aplicaciones abiertas en memoria a la vez y detén el escaneo continuo de redes Wi-Fi y Bluetooth cuando ya estás conectado:
```bash
adb shell settings put global activity_manager_constants max_cached_processes=4
adb shell settings put global wifi_scan_always_enabled 0
adb shell settings put global ble_scan_always_enabled 0

```


*Verificación:* Ejecuta `adb shell settings get global activity_manager_constants` y comprueba que devuelve `max_cached_processes=4`.
4. **Inhabilitar servicios del sistema innecesarios en un reloj fijo:**
El comando `pm disable-user` congela paquetes del sistema sin tocar particiones protegidas, liberando memoria residente de forma segura y reversible:
```bash
adb shell pm disable-user --user 0 com.android.printspooler
adb shell pm disable-user --user 0 com.android.wallpaper.livepicker
adb shell pm disable-user --user 0 com.android.dreams.basic
adb shell pm disable-user --user 0 com.android.dreams.phototable

```


*Verificación:* Cada comando responde con `new state: disabled-user` en la terminal.
5. **Fijar la orientación horizontal y evitar que la pantalla se apague:**
Como el Mi Smart Clock no tiene batería y usa un panel de 4 pulgadas en formato apaisado, bloquea la rotación y mantén la pantalla activa mientras reciba corriente:
```bash
adb shell settings put system accelerometer_rotation 0
adb shell settings put system user_rotation 1
adb shell settings put global stay_on_while_plugged_in 3

```


*(Nota: si la imagen queda invertida boca abajo en tu compilación GSI, cambia `user_rotation 1` por `user_rotation 3`).*
*Verificación:* La interfaz se muestra en horizontal ocupando el ancho de la pantalla y no entra en suspensión tras varios minutos de inactividad.
6. **Reiniciar y comprobar la memoria libre:**
Aplica los cambios con un reinicio limpio y revisa el estado de la memoria RAM y zRAM:
```bash
adb reboot

```


Tras arrancar de nuevo, consulta el uso de memoria:
```bash
adb shell free -m

```


*Verificación:* El sistema arranca directamente en horizontal y el comando `free -m` muestra al menos entre 300 MB y 450 MB de memoria disponible antes de abrir tu aplicación principal.

---

### Ajuste adicional si tu ROM incluye acceso root (`adb root`)

Si la imagen GSI que instalaste es una compilación `userdebug` con `adb root` habilitado, puedes activar el perfil **Android Go (`low_ram`)** añadiendo `ro.config.low_ram=true` en `/vendor/build.prop` (o mediante Magisk). Este perfil desactiva la pantalla dividida, reduce la caché gráfica del lanzador y libera alrededor de 100 MB extra de RAM.

Para usar **Amazon Alexa** en el Mi Smart Clock (X04G) sin tienda de aplicaciones de Google, debes instalar su paquete APK mediante ADB, concederle permisos de micrófono y superposición en pantalla, y configurarla como asistente predeterminado para que escuche en segundo plano.

### 1. Comprobar la arquitectura y obtener el APK

1. **Verifica qué arquitectura usa tu ROM GSI:**
Con el reloj conectado por USB, consulta si tu compilación ejecuta binarios de 32 bits (`armeabi-v7a`, lo más común en el MT8167S) o de 64 bits (`arm64-v8a`):
```bash
adb shell getprop ro.product.cpu.abi

```


*Verificación:* La terminal devuelve `armeabi-v7a` o `arm64-v8a`.
2. **Descarga el instalador de Amazon Alexa:**
Obtén el archivo APK oficial de **Amazon Alexa** correspondiente a la arquitectura devuelta en el paso anterior desde un repositorio fiable de archivos APK (como APKMirror) y guárdalo en tu ordenador como `alexa.apk`.
*(Nota: asegúrate de que tu ROM incluye **Android System WebView** instalado; de lo contrario, la pantalla de inicio de sesión de Amazon no cargará).*

---

### 2. Instalar Alexa y conceder permisos por ADB

Ejecuta estos comandos desde la carpeta donde guardaste `alexa.apk` para instalar la aplicación y habilitar el acceso al micrófono y a la barra luminosa inferior sin tener que navegar por menús pequeños:

```bash
adb install -r alexa.apk
adb shell pm grant com.amazon.dee.app android.permission.RECORD_AUDIO
adb shell appops set com.amazon.dee.app SYSTEM_ALERT_WINDOW allow

```

*Verificación:* El primer comando devuelve `Success` y el icono de Amazon Alexa aparece en el cajón de aplicaciones del reloj.

---

### 3. Iniciar sesión y activar la palabra de activación

1. Abre **Amazon Alexa** en la pantalla del reloj e inicia sesión con tu cuenta de Amazon (completa la verificación en dos pasos desde tu teléfono si te la solicita).
2. Dentro de la aplicación, entra en **Más -> Configuración -> Configuración de la aplicación** y activa la opción **Manos libres** (o *Alexa manos libres*).
3. Acepta los avisos de grabación de audio para que el servicio quede a la escucha de la palabra *"Alexa"*.

---

### 4. Fijar Alexa como asistente predeterminado y evitar cierres por RAM

Para que Android no cierre el proceso de escucha en segundo plano cuando quede poca memoria libre, asigna el rol de asistente digital y añade la aplicación a la lista blanca de ahorro de energía:

```bash
adb shell cmd role add-role-holder android.app.role.ASSISTANT com.amazon.dee.app
adb shell dumpsys deviceidle whitelist +com.amazon.dee.app

```

*(Si tu versión de Android no reconoce el comando `cmd role`, configúralo manualmente en **Ajustes -> Aplicaciones -> Aplicaciones predeterminadas -> App de asistencia digital** seleccionando **Amazon Alexa**).*

*Verificación:* Al decir *"Alexa"* cerca del reloj, aparece la franja azul en el borde inferior de la pantalla y el altavoz responde por voz.

> **Limitaciones de hardware a tener en cuenta:** Al sustituir el firmware oficial de Xiaomi se pierde el procesado acústico por hardware para campo lejano, por lo que tendrás que hablar más cerca o más alto que con el sistema original. Además, dado que la app de Alexa consume bastante memoria para el **1 GB de RAM** del reloj, conviene mantenerla abierta en primer plano si notas que deja de responder tras varias horas en reposo.


Por seguridad, las versiones modernas de Android bloquean que una aplicación abra su interfaz por sí sola al encender el dispositivo a menos que sea el lanzador principal (*Launcher*) o tenga permiso de superposición en pantalla.

Para no gastar la poca memoria disponible (**1 GB de RAM**), la mejor solución es instalar una utilidad ultraligera de autoarranque (como **Launch on Boot**, disponible en F-Droid y GitHub), que abre **Amazon Alexa** al iniciar y luego se cierra por completo para liberar memoria.

### Pasos para configurar el arranque automático

1. **Descargar e instalar una utilidad ligera de autoarranque:**
Descarga en tu ordenador el archivo APK de **Launch on Boot** (desde F-Droid o su repositorio oficial en GitHub), guárdalo como `boot.apk` e instálalo mediante ADB:
```bash
adb install -r boot.apk

```


*Verificación:* La terminal devuelve `Success` y el icono de la utilidad aparece en el cajón de aplicaciones del reloj.
2. **Obtener el nombre exacto del paquete instalado:**
Consulta el identificador interno de la utilidad que acabas de instalar para usarlo en los siguientes comandos:
```bash
adb shell pm list packages | grep -i boot

```


*Verificación:* La terminal muestra una línea con el formato `package:nombre.del.paquete` (anota el texto que aparece después de los dos puntos).
3. **Conceder el permiso de superposición en pantalla (obligatorio en Android 10 o superior):**
Sin este permiso, Android impedirá que la utilidad lance la ventana de Alexa tras el encendido. Sustituye `nombre.del.paquete` por el identificador del paso anterior:
```bash
adb shell appops set nombre.del.paquete SYSTEM_ALERT_WINDOW allow
adb shell dumpsys deviceidle whitelist +nombre.del.paquete

```


*Verificación:* Ejecuta `adb shell appops get nombre.del.paquete SYSTEM_ALERT_WINDOW` y confirma que devuelve `allow`.
4. **Seleccionar Amazon Alexa dentro de la utilidad:**
* Abre **Launch on Boot** en la pantalla del reloj y activa el interruptor principal (*Enabled*).
* Pulsa en seleccionar aplicación (*Select App*) y elige **Amazon Alexa** de la lista.
* Si la app ofrece una opción de retraso al inicio (*Boot Delay*), configúrala en **5 o 10 segundos** para dar tiempo a que el Wi-Fi y el audio terminen de cargarse antes de abrir Alexa.
*Verificación:* En la pantalla principal de la utilidad aparece **Amazon Alexa** seleccionada y el estado figura como activo.


5. **Comprobar el arranque tras un reinicio:**
Reinicia el reloj desde la terminal (o desconéctalo de la corriente y vuelve a enchufarlo) y espera unos 45 segundos sin tocar la pantalla:
```bash
adb reboot

```


*Verificación:* Tras mostrarse el escritorio durante unos segundos, la interfaz de **Amazon Alexa** se abre automáticamente en pantalla completa.

---

### Alternativa si Alexa se cierra tras varias horas de uso

El método anterior abre Alexa únicamente cuando enciendes el reloj. Si notas que Android cierra la aplicación tras varias horas por falta de memoria RAM y quieres que vuelva a abrirse automáticamente en cualquier momento, instala un **lanzador en modo kiosco** ligero (como *Kiosk Launcher* o *Fully Kiosk*) y fíjalo como pantalla de inicio predeterminada en **Ajustes -> Aplicaciones -> Aplicaciones predeterminadas -> App de inicio**.

