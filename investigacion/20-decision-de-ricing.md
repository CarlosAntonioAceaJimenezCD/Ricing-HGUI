# 20 · Decisión de ricing: rendimiento + flujo TUI (2026-11-28)

> Documento de decisión según el proceso de *discovery*: pregunta, respuestas,
> supuestos explícitos, al menos dos opciones viables, recomendación,
> criterios de aceptación y plan por fases. **No se ha aplicado ningún cambio
> nuevo al escribir este documento**; lo único aplicado está en
> [19-integrar-tui.md](19-integrar-tui.md).

## 1. Pregunta que decide este documento

> ¿Qué dirección tomar con el rice de esta CachyOS + Hyprland 0.57.2 durante
> las próximas semanas para conseguir **menor consumo** y un **flujo teclado/TUI**,
> sin perder la interfaz gráfica ni arriesgar un escritorio que ya funciona?

## 2. Respuestas recibidas (cuestionario)

| Bloque | Respuesta | Interpretación |
|---|---|---|
| B1 | **B + C** | Rendimiento **y** flujo TUI (dos objetivos; el primero manda por el riesgo) |
| B2-1 | **1** | Tolerancia al riesgo: **nula** |
| B2-2 | **B** | 1–3 h/semana |
| B2-3 | **No** | Sin sesión/VM de prueba |
| B3 | **D** | No tocar el compositor |
| B4-1 | **C** | Interés en AGS/Quickshell propio (aplazar, ver §3) |
| B4-2 | **C** | Mixto: panel para estado, TUI para cambiar |
| B4-3 | **B + C** | Rofi/Fuzzel/Wofi **y** gum/fzf; "revisar primero" |
| B4-4 | **Sí** | Reglas de ventana flotante centrada estilo Omarchy |
| B5-1 | **B** | Color generado desde el wallpaper (matugen/wallust/pywal) |
| B5-2 | (sin responder) | Paleta concreta abierta |
| B5-3 | **B** | "Mis propios scripts" como dueños del tema (ver §3) |
| B5-4 | (sin responder) | Apps GUI a tematizar abiertas |
| B6-1 | **D** | Probar `foot` |
| B6-2 | **D** | Prompt sin decidir |
| B6-3 | **B** | Neovim |
| B7 | "tengo que probarlas" | Adopción de TUI abierta; evaluar una a una |
| B8-1 | **B + D** | Wallpaper dinámico por hora/clima **y** generativo; probar diferencias |
| B8-2 | **C** | JetBrains/Iosevka + Nerd para iconos |
| B8-3 | **D** | Cursor/iconos abiertos |
| B9-1 | **A** | Mantener y ampliar la GUI de ricing |
| B9-2 | **Sí** | Escribir `19-integrar-tui.md` y documento de decisión |
| B9-3 | **B** | Solo el repo de investigación público (nunca dotfiles con secretos) |
| B10-2 | (sin marcar) | Dónde compartir: abierto, bloqueado por B9-3 |
| B11 | **A + B** | Documento de decisión **y** plan por fases con comandos/backups |

## 3. Supuestos y conflictos (explícitos, no escondidos)

1. **Rendimiento vs. shell propia.** B4-1 pide AGS/Quickshell, pero B2-1=1 y
   B2-3=No prohíben experimentar sobre el escritorio real. Medido:
   `noctalia ≈ 50 MB RSS`, `Hyprland ≈ 63 MB RSS`, `kitty ≈ 36 MB RSS`.
   Un shell QML propio **no garantiza menos consumo** que Noctalia y cuesta
   semanas de trabajo. Se trata como **hipótesis a evaluar después**, no como
   decisión actual.
2. **Dos dueños del color.** B5-1 quiere color generado desde el wallpaper y
   B5-3 dice "mis propios scripts"; hoy **Noctalia** es quien genera y aplica
   paletas a 7 destinos. Si ambos escriben lo mismo, se pisan. Regla propuesta:
   *una sola fuente de verdad*: Noctalia sigue mandando en GTK/kitty/alacritty;
   tus scripts generan **solo** los archivos que Noctalia no toca (foot, fuzzel,
   nvim, TUI). Si luego quieres que tus scripts manden en todo, hay que
   desactivar el generador de Noctalia y documentarlo en un doc nuevo.
3. **B7 abierto.** No instalaremos TUI "porque sí": fase de prueba temporal con
   comandos, sin atajos permanentes hasta que decidas.
4. **B8-1 abierto.** "Dinámico por hora/clima" (scripts + `hyprpaper`/`swaybg`)
   y "generativo" (matugen desde la imagen) son cosas distintas: el primero
   cambia **la imagen**, el segundo cambia **los colores**. Se comparan con
   captura y medición antes de elegir.
5. **B10-2** queda en suspenso mientras B9-3 diga "solo repo de investigación".

## 4. Evidencia recogida

### 4.1 Launcher (B4-3)

