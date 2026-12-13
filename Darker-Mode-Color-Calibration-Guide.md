# Guia de Calibração de Cores e Reimplementação — Dark Tint (OKLab)

Guia técnico documentando todos os ajustes de cor feitos no motor de **Dark Tint** (evoluído da branch [`feat/auto-dominant-tint-dark-levels`](https://github.com/reystefan/ChromaLeon/tree/feat/auto-dominant-tint-dark-levels) para o slider contínuo na branch [`feat/dark-tint-slider`](https://github.com/reystefan/ChromaLeon/tree/feat/dark-tint-slider)) e os motivos de cada escolha, para facilitar a reimplementação em futuras versões oficiais do [Fabito02/ChromaLeon](https://github.com/Fabito02/ChromaLeon) caso a arquitetura de cores mude.

---

## 1. Arquitetura desacoplada

Todo o motor de transformação de superfícies escuras fica isolado em um módulo puro e autocontido: [`utils/darkTintUtils.js`](https://github.com/reystefan/ChromaLeon/blob/feat/dark-tint-slider/utils/darkTintUtils.js).

- **Não depende** do algoritmo de extração de cores do wallpaper (`utils/colorUtils.js`) nem de APIs do GNOME/GJS.
- **Não duplica templates CSS**: opera em memória sobre os templates escuros padrão (`templates/shell/tinted_dark.template.css`, `templates/gtk/gtk4_tinted.template.css` e `templates/gtk/gtk3_dark_tinted.template.css`) dentro de `utils/themeUtils.js`, sempre **antes** da substituição dos tokens de tint/accent (`@@ACCENT@@`, `-st-accent-color`, `@@TINT_STRENGTH*@@`).
- **Ordem de pipeline:** primeiro aplica `boostElevated*TintStrength()` (classificando as superfícies pelas cores base **originais do Adwaita**, garantindo classificação estável em qualquer ponto do slider) e em seguida aplica `applyDarkTintIntensity()`.

### Curva contínua (`0–100%`) e os 4 marcos do slider **Dark Tint Intensity**

Na branch `feat/dark-tint-slider`, o antigo seletor de 3 níveis (`Default` / `Darker` / `Darkest`) foi substituído por um slider contínuo `dark-tint-intensity` (`0–100%`, passo de `5`, debounce de `250ms`) ancorado em 4 pontos de referência em OKLab:

| Valor | Marco | Comportamento |
| :--- | :--- | :--- |
| `0%` | **Default** | Luminosidade original do Adwaita, mas já com **neutralização do subtom frio** (`a = 0, b = 0`) e sem boost de tint (`boostWeight = 0`). |
| `40%` | **Darker** | Escurecimento perceptual calibrado (`ΔL = -0.0751`, `#222226 → #111111`), compressão de meios-tons (`0.55`) e pico de reforço de tint em superfícies elevadas (`boostWeight = 1.0`). |
| `75%` | **Darkest** | Escurecimento profundo em OKLab (`#222226 → #090909`, `#36363a → #1b1b1b`), compressão de meios-tons (`0.45`) e boost suavizado (`boostWeight = 0.6`), substituindo a antiga divisão `r/2` em sRGB sem saltos visuais. |
| `100%` | **OLED** | Fundos principais em preto puro (`#000000` em `view`, `window` e `#panel`), mantendo separação sutil de contêineres (`sidebar` `#0f0f0f`, `popover` `#141414`), compressão (`0.35`) e boost leve (`boostWeight = 0.4`). |

> Valores intermediários (ex.: `20%`, `55%`, `85%`) interpolam linearmente a luminosidade OKLab entre os marcos adjacentes.

---

## 2. Os 5 ajustes de cor do motor e seus motivos

### Ajuste 1 — Curva perceptual por partes em OKLab (`0% → 40% → 75% → 100%`)

- **Problema original:** o modo *Darker* clássico dividia os canais sRGB por 2 (`#222226 → #111113`, `#36363a → #1b1b1d`). Como o espaço sRGB é não linear para a percepção humana, dividir por 2 comprimia os degraus entre superfícies (janelas, sidebars, headerbars e popups ficavam visualmente muito próximos) e impedia transições suaves entre níveis.
- **Solução:** filtrar superfícies neutras escuras via `isDarkNeutralSurface(r, g, b)` (`min >= 21`, `max <= 144`, `max - min <= 16`), converter para **OKLab** e interpolar a luminosidade entre os 4 marcos ancorados nas superfícies principais do Adwaita (`window` `#222226`, `sidebar` `#2e2e32`, `popover` `#36363a`):
  - **Em `40%` (`Darker`):** passo constante `OKLAB_DELTA_L = rgbToOklab(0x22, 0x22, 0x26)[0] - rgbToOklab(0x11, 0x11, 0x13)[0]` (`≈ 0.0751`), ancorando `#222226` exatamente em `#111111`.
  - **Em `75%` (`Darkest`):** âncora de janela em `#090909` e popover em `#1b1b1b`.
  - **Em `100%` (`OLED`):** `L <= OKLAB_WINDOW_L` vai para `#000000`; entre `window` e `sidebar` usa curva raiz (`Math.pow(span, 0.5)`) até `#0f0f0f` e segue até `#141414` em `popover`, evitando que sidebars e popovers desapareçam no fundo preto.
- **Resultado:** preserva a hierarquia de contraste padrão do GNOME de `0%` até `100%`, ignorando texto claro, sombras puras (`rgba(0, 0, 0, ...)`) e cores cromáticas.

### Ajuste 2 — Neutralização contínua do subtom azulado do Adwaita (`a = 0, b = 0`)

- **Problema:** as bases escuras originais do Adwaita carregam um viés frio azul-arroxeado (ex.: `#222226`, `#2e2e32`, `#36363a`, em que o canal azul tem `+4` sobre R e G). Quando o tint escolhido é quente (laranja, vermelho, amarelo, marrom) em intensidade baixa (`5%`–`10%`), o azul da base briga com o tint quente e deixa a interface acinzentada ou arroxeada. Além disso, manter o viés azulado em `0%` criava um salto brusco de temperatura de cor entre `0%` e `5%`.
- **Solução:**
  - Em `transformDarkSurfaceRgb()` (`utils/darkTintUtils.js`), projetar sempre em `oklabToRgb(nextL, 0, 0)` em **toda a faixa `0–100%`** (inclusive em `0%`, preservando a luminosidade original `L` do Adwaita).
  - No `#panel` escuro do GNOME Shell (`getDarkPanelColors(intensity)`), derivar fundo e sombra continuamente da mesma curva (`#1b1b1b` em `0%`, `#0a0a0a` em `40%`, `#040404` em `75%`, `#000000` em `100%`, com opacidade da borda variando de `0.55` em `0%` até `0.65` em `>= 40%`).
- **Resultado:** o tint do usuário/wallpaper define 100% da temperatura de cor em qualquer posição do slider, sem salto entre `0%` e `5%`.

### Ajuste 3 — Compressão de meios-tons acima de popover (`0.55` / `0.45` / `0.35`)

- **Problema:** no GNOME Shell, elementos internos de menus (`.quick-toggle`, `.message`, `.events-button`, `.popup-sub-menu`, botões com `st-mix(#ffffff, ..., 9%)` e `st-lighten(...)`) e no GTK4 (`toast` `#505053`, `banner` `#7d7d83`) partem de cinzas mais claros que `#36363a`. Aplicando apenas `-ΔL`, eles ficavam claros demais em relação às bases escurecidas e neutralizadas, gerando aparência lavada.
- **Solução:** acima de `OKLAB_POPOVER_L = rgbToOklab(0x36, 0x36, 0x3a)[0]`, comprimir o excedente de luminosidade com fatores progressivos conforme a profundidade do marco:
  - `Darker (40%)`: `MIDTONE_COMPRESSION_DARKER = 0.55` (`#47474c → #2d2d2d`, `#505053 → #313131`, `#7d7d83 → #484848`)
  - `Darkest (75%)`: `MIDTONE_COMPRESSION_DARKEST = 0.45` (`#47474c → #222222`, `#505053 → #252525`, `#7d7d83 → #373737`)
  - `OLED (100%)`: `MIDTONE_COMPRESSION_MAX = 0.35` (`#47474c → #191919`, `#505053 → #1c1c1c`, `#7d7d83 → #292929`)

### Ajuste 4 — Reforço contínuo de tint nas superfícies elevadas do GNOME Shell (`até +5%`)

- **Problema:** o **Quick Settings**, o menu de **Calendário/Notificações** e todos os popups compartilham `.popup-menu-content, .candidate-popup-content` com base `#36363a → #242424` em `Darker`, consideravelmente mais clara que `window_bg_color` do GTK (`#111111`). Sem o subtom azulado original, misturar apenas `5%` (*Subtle*) ou `10%` (*Default*) em superfícies mais claras derruba a relação perceptual croma/luminosidade (`C/L`) em ~37%–59%, deixando popups desbotados.
- **Por que não alterar só `.popup-menu-content`:** `.calendar .calendar-day`, `.button.flat` e `.icon-button.flat` usam a mesma base `#36363a`, e os cartões internos (`.quick-toggle-menu`, `.message`, `.events-button`, `.world-clocks-button`, `.weather-button`, `.popup-sub-menu`) precisam acompanhar o mesmo tom para não destoar do fundo.
- **Solução:** `boostElevatedShellTintStrength(css, baseStrengthPct, intensity)` roda **antes** de `applyDarkTintIntensity` e aplica `+Math.round(5 * weight)%` em toda expressão `st-mix(@@ACCENT@@, <surface>, @@TINT_STRENGTH@@)` cuja superfície neutra original do Adwaita tenha `min(r, g, b) >= 0x36` (`#36363a` e mais claras).
- **Curva de peso (`getDarkTintBoostWeight`):** `0` em `0%` → sobe linearmente até `1.0` em `40%` (`+5%`) → desce suavemente para `0.6` em `75%` (`+3%`) e `0.4` em `100%` (`+2%`), pois em fundos muito escuros o tint já se destaca naturalmente.
- **O que fica intacto:** `#overviewGroup` (`#222226`), `.osd-window` (`#2e2e33`), `#panel` e textos/ícones claros (`#fafafb`, `#cccccc`).

### Ajuste 5 — Reforço contínuo em dois degraus no GTK4 e GTK3 (`até +0.03` e `+0.05`)

- **Problema:** superfícies elevadas no GTK sofriam a mesma queda de saturação perceptual (`sidebar_bg_color` e `headerbar_bg_color` em `#2e2e32 → #1c1c1c` perdiam ~32% de `C/L` em comparação com `#111111`; `popover_bg_color` e `dialog_bg_color` em `#36363a → #242424` repetiam o efeito dos popups do Shell).
- **Solução:** `boostElevatedGtkTintStrength(css, baseDarkStrength, baseLightStrength, intensity)` roda **antes** de `applyDarkTintIntensity`, classificando pelas bases originais do Adwaita e usando `Number(v.toFixed(2))` para evitar ruído de ponto flutuante:
  - **Faixa intermediária (`0x28 <= min < 0x36`, ex.: `#28282c`–`#2e2e32`) → `+0.03 * weight`:** `sidebar_bg_color`, `headerbar_bg_color`, `sidebar_backdrop_color`, `secondary_sidebar_bg_color`.
  - **Faixa elevada (`min >= 0x36`, ex.: `#36363a`+) → `+0.05 * weight`:** `popover_bg_color`, `dialog_bg_color`, `toast`, `banner`.
- **O que fica intacto:** `view_bg_color` (`#1d1d20`), `window_bg_color` (`#222226`), `headerbar_backdrop_color` (`#222226`), `secondary_sidebar_backdrop_color` (`#252529`), `card_bg_color` (`rgba(255, 255, 255, 0.08)` — reforçar o fator alteraria sua opacidade), e todo o bloco `@media (prefers-color-scheme: light)`.

---

## 3. Mapa completo das superfícies nos 4 marcos

| Componente | Original Adwaita | `Default` (`0%`) | `Darker` (`40%`) | `Darkest` (`75%`) | `OLED` (`100%`) | Boost de tint (pico em `40%`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `#panel` (Shell) | `#1b1b1d` | `#1b1b1b` | `#0a0a0a` | `#040404` | `#000000` | Base |
| `view_bg_color` (GTK) | `#1d1d20` | `#1d1d1d` | `#0d0d0d` | `#050505` | `#000000` | Base |
| `window_bg_color` / `#overviewGroup` | `#222226` | `#222222` | `#111111` | `#090909` | `#000000` | Base |
| `secondary_sidebar_bg` / `sidebar_backdrop` (GTK) | `#28282c` | `#282828` | `#171717` | `#0e0e0e` | `#060606` | `+0.03` (`0.08 / 0.13 / 0.18 / 0.23`) |
| `sidebar_bg` / `headerbar_bg` (GTK) | `#2e2e32` | `#2e2e2e` | `#1c1c1c` | `#141414` | `#0f0f0f` | `+0.03` (`0.08 / 0.13 / 0.18 / 0.23`) |
| `.osd-window` (Shell) | `#2e2e33` | `#2e2e2e` | `#1c1c1c` | `#141414` | `#0f0f0f` | Base |
| `.popup-menu-content` / `popover_bg` / `dialog_bg` | `#36363a` | `#363636` | `#242424` | `#1b1b1b` | `#141414` | `+5%` (`10% / 15% / 20% / 25%`) |
| `#dash .dash-background` (Shell) | `#38383b` | `#383838` | `#252525` | `#1c1c1c` | `#151515` | `+5%` (`10% / 15% / 20% / 25%`) |
| `.quick-toggle-menu` / `.events-button` / `.calendar` | `#47474c` | `#474747` | `#2d2d2d` | `#222222` | `#191919` | `+5%` (`10% / 15% / 20% / 25%`) |
| `toast` (GTK4) | `#505053` | `#505050` | `#313131` | `#252525` | `#1c1c1c` | `+0.05` (`0.10 / 0.15 / 0.20 / 0.25`) |
| `.message` / `.popup-sub-menu` (Shell) | `#54545a` | `#555555` | `#333333` | `#272727` | `#1d1d1d` | `+5%` (`10% / 15% / 20% / 25%`) |
| `banner` (GTK4) | `#7d7d83` | `#7e7e7e` | `#484848` | `#373737` | `#292929` | `+0.05` (`0.10 / 0.15 / 0.20 / 0.25`) |

---

## 4. Checklist de reimplementação em uma futura versão oficial

Se uma nova versão oficial do ChromaLeon alterar a extração de cores ou a estrutura de templates, siga estes passos para trazer o mesmo motor:

1. **Copiar o motor puro:** copie [`utils/darkTintUtils.js`](https://github.com/reystefan/ChromaLeon/blob/feat/dark-tint-slider/utils/darkTintUtils.js) integralmente para o projeto (zero dependências internas).
2. **Conferir as regexes contra os novos templates:**
   - Em `ELEVATED_SHELL_MIX_RE`, verifique se o template escuro do Shell ainda usa `st-mix(@@ACCENT@@, ..., @@TINT_STRENGTH@@)`. Se o placeholder mudar (ex.: `@@TINT@@`), atualize apenas essa regex.
   - Em `ELEVATED_GTK_MIX_RE`, verifique o nome da variável de cor usada no `mix(#hex, <var>, @@TINT_STRENGTH(?:_DARK)?@@)` (na v2.5.2 original era `@accent_bg_color`, neste fork é `@chromaleon_tint_color`). Atualize na regex se mudar.
3. **Ligar os 3 pontos em `utils/themeUtils.js`:**
   - **Painel escuro (`#panel`):**
     ```js
     const [panelBg, panelShadow] = getDarkPanelColors(darkTintIntensity);
     ```
   - **Shell escuro** (antes de substituir `@@ACCENT@@` e `@@TINT_STRENGTH@@`):
     ```js
     if (tinted) {
       textDark = boostElevatedShellTintStrength(
         textDark,
         getConvertedStrength(tintStrength, false),
         darkTintIntensity,
       );
       textDark = applyDarkTintIntensity(textDark, darkTintIntensity);
     }
     ```
   - **GTK4 e GTK3 escuro** (dentro de `renderGtkTemplate`, antes de substituir `@@TINT_STRENGTH*@@`):
     ```js
     if (transformDark) {
       rawCss = boostElevatedGtkTintStrength(
         rawCss,
         getConvertedStrength(tintStrength, true, 0.1),
         getConvertedStrength(tintStrength, true, 0.12),
         darkTintIntensity,
       );
       rawCss = applyDarkTintIntensity(rawCss, darkTintIntensity);
     }
     ```
   - **Submenus dos Quick Settings (`.quick-toggle-menu .popup-menu-item`):** opcionalmente anexar os overrides translúcidos `QUICK_TOGGLE_MENU_ITEM_HOVER_DARK` (`rgba(255, 255, 255, 0.10)` / `0.16`) e `QUICK_TOGGLE_MENU_ITEM_HOVER_LIGHT` (`rgba(0, 0, 0, 0.10)` / `0.16`) ao final de `cssDark` e `cssLight` para manter contraste claro e equilibrado no hover/active sem editar `templates/shell/`.
4. **UI e GSettings (opcional):**
   - Para manter o slider contínuo: adicione `dark-tint-intensity` (`range 0..100`, default `0`) em `schemas/org.gnome.shell.extensions.chromaleon.gschema.xml`, o `Gtk.Scale` com marcações em `ui/preferencesPage.js` (e estilos compactos em `prefs.css`), além da migração única das chaves legadas `darker` / `dark-tint-level` no `enable()` de `extension.js`.
   - Se preferir não mexer na UI/schema oficial: basta mapear o switch booleano `darker === true` para `DARK_TINT_DARKER` (`40`) e `false` para `DARK_TINT_DEFAULT` (`0`).

---

## 5. Commits de referência

### Base de calibração (`feat/auto-dominant-tint-dark-levels`)
- `8113a76` + `9a17f57`: motor dinâmico de 3 níveis (`darkTintUtils.js`) + seletor na UI/schema com migração do `darker` legado.
- `0cf33cb`: neutralização do subtom azulado (`a = 0, b = 0`) + `#panel` neutro (`#0a0a0a`).
- `2e4df60`: compressão de meios-tons acima de `#36363a` (`MIDTONE_COMPRESSION = 0.55`).
- `a0e85e5`: reforço de tint nos popups e superfícies elevadas do Shell (`+5%`).
- `29124dd`: reforço de tint em dois degraus no GTK4/GTK3 (`+0.03` em sidebars/headerbars e `+0.05` em popovers/dialogs/toasts/banners).

### Evolução para o slider contínuo (`feat/dark-tint-slider`)
- `2c28886`: curva OKLab contínua `0–100%`, `getDarkPanelColors()`, `getDarkTintBoostWeight()`, classificação de boost nas cores originais do Adwaita, slider `Gtk.Scale` em `ui/preferencesPage.js` e migração automática de `darker` / `dark-tint-level`.
- `0b903b9`: marcações compactas no slider e rótulo `OLED` em `100%`.
- `17e65de`: neutralização contínua do subtom frio também em `0%` (`Default`), eliminando o salto de temperatura entre `0%` e `5%`.
- `07b41e0` + `3fad624`: override translúcido simétrico (`0.10`/`0.16`) de hover/active em `.quick-toggle-menu .popup-menu-item` no `utils/themeUtils.js` (dark e light), melhorando o contraste nos submenus dos Quick Settings sem editar `templates/shell/`.