# 19 · Integrar TUI sin perder la GUI

> Guía aplicada el 2026-11-27 sobre CachyOS + Hyprland 0.57.2 (config Lua) +
> Noctalia 5.6 + fish 4.9.3 + UWSM. Objetivo: **añadir** aplicaciones TUI al
> escritorio gráfico actual, no reemplazar la GUI ni la barra.

## 1. Principio

Una TUI corre **dentro de un emulador de terminal**. Para el compositor es una
ventana más: no necesita X11, no cambia el `hl.*` API y no desplaza a Noctalia.
La integración "estilo Omarchy" se logra con cuatro piezas:

1. tipografía Nerd (iconos),
2. mismo esquema de color que el resto del rice,
3. ventana flotante centrada mediante `hl.window_rule`,
4. atajos + entradas `.desktop` para que aparezca en el launcher.

## 2. Instalado (paquetes oficiales)

```bash
sudo pacman -S --needed yazi lazygit gitui zoxide tmux htop ncdu gum chafa neovim
```

Ya estaban presentes: `kitty`, `alacritty`, `ghostty`, `fzf`, `fd`, `eza`,
`bat`, `rg`, `btop`, `micro`, `vim`, `nmtui`, `whiptail`.

## 3. Cambios aplicados y verificados

| Archivo | Cambio | Verificación |
|---|---|---|
| `~/.config/kitty/kitty.conf` | `font_family/bold_font/italic_font` = `FantasqueSansM Nerd Font Mono` **sin comillas** | `kitty +runpy … .font_family.system` → sin comillas; con comillas kitty carga Noto Sans Mono por fallback |
| `~/.config/alacritty/alacritty.toml` | los 4 `family` pasan de `monospace` a la Nerd | `tomllib` + `alacritty --config-file … --daemon` sin `Unused config key` |
| `~/.config/uwsm/env` | `EDITOR=micro`, `VISUAL=micro` | `sh -n` + `env -i sh -c '. env; echo $EDITOR'` |
| `~/.config/fish/conf.d/tui.fish` | `zoxide init fish | source` y abreviaturas `f g gu ncd m tm` | `fish -n` + `abbr --list` |
| `~/.config/hypr/config/binds.lua` | +9 líneas: `SUPER+G` lazygit, `+R` yazi, `+M` btop, `+N` ncdu, `+H` tmux | `luac -p`, `hyprland --verify-config` → `config ok`, 5 binds activos en `hyprctl binds` |
| `~/.local/share/applications/tui-*.desktop` | entradas para Lazygit y Yazi | `desktop-file-validate` sin salida |

Comandos de comprobación:

```bash
hyprland --verify-config
luac -p ~/.config/hypr/config/binds.lua
kitty +runpy 'from kitty.config import load_config; print(repr(load_config("/home/thony70807/.config/kitty/kitty.conf").font_family.system))'
fish -n ~/.config/fish/conf.d/tui.fish
desktop-file-validate ~/.local/share/applications/tui-*.desktop
hyprctl reload    # para que los binds nuevos estén vivos en la sesión
```

### Decisiones corregidas tras la revisión

- **Comillas en kitty**: `font_family "FantasqueSansM Nerd Font Mono"` es
  sintácticamente válido pero kitty no quita las comillas (`FontSpec.from_setting`)
  y `fc-match` cae a `NotoSansMono`. Sin comillas funciona.
- **`abbr -a du ncdu`** secuestraba el `du` del sistema (`du -sh` → `ncdu -sh`).
  Se usa `ncd`.
- **Categorías `.desktop`**: una sola principal (`Utility`, `Utility;FileTools`)
  para evitar avisos de `desktop-file-validate`.

## 4. Compatibilidad con lo que ya tienes

- **Noctalia**: sus `apply.sh` de temas conservan `kitty.conf` y
  `alacritty.toml` (verificado sobre copias);_no_ reescriben esos archivos
  completos. La GUI `hypr-rice-gui` escribe `ui-settings.lua`,
  `ui-bindings.lua`, `variables.lua` y `config.toml`, no estos archivos.
- **AZERTY**: las letras G/R/M/N/H son seguras; el fix `digitCode(d)` sigue
  siendo necesario solo para la fila de números.
- **Swallow**: `enable_swallow=true`. Los binds del compositor no tienen
  terminal padre, así que no se activa; si una TUI lanza una GUI, el terminal
  se oculta (comportamiento esperado).
- **Red**: `NetworkManager` activo, `iwd` inactivo. `impala` exige `iwd` y pide
  desactivar NetworkManager, así que **descartado**. Alternativas de
  `awesome-tuis` compatibles: `nmtui` (ya instalado), `wifitui` (NM e iwd por
  D-Bus) y `wlctl` (NetworkManager).
- **Bluetooth**: servicio inactivo; `bluetui`/`bluetuith` solo tienen sentido
  si activas BlueZ y tienes dispositivos.

## 5. Reversión

```bash
ls ~/ricing/backups-tui/    # 4 archivos con timestamp del 2026-11-27
cp ~/ricing/backups-tui/binds.lua.2026-11-27-1733 ~/.config/hypr/config/binds.lua
hyprctl reload
```

## 6. Fuentes

- [awesome-tuis](https://github.com/rothgar/awesome-tuis) — categorías
  *Miscellaneous* (`bluetui`, `impala`, `nmtui`, `wifitui`, `wlctl`) y
  *Multimedia* (`wiremix`).
- [Manual de TUIs de Omarchy 3](https://manuals.omamix.org/2/the-omarchy-manual/59/tuis)
  y [manual actual](https://omarchy.org/manual/tuis/) — patrón de terminal
  flotante para TUI de sistema.
- [Wiki de Hyprland: window rules](https://wiki.hypr.land/config/window-rules/)
  y copia local en `sources/2026-11-21-hyprland-window-rules.md` (`float`,
  `center`, `size`).
- [Config de fuentes de kitty](https://sw.kovidgoyal.net/kitty/conf/) y
  [`foot(1)`](https://man.archlinux.org/man/foot.1.en) (`-e` se ignora por
  compatibilidad: `foot lazygit`). **Nota actualizada:** `foot` se instaló
  después y las TUI se lanzan con `env LC_ALL=C.UTF-8 foot <cmd>`;
  ver [21-logica-quickshell.md](21-logica-quickshell.md), errores 2 y 16.

---

*Documento de apoyo al [perfil del sistema](00-perfil-del-sistema.md) y a la
[decisión de ricing](20-decision-de-ricing.md).*
