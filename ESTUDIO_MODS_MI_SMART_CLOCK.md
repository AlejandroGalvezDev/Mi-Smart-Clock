# Estudio exhaustivo: modificaciones, mejoras y firmwares para Xiaomi Mi Smart Clock (X04G / LX04)

**Fecha de recopilación:** 2026-12-10 (actualización)  
**Versión anterior:** 2026-12-03  
**Alcance:** Investigación exhaustiva sobre mods, firmwares, mejoras, hacks, herramientas y casos de uso para Xiaomi Mi Smart Clock (global **X04G** y china **LX04**).  
**Fuentes consultadas:** XDA Forums, GitHub (octathorp, Informatic, AyraHikari, kstarock, datingesp-hash, stelios333, reiryuki, bkerler), Home Assistant Community, Reddit (r/homeassistant, r/homeautomation, r/Xiaomi), Android Stack Exchange, View Assist docs, Nura/postmarketOS Wiki, YouTube, Telegram, 4PDA, blogs técnicos, Archive.org y Trust/Mi.com.

---

## Aviso importante

- Flashear, desbloquear bootloader o modificar particiones implica **riesgo de brick**, pérdida de datos, pérdida de funciones originales y posibles problemas de seguridad.
- **Haz backup completo** antes de tocar nada. En X04G no hay un camino de firmware stock oficial tan cómodo como en móviles; el backup de mtkclient es la red de seguridad principal.
- Varias rutas usan **SELinux permissive / verity desactivado** en GSI: útil para compatibilidad, pero reduce endurecimiento de seguridad.
- Este documento es informativo; valida pasos y archivos contra las fuentes antes de ejecutar. La verificación de checksums es obligatoria.

---

## Resumen ejecutivo

- **Dispositivo:** Xiaomi Mi Smart Clock, variantes **X04G** (global, Google Assistant, Android Go 10 / Android Things) y **LX04** (China, XiaoAI, Android 8.1). **Mismo hardware**, distinto software/particionado.
- **Hardware clave:** MediaTek **MT8167A** (28 nm, 4× Cortex-A35, ARMv8-A en AArch32), **1 GB LPDDR3-1600**, **4 GB eMMC 5.1** (≈3.53 GiB utilizables, super ≈1.5 GB), pantalla 3.97–4" IPS 800×480, Wi-Fi 2.4 GHz, BT 5.0, microUSB 2.0, 2 mics, altavoz 1.5", 272 g, 5V/2A. **Sin batería interna ni microSD.**
- **Estado del modding:** maduro pero técnico. La ruta más consolidada es: **backup con mtkclient → desbloqueo bootloader (`seccfg unlock`) → flasheo GSI LineageOS 20 vía `super` → apps de dashboard/voz**.
- **Limitación principal:** 1 GB RAM / 4 GB eMMC. No viable para GApps pesadas ni dashboards complejos; adecuado para panel HA simple, reloj, música ligera o asistente de voz. La app Casa de ~100 KB consume ~5 MB GPU frente a ~100–150 MB de Fully Kiosk/WebView.
- **Bootloader:** no hay desbloqueo oficial de Xiaomi para este IoT. El método probado es **mtkclient en BROM** (`volumen+ mantenido al conectar`, `mtk da seccfg unlock`). mtkclient **1.63** es el que funciona; versiones más nuevas se han reportado como fallidas.

---

## 1. Listado de modificaciones / firmwares / mejoras

