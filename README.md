# Lumina

[![License: MIT](https://img.shields.io/badge/License-MIT-0078d4)](LICENSE)
[![VS Code: Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-0078d4)](https://marketplace.visualstudio.com/items?itemName=RazikSF.lumina-themes)
[![VSCodium · Cursor: Open VSX](https://img.shields.io/badge/VSCodium%20%C2%B7%20Cursor-Open%20VSX-a60ee5)](https://open-vsx.org/extension/RazikSF/lumina-themes)

Color themes for **Emacs**, **Neovim**, **VS Code**, **WezTerm** and your
terminal: sixteen flavors, each with a dark and a light version, plus
Vitrail, a high-contrast pair for low vision.

Lumina is a family of **immersion themes**: each flavor takes its
background and every ink from one scene: a sky at dusk, a lagoon, embers,
an illuminated manuscript. Rayleigh is the default flavor.

- **Easy on the eyes.** Soft text, tinted by the background.
- **Readable.** Every code color reaches 4.5:1 on its background
  (WCAG AA).
- **The same everywhere.** One palette and one role per color in every
  editor, and in over 150 Emacs packages; each editor's grammar decides
  which words it can tell apart.

**Install:** [Emacs](#emacs) · [Neovim](#neovim) · [VS Code](#vs-code) ·
[WezTerm](#wezterm) · [other terminals](#terminals-and-other-tools-base24)

<img src="assets/screens/lumina-rayleigh-dark.svg" width="100%">
<img src="assets/screens/lumina-rayleigh-light.svg" width="100%">

*Rayleigh, the default flavor, in Emacs: the blue hour by night, a clear noon by day.*

<img src="assets/duo/lumina-rayleigh-dark.png" width="100%">

*The same Rayleigh in VS Code (with the Python extension), Neovim (tree-sitter alone) and the terminal. The language server knows that `dataclass` and `field` are callables; a grammar alone does not.*

## Flavors

<!-- flavors -->
Each swatch shows the six code colors in role order: keywords, functions, types,
strings, constants, builtins; dark variant on the left, light on the right.

| Flavor | Scene |
|---|---|
| <img src="assets/swatches/lumina-rayleigh.svg" width="240" alt="Rayleigh swatch"><br>**Rayleigh** | **Dark.** Twilight after sunset: the blue hour, a peach horizon, the lavender and pink Belt of Venus and the last gold<br>**Light.** A clear sky at noon: blue, gold, raspberry, brick and violet inks on pale sky paper |
| <img src="assets/swatches/lumina-cherenkov.svg" width="240" alt="Cherenkov swatch"><br>**Cherenkov** | **Dark.** The blue glow of a reactor pool: electric blue, cyan, violet and brass on deep navy<br>**Light.** The same glow by day: cobalt, teal, violet and bronze inks on blue-white paper |
| <img src="assets/swatches/lumina-quartz.svg" width="240" alt="Quartz swatch"><br>**Quartz** | **Dark.** Rock crystal at night: rose quartz, ice blue, lilac, aventurine green, honey and citrine on violet-gray stone<br>**Light.** Rock crystal by day: raspberry, glacier blue, violet, green, honey and citrine inks on pale gray stone |
| <img src="assets/swatches/lumina-olive.svg" width="240" alt="Olive swatch"><br>**Olive** | **Dark.** An olive grove at night: olive green, apricot, sea green, honey and lavender on olive black<br>**Light.** An olive grove in the Mediterranean sun: olive, burnt orange, teal, honey and purple inks on pale olive paper |
| <img src="assets/swatches/lumina-dusk.svg" width="240" alt="Dusk swatch"><br>**Dusk** | **Dark.** Dusk over the hills: orange, pink, periwinkle, gold and turquoise on a plum sky<br>**Light.** The hour before sunset: orange, pink, indigo, ochre and teal inks on lavender paper |
| <img src="assets/swatches/lumina-oxblood.svg" width="240" alt="Oxblood swatch"><br>**Oxblood** | **Dark.** Oxblood velvet by candlelight: rose, candle gold, leaf green, mauve and turquoise on dark blood red<br>**Light.** The velvet in daylight: raspberry, bronze, leaf green, violet and teal inks on powder-pink paper |
| <img src="assets/swatches/lumina-lagoon.svg" width="240" alt="Lagoon swatch"><br>**Lagoon** | **Dark.** A lagoon at night: turquoise, coral, lavender and sand on deep teal<br>**Light.** Shallow water at noon: teal, coral red, violet and sand-gold inks on aqua paper |
| <img src="assets/swatches/lumina-ember.svg" width="240" alt="Ember swatch"><br>**Ember** | **Dark.** Embers in a dark hearth: glowing coral, amber, pink, straw yellow and flame blue on dark maroon<br>**Light.** Warm ash in the morning: ember red, bronze, pink, moss and blue inks on rosy ash paper |
| <img src="assets/swatches/lumina-canopy.svg" width="240" alt="Canopy swatch"><br>**Canopy** | **Dark.** Under the forest canopy: leaf green, sunlit gold, turquoise, coral and orchid on deep forest green<br>**Light.** Light through the leaves: leaf green, bronze, teal, coral red and orchid inks on soft green paper |
| <img src="assets/swatches/lumina-harbor.svg" width="240" alt="Harbor swatch"><br>**Harbor** | **Dark.** A harbor at night: lamp gold, sky blue, sea green, coral and violet on navy<br>**Light.** A sea chart: copper, sea blue, green, coral red and violet inks with navy text on cream paper |
| <img src="assets/swatches/lumina-espresso.svg" width="240" alt="Espresso swatch"><br>**Espresso** | **Dark.** A coffee roastery at night: caramel, cream, sky blue, pistachio and rose on roasted brown<br>**Light.** Espresso text on crema paper: copper, bronze, blue and green inks |
| <img src="assets/swatches/lumina-aurora.svg" width="240" alt="Aurora swatch"><br>**Aurora** | **Dark.** The northern lights: aurora green, violet, cyan, pink and pale gold on a green-black night<br>**Light.** A snowfield under the aurora: green, violet, sea blue, magenta and old gold inks on green-tinted snow |
| <img src="assets/swatches/lumina-parchment.svg" width="240" alt="Parchment swatch"><br>**Parchment** | **Dark.** An illuminated manuscript by lamplight: lapis, gold leaf, verdigris, vermilion and purple on dark vellum<br>**Light.** Vellum by daylight: lapis, old gold, verdigris, vermilion and purple inks |
| <img src="assets/swatches/lumina-nebula.svg" width="240" alt="Nebula swatch"><br>**Nebula** | **Dark.** A nebula in deep space: lavender, pink, turquoise and star gold on indigo black<br>**Light.** The nebula in an atlas: violet, magenta, teal and copper inks on lavender paper |
| <img src="assets/swatches/lumina-polaire.svg" width="240" alt="Polaire swatch"><br>**Polaire** | **Dark.** A polar night: glacier blue, aurora green, violet, rose and the low sun on dark ice<br>**Light.** Pale ice under a low sun: glacier blue, aurora green, violet, copper and rose inks |
| <img src="assets/swatches/lumina-doppler.svg" width="240" alt="Doppler swatch"><br>**Doppler** | **Dark.** A star receding in the night: redshifted coral, blueshifted sky, lilac, gold and mint on deep navy<br>**Light.** The same spectrum by day: coral red, blue, violet, bronze and green inks on pearl gray paper |
| <img src="assets/swatches/lumina-vitrail.svg" width="240" alt="Vitrail swatch"><br>**Vitrail** | **Dark.** Stained glass by night: cobalt, gold, emerald, ruby and amethyst glass lit in black lead<br>**Light.** Stained glass by day: jewel inks on pale stone |

### Gallery

Open a flavor to see it in Emacs, dark then light.

<details><summary><b>Rayleigh</b></summary>

<img src="assets/screens/lumina-rayleigh-dark.svg" width="100%">
<img src="assets/screens/lumina-rayleigh-light.svg" width="100%">

</details>

<details><summary><b>Cherenkov</b></summary>

<img src="assets/screens/lumina-cherenkov-dark.svg" width="100%">
<img src="assets/screens/lumina-cherenkov-light.svg" width="100%">

</details>

<details><summary><b>Quartz</b></summary>

<img src="assets/screens/lumina-quartz-dark.svg" width="100%">
<img src="assets/screens/lumina-quartz-light.svg" width="100%">

</details>

<details><summary><b>Olive</b></summary>

<img src="assets/screens/lumina-olive-dark.svg" width="100%">
<img src="assets/screens/lumina-olive-light.svg" width="100%">

</details>

<details><summary><b>Dusk</b></summary>

<img src="assets/screens/lumina-dusk-dark.svg" width="100%">
<img src="assets/screens/lumina-dusk-light.svg" width="100%">

</details>

<details><summary><b>Oxblood</b></summary>

<img src="assets/screens/lumina-oxblood-dark.svg" width="100%">
<img src="assets/screens/lumina-oxblood-light.svg" width="100%">

</details>

<details><summary><b>Lagoon</b></summary>

<img src="assets/screens/lumina-lagoon-dark.svg" width="100%">
<img src="assets/screens/lumina-lagoon-light.svg" width="100%">

</details>

<details><summary><b>Ember</b></summary>

<img src="assets/screens/lumina-ember-dark.svg" width="100%">
<img src="assets/screens/lumina-ember-light.svg" width="100%">

</details>

<details><summary><b>Canopy</b></summary>

<img src="assets/screens/lumina-canopy-dark.svg" width="100%">
<img src="assets/screens/lumina-canopy-light.svg" width="100%">

</details>

<details><summary><b>Harbor</b></summary>

<img src="assets/screens/lumina-harbor-dark.svg" width="100%">
<img src="assets/screens/lumina-harbor-light.svg" width="100%">

</details>

<details><summary><b>Espresso</b></summary>

<img src="assets/screens/lumina-espresso-dark.svg" width="100%">
<img src="assets/screens/lumina-espresso-light.svg" width="100%">

</details>

<details><summary><b>Aurora</b></summary>

<img src="assets/screens/lumina-aurora-dark.svg" width="100%">
<img src="assets/screens/lumina-aurora-light.svg" width="100%">

</details>

<details><summary><b>Parchment</b></summary>

<img src="assets/screens/lumina-parchment-dark.svg" width="100%">
<img src="assets/screens/lumina-parchment-light.svg" width="100%">

</details>

<details><summary><b>Nebula</b></summary>

<img src="assets/screens/lumina-nebula-dark.svg" width="100%">
<img src="assets/screens/lumina-nebula-light.svg" width="100%">

</details>

<details><summary><b>Polaire</b></summary>

<img src="assets/screens/lumina-polaire-dark.svg" width="100%">
<img src="assets/screens/lumina-polaire-light.svg" width="100%">

</details>

<details><summary><b>Doppler</b></summary>

<img src="assets/screens/lumina-doppler-dark.svg" width="100%">
<img src="assets/screens/lumina-doppler-light.svg" width="100%">

</details>

<details><summary><b>Vitrail</b></summary>

<img src="assets/screens/lumina-vitrail-dark.svg" width="100%">
<img src="assets/screens/lumina-vitrail-light.svg" width="100%">

</details>
<!-- /flavors -->

## Install

### Emacs

Requires Emacs 27.1 or later. The package is `lumina-themes`.

**Emacs 30, `use-package` with `:vc`**:
```elisp
(use-package lumina-themes
  :vc (:url "https://github.com/RazikSF/lumina-themes" :lisp-dir "emacs")
  :config (load-theme 'lumina-rayleigh-dark t))
```

**Doom Emacs**, in `packages.el`:
```elisp
(package! lumina-themes
  :recipe (:host github :repo "RazikSF/lumina-themes"
           :files ("emacs/*.el" "emacs/themes/*.el")))
```
then in `config.el`:
```elisp
(setq doom-theme 'lumina-rayleigh-dark)
```

**straight.el**:
```elisp
(straight-use-package
 '(lumina-themes :type git :host github :repo "RazikSF/lumina-themes"
                 :files ("emacs/*.el" "emacs/themes/*.el")))
(load-theme 'lumina-rayleigh-dark t)
```

**elpaca**:
```elisp
(elpaca (lumina-themes :host github :repo "RazikSF/lumina-themes"
                       :files ("emacs/*.el" "emacs/themes/*.el")))
```

**By hand**: clone the repository, then
```elisp
(add-to-list 'load-path "/path/to/lumina-themes/emacs")
(add-to-list 'custom-theme-load-path "/path/to/lumina-themes/emacs/themes")
(load-theme 'lumina-rayleigh-dark t)
```

The themes are plain `deftheme` files with no dependencies. Each one sets
about 3,000 faces: the core interface, built-in modes and over 150
packages (org and org-modern, magit, vertico, corfu, company, consult,
marginalia, embark, treemacs, dirvish, lsp-mode, eglot, tree-sitter,
flycheck, flymake, meow, evil, vterm, mu4e, elfeed, markdown, web-mode,
doom-modeline, transient, which-key, avy and more). Faces of packages
you do not use are simply ignored.

**Commands** (after `(require 'lumina-themes)`):

| Command | Effect |
|---|---|
| `lumina-themes-select` | pick a Lumina theme with completion |
| `lumina-themes-toggle` | switch between the dark and light variant of the current flavor |
| `lumina-themes-load-random` | load a random Lumina theme (`C-u`: dark only, `C-u C-u`: light only) |
| `lumina-themes-reapply` | re-apply the options below after changing them |

**Options**, set before loading a theme:

```elisp
(setq lumina-themes-italic-comments    t)    ; italic comments (default)
(setq lumina-themes-italic-types       nil)  ; italic type names
(setq lumina-themes-bold-keywords      nil)  ; bold keywords
(setq lumina-themes-brighter-comments  nil)  ; comments at the docstring contrast
(setq lumina-themes-comment-bg         nil)  ; tinted background behind comments
(setq lumina-themes-padded-modeline    nil)  ; t, or a padding width in pixels
```

### Neovim

Requires Neovim 0.8 or later with true colors (`termguicolors`, on by
default since Neovim 0.10 in terminals that support it). The
colorschemes are written in Lua; Vim is not supported.

**lazy.nvim**:
```lua
{
  "RazikSF/lumina-themes",
  lazy = false,
  priority = 1000,
  config = function()
    vim.cmd.colorscheme("lumina-rayleigh-dark")
  end,
}
```

**vim-plug**: `Plug 'RazikSF/lumina-themes'`, then
`colorscheme lumina-rayleigh-dark`.

`:colorscheme lumina` picks the flavor named by `vim.g.lumina_flavor`
(Rayleigh when it is unset), dark or light after `background`.

Each colorscheme sets about 1,700 highlight groups: the interface,
tree-sitter captures, LSP semantic tokens, diagnostics, the terminal
colors and some 40 plugins (telescope, fzf-lua, snacks, nvim-tree,
neo-tree, oil, nvim-cmp, blink.cmp, gitsigns, neogit, diffview, flash,
leap, noice, which-key, trouble, lazy, mason, dap-ui, neotest,
render-markdown, mini, bufferline, aerial and more). A lualine theme of
the same name ships with each one:

```lua
require("lualine").setup({ options = { theme = "lumina-rayleigh-dark" } })
```

### VS Code

Install **Lumina Themes** from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=RazikSF.lumina-themes)
(VS Code) or from [Open VSX](https://open-vsx.org/extension/RazikSF/lumina-themes)
(VSCodium, Cursor and other editors built on VS Code): search for
*Lumina Themes* in the Extensions view, or run

```sh
code --install-extension RazikSF.lumina-themes
```

Then open the theme picker (`Ctrl+K Ctrl+T`, `Cmd+K Cmd+T` on macOS) and
choose a Lumina flavor.

### WezTerm

```lua
config.color_scheme_dirs = { "/path/to/lumina-themes/wezterm" }
config.color_scheme = "lumina-rayleigh-dark"
```

### Terminals and other tools: base24

The `base24/` files are standard [tinted-theming](https://github.com/tinted-theming/home)
schemes. Use them with [tinty](https://github.com/tinted-theming/tinty) or
any tinted-theming template to color your terminal, `bat`, `fzf`, `btop`
and the rest of your tools.

## Names

`lumina-<flavor>-<dark|light>`, for example `lumina-rayleigh-dark` or
`lumina-aurora-light`, in every editor. The high-contrast pair is
`lumina-vitrail-dark` and `lumina-vitrail-light`: text above 16:1,
comments above 6:1, and every code color at 7:1 or more (WCAG AAA).

## Contributing

The theme files are generated: please do not edit them by hand. Open an
issue for a color that lands wrong, an unreadable surface or a missing
package; name the face or highlight group and attach a screenshot.

## License

[MIT](LICENSE).