| Opción | Tamaño instalado | Dependencias relevantes | Wayland | Veredicto |
|---|---|---|---|---|
| **fuzzel** | 328 KiB | cairo, fcft, resvg, wayland | nativo | ⭐ recomendado: ligero y nativo |
| wofi | 132 KiB | GTK3 + gdk-pixbuf + pango | nativo | Tiny en disco, pero arrastra GTK3 en memoria |
| rofi 2.1 | 1,1 MiB | X11 (xcb, xkbcommon-x11) + wayland | puente | Más temas, más dependencias X11 |
| gum / fzf | ya instalados | — | — | No son launcher de apps: ideales para menús TUI |

Propuesta: **fuzzel** como launcher de aplicaciones + **gum/fzf** para menús
dentro del terminal. No instalar Rofi "por ahora".

### 4.2 Terminal (B6-1)

`foot 1.28` ocupa **812 KiB** y es Wayland nativo. Su modo servidor
(`foot --server` + `footclient`) comparte fuentes y cachés entre terminales y
**reduce memoria**, con el riesgo de que un crash afecte a todas las ventanas.
Sintaxis: `foot lazygit` (la opción `-e` se ignora por compatibilidad,
confirmado en `foot(1)`).

### 4.3 Fuentes (B8-2)

| Paquete | Tamaño instalado |
|---|---|
| `ttf-jetbrains-mono-nerd` | **232 MiB** |
| `ttf-iosevka-nerd` | **1,1 GiB** |
| Fantasque/Meslo Nerd (ya instaladas) | 0 (presentes) |

Recomendación: **JetBrains Mono Nerd** si quieres cambiar; **_evitar_
Iosevka Nerd** en este equipo por 1,1 GiB. Mantener Fantasque para la TUI ya
configurada.

### 4.4 CPU/GPU y consumo

GPU Intel Sandy Bridge (2011), un monitor 1440×900, sin VRR/HDR. El mayor
consumo observado no está en el shell sino en Firefox (~276 MB) y opencode.
Optimizar blur/animaciones de Hyprland y el número de ventanas GUI suele dar
más ahorro que sustituir la barra.

## 5. Opciones viables

### Opción A — "Conservador medible" (recomendada)

Mantener **Hyprland + Noctalia + la GUI**. Cambiar solo lo medible y reversible:
`foot`/`fuzzel`, reglas flotantes, TUI probadas una a una, color generado con
scripts propios **sin pisar** los archivos de Noctalia, y medición antes/después.

- **Pros:** riesgo 1 compatible; 1–3 h/semana suficiente; no toca el compositor;
  se revierte con backups.
- **Contras:** no entrega una shell propia; el ahorro es gradual.

### Opción B — "Shell propia AGS/Quickshell"

Sustituir Noctalia por un shell QML propio (barra + paneles + launcher).

- **Pros:** control total, look propio, sin dependencia de Noctalia.
- **Contras:** contradice B2-1 y B2-3; semanas de trabajo; verificación de
  iconos/bandeja/portales; consumo incierto (~50 MB actuales). **No ahora.**

### Opción C — "Barless + gum/fzf"

Ocultar la barra y abrir widgets TUI por atajo (`nmtui`, `wiremix`, `gum`).

- **Pros:** mínimos píxeles y proceso menos; muy "TUI puro".
- **Contras:** B4-2 pidió **mixto**, no barless; pierdes estado de red/batería a
  simple vista; fricción diaria. Descartada por ahora, conservada como alternativa.

## 6. Recomendación y compuertas (*gates*)

**Elegir A ahora.** La opción B solo se reevaluará si, tras la fase F1, se cumple:
`Δ RSS < -20 MB` frente a la línea base **y** existe una sesión de prueba. La
opción C solo si tras F3 te resulta cómodo vivir sin barra durante una semana.

## 7. Plan por fases (comandos y backups; **no ejecutado**)

### F0 — Línea base y respaldo (10 min)

```bash
mkdir -p ~/ricing/backups-ricing/2026-11-28
ps -eo rss,comm --sort=-rss | grep -E 'noctalia|Hyprland|kitty|alacritty|foot' \
  > ~/ricing/backups-ricing/2026-11-28/rss-before.txt
hyprland --verify-config > ~/ricing/backups-ricing/2026-11-28/config-before.txt
cp -a ~/.config/hypr/config/windowrules.lua ~/.config/hypr/config/binds.lua \
      ~/.config/fish/conf.d/tui.fish ~/ricing/backups-ricing/2026-11-28/
```

### F1 — Terminal y launcher ligeros (30 min, reversible)

```bash
sudo pacman -S --needed foot fuzzel
mkdir -p ~/.config/foot ~/.config/fuzzel
cat > ~/.config/foot/foot.ini <<'EOF'
[main]
font=FantasqueSansM Nerd Font Mono:size=11
term=foot
EOF
foot --check-config
cat > ~/.config/fuzzel/fuzzel.ini <<'EOF'
[main]
font=FantasqueSansM Nerd Font Mono:size=14
EOF
```