| # | Mod / Firmware / Mejora | Qué aporta | Requisitos / Riesgos | Estado | Fuentes |
|---|---|---|---|---|---|
| 1 | **Backup completo eMMC (mtkclient)** | Copia de seguridad para recuperar el reloj; base de cualquier mod. | mtkclient (1.63 recomendado), drivers USB, Linux/Windows; proceso lento; imprescindible. | Maduro | [x04g_tools](https://github.com/octathorp/x04g_tools), [Informatic](https://github.com/Informatic/xiaomi-x04g-research), [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/) |
| 2 | **Desbloqueo bootloader (`mtk da seccfg unlock`)** | Permite flashear boot/super/vbmeta/custom. | Borra datos/puede requerir wipe; "Orange State"; riesgo si se interrumpe. | Maduro | [Informatic](https://github.com/Informatic/xiaomi-x04g-research), [XDA Unlock](https://xdaforums.com/t/unlocking-the-xiaomi-mi-smart-clock.4576091/), [BackupFlash](https://github.com/octathorp/x04g_tools/blob/master/howtos/BackupFlash.md) |
| 3 | **Root + ADB por boot.img parcheado (Magisk v26.1)** | Root, ADB, shell; base para depuración y tweaks. | Parcheo con `magiskboot`/scripts; no usar instalador Magisk normal en stock; posible exposición de shell en red (TCP 1337 en Informatic) si se habilita. | Funcional / experimental según uso | [Informatic](https://github.com/Informatic/xiaomi-x04g-research), [AyraHikari root-adb-debug](https://github.com/AyraHikari/xiaomi-x04g-lx04/blob/main/root-adb-debug.md), [Magisk](https://github.com/topjohnwu/Magisk) |
| 4 | **Conversión LX04 (China) ↔ X04G (Global)** | Cambia idioma/ecosistema (XiaoAI ↔ Google Assistant) y particionado. | SP Flash Tool/SN Write/mtkclient; reescribir MAC/NVRAM; riesgo alto de brick si GPT/preloader mal. | Documentado, técnico | [XDA conversión](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/), [AyraHikari](https://github.com/AyraHikari/xiaomi-x04g-lx04), [kstarock](https://github.com/kstarock/Xiaomi-Smart-clock-lx04-global-conversion), [View Assist](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock) |
| 5 | **LineageOS 20 GSI (Android 13, recomendado)** | Convierte el reloj en Android más usable; base para HA/dashboard/apps. | Unlock, `super.img` GSI, boot con SELinux permissive, vbmeta verity off; boot lento; 1 GB RAM. | El más usado | [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [x04g_tools](https://github.com/octathorp/x04g_tools), [LOS20 AFH](https://androidfilehost.com/?fid=10620683726822080854) |
| 6 | **Otros GSIs (AOSP 10/13, vanilla/microG)** | Alternativas más ligeras o distintas; microG en vez de GApps. | GApps pesadas = mal rendimiento; compatibilidad variable; mismos riesgos de GSI. | Funcional con matices | [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [PHH GSI list](https://github.com/phhusson/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list) |
| 7 | **Android 8.1 engineering ROM LX04 (leak)** | Punto de partida histórico para LX04; acceso a sistema más abierto que stock. | Firmware leak antiguo; mic/BT limitados en eng ROM; no es ruta final recomendada. | Legacy | [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [AFH ROM](https://androidfilehost.com/?fid=10620683726822080151), [AFH tool](https://androidfilehost.com/?fid=10620683726822080152) |
| 8 | **Dashboard HA: Fully Kiosk Browser** | Panel Lovelace dedicado, kiosko, pantalla siempre activa. | Mejor con dashboard simple (Masonry); WebView/secciones pueden crashear; permisos ADB. | Muy usado | [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [Reddit HA hack](https://www.reddit.com/r/homeassistant/comments/1f6xu37/hacked_my_xiaomi_mi_smart_clock_into_a_home/) |
| 9 | **Casa (app nativa ~100 KB) / Kiosk Satellite / Wallpanel** | Alternativas a Fully Kiosk: dashboard nativo de bajo uso, DLNA/UPnP, kiosko dedicado. | Casa requiere root/GSI; DLNA en lugar de Google Cast (no hay certificados); Casa sustituye Launcher3. | Funcional / recomendado en 1 GB | [CasaApp](https://github.com/datingesp-hash/MiSmartClock-CasaApp), [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [Kiosk Satellite](https://github.com/jxlarrea/kiosk-satellite) |
| 10 | **View Assist / VACA (voz + pantalla)** | Satélite Assist: wake word local, dashboard, media, sensores, BT proxy. | Requiere HA + integración VACA; configurar gain/wake threshold; rendimiento limitado. | Recomendado para HA voice | [View Assist](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock), [VACA](https://github.com/msp1974/ViewAssist_Companion_App), [VACA wiki](https://github.com/msp1974/ViewAssist_Companion_App/wiki) |
| 11 | **HassMic / Wyoming Satellite / RTPMic** | Micrófono remoto para HA Assist/Wyoming. | RTPMic puede fallar en background; HassMic reportado estable; depende de red. | Funcional, depende setup | [HassMic](https://github.com/jeffc/hassmic), [Wyoming Satellite](https://github.com/rhasspy/wyoming-satellite), [wyoming-satellite-termux](https://github.com/pantherale0/wyoming-satellite-termux) |
| 12 | **Apps multimedia / utilidad** | Música (Snapcast/Music Assistant, Spotify/YouTube en global, Navidrome/Tempus), marco fotos, clima, reloj, atajos. | Altavoz modesto; audio FKB "sub par" según usuarios; 1 GB RAM. | Funcional | [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [The Perfect Device](https://sometimes.digital/posts/the-perfect-device/) |
| 13 | **Tweaks de sistema** | Boot animation stock (acelera arranque), remapeo botones, display size, ADB TCP 5555, `SYSTEM_ALERT_WINDOW`. | Requiere Magisk/ADB; no todo botón remapeable; cambios pueden afectar estabilidad. | Funcional | [x04g_bootanim](https://github.com/stelios333/x04g_bootanim), [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007) |
| 14 | **TWRP / recovery custom** | Recovery alternativa teórica. | Device tree existe pero **inmaduro**; stock recovery rechaza unsigned; no es ruta principal. | Experimental | [TWRP tree](https://github.com/MaxCaiLC/twrp_xiaomi_lx04_device_tree), [Recovery thread](https://xdaforums.com/t/mi-smart-clock-how-to-enter-recovery-mode-fastbootd.4586969/) |
| 15 | **Proyectos IA/voz alternativos (LX04, nicho)** | DeepSeek/Doubao/bridges sobre LX04 manteniendo wake XiaoAI en algunos casos. | Muy específicos, LX04/firmware chino; requieren root/ADB/host externo. | Nicho / experimental | [xiaoai-deepseek-lx04](https://github.com/Goldloli/xiaoai-deepseek-lx04), [xiaoai-lx04-doubao](https://github.com/rothdren-lion/xiaoai-lx04-doubao) |
| 16 | **postmarketOS / Nura (Linux mainline)** | Port de Linux en lugar de Android; kernel mainline 6.11-rc4, sin cpuidle (PSCI). | pmbootstrap, método de flasheo; poca experiencia diaria; no apps Android. | Experimental | [Nura Wiki](https://wiki.nura.eco/wiki/Xiaomi_Mi_Smart_Clock_(xiaomi-x04g)) |
| 17 | **De-Bloater (Magisk module)** | Desactiva apps preinstaladas (incl. Assistant) para reducir RAM/CPU. | Root; eficacia depende del ROM; ROM custom puede perder receptor BT. | Muy usado | [De-Bloater](https://github.com/sunilpaulmathew/De-Bloater) |
| 18 | **Ultra Small Launcher / reiryuki Miui-Clock** | Lanzador ultra mínimo; port del reloj Xiaomi como módulo Magisk. | Root; requiere Miui-Core primero (reiryuki). | Complementario | [Ultra Small Launcher](https://blakadder.com/assets/files/ultra-small-launcher.apk), [Miui-Clock](https://github.com/reiryuki/Miui-Clock-Magisk-Module) |
| 19 | **MTK Client (habilitador)** | BROM/dump/unlock/preloader/flasheo; layer habilitante de casi todas las mods. | GPL-3.0; Linux preferente; volumen+ al conectar; 1.63 recomendado. | Activo | [bkerler/mtkclient](https://github.com/bkerler/mtkclient) |
| 20 | **SP Flash Tool / SN Write / Android Image Kitchen** | Flasheo de imágenes de fábrica/GPT/preloader y herramientas de repack. | Versiones 5.1728/5.1812; NO "Format All + Download" ni "Firmware Upgrade" (borra proinfo/nvram). | Maduro | [XDA conversión](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/), [AIC](https://forum.xda-developers.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/) |

---

## 2. Detalle por áreas

### A. Base técnica (imprescindible)

- **Backup:** `mtk rl dump` o `rf flash_mico_x04g.bin` (puede tardar hasta ~30 min). Sin esto, un fallo puede dejarte sin retorno fácil, especialmente en X04G. Fuentes: [x04g_tools](https://github.com/octathorp/x04g_tools), [Informatic](https://github.com/Informatic/xiaomi-x04g-research).
- **Unlock bootloader:** `python mtk.py da seccfg unlock` con VOL+ mantenido al conectar (BROM `0e8d:0003`). Luego fastboot/recovery. Fuente: [XDA Unlock](https://xdaforums.com/t/unlocking-the-xiaomi-mi-smart-clock.4576091/).
- **Root/ADB:** boot parcheado con Magisk; Informatic documenta ADB/shell y puerto TCP 1337. Fuente: [Informatic README](https://github.com/Informatic/xiaomi-x04g-research/blob/main/README.md).
- **mtkclient 1.63 recomendado** (la última se reporta fallida). macOS no soporta el flasheo; Ubuntu 22.04 sí, Ubuntu 24 no; Proxmox USB passthrough falla. Linux preferible.

### B. Firmwares / SO

- **LineageOS 20 GSI (mejor equilibrio):** imagen preparada por octathorp (20221111-UNOFFICIAL-a64_bvS-vndklite, basada en Andy Yan GSI), con boot sin SELinux y super con vendor corregido; funciona Wi-Fi, touch, audio, luz, volumen; BT/mic OK en GSI; **proximidad reportada como no funcional** en algunos builds; primer arranque muy lento (~6 min) y setup cortado (scrollear para continuar). Fuentes: [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [AFH LOS20](https://androidfilehost.com/?fid=10620683726822080854).
- **GSI genérico:** posible con Treble/PHH, pero hay que inyectar en `super`, desactivar SELinux/permisivo y cuidar A/B + binder 64. Fuente: [WorkingWithGSI](https://github.com/octathorp/x04g_tools/blob/master/howtos/WorkingWithGSI.md).
- **Conversión LX04↔X04G:** útil si compraste la versión china o quieres cambiar ecosistema. Incluye GPT/preloader/boot1/NVRAM/MAC. kstarock documenta por partición: preloader_mico_x04g.bin 169,132 bytes (SHA-256 84f621317857a28f5566919c3e0770004ecba4f1583a12477b129a2fee3aa530), boot.bin 16,777,216 bytes (ca7719a8a9407b4d47dfeb5a15b6ab810b43f4de41ff43c0bf265b2ecfcd3d4d), full_flash/flash_mico_x04g.img 3,959,422,976 bytes (80353837682340fea64413079c5f320e39432c012649e72aecc2509a9fec303e). Fuentes: [XDA conversión](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/), [AyraHikari](https://github.com/AyraHikari/xiaomi-x04g-lx04), [kstarock](https://github.com/kstarock/Xiaomi-Smart-clock-lx04-global-conversion).
- **Software stock:** X04G Android 10 (Go/Things) build **1.7.5**, `QP1A.190711.020`, fingerprint `xiaomi/mico_x04g/mico_x04g:10/QP1A.190711.020/1.7.5:user/release-keys`, kernel `mico_x04g-451d69f-20210619014509-202112`, preloader 0.1.00. Paquete OEM reportado `x04g_global_images_1.7.5_20210324.0000.00_10.0_global_8cf90dc97b.tgz`. Dump verificado `dump_mico_x04g.tar.xz`: 857,491,844 bytes, SHA-256 `9ffd2a4b1b66d7f1ae0496b5e7e2f4db3e1d14cad74d03802f1df30d64dde214`.

### C. Home Assistant / Smart Home

- **Fully Kiosk Browser:** camino más simple para dashboard. Recomendado: dashboard simple, Masonry, ocultar menús con Kiosk Mode (`?kiosk` en la URL). Fuente: [HA Community](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007).
- **Casa:** app nativa ~100 KB, ~5 MB GPU, DLNA/UPnP media renderer, sustituye Launcher3; activa AOT/dex2oat manual (kernel 4.14 sin `pidfd_open`), módulo para desactivar bootanim pesado; desactiva ~45 apps y ajusta VM/lmkd para PSI full ~20%→~0. Fuente: [CasaApp](https://github.com/datingesp-hash/MiSmartClock-CasaApp).
- **View Assist + VACA:** camino más completo para **voz + pantalla** en HA. Wake word local (OpenWakeWord/MicroWakeWord), satélite Assist, controles de pantalla/media/sensores. Fuentes: [View Assist docs](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock), [VACA](https://github.com/msp1974/ViewAssist_Companion_App).
- **HassMic/Wyoming:** alternativa si solo quieres micrófono/satélite de voz. Fuentes: [HassMic](https://github.com/jeffc/hassmic), [HA Wyoming](https://community.home-assistant.io/t/use-android-device-as-microphone-for-ha-wyoming-satellite/776749).
- **Ojo:** tras GSI no hay Firebase, así que las notificaciones push de la app HA companion no llegan; solo integración local.

### D. Problemas comunes y workarounds

| Problema | Causa típica | Workaround | Fuente |
|---|---|---|---|
| Quemado / red state con reinicios cada 5 s | Falta preloader o se escribió mal un bloque (proinfo vs preloader), o se flasheó en fastbootd en vez de bootloader | Backup con MTKClient antes de nada; recuperar con MTKClient/SP Flash; pantalla negra probar `boot1_for_microx04g.bin`; para vbmeta salir a bootloader por el menú, no fastbootd | x3, x4, r4, g6 |
| MTKClient no instala/detecta el reloj | Versión reciente falla en el unlock; distro moderna sin dependencias; Proxmox passthrough; macOS | MTKClient 1.63 (no la última) o ISO live v6; Ubuntu 22.04 (no 24); PC físico; volumen arriba al conectar/reconectar; SP Flash sin botones | r4, r5, h1, x2 |
| Arranque 5–6 min o pantalla en blanco | Animación Lineage grande y cargas de GPU; GSI sin optimizar | Animación OEM vía módulo Magisk, esperar sin interrumpir, usar imagen ya repackeada | x1, r1, g4 |
| Crashes / bootloops con apps o Fully Kiosk | Alimentación insuficiente y presión de RAM con 1 GB | Fuente/cable de calidad (o PSU RPi), mínimo de apps, desactivar fondo, ajustar lmkd/swap, instalar por adb | r4, h1, g4 |
| Wi-Fi no conecta | Red WPA2/WPA3 mixta o parpadeo tras el primer arranque | Fijar **WPA2**; probar 2.4 GHz; reset de fábrica si se edito MAC/NVRAM | h1, x4 |
| No se instalan APKs desde el navegador | El navegador no enlaza con el instalador de paquetes | `adb push` + `install`, o vía Fully Kiosk/local; en root con módulos | h1, r4, x1 |
| Alarma no suena o desaparece (ROM stock + Magisk) | Conflictito con Assistant Core al abrir otra app sobre la alarma | Alarma también en Google Clock (no posponible); para detenerla deshabilitar/habilitar la app de alarma; o ROM personalizada | x3 |
| Screensaver crash/no arranca/borra alarmas; el reloj se duerme solo | Bug del código de screensaver y ausencia de botón de power en X04G | Evitar screensaver (reloj flotante/Always Clock), `RECEIVE_BOOT_COMPLETED`, revisar MTK DuraSpeed/optimizaciones de batería, pantallas de fábrica | x3, r1 |
| Sin barra de estado/navegación o sin UI tras quitar el launcher de Assistant | ROM stock sin barra ni gestos; el Assistant es el launcher | ROM personalizada (GSI) o dejar el launcher de Assistant y quitar otras apps; asignar launcher por defecto | r5, r1 |
| Conversion con misma IP/MAC o fallo de Google Home | NVRAM/NVDATA con MAC duplicado o campos incompletos | Editar MAC con HxD en nvram/nvdata, backup del NVRAM, borrar NVDATA y flashear; si falla Google Home, reset de fábrica | x4 |
| Instalación normal de Magisk va a bootloop | No se pueden instalar apps antes de root/ADB y el parcheado se sobrescreve | Usar boot.img ya parchado (o el del GSI), abrir Magisk solo como GUI, no reinstalar la app sin reflashear boot | r4, r1, g3 |
| Microfono/audio ausentes en ROM personalizada | Vendor/audio mal configurado o blob incorrecto | Usar `super.img` con vendor.img modificado de octathorp; probar el GSI con su vendor; buscar builds que corrijan audio | x1, r3 |
| Setup wizard cortado al primer arranque | Comportamiento de la imagen GSI | Scroll hasta el final para continuar; si no, re-ejecutar wizard en modo recovery/ADB | x1 |
| Root/Magisk y bootloop al reinstalar | App de Magisk no sobrevive a flashear boot | No reinstalar sin reflashear el boot parcheado; usar módulo o boot ya parcheado | r1, r4 |

Fuentes generales: [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [The Perfect Device](https://sometimes.digital/posts/the-perfect-device/), [x04g_bootanim](https://github.com/stelios333/x04g_bootanim).

---

## 3. Herramientas clave

| Herramienta | Uso | Enlace |
|---|---|---|
| **mtkclient 1.63** | Backup, unlock, read/write particiones MTK, preloader, brick recovery | https://github.com/bkerler/mtkclient |
| **SP Flash Tool 5.1728/5.1812** | Flasheo ROMs/engineering/conversiones; nunca "Format All + Download" ni "Firmware Upgrade" | https://spflashtool.com/download/ |
| **SN Write Tool + APDB** | Reparar/escribir MAC/NVRAM en conversiones (HxD) | [XDA conversión](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/) |
| **x04g_tools** | Scripts/howtos para super/GSI/backup (BackupFlash, FlashCustomImages, UnpackRepackSuper, WorkingWithGSI) | https://github.com/octathorp/x04g_tools |
| **Android Image Kitchen** | Desempaquetar/reempaquetar boot.img | https://forum.xda-developers.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/ |
| **Magisk / magiskboot** | Root/parcheo boot | https://github.com/topjohnwu/Magisk |
| **Platform Tools (adb/fastboot)** | Instalar APKs, fastboot flash | https://developer.android.com/tools/releases/platform-tools |
| **lpdump/lpunpack, simg2img** | Manipular super/bin/img | https://github.com/phhusson/lptools |
| **PostmarketOS pmbootstrap** | Port Linux (opcional) | https://wiki.postmarketos.org/wiki/Pmbootstrap |

---

## 4. Fuentes principales

### GitHub / técnico
- [octathorp/x04g_tools](https://github.com/octathorp/x04g_tools) — tools/howtos y build LOS20 de referencia
- [Informatic/xiaomi-x04g-research](https://github.com/Informatic/xiaomi-x04g-research) — dump/unlock/root/ADB en stock
- [AyraHikari/xiaomi-x04g-lx04](https://github.com/AyraHikari/xiaomi-x04g-lx04) — conversión + root (más activo)
- [kstarock/Xiaomi-Smart-clock-lx04-global-conversion](https://github.com/kstarock/Xiaomi-Smart-clock-lx04-global-conversion) — conversión con manifest y checksums (2 commits, nov 2026)
- [datingesp-hash/MiSmartClock-CasaApp](https://github.com/datingesp-hash/MiSmartClock-CasaApp) — app nativa + DLNA/UPnP
- [stelios333/x04g_bootanim](https://github.com/stelios333/x04g_bootanim) — módulo bootanim OEM
- [reiryuki/Miui-Clock-Magisk-Module](https://github.com/reiryuki/Miui-Clock-Magisk-Module) — port reloj Xiaomi
- [sunilpaulmathew/De-Bloater](https://github.com/sunilpaulmathew/De-Bloater) — debloat
- [bkerler/mtkclient](https://github.com/bkerler/mtkclient) — habilitador BROM
- [dinki/View-Assist (VACA)](https://github.com/msp1974/ViewAssist_Companion_App) — voz + pantalla
- [jeffc/hassmic](https://github.com/jeffc/hassmic) — satélite Wyoming
- [MaxCaiLC/twrp_xiaomi_lx04_device_tree](https://github.com/MaxCaiLC/twrp_xiaomi_lx04_device_tree) — TWRP (LX04, inmaduro)

### XDA / foros / comunidad
- [Xiaomi Mi Smart Clock - Development guide, GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/)
- [Unlocking the Xiaomi Mi Smart Clock](https://xdaforums.com/t/unlocking-the-xiaomi-mi-smart-clock.4576091/)
- [[DISCUSSION] X04G Unlock and Custom Apps and Conversion of LX04 to X04G](https://xdaforums.com/t/discussion-x04g-unlock-and-custom-apps-and-conversion-of-lx04-to-x04g-and-vice-versa.4666408/)
- [[GUIDE] Convert LX04 ↔ X04G](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/)
- [Xiaomi Mi Smart Clock main thread](https://xdaforums.com/t/xiaomi-mi-smart-clock.4442335/)
- [Recovery/fastbootd](https://xdaforums.com/t/mi-smart-clock-how-to-enter-recovery-mode-fastbootd.4586969/)
- [Do any open source Android ROMs work on smart clocks? (Stack Exchange)](https://android.stackexchange.com/questions/230934/do-any-open-source-android-roms-work-on-smart-clocks)
- [Home Assistant: Hack Mi Smart Clock to display lovelace ui](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007)

### Reddit / HA / blogs
- [Hacked My Xiaomi Mi Smart Clock into a Home Assistant Display!](https://www.reddit.com/r/homeassistant/comments/1f6xu37/hacked_my_xiaomi_mi_smart_clock_into_a_home/)
- [I bought a cheap Xiaomi alarm clock and turned it into a HA display](https://www.reddit.com/r/homeassistant/comments/1evc5j2/i_bought_a_cheap_xiaomi_alarm_clock_and_turned_it/)
- [Seems everyone is giving the smart clock a go](https://www.reddit.com/r/homeassistant/comments/1fbybqa/seems_everyone_is_giving_the_smart_clock_a_go/)
- [Mi smart clock](https://www.reddit.com/r/homeassistant/comments/1xql2s6/mi_smart_clock/)
- [Bye Google Home, Home Assistant is my ecosystem now (ft. Mi Smart Clock)](https://www.reddit.com/r/homeassistant/comments/1jxust1/bye_google_home_home_assistant_is_my_ecosystem/)
- [Modding an unexpected device](https://www.reddit.com/r/homeassistant/comments/1hz44ar/modding_an_unexpected_device/)
- [I bricked my Mi Smart Clock, so I built my own with a Raspberry Pi (PiClock)](https://www.reddit.com/r/homeautomation/comments/1v9udbg/i_bricked_my_mi_smart_clock_so_i_built_my_own/)
- [Upgrade Chinese Mi AI Touch Screen Speaker to global Mi Smart Clock?](https://www.reddit.com/r/Xiaomi/comments/m47p1i/any_possible_way_to_upgrade_mi_ai_touch_screen/)
- [4PDA: Xiaomi Mi Smart Clock / Xiao AI Touchscreen Speaker](https://4pda.to/forum/index.php?showtopic=973659)
- [The Perfect Device](https://sometimes.digital/posts/the-perfect-device/)
- [View Assist docs: Xiaomi Smart Clock](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock)
- [Nura/postmarketOS Wiki: Xiaomi Mi Smart Clock](https://wiki.nura.eco/wiki/Xiaomi_Mi_Smart_Clock_(xiaomi-x04g))
- [Internet Archive: lineage-os-20-x-04-g](https://archive.org/details/lineage-os-20-x-04-g)

### YouTube (recursos multimedia)
- [Google tried their best to keep it locked down PART 2 — ShuffleHands220 (Lenovo Smart Clock 2)](https://www.youtube.com/watch?v=XQZ69RzYNa0) — método de flasheo/reparto, 2026-11-24
- [Bedside Home Assistant Dashboard — camerongray1515 (Lenovo Smart Clock 2)](https://www.youtube.com/watch?v=uSHpvbbvz7Q) — guía completa post-flash, ~55 min
- [Home Assistant in Fully Kiosk on Lenovo Smart Clock 2 — hoptalk_hoptravel](https://www.youtube.com/watch?v=Z9oHF71npKI) — 43 s, truco `?kiosk`
- [I Hacked an Echo Show 5 Into the Best Home Assistant Clock — Mark Watt Tech](https://www.youtube.com/watch?v=bRlWNrB2dDI) — patrón explotación+ROM+kiosco
- [How To Hard Reset Xiaomi Mi Smart Clock — Network Ecology](https://www.youtube.com/watch?v=H2wTfCKBGyQ) — reset 2025-11-18
- [How To Hard Reset Xiaomi Mi Smart Clock — TechTrale](https://www.youtube.com/watch?v=Pr5IPAjFR44) — reset 2024-07-14
- [Mi Smart Clock - Long Term Review - 2024 — Art Gonzales](https://www.youtube.com/watch?v=jaTybdUxO2Y) — reseña producto
- [Xiaomi Mi Smart Clock versión global + voz en HA — Alex Kvazis](https://www.youtube.com/watch?v=sklAHSCF1hw) — 2021-11-23

### Telegram / blogs
- [@AyraProject (AyraHikari)](https://t.me/s/AyraProject) — guías LX04→X04G y root; el único canal confirmado específico del reloj (contenido actual de ports de móviles)
- [@hyperos_library](https://t.me/hyperos_library) — mods/módulos Xiaomi (móviles, adyacente)
- [@xiaomiuimods](https://t.me/xiaomiuimods) — mods MIUI/HyperOS (móviles, adyacente)
- [@Home_Assistant](https://t.me/s/Home_Assistant) — comunidad HA (adyacente)
- [ezGeek blog: HA on a £29 Lenovo Smart Clock 2](https://blog.ezgeek.co.uk/2023/01/18/ha-working-on-a-29-lenovo-smart-clock-2/)

### Firmware / oficial / seguridad
- [Trust/Mi.com: Security updates for IoT devices](https://trust.mi.com/misrc/updates/iot)
- [Mi.com: Mi Smart Clock specs](https://www.mi.com/global/product/mi-smart-clock/specs/)
- [Mi Smart Clock FAQ oficial](https://www.mi.com/global/support/faq/details/KA-07598/)
- [Google Home: cambio de Assistant a Gemini](https://support.google.com/googlehome/answer/18957422?hl=es)
- [PHH Treble GSI list](https://github.com/phhusson/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list)

---

## 5. Recomendación práctica (según objetivo)

- **Panel HA simple y estable:** desbloqueo + LineageOS 20 GSI + **Fully Kiosk** (o **Casa** si quieres bajo uso) + dashboard Masonry simple + WPA2 + buena fuente USB + módulo bootanim.
- **Reloj con voz HA:** misma base + **View Assist/VACA** (o HassMic/Wyoming si solo voz).
- **Tienes LX04 chino y quieres global:** primero evalúa conversión LX04→X04G con AyraHikari/kstarock; viable pero delicada (GPT/preloader/NVRAM/MAC). Guarda el dump completo.
- **Solo root/ADB sin cambiar SO:** Informatic: dump → seccfg unlock → boot parcheado Magisk + `init.adb.rc` → reflash boot.
- **Linux/mainline:** postmarketOS/Nura si el objetivo es experimentar, no uso diario.
- **No quieres riesgo:** no flashees; usa el X04G global stock con Google Assistant/Chromecast donde aplique, aceptando sus limitaciones.

---

## 6. Riesgos y cautelas (consolidado)

- **Brick:** preloader/DA principal; mtkclient bootrom recovery suele funcionar, pero backup completo es obligatorio y no hay recovery imágenes públicas.
- **Verified boot/vbmeta:** `--disable-verity --disable-verification` para super/boot; puede romper Play Integrity, OTA y algunos Google services; FRP/device-management tras cambio de ROM.
- **1 GB RAM:** GApps/Google services inutilizables; Casa/debloater/lanzadores ligeros. ROM custom puede perder receptor Bluetooth.
- **Particiones:** LX04 (8.1) ≠ X04G (10); no flashar imágenes cruzadas sin conversión GPT/preloader/boot1.
- **mtkclient:** 1.63 recomendado; Linux mejor; macOS no; Ubuntu 24 no; Proxmox passthrough falla; VOL+/VOL- para BROM.
- **Firmware leak/propiedad:** imágenes propietarias; kstarock no redistribuye; verificar legalidad y términos del fabricante.
- **Boot anim/GPU:** LineageOS 1080×360/480 frames puede consumir ~765 MB GPU y colgar `system_server` ~2 min; módulo OEM lo reduce a ~33 MB y arranque ~2 min.
- **Proyectos maduros:** octathorp/Informatic 2023, kstarock 2 commits nov 2026; validar versión de herramientas y modelo/build exactos.

---

## 7. Flujo común (resumen operativo)

1. **Backup:** `mtk rl dump` completo (userdata, super, preloader, boot, vbmeta, nvram, proinfo). Respeta nvram/proinfo en conversiones.
2. **Unlock:** VOL+ al conectar → `mtk da seccfg unlock` → estado Orange. Algunos guías exigen borrar `metadata,userdata,md_udc` antes.
3. **Convertir o flashear:** LX04→X04G: escribir `gpt_x04g.bin`, flashear dump global con `preloader_mico_x04g.bin`, `boot1_for_microx04g.bin` a preloader, borrar userdata/cache/proinfo, restaurar proinfo, reset. Custom ROM: `fastboot flash super/boot` y `fastboot --disable-verity --disable-verification flash vbmeta`; GSI se inserta en `super` primero (system/vendor son lógicas).
4. **Root/ADB:** boot parcheado Magisk (stock o GSI) o Magisk en el GSI; ADB USB y opcional TCP 1337/5555.
5. **Personalizar:** Casa/VACA/HassMic/Fully Kiosk, módulos bootanim/debloater, desactivar bloat, display size, ADB debugging.
6. **Recuperación:** si preloader/vbmeta dañado, VOL+ → bootrom → `mtkclient` restaurar dump o preloader/DA correctos. Mantener el backup hasta confirmar estabilidad.