# Estudio exhaustivo: modificaciones, mejoras y firmwares para Xiaomi Mi Smart Clock (X04G / LX04)

**Fecha de recopilación:** 2026-12-03  
**Alcance:** Investigación exhaustiva sobre mods, firmwares, mejoras, hacks, herramientas y casos de uso para Xiaomi Mi Smart Clock (global **X04G** y china **LX04**).  
**Fuentes consultadas:** XDA Forums, GitHub, Home Assistant Community, Reddit, 4PDA, View Assist docs, blogs técnicos, YouTube, Archive.org, postmarketOS/Nura Wiki, documentación oficial Xiaomi.

---

## Aviso importante

- Flashear, desbloquear bootloader o modificar particiones implica **riesgo de brick**, pérdida de datos, pérdida de funciones originales y posibles problemas de seguridad.
- **Haz backup completo** antes de tocar nada. En X04G no hay un camino de firmware stock oficial tan cómodo como en móviles; el backup de mtkclient es la red de seguridad principal.
- Varias rutas usan **SELinux permissive / verity desactivado** en GSI: útil para compatibilidad, pero reduce endurecimiento de seguridad.
- Este documento es informativo; valida pasos y archivos contra las fuentes antes de ejecutar.

---

## Resumen ejecutivo

- **Dispositivo:** Xiaomi Mi Smart Clock, variantes **X04G** (global, Google Assistant, Android Go 10 / Android Things) y **LX04** (China, XiaoAI, Android 8.1). **Mismo hardware**, distinto software/particionado.
- **Hardware clave:** MediaTek **MT8167A**, 4× Cortex-A35 @ 1.5 GHz, PowerVR GE8300, **1 GB RAM**, **4 GB eMMC**, pantalla 4" 800×480, Wi-Fi 2.4 GHz, BT 5.0, microUSB con datos, 2 mics, 1 altavoz 1.5", sensor luz/proximidad, **sin batería interna**.
- **Estado del modding:** maduro pero técnico. La ruta más consolidada es: **backup con mtkclient → desbloqueo bootloader → flasheo GSI LineageOS 20 vía `super` → apps de dashboard/voz**.
- **Limitación principal:** 1 GB RAM / 4 GB eMMC. No viable para GApps pesadas ni dashboards complejos; adecuado para panel HA simple, reloj, música ligera o asistente de voz.

---

## 1. Listado de modificaciones / firmwares / mejoras

