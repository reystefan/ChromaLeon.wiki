# Guia de Calibração de Cores e Reimplementação — Modo Darker

Guia técnico documentando todos os ajustes de cor feitos no novo modo **Darker** (branch [`feat/auto-dominant-tint-dark-levels`](https://github.com/reystefan/ChromaLeon/tree/feat/auto-dominant-tint-dark-levels)) e os motivos de cada escolha, para facilitar a reimplementação em futuras versões oficiais do [Fabito02/ChromaLeon](https://github.com/Fabito02/ChromaLeon) caso a arquitetura de cores mude.

---

## 1. Arquitetura desacoplada

Todo o motor de transformação de superfícies escuras fica isolado em um módulo puro e autocontido: [`utils/darkTintUtils.js`](https://github.com/reystefan/ChromaLeon/blob/feat/auto-dominant-tint-dark-levels/utils/darkTintUtils.js).

- **Não depende** do algoritmo de extração de cores do wallpaper (`utils/colorUtils.js`).
- **Não duplica templates CSS**: opera em memória sobre os templates escuros padrão (`templates/shell/tinted_dark.template.css`, `templates/gtk/gtk4_tinted.template.css` e `templates/gtk/gtk3_dark_tinted.template.css`) dentro de `utils/themeUtils.js`, sempre **antes** da substituição dos tokens de tint/accent (`@@ACCENT@@`, `-st-accent-color`, `@@TINT_STRENGTH*@@`).

Os 3 níveis do seletor **Dark Tint Level** são:

| Valor | Nome | Comportamento |
| :--- | :--- | :--- |
| `0` | **Default** | Superfícies originais do Adwaita (sem transformação). |
| `1` | **Darker** | Novo modo calibrado: escurecimento perceptual em OKLab + base neutra (`a = 0, b = 0`) + compressão de meios-tons + reforço proporcional de tint em superfícies elevadas. |
| `2` | **Darkest** | Antigo modo *Darker* do ChromaLeon (`r/2, g/2, b/2` em sRGB), preservado para quem prefere fundos quase pretos. |

---

## 2. Os 5 ajustes de cor do modo `Darker` e seus motivos

### Ajuste 1 — Escurecimento perceptual em OKLab (`ΔL = -0.0751`)

- **Problema original:** o modo *Darker* clássico dividia os canais sRGB por 2 (`#222226 → #111113`, `#36363a → #1b1b1d`). Como o espaço sRGB é não linear para a percepção humana, dividir por 2 comprimia os degraus entre superfícies (janelas, sidebars, headerbars e popups ficavam visualmente muito próximos).
- **Solução:** filtrar superfícies neutras escuras via `isDarkNeutralSurface(r, g, b)` (`min >= 21`, `max <= 144`, `max - min <= 16`), converter para **OKLab** e subtrair um passo constante de luminosidade ancorado na janela principal (`#222226 → #111113`):
  ```js
  const OKLAB_DELTA_L =
    rgbToOklab(0x22, 0x22, 0x26)[0] - rgbToOklab(0x11, 0x11, 0x13)[0]; // ≈ 0.0751
  ```
- **Resultado:** preserva a hierarquia de contraste padrão do GNOME entre `view`, `window`, `sidebar`/`headerbar` e `popover`, ignorando texto claro, sombras puras (`rgba(0, 0, 0, ...)`) e cores cromáticas.

### Ajuste 2 — Neutralização do subtom azulado do Adwaita (`a = 0, b = 0`)

- **Problema:** as bases escuras originais do Adwaita carregam um viés frio azul-arroxeado (ex.: `#222226`, `#2e2e32`, `#36363a`, em que o canal azul tem `+4` sobre R e G). Quando o tint escolhido é quente (laranja, vermelho, amarelo, marrom) em intensidade baixa (`5%`–`10%`), o azul da base briga com o tint quente e deixa a interface acinzentada ou arroxeada.
- **Solução:**
  - Em `transformDarkSurfaceRgb()` (`utils/darkTintUtils.js`), ao reconverter de OKLab para sRGB no nível `Darker`, zerar os eixos cromáticos com `oklabToRgb(nextL, 0, 0)` (e ancorar `#222226` exatamente em `#111111`).
  - No `#panel` escuro do GNOME Shell (`utils/themeUtils.js`), usar base e sombra também neutras: `#0a0a0a` e `rgba(28, 28, 28, 0.65)`.
- **Resultado:** o tint do usuário/wallpaper passa a definir 100% da temperatura de cor da interface, sem interferência azulada.

### Ajuste 3 — Compressão de meios-tons acima de popover (`MIDTONE_COMPRESSION = 0.55`)

- **Problema:** no GNOME Shell, elementos internos de menus (`.quick-toggle`, `.message`, `.events-button`, `.popup-sub-menu`, botões com `st-mix(#ffffff, ..., 9%)` e `st-lighten(...)`) e no GTK4 (`toast` `#505053`, `banner` `#7d7d83`) partem de cinzas mais claros que `#36363a`. Aplicando apenas `-ΔL`, eles ficavam claros demais em relação às bases neutralizadas, gerando aparência lavada.
- **Solução:** aplicar uma curva por partes em OKLab acima de `OKLAB_POPOVER_L = rgbToOklab(0x36, 0x36, 0x3a)[0]`:
  ```js
  const nextL =
    L <= OKLAB_POPOVER_L
      ? Math.max(0, L - OKLAB_DELTA_L)
      : OKLAB_POPOVER_DARKER_L + (L - OKLAB_POPOVER_L) * MIDTONE_COMPRESSION;
  ```
- **Resultado:** mantém intactos os degraus até `#36363a → #242424`, comprimindo suavemente os cinzas médios acima dele (`#47474c → #2d2d2d`, `#54545a → #343434`, `#505053 → #313131`, `#7d7d83 → #484848`).

### Ajuste 4 — Reforço de tint nas superfícies elevadas do GNOME Shell (`+5%`)

- **Problema:** o **Quick Settings**, o menu de **Calendário/Notificações** e todos os popups compartilham `.popup-menu-content, .candidate-popup-content` com base `#242424` (`L = 0.260`), consideravelmente mais clara que `window_bg_color` do GTK (`#111111`, `L = 0.178`). Sem o subtom azulado original, misturar apenas `5%` (*Subtle*) ou `10%` (*Default*) em `#242424`–`#343434` derruba a relação perceptual croma/luminosidade (`C/L`) em ~37%–59%, deixando popups desbotados.
- **Por que não alterar só `.popup-menu-content`:** `.calendar .calendar-day`, `.button.flat` e `.icon-button.flat` usam a mesma base `#36363a → #242424`, e os cartões internos (`.quick-toggle-menu`, `.message`, `.events-button`, `.world-clocks-button`, `.weather-button`, `.popup-sub-menu`) precisam acompanhar o mesmo tom para não destoar do fundo.
- **Solução:** `boostElevatedShellTintStrength(css, strengthPct)` aplica `+5%` (`getConvertedStrength(tintStrength, false, 15)` → `10% / 15% / 20% / 25%`) em toda expressão `st-mix(@@ACCENT@@, <surface>, @@TINT_STRENGTH@@)` cuja superfície neutra (`r === g === b`) esteja entre **`#242424` (`0x24`) e `#606060` (`0x60`)** (hex ou `rgba` com `alpha > 0`).
- **O que fica intacto:** `#overviewGroup` (`#111111`), `.osd-window` (`#1c1c1c`), `#panel` (`#0a0a0a`) e textos/ícones claros (`#fafafb`, `#cccccc`).

### Ajuste 5 — Reforço de tint em dois degraus no GTK4 e GTK3 (`+0.03` e `+0.05`)

- **Problema:** superfícies elevadas no GTK sofriam a mesma queda de saturação perceptual (`sidebar_bg_color` e `headerbar_bg_color` em `#1c1c1c` perdiam ~32% de `C/L` em comparação com `#111111`; `popover_bg_color` e `dialog_bg_color` em `#242424` repetiam o efeito dos popups do Shell).
- **Solução:** `boostElevatedGtkTintStrength(css, midStrength, elevatedStrength)` reforça apenas superfícies neutras do modo escuro (usando `Number(v.toFixed(2))` para evitar ruído de ponto flutuante como `0.18000000000000002`):
  - **Faixa intermediária (`#171717`–`#232323`) → `+0.03`** (`0.08 / 0.13 / 0.18 / 0.23`): `sidebar_bg_color`, `headerbar_bg_color`, `sidebar_backdrop_color`, `secondary_sidebar_bg_color`.
  - **Faixa elevada (`#242424`–`#606060`) → `+0.05`** (`0.1 / 0.15 / 0.2 / 0.25`): `popover_bg_color`, `dialog_bg_color`, `toast`, `banner`.
- **O que fica intacto:** `view_bg_color` (`#0d0d0d`), `window_bg_color` (`#111111`), `headerbar_backdrop_color` (`#111111`), `secondary_sidebar_backdrop_color` (`#141414`), `card_bg_color` (`rgba(255, 255, 255, 0.08)` — reforçar o fator alteraria sua opacidade), e todo o bloco `@media (prefers-color-scheme: light)`.

---

## 3. Mapa completo das superfícies no modo `Darker`

| Componente | Original Adwaita | Base `Darker` (neutra) | Força do tint (*Subtle / Default / Strong / Vibrant*) |
| :--- | :--- | :--- | :--- |
| `#panel` (Shell) | `#1b1b1d` | `#0a0a0a` | `5% / 10% / 15% / 20%` (base) |
| `view_bg_color` (GTK) | `#1d1d20` | `#0d0d0d` | `0.05 / 0.10 / 0.15 / 0.20` (base) |
| `window_bg_color` / `#overviewGroup` | `#222226` | `#111111` | `5% / 10% / 15% / 20%` (base) |
| `secondary_sidebar_bg` / `sidebar_backdrop` (GTK) | `#28282c` | `#171717` | `0.08 / 0.13 / 0.18 / 0.23` (`+0.03`) |
| `sidebar_bg` / `headerbar_bg` (GTK) | `#2e2e32` | `#1c1c1c` | `0.08 / 0.13 / 0.18 / 0.23` (`+0.03`) |
| `.osd-window` (Shell) | `#2e2e33` | `#1c1c1c` | `5% / 10% / 15% / 20%` (base) |
| `.popup-menu-content` / `popover_bg` / `dialog_bg` | `#36363a` | `#242424` | `10% / 15% / 20% / 25%` (`+5%`) |
| `#dash .dash-background` (Shell) | `#38383b` | `#252525` | `10% / 15% / 20% / 25%` (`+5%`) |
| `.quick-toggle-menu` / `.events-button` / `.calendar` | `#47474c` | `#2d2d2d` | `10% / 15% / 20% / 25%` (`+5%`) |
| `toast` (GTK4) | `#505053` | `#313131` | `0.10 / 0.15 / 0.20 / 0.25` |
| `.message` / `.popup-sub-menu` (Shell) | `#54545a` / `#56565c` | `#343434` | `10% / 15% / 20% / 25%` (`+5%`) |
| `banner` (GTK4) | `#7d7d83` | `#484848` | `0.10 / 0.15 / 0.20 / 0.25` |

---

## 4. Checklist de reimplementação em uma futura versão oficial

Se uma nova versão oficial do ChromaLeon alterar a extração de cores ou a estrutura de templates, siga estes passos para trazer o mesmo modo **Darker**:

1. **Copiar o motor puro:** copie [`utils/darkTintUtils.js`](https://github.com/reystefan/ChromaLeon/blob/feat/auto-dominant-tint-dark-levels/utils/darkTintUtils.js) integralmente para o projeto (zero dependências internas).
2. **Conferir as regexes contra os novos templates:**
   - Em `ELEVATED_SHELL_MIX_RE`, verifique se o template escuro do Shell ainda usa `st-mix(@@ACCENT@@, ..., @@TINT_STRENGTH@@)`. Se o placeholder mudar (ex.: `@@TINT@@`), atualize apenas essa regex.
   - Em `ELEVATED_GTK_MIX_RE`, verifique o nome da variável de cor usada no `mix(#hex, <var>, @@TINT_STRENGTH_DARK@@)` (na v2.5.2 original era `@accent_bg_color`, neste fork é `@chromaleon_tint_color`). Atualize na regex se mudar.
3. **Ligar os 3 pontos em `utils/themeUtils.js`:**
   - **Painel escuro (`#panel`):**
     ```js
     const [panelBg, panelShadow] =
       darkTintLevel === 1
         ? ["#0a0a0a", "rgba(28, 28, 28, 0.65)"]
         : darkTintLevel === 2
           ? ["#0f0f10", "rgba(34, 34, 38, 0.65)"]
           : ["#1b1b1d", "rgba(46, 46, 50, 0.55)"];
     ```
   - **Shell escuro** (antes de substituir `@@ACCENT@@` e `@@TINT_STRENGTH@@`):
     ```js
     if (tinted && darkTintLevel > 0) {
       textDark = applyDarkTintLevel(textDark, darkTintLevel);
       if (darkTintLevel === DARK_TINT_LEVEL_DARKER) {
         textDark = boostElevatedShellTintStrength(
           textDark,
           getConvertedStrength(tintStrength, false, 15),
         );
       }
     }
     ```
   - **GTK4 e GTK3 escuro** (dentro de `renderGtkTemplate`, antes de substituir `@@TINT_STRENGTH*@@`):
     ```js
     if (transformDark && darkTintLevel > 0) {
       rawCss = applyDarkTintLevel(rawCss, darkTintLevel);
       if (darkTintLevel === DARK_TINT_LEVEL_DARKER) {
         rawCss = boostElevatedGtkTintStrength(
           rawCss,
           getConvertedStrength(tintStrength, true, 0.13),
           getConvertedStrength(tintStrength, true, 0.15),
         );
       }
     }
     ```
4. **UI e GSettings (opcional):**
   - Se quiser manter os 3 níveis na UI: adicione `dark-tint-level` (`0`, `1`, `2`) em `schemas/org.gnome.shell.extensions.chromaleon.gschema.xml` e o `Adw.ComboRow` em `ui/themePage.js` (com migração única do `darker = true` legado para `2`).
   - Se preferir não mexer na UI/schema oficial: basta mapear o switch booleano `darker === true` para `DARK_TINT_LEVEL_DARKER` (`1`).

---

## 5. Commits de referência (`feat/auto-dominant-tint-dark-levels`)

- `969f17c` + `34f6691`: motor dinâmico de 3 níveis (`darkTintUtils.js`) + seletor na UI/schema com migração do `darker` legado.
- `581cc87`: neutralização do subtom azulado (`a = 0, b = 0`) + `#panel` neutro (`#0a0a0a`).
- `35c8624`: compressão de meios-tons acima de `#36363a` (`MIDTONE_COMPRESSION = 0.55`).
- `74bd525`: reforço de tint nos popups e superfícies elevadas do Shell (`+5%`).
- `3079331`: reforço de tint em dois degraus no GTK4/GTK3 (`+0.03` em sidebars/headerbars e `+0.05` em popovers/dialogs/toasts/banners).
