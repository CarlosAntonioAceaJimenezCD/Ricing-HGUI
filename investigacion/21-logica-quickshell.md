# 21 · Lógica reutilizable: migración a Quickshell (Hyprland 0.57.2)

> Guardado el 2026-11-28. Documenta **cómo** se migró el shell de Noctalia a
> Quickshell 0.3.2 sin tocar greetd, y todos los errores corregidos, para poder
> repetirlo o retomarlo sin volver a investigar. Código en
> `~/.config/quickshell/hypr-shell/`.

## 1. restricciones y decisiones

1. En Wayland **no se puede cambiar el compositor en caliente** ([FAQ oficial](https://wayland.freedesktop.org/faq.html)): Hyprland *es* la sesión. Se descartó "cambiar a KDE sin reiniciar"; se emuló el look con Quickshell.
2. El login es `greetd` → `/usr/bin/noctalia-greeter-session` (`/etc/greetd/config.toml`). **No tocar**: greetd, `/etc/pam.d/greetd`, `/var/lib/noctalia-greeter/`, ni desinstalar `noctalia-greeter`. Es independiente del shell `noctalia`.
3. El bloqueo dentro de la sesión se migró a `hyprlock` + `hypridle` (timeout 900 s). `loginctl lock-session` solo no bloquea: hypridle ejecuta `lock_cmd`.
4. Todo se hizo **sin reiniciar la sesión**: backups, prueba en foreground, corte con `pkill noctalia` + arranque de Quickshell + `hyprctl reload`.

## 2. Arquitectura implementada

```
~/.config/quickshell/hypr-shell/
├─ shell.qml            # ShellRoot: Bar, Osd, NotificationsPanel, Ipc
├─ Bar.qml              # PanelWindow 32 px + launcher + popup de fecha
├─ Theme.qml            # pragma Singleton: FileView(theme.json) + JsonAdapter
├─ ShellState.qml       # pragma Singleton: launcherOpen/calendarOpen/osdVisible…
├─ NotificationsPanel.qml
├─ Osd.qml
├─ Ipc.qml              # IpcHandler target "shell"
├─ theme.json           # única fuente de color (matugen puede reescribirla)
└─ .qmlls.ini
```

- Barra: `Variants { model: Quickshell.screens }` + `PanelWindow` con 3 anclas, `implicitHeight: 32`, `color: "transparent"`, `WlrLayershell.namespace`, Rectangle interior con `radius: 8`, `border.width: 0` (QTBUG-137166).
- Centrado absoluto: `RowLayout` con `Layout.fillWidth: true` en los bloques izquierdo y derecho, y centro de ancho fijo. Así la hora no se desplaza aunque cambien los indicadores.
- Hora: `HH:mm:ss`; clic derecho añade `DD de MMM del YYYY` **en la misma barra**; clic central lanza `env LC_ALL=C.UTF-8 foot calcurse`.
- IPC: `qs -c hypr-shell ipc call shell <fn>`. **Sin `-c` falla** con *"Could not find default config"*.

## 3. API verificada (v0.3.2)

| Necesidad | API correcta |
|---|---|
| Barra Wayland | `import Quickshell.Wayland`; `PanelWindow` + `anchors`/`exclusiveZone` (3 anclas) |
| Popup | `PopupWindow { anchor.window: bar; anchor.rect.y: bar.height; visible: …; grabFocus: true }` — debe estar en el MISMO archivo que la ventana anclada |
| Apps | `DesktopEntries.applications` (ObjectModel). `modelData.name` / `modelData.execute()`; no usar `for…of` sobre el ObjectModel |
| Notificaciones | `NotificationServer`; en `onNotification` hacer `notification.tracked = true` o se descarta |
| Volumen | `PwObjectTracker { objects: [Pipewire.defaultAudioSink] }` y `Pipewire.defaultAudioSink?.audio?.volume`; sin tracker el nodo está unbound |
| Red | `import Quickshell.Networking`; `Networking.wifiEnabled`, `Networking.devices` (NetworkManager por D-Bus) |
| Bluetooth | `import Quickshell.Bluetooth`; `Bluetooth.adapters.count` (BlueZ; si no hay servicio, solo aviso) |
| Batería | `UPower.displayDevice.ready` + `UPower.displayDevice.isLaptopBattery` + `.percentage` (0–100). **No existen** `chargePercent` ni `stateDisplay` |
| Media | `Mpris.players.get(0)` → `trackArtist`, `trackTitle`, `togglePlaying()` |
| Tema en caliente | `FileView { watchChanges: true; onFileChanged: reload(); JsonAdapter { … } }`; `JsonAdapter` es **JSON-only** |
| Procesos | `Process { command: [...]; stdout: StdioCollector { onStreamFinished: … } }`; `Quickshell.execDetached([...])` |

## 4. Errores reales corregidos (no repetir)

1. **kitty**: `font_family "Name With Spaces"` → kitty no quita comillas y cae a Noto Sans Mono. Escribir **sin comillas**.
2. **Terminal para TUI**: `foot` se instaló después (no estaba en el comando original). `kitty` y `alacritty` fallan con `LANG=es_CU` porque `/usr/share/X11/locale/iso8859-1/Compose` tiene strings UTF-8 inválidos (`xkbcommon: ERROR … failed to parse file`). La combinación verificada es **`env LC_ALL=C.UTF-8 foot <cmd>`** (`foot -e <cmd>` también funciona; `-e` se ignora por compatibilidad). `es_CU.utf8` también falló; `C.UTF-8` es el único seguro.
3. **fish**: `abbr -a du ncdu` rompe `du -sh`; usar `ncd`.
4. **`.desktop`**: una sola categoría principal (`Utility`, `Utility;FileTools`).
5. **hyprpaper 0.8.5**: ya no usa `preload`/`wallpaper =`. Sintaxis nueva:
   ```
   wallpaper {
       monitor = VGA-1
       path = /ruta/imagen.png
       fit_mode = cover
   }
   ```
6. **`qs ipc`**: siempre con `-c hypr-shell` (o `-p …`).
7. **`Component.onCompleted`**: da *"Non-existent attached object"* en `Singleton` y en `ShellRoot`. No usar.
8. **`Quickshell.inhibitReloadPopup()`**: solo válido desde `reloadCompleted()`/`reloadFailed()`. La forma robusta es `QS_NO_RELOAD_POPUP=1` en el arranque (puesto en `autostart.lua`).
9. **Aviso "config reloaded" atascado**: era el popup interno de Quickshell (capa `quickshell`), no nuestro panel. `QS_NO_RELOAD_POPUP=1` lo elimina.
10. **Panel de notificaciones pegado**: `Timer { running: parent.visible }` no funcionaba; usar `running: ShellState.notificationsOpen` + `hideTimer.restart()` en cada notificación. Verificado con `notify-send`: aparece y se oculta en 4,5 s.
11. **Modelo del launcher vacío**: `DesktopEntries` carga de forma asíncrona; usar el ObjectModel directamente como `model`, no un `ListModel` llenado en `onCompleted`.
12. **Locks huérfanos**: tras matar Quickshell, `quickshell -n -d -c hypr-shell` dice *"An instance is already running"*. Limpiar `/run/user/1000/quickshell/by-id/*`, `by-shell/hypr-shell/*`, `by-path/*` (con ninguna instancia activa).
13. **Watcher de archivos**: el tool `write` reemplaza el archivo (nuevo inode) y el watcher a veces no recarga. Si un cambio no se ve, reiniciar el shell (kill + start) en vez de esperar.
14. **`Theme.qml`**: `property color` dio *"color is not a type"*; usar `property string` y Qt lo convierte al asignar a `color`.
15. **`UPowerDevice`**: usar `percentage`/`isLaptopBattery`; no `chargePercent`/`stateDisplay`.
16. **`foot` no instalado inicialmente**: estaba en el plan pero no en el comando que se ejecutó; se instaló después y ahora todos los lanzamientos TUI usan `foot` con `LC_ALL=C.UTF-8` (ver error 2).
17. **`hypridle` muerto en la sesión**: al matarlo temporalmente durante las pruebas no se reinició; el `autostart.lua` lo arranca en el próximo login, pero en la sesión en curso hay que levantarlo a mano (`hypridle &`). Revisar siempre `pgrep hypridle` en la verificación final.

## 5. Comandos de arranque y verificación

```bash
# arranque manual
QS_NO_RELOAD_POPUP=1 quickshell -n -d -c hypr-shell

# verificación
qs -c hypr-shell list
qs -c hypr-shell ipc show
qs -c hypr-shell ipc call shell calendar     # hora + fecha en la barra
qs log -i <id> -t 200 | grep -aE 'ERROR|TypeError'
hyprctl layers                              # hyprpaper + hypr-shell (y nada más)
hyprland --verify-config                    # config ok
notify-send prueba                          # panel aparece y se oculta solo
```

## 6. Atajos migrados

`SUPER+Space` launcher · `SUPER+L` hyprlock · `SUPER+SHIFT+N` `env LC_ALL=C.UTF-8 foot nmtui` · volumen `wpctl` + OSD · media `playerctl` · brillo `brightnessctl` · capturas `grim|swash` · `SUPER+A` notificaciones · `SUPER+R/G/M/N/H` TUI (yazi, lazygit, btop, ncdu, tmux), todos con `LC_ALL=C.UTF-8`.

## 7. Fuentes

- [Quickshell v0.3.2 docs](https://quickshell.org/docs/v0.3.2/guide) y [tipos](https://quickshell.org/docs/v0.3.2/types)
- [awesome-tuis](https://github.com/rothgar/awesome-tuis) y [awesome-ricing](https://github.com/fosslife/awesome-ricing)
- [noctalia-greeter](https://github.com/noctalia-dev/noctalia-greeter) (independiente del shell)
- Docs locales: [19-integrar-tui.md](19-integrar-tui.md), [20-decision-de-ricing.md](20-decision-de-ricing.md)