Medir: `ps -eo rss,comm --sort=-rss | grep -E 'noctalia|foot|kitty'` y
comprobar `fuzzel --version`. **Gate** de la opción B aquí.

### F2 — Ventanas flotantes centradas (15 min)

Añadir a `~/.config/hypr/config/windowrules.lua` (sintaxis verificada en la
wiki de Hyprland 0.57):

```lua
hl.window_rule({ match = { class = "foot" }, float = true, center = true, size = { 900, 600 } })
hl.window_rule({ match = { class = "kitty" }, float = true, center = true, size = { 900, 600 } })
```

Cuidado: ya existe una regla de opacidad para terminales; revisar el orden.
Validar con `hyprland --verify-config` y `hyprctl reload`.

### F3 — Color del wallpaper con dueño único (1–2 h)

- Instalar `sudo pacman -S --needed matugen` (11,4 MiB).
- Escribir plantillas en `~/.config/matugen/templates/` **solo** para foot,
  fuzzel, nvim y TUI.
- Noctalia sigue generando GTK/kitty/alacritty.
- Probar `wallust`/`pywal` solo si matugen no puede exportar a esos destinos
  (wallust y pywal no están en los repos oficiales; requerirían AUR).
- Comparar B8-1: captura con fondo estático vs. dinámico por hora, y medir
  CPU del proceso cambiador (`ps -o %cpu,comm -C …`).

### F4 — Fuentes y editor (30 min)

```bash
sudo pacman -S --needed ttf-jetbrains-mono-nerd   # 232 MiB; NO iosevka-nerd (1,1 GiB)
fc-list : family | grep -i 'JetBrainsMono.*Nerd'
```

Neovim ya está instalado; configuración pendiente de tu decisión (B6-2 prompt
y B8-3 cursor siguen abiertos).

### F5 — Prueba de TUI, una por una (1 h/semana)

Sin atajos nuevos hasta que decidas:

```bash
yazi          # archivos
lazygit       # git
gitui         # git alternativo
btop          # monitor
ncdu ~/Descargas
tmux new -s prueba
chafa --size=60x30 ~/Imágenes/*.jpg
```

Candidatas de `awesome-tuis` a probar (no en repos oficiales): `wifitui`,
`wlctl`, `bluetuith`, `clipse`, `systemd-manager-tui`, `superfile`, `bottom`.

### F6 — Revisión de decisiones (30 min)

Actualizar este documento con lo medido. Solo entonces decidir B (shell propia)
o C (barless) y reescribir los criterios de aceptación.

## 8. Criterios de aceptación

| Criterio | Comprobación |
|---|---|
| GUI y Noctalia intactas | `hyprland --verify-config` → `config ok`; barra y GUI visibles |
| Sin regresión de atajos | `hyprctl binds -j` conserva los 5 binds TUI (~113–118 binds totales) |
| Consumo no aumenta | `rss-after.txt` vs `rss-before.txt`: Δ Noctalia/terminal ≤ 0 MB tras F1 |
| Tema sin conflicto | `grep -R 'family\\|font_family' ~/.config/{foot,fuzzel,kitty,alacritty}` muestra un único dueño por archivo |
| Reversibilidad | `cp -a` desde `~/ricing/backups-ricing/2026-11-28/` + `hyprctl reload` |

## 9. Preguntas abiertas (para no decidir por ti)

1. B5-2: ¿paleta fija concreta si finalmente no quieres M3?
2. B5-4: ¿Firefox / Spotify / Discord / VSCode a tematizar?
3. B6-2: ¿prompt actual (fish-pure), Starship o Tide?
4. B8-3: ¿mantener Bibata + Adwaita o cambiar?
5. B10-2: ¿publicar en GitHub, Dotfyle o Reddit? (Solo after B9-3.)

## 10. Fuentes

- Listas: [awesome-ricing](https://github.com/fosslife/awesome-ricing),
  [awesome-linux-ricing](https://github.com/avtzis/awesome-linux-ricing),
  [awesome-tuis](https://github.com/rothgar/awesome-tuis).
- Terminal: [`foot(1)`](https://man.archlinux.org/man/foot.1.en) y
  [`pacman -Si foot/fuzzel/wofi/rofi/matugen/ttf-*-nerd`](https://wiki.archlinux.org/title/Pacman).
- Reglas: [Hyprland window rules](https://wiki.hypr.land/config/window-rules/).
- Shell/barra: [manual de la barra de Omarchy](https://omarchy.org/manual/the-top-bar/)
  y [manual de TUIs de Omarchy 3](https://manuals.omamix.org/2/the-omarchy-manual/59/tuis).
- Estado real: [perfil del sistema](00-perfil-del-sistema.md) y
  [guía TUI aplicada](19-integrar-tui.md).