| # | Mod / Firmware / Mejora | Qué aporta | Requisitos / Riesgos | Estado | Fuentes |
|---|---|---|---|---|---|
| 1 | **Backup completo eMMC (mtkclient)** | Copia de seguridad para recuperar el reloj; base de cualquier mod. | mtkclient, drivers USB, Linux/Windows; proceso lento; imprescindible. | Maduro | [x04g_tools](https://github.com/octathorp/x04g_tools), [Informatic](https://github.com/Informatic/xiaomi-x04g-research), [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/) |
| 2 | **Desbloqueo bootloader (`mtk da seccfg unlock`)** | Permite flashear boot/super/vbmeta/custom. | Borra datos/puede requerir wipe; “Orange State”; riesgo si se interrumpe. | Maduro | [Informatic](https://github.com/Informatic/xiaomi-x04g-research), [XDA Unlock](https://xdaforums.com/t/unlocking-the-xiaomi-mi-smart-clock.4576091/), [BackupFlash](https://github.com/octathorp/x04g_tools/blob/master/howtos/BackupFlash.md) |
| 3 | **Root + ADB por boot.img parcheado (Magisk v26.1)** | Root, ADB, shell; base para depuración y tweaks. | Parcheo con `magiskboot`/scripts; no usar instalador Magisk normal en stock; posible exposición de shell en red si se habilita. | Funcional / experimental según uso | [Informatic](https://github.com/Informatic/xiaomi-x04g-research), [AyraHikari root-adb-debug](https://github.com/AyraHikari/xiaomi-x04g-lx04/blob/main/root-adb-debug.md), [Magisk](https://github.com/topjohnwu/Magisk) |
| 4 | **Conversión LX04 (China) ↔ X04G (Global)** | Cambia idioma/ecosistema (XiaoAI ↔ Google Assistant) y particionado. | SP Flash Tool/SN Write Tool/mtkclient; reescribir MAC/NVRAM; riesgo alto de brick si GPT/preloader mal. | Documentado, técnico | [XDA conversión](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/), [AyraHikari](https://github.com/AyraHikari/xiaomi-x04g-lx04), [View Assist](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock) |
| 5 | **LineageOS 20 GSI (Android 13, recomendado)** | Convierte el reloj en Android más usable; base para HA/dashboard/apps. | Unlock, `super.img` GSI, boot con SELinux permissive, vbmeta verity off; boot lento; 1GB RAM. | El más usado | [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [x04g_tools](https://github.com/octathorp/x04g_tools), [LOS20 AFH](https://androidfilehost.com/?fid=10620683726822080854) |
| 6 | **Otros GSIs (AOSP 10/13, vanilla/microG)** | Alternativas más ligeras o distintas; microG en vez de GApps. | GApps pesadas = mal rendimiento; compatibilidad variable; mismos riesgos de GSI. | Funcional con matices | [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [PHH GSI list](https://github.com/phhusson/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list) |
| 7 | **Android 8.1 engineering ROM LX04 (leak)** | Punto de partida histórico para LX04; acceso a sistema más abierto que stock. | Firmware leak antiguo; mic/BT limitados en eng ROM; no es ruta final recomendada. | Legacy | [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [AFH ROM](https://androidfilehost.com/?fid=10620683726822080151), [AFH tool](https://androidfilehost.com/?fid=10620683726822080152) |
| 8 | **Dashboard HA: Fully Kiosk Browser** | Panel Lovelace dedicado, kiosko, pantalla siempre activa. | Mejor con dashboard simple (Masonry); WebView/secciones pueden crashear; permisos ADB. | Muy usado | [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [Reddit HA hack](https://www.reddit.com/r/homeassistant/comments/1f6xu37/hacked_my_xiaomi_mi_smart_clock_into_a_home/) |
| 9 | **HA Companion App / Kiosk Satellite / BrowserMod** | Alternativas a FKB; integración nativa HA o kiosko dedicado. | HA Companion puede ser pesada/crashear; push Firebase no funciona tras GSI (solo local). | Funcional / variable | [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [Kiosk Satellite](https://github.com/jxlarrea/kiosk-satellite) |
| 10 | **View Assist / VACA (voz + pantalla)** | Satélite Assist: wake word local, dashboard, media, sensores, BT proxy. | Requiere HA + integración VACA; configurar gain/wake threshold; rendimiento limitado. | Recomendado para HA voice | [View Assist](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock), [VACA](https://github.com/msp1974/ViewAssist_Companion_App), [VACA wiki](https://github.com/msp1974/ViewAssist_Companion_App/wiki) |
| 11 | **HassMic / Wyoming Satellite / RTPMic** | Micrófono remoto para HA Assist/Wyoming. | RTPMic puede fallar en background; HassMic reportado estable; depende de red. | Funcional, depende setup | [HassMic](https://github.com/jeffc/hassmic), [Wyoming Satellite](https://github.com/rhasspy/wyoming-satellite), [wyoming-satellite-termux](https://github.com/pantherale0/wyoming-satellite-termux) |
| 12 | **Apps multimedia / utilidad** | Música (Snapcast/Music Assistant, Spotify/YouTube en global, Navidrome/Tempus), marco fotos, clima, reloj, atajos. | Altavoz modesto; audio FKB “sub par” según usuarios; 1GB RAM. | Funcional | [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [The Perfect Device](https://sometimes.digital/posts/the-perfect-device/) |
| 13 | **Tweaks de sistema** | Boot animation stock (acelera arranque), remapeo botones, display size, ADB TCP 5555, `SYSTEM_ALERT_WINDOW`. | Requiere Magisk/ADB; no todo botón remapeable; cambios pueden afectar estabilidad. | Funcional | [x04g_bootanim](https://github.com/stelios333/x04g_bootanim), [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007) |
| 14 | **TWRP / recovery custom** | Recovery alternativa teórica. | Device tree existe pero **inmaduro**; stock recovery rechaza unsigned; no es ruta principal. | Experimental | [TWRP tree](https://github.com/MaxCaiLC/twrp_xiaomi_lx04_device_tree), [Recovery thread](https://xdaforums.com/t/mi-smart-clock-how-to-enter-recovery-mode-fastbootd.4586969/) |
| 15 | **Proyectos IA/voz alternativos (LX04, nicho)** | DeepSeek/Doubao/bridges sobre LX04 manteniendo wake XiaoAI en algunos casos. | Muy específicos, LX04/firmware chino; requieren root/ADB/host externo. | Nicho / experimental | [xiaoai-deepseek-lx04](https://github.com/Goldloli/xiaoai-deepseek-lx04), [xiaoai-lx04-doubao](https://github.com/rothdren-lion/xiaoai-lx04-doubao) |

---

## 2. Detalle por áreas

### A. Base técnica (imprescindible)

- **Backup**: `mtk rf ...` / dump completo. Sin esto, un fallo puede dejarte sin retorno fácil, especialmente en X04G.  
  Fuentes: [x04g_tools](https://github.com/octathorp/x04g_tools), [Informatic](https://github.com/Informatic/xiaomi-x04g-research).
- **Unlock bootloader**: `mtk da seccfg unlock`; luego fastboot/recovery.  
  Fuente: [XDA Unlock](https://xdaforums.com/t/unlocking-the-xiaomi-mi-smart-clock.4576091/).
- **Root/ADB**: boot parcheado con Magisk; Informatic documenta ADB/shell y notas.  
  Fuente: [Informatic README](https://github.com/Informatic/xiaomi-x04g-research/blob/main/README.md).

### B. Firmwares / SO

- **LineageOS 20 GSI (mejor equilibrio)**: imagen preparada por octathorp (boot SELinux permissive + super con GSI + vendor mod). Funciona Wi-Fi, touch, audio, luz, volumen; BT/mic OK en GSI; **proximidad reportada como no funcional** en algunos builds; primer arranque muy lento.  
  Fuentes: [XDA GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/), [AFH LOS20](https://androidfilehost.com/?fid=10620683726822080854).
- **GSI genérico**: posible con Treble/PHH, pero hay que inyectar en `super`, desactivar SELinux/permisivo y cuidar A/B + binder 64.  
  Fuente: [WorkingWithGSI](https://github.com/octathorp/x04g_tools/blob/master/howtos/WorkingWithGSI.md).
- **Conversión LX04↔X04G**: útil si compraste la versión china o quieres cambiar ecosistema. Incluye GPT/preloader/boot1/NVRAM/MAC.  
  Fuentes: [XDA conversión](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/), [AyraHikari](https://github.com/AyraHikari/xiaomi-x04g-lx04).

### C. Home Assistant / Smart Home

- **Fully Kiosk Browser**: camino más simple para dashboard. Recomendado: dashboard simple, Masonry, ocultar menús con Kiosk Mode.  
  Fuente: [HA Community](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007).
- **View Assist + VACA**: camino más completo si quieres **voz + pantalla** en HA. Wake word local (OpenWakeWord/MicroWakeWord), satélite Assist, controles de pantalla/media/sensores.  
  Fuentes: [View Assist docs](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock), [VACA](https://github.com/msp1974/ViewAssist_Companion_App).
- **HassMic/Wyoming**: alternativa si solo quieres micrófono/satélite de voz.  
  Fuentes: [HassMic](https://github.com/jeffc/hassmic), [HA Wyoming](https://community.home-assistant.io/t/use-android-device-as-microphone-for-ha-wyoming-satellite/776749).

### D. Problemas comunes y workarounds

| Problema | Causa típica | Workaround |
|---|---|---|
| Wi-Fi no conecta tras flash | WPA2/WPA3 mixto | Usar **WPA2** puro en esa red/SSID. |
| Pantalla blanca/negra larga al arrancar | Boot GSI/Lineage lento en este hardware | Esperar; usar bootanim stock con Magisk. |
| WebView/HA app crashea | 1GB RAM, dashboards pesados, sections view | Dashboard simple, Masonry, FKB en vez de companion pesada. |
| No aparece permiso “draw over apps” | Limitado por sistema/dispositivo | `adb shell pm grant de.ozerov.fully android.permission.SYSTEM_ALERT_WINDOW`. |
| Bootloop/crashes aleatorios | Cable/PSU insuficiente | Usar cargador/cable de buena calidad (2A estable). |
| Notificaciones push no llegan | Sin Firebase/Google services tras GSI | Usar notificaciones locales/integración HA local. |

Fuentes: [HA 667007](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007), [The Perfect Device](https://sometimes.digital/posts/the-perfect-device/), [x04g_bootanim](https://github.com/stelios333/x04g_bootanim).

---

## 3. Herramientas clave

| Herramienta | Uso | Enlace |
|---|---|---|
| **mtkclient** | Backup, unlock, read/write particiones MTK | https://github.com/bkerler/mtkclient |
| **SP Flash Tool** | Flasheo ROMs/engineering/conversiones | https://spflashtool.com/download/ |
| **SN Write Tool + APDB** | Reparar/escribir MAC/NVRAM en conversiones | https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/ |
| **x04g_tools** | Scripts/howtos para super/GSI/backup | https://github.com/octathorp/x04g_tools |
| **Android Image Kitchen** | Desempaquetar/reempaquetar boot.img | https://forum.xda-developers.com/t/tool-android-image-kitchen-unpack-repack-kernel-ramdisk-win-android-linux-mac.2073775/ |
| **Magisk** | Root/parcheo boot | https://github.com/topjohnwu/Magisk |
| **Platform Tools (adb/fastboot)** | Instalar APKs, fastboot flash | https://developer.android.com/tools/releases/platform-tools |

---

## 4. Fuentes principales

### XDA / desarrollo
- [Xiaomi Mi Smart Clock - Development guide, GSI](https://xdaforums.com/t/xiaomi-mi-smart-clock-development-guide-gsi.4629771/)
- [Unlocking the Xiaomi Mi Smart Clock](https://xdaforums.com/t/unlocking-the-xiaomi-mi-smart-clock.4576091/)
- [[GUIDE] Convert LX04 ↔ X04G](https://xdaforums.com/t/guide-xiaomi-smart-clock-guide-to-convert-lx04-china-edition-to-x04g-global-edition-and-vice-versa.4665010/)
- [Xiaomi Mi Smart Clock main thread](https://xdaforums.com/t/xiaomi-mi-smart-clock.4442335/)
- [Recovery/fastbootd](https://xdaforums.com/t/mi-smart-clock-how-to-enter-recovery-mode-fastbootd.4586969/)

### GitHub / técnico
- [octathorp/x04g_tools](https://github.com/octathorp/x04g_tools)
- [Informatic/xiaomi-x04g-research](https://github.com/Informatic/xiaomi-x04g-research)
- [AyraHikari/xiaomi-x04g-lx04](https://github.com/AyraHikari/xiaomi-x04g-lx04)
- [stelios333/x04g_bootanim](https://github.com/stelios333/x04g_bootanim)
- [MaxCaiLC/twrp_xiaomi_lx04_device_tree](https://github.com/MaxCaiLC/twrp_xiaomi_lx04_device_tree)
- [msp1974/ViewAssist_Companion_App](https://github.com/msp1974/ViewAssist_Companion_App)
- [bkerler/mtkclient](https://github.com/bkerler/mtkclient)

### Home Assistant / comunidad
- [HA Community: Hack Mi Smart Clock to display Lovelace UI](https://community.home-assistant.io/t/hack-mi-smart-clock-to-display-lovelace-ui/667007)
- [View Assist: Xiaomi Smart Clock (X04G/LX04)](https://dinki.github.io/View-Assist/docs/supported-devices/android-devices/xiaomi-smart-clock)
- [Reddit: Hacked My Xiaomi Mi Smart Clock into a HA Display](https://www.reddit.com/r/homeassistant/comments/1f6xu37/hacked_my_xiaomi_mi_smart_clock_into_a_home/)
- [Reddit: Bye Google Home, Home Assistant is my ecosystem now](https://www.reddit.com/r/homeassistant/comments/1jxust1/bye_google_home_home_assistant_is_my_ecosystem/)
- [sometimes.digital: The Perfect Device](https://sometimes.digital/posts/the-perfect-device/)

### Foros / videos / otros
- [4PDA: Xiaomi Mi Smart Clock / Xiao AI Touchscreen Speaker](https://4pda.to/forum/index.php?showtopic=973659)
- [YouTube: Xiaomi Mi Smart Clock Home Assistant (FKB)](https://www.youtube.com/watch?v=jbLXtnnR2ek)
- [YouTube: Smart Dashboard For Home Assistant With Music | Fully Kiosk](https://www.youtube.com/watch?v=K-k6HWVAAuI)
- [Archive.org: dump_mico_x04g](https://archive.org/details/dump_mico_x04g)
- [Nura/postmarketOS wiki: Xiaomi Mi Smart Clock](https://wiki.nura.eco/wiki/Xiaomi_Mi_Smart_Clock_(xiaomi-x04g))
- [Mi Smart Clock FAQ oficial](https://www.mi.com/global/support/faq/details/KA-07598/)

---

## 5. Recomendación práctica (según objetivo)

- **Panel HA simple y estable:** desbloqueo + LineageOS 20 GSI + **Fully Kiosk** + dashboard Masonry simple + WPA2 + buena fuente USB.
- **Reloj con voz HA:** misma base + **View Assist/VACA** (o HassMic/Wyoming si solo voz).
- **Tienes LX04 chino y quieres global:** primero evalúa conversión LX04→X04G; viable pero delicada (GPT/preloader/NVRAM/MAC).
- **No quieres riesgo:** no flashees; usa el X04G global stock con Google Assistant/Chromecast donde aplique, aceptando sus limitaciones.
