---
version: alpha
name: Computer MCP
description: Your computer as a compact machine whose screen lights amber when a chat works on it, on a violet field. Ivory, ink, violet and amber.
colors:
  primary: "#17161F"
  secondary: "#5F5B70"
  tertiary: "#5A4BF5"
  tertiary-dark: "#8B80FF"
  on-tertiary: "#FFFFFF"
  on-tertiary-dark: "#121019"
  tertiary-hover: "#4A3BE0"
  signal: "#FFB347"
  signal-dark: "#FFC266"
  on-signal: "#17161F"
  neutral: "#F4EFE3"
  surface: "#FBF8F1"
  surface-raised: "#FFFFFF"
  on-surface: "#17161F"
  on-surface-muted: "#5F5B70"
  line: "#E7E1D3"
  surface-dark: "#121019"
  surface-raised-dark: "#1C1A26"
  on-surface-dark: "#F4EFE3"
  on-surface-muted-dark: "#A9A4BA"
  line-dark: "#2C2938"
  accent-text: "#5A4BF5"
  accent-text-dark: "#8B80FF"
  computer-case: "#F4EFE3"
  computer-case-dark: "#E9E2D2"
  computer-edge: "#DDD5C3"
  computer-edge-dark: "#BFB6A3"
  computer-chin: "#E3DAC6"
  computer-chin-dark: "#CFC5B0"
  link-rail: "#E6E2FF"
  link-rail-dark: "#2A2547"
  success: "#1A7A43"
  success-dark: "#5FD08A"
  danger: "#B42318"
  danger-dark: "#FF8A8A"
  caution: "#FFCC00"
  focus: "#5A4BF5"
  focus-dark: "#8B80FF"
typography:
  headline-display:
    fontFamily: Inter
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.07
    letterSpacing: -0.005em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.125
    letterSpacing: 0.004em
  headline-sm:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.004em
  headline-zh:
    fontFamily: PingFang SC
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.14
    letterSpacing: 0em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.011em
  body-md:
    fontFamily: Inter
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.53
    letterSpacing: -0.011em
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.006em
  label-lg:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.01em
  label-md:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6
  social-preview-title:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: 600
    lineHeight: 80px
    fontVariation: "'opsz' 32"
  social-preview-owner:
    fontFamily: Inter
    fontSize: 26px
    fontWeight: 600
    lineHeight: 34px
    fontVariation: "'opsz' 28"
  social-preview-body:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: 400
    lineHeight: 42px
    fontVariation: "'opsz' 32"
  terminal:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
rounded:
  none: 0px
  sm: 6px
  md: 12px
  lg: 20px
  xl: 28px
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  section: 112px
  content-max: 1180px
  gutter: 24px
  link-width: 40px
  terminal-padding: 20px
  terminal-title-bar: 36px
  terminal-min-width: 560px
  hairline: 1px
components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  page-caption:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
  page-metadata:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.secondary}"
  page-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-surface-dark}"
  page-dark-caption:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-surface-muted-dark}"
  accent-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.accent-text}"
    typography: "{typography.label-md}"
  accent-text-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.accent-text-dark}"
    typography: "{typography.label-md}"
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 14px
  button-primary-hover:
    backgroundColor: "{colors.tertiary-hover}"
    textColor: "{colors.on-tertiary}"
  button-primary-dark:
    backgroundColor: "{colors.tertiary-dark}"
    textColor: "{colors.on-tertiary-dark}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 14px
  button-secondary:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 14px
  button-secondary-dark:
    backgroundColor: "{colors.surface-raised-dark}"
    textColor: "{colors.on-surface-dark}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.md}"
    padding: 14px
  chat-card:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 18px
  chat-card-dark:
    backgroundColor: "{colors.surface-raised-dark}"
    textColor: "{colors.on-surface-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 18px
  chat-request:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.on-signal}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 10px
  chat-request-dark:
    backgroundColor: "{colors.signal-dark}"
    textColor: "{colors.on-signal}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 10px
  computer-case:
    backgroundColor: "{colors.computer-case}"
  computer-case-dark:
    backgroundColor: "{colors.computer-case-dark}"
  computer-edge:
    backgroundColor: "{colors.computer-edge}"
    width: 1.5px
  computer-edge-dark:
    backgroundColor: "{colors.computer-edge-dark}"
    width: 1.5px
  computer-chin:
    backgroundColor: "{colors.computer-chin}"
  computer-chin-dark:
    backgroundColor: "{colors.computer-chin-dark}"
  computer-screen:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.on-signal}"
    typography: "{typography.code-md}"
  computer-screen-dark:
    backgroundColor: "{colors.signal-dark}"
    textColor: "{colors.on-signal}"
    typography: "{typography.code-md}"
  link-rail:
    backgroundColor: "{colors.link-rail}"
    width: "{spacing.link-width}"
  link-rail-dark:
    backgroundColor: "{colors.link-rail-dark}"
    width: "{spacing.link-width}"
  link-active:
    backgroundColor: "{colors.signal}"
    width: 6px
  packet:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 6px
  packet-dark:
    backgroundColor: "{colors.surface-raised-dark}"
    textColor: "{colors.on-surface-dark}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 6px
  status-success:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.success}"
    typography: "{typography.code-md}"
  status-success-dark:
    backgroundColor: "{colors.surface-raised-dark}"
    textColor: "{colors.success-dark}"
    typography: "{typography.code-md}"
  status-removed:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.danger}"
    typography: "{typography.code-md}"
  status-removed-dark:
    backgroundColor: "{colors.surface-raised-dark}"
    textColor: "{colors.danger-dark}"
    typography: "{typography.code-md}"
  badge-caution:
    backgroundColor: "{colors.caution}"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 4px
  chip:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 6px
  code-block:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    typography: "{typography.code-md}"
    rounded: "{rounded.md}"
    padding: 16px
  divider:
    backgroundColor: "{colors.line}"
    height: 1px
  divider-dark:
    backgroundColor: "{colors.line-dark}"
    height: 1px
  focus-ring:
    backgroundColor: "{colors.focus}"
    width: 2px
  focus-ring-dark:
    backgroundColor: "{colors.focus-dark}"
    width: 2px
  social-preview:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.social-preview-title}"
    size: 288px
    padding: 80px
  social-preview-owner:
    textColor: "{colors.accent-text}"
    typography: "{typography.social-preview-owner}"
  social-preview-about:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.social-preview-body}"
  social-preview-gap:
    width: 64px
    height: 16px
  profile-header:
    size: 128px
  profile-member-header:
    size: 64px
  profile-row:
    size: 40px
  profile-member-row:
    size: 28px
  terminal:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.terminal}"
    rounded: "{rounded.md}"
    padding: "{spacing.terminal-padding}"
    width: "{spacing.terminal-min-width}"
  terminal-dark:
    backgroundColor: "{colors.surface-raised-dark}"
    textColor: "{colors.on-surface-muted-dark}"
  terminal-frame:
    backgroundColor: "{colors.line}"
    size: "{spacing.hairline}"
  terminal-frame-dark:
    backgroundColor: "{colors.line-dark}"
  terminal-title-bar:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface-muted}"
    height: "{spacing.terminal-title-bar}"
  terminal-title-bar-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-surface-muted-dark}"
  terminal-prompt:
    textColor: "{colors.tertiary}"
  terminal-prompt-dark:
    textColor: "{colors.tertiary-dark}"
  terminal-command:
    textColor: "{colors.on-surface}"
  terminal-command-dark:
    textColor: "{colors.on-surface-dark}"
---

# Computer MCP

## Overview

Computer MCP lets the chat people already use reach their own computers. ChatGPT can read and write
code and run commands there, use local CLI tools, MCP servers, Skills and Computer Use, and hand
work to Codex, Claude Code or Cursor when that helps. Each computer decides what it allows.

The visual system draws that model directly. The computer is the **compact machine** of the App icon
— an ivory case, a recessed chin and a screen. The chat is a separate card, and one **secure link**
runs from its request into the computer; calls travel along the link as small packets. Everything
that belongs to the active path — the request, the link and the screen it lights — is amber. Each
member repository shows the same computer with its own glyph on the screen. Violet is the field the
computer stands on and the color of actions: buttons and links.

The look is warm, tactile and exact: ivory and ink with one violet field and one amber light,
crisp offset shadows, plain system type. It
should feel like a well-made tool that runs on your own machine, not a cloud service. Audience:
developers and people who want ChatGPT to code and operate their computer for them. Tone: direct,
concrete, unhurried. Density: generous on marketing surfaces, compact in reference material.

This file owns visual tokens and rules for every public surface: the App icon, component icons,
README logos, social previews, the organization profile and the website. Product meaning, the
tagline and voice belong to the App's Product Identity document. The App's own interface follows
the system appearance and Apple's Human Interface Guidelines; the brand appears only in its icon and
About window.

## Colors

- **Ink (#17161F):** text, the glyph on the computer's screen and code surfaces. Never pure black.
- **Slate (#5F5B70):** secondary text, captions and metadata.
- **Violet (#5A4BF5; #8B80FF on dark):** actions and navigation — primary buttons, links and the
  App icon's field. Labels on violet are white (#121019 on the dark-mode violet). Hover darkens the
  fill to **#4A3BE0**.
- **Amber (#FFB347; #FFC266 on dark):** the active path — the chat request, the active link and the
  screen it lights — plus the App icon's screen. Labels on amber are ink; amber is never used as
  text on light surfaces.
- **Ivory (#F4EFE3):** chips, the computer's case (**#DDD5C3** edge, **#E3DAC6** chin; **#E9E2D2**,
  **#BFB6A3** and **#CFC5B0** on dark) and text on code surfaces.
- **Product colors:** each component icon takes the main color of the product it serves, as listed
  in the [Icon Family](#icon-family); these colors appear only in those icons.
- **Link rail (#E6E2FF; #2A2547 on dark):** the band under the active link.
- **Surfaces:** page **#FBF8F1** and raised **#FFFFFF** in light mode; **#121019** and **#1C1A26**
  in dark mode, with lines **#E7E1D3** and **#2C2938**.
- **Status:** success **#1A7A43** (**#5FD08A** on dark), removals **#B42318** (**#FF8A8A** on dark),
  caution **#FFCC00** with ink text for actions that need confirmation — a badge only, distinct
  from the amber of the active path.
- **Focus (#5A4BF5; #8B80FF on dark):** keyboard focus rings only; never decorative.

Every surface exists in light and dark and follows the viewer's system appearance. Text pairs meet
WCAG AA in both modes.

## Typography

Interface text uses the platform's system typeface, the way Apple's own pages do: **SF Pro** for
Latin text, **PingFang SC** for Chinese and **SF Mono** for code on Apple devices, through the
system font stack on the web. Headlines are semibold with slightly tight tracking; labels, buttons
and navigation are set in the same sans in sentence case. Monospace is reserved for real code: tool
names, paths, commands and output.

Apple's font license does not cover brand artwork, so text rendered into images — social previews
and terminal demos — uses the open fonts bundled in `.github/design/fonts/` with their licenses:
**Inter** (OFL) for Latin and **JetBrains Mono** (OFL) for code. The Latin and code tokens above
carry these artwork faces and web text maps them to the system stack; `headline-zh` is the web's
Chinese headline in PingFang SC.

## Layout

A 12-column grid capped at 1180px with 24px gutters; marketing sections are separated by 112px and
spacing follows a 4px unit. Reference pages use a single 720px reading column.

- **Hero:** copy on the left; on the right, the chat card sits high and the computer sits low, with
  the link leaving the request, bending once and entering the top of the computer. Packets sit on
  the vertical run of the link.
- **README first screen:** centered, in order: the repository's logo from `.github/assets/logo/`
  in light and dark, its name, its accepted sentence, its badges and a navigation row, using the
  organization presentation toolchain.
- **Terminal demo:** a CLI's Quick look is a recorded session on a card in the surface color, with a
  neutral title bar carrying the session's title, a hairline frame and 12px corners; prompts in
  violet, commands in ink and output in muted ink, set in JetBrains Mono, rendered in light and dark
  by the organization presentation toolchain from the terminal components.
- **Social preview (1280 × 640):** the icon on the left at the social-preview size, then the
  owner, the title and the repository's complete About sentence, rendered by the
  organization presentation toolchain from the social-preview components and `profile/catalog.json`.
- **Organization profile:** generated from `profile/catalog.json` with the profile components:
  the umbrella mark, the promise and a secondary line, navigation, and the repositories by the
  reader's job.
- **Website:** compact sticky navigation with the App icon, product name, core links, language
  switch and download action; the hero; three highlights that lead to the sections on worktrees,
  the sandbox and permissions; a project with its worktrees; the sandbox boundary on an ink band,
  showing what programs can write, read and not reach, network access through the egress proxy,
  and Full access beside it; Privacy & Security with a permission request; one chat connected to
  two computers; a dated, sourced comparison with related products;
  three setup steps with a first tool call; FAQ, closing line and organization footer. The
  homepage is Chinese by default with a complete English version.

## Elevation & Depth

Depth comes from **crisp shadows and layering**, not blur. Cards cast a short shadow (`0 1px 0
rgba(0,0,0,.05), 0 22px 40px -14px rgba(10,16,30,.30)`) and the computer casts a drop shadow
following its outline (`0 18px 26px rgba(10,16,30,.22)`; `0 22px 30px rgba(0,0,0,.55)` on dark); its
chin sits one layer behind its case. The link runs on the page plane, beneath cards and the
computer. In dark mode, shadows deepen (`0 24px 48px -16px rgba(0,0,0,.6)`) and raised surfaces add
a 1px line border.

## Shapes

Cards use a 20px radius; buttons 12px; chips 6px; packets are fully rounded. The link is a
straight band with round caps that bends at most once. The computer is drawn from the App icon's own
layers with continuous corners; component icons take the framework generator's slab geometry.

## Icon Family

- **Component icon** — Shared Workflows uses a violet slab with a cycle glyph,
  generated from the `icons` entry in [Iconography](#iconography).
- **App icon** — Computer MCP uses an original compact computer in ivory glass
  with an amber screen and a recessed chin. The `app_icons` entry supplies the
  violet field and design grid. The generator produces an Icon Composer
  document and a legacy `AppIcon.icns`.
- **Mark and distribution** — The website and Homebrew tap use the App icon,
  which also serves as the organization mark and avatar.
- **Brand artwork** — Do not use SF Symbols or SF Pro.

## Iconography

The `apple-app-icon-design` generator reads the `app_icons` entry for Computer
MCP. The original layers in `.github/design/icons/computer-mcp/layers/` draw
the recessed chin, amber screen light and ivory glass case on the design grid.
The four groups keep the grid and the three materials separate. The grid
extends to the outline, leaving 0.7% outside the shape, and its hairlines fade
below 32 px. The chin and case sit over the white grid and share the same
ivory lightness, with depth separating them.

Component icons are generated from the `icons` entries with the `apple-framework-icon-design`
generator; their palette lint is clean. Glyphs are layered: each part has its own color, and parts
marked `surface` lie only on the glyph's top. The face texture is the App's design grid redrawn in
face units.

```json
{
  "app_icons": {
    "computer-mcp": {
      "background": "#5A4BF5",
      "gradient": true,
      "groups": [
        {
          "name": "Grid",
          "layers": [
            {
              "source": ".github/design/icons/computer-mcp/layers/grid.svg",
              "name": "grid",
              "fill": {
                "solid": "#FFFFFF"
              },
              "opacity": 0.2
            }
          ],
          "shadow": {
            "kind": "none",
            "opacity": 0
          },
          "specular": false
        },
        {
          "name": "Base",
          "layers": [
            {
              "source": ".github/design/icons/computer-mcp/layers/crt-base.svg",
              "name": "crt-base",
              "fill": {
                "automatic-gradient": "#D8CDB0A6"
              }
            }
          ],
          "shadow": {
            "kind": "neutral",
            "opacity": 0.4
          },
          "translucency": {
            "enabled": true,
            "value": 0.35
          },
          "blur-material": 0.5,
          "refractivity": {
            "enabled": true,
            "strength": 0.6,
            "depth": 0
          }
        },
        {
          "name": "Light",
          "layers": [
            {
              "source": ".github/design/icons/computer-mcp/layers/crt-light.svg",
              "name": "crt-light",
              "fill": {
                "automatic-gradient": "#FFB347"
              }
            }
          ],
          "shadow": {
            "kind": "layer-color",
            "opacity": 0.5
          },
          "translucency": {
            "enabled": true,
            "value": 0.1
          }
        },
        {
          "name": "Computer",
          "layers": [
            {
              "source": ".github/design/icons/computer-mcp/layers/crt-body.svg",
              "name": "crt-body",
              "fill": {
                "automatic-gradient": "#F6EEDBA6"
              }
            }
          ],
          "shadow": {
            "kind": "neutral",
            "opacity": 0.5
          },
          "translucency": {
            "enabled": true,
            "value": 0.35
          },
          "blur-material": 0.5,
          "refractivity": {
            "enabled": true,
            "strength": 0.6,
            "depth": 0
          }
        }
      ],
      "styles": {
        "liquid-glass": {
          "design_generation": 27
        }
      }
    }
  },
  "icons": {
    "github-workflows": {
      "hue": 275,
      "bands": 3,
      "glyph_rotation": -45,
      "texture": {
        "d": "M0 -0.6 V0.6 M-0.6 0 H0.6 M-0.25 -0.25 V0.25 M-0.25 -0.25 H0.25 M0.25 -0.25 V0.25 M-0.25 0.25 H0.25 M0.25 0.25 V0.452 Q0.25 0.47 0.268 0.47 H0.31 Q0.47 0.47 0.47 0.31 V0.25 Z M0.25 -0.25 V-0.452 Q0.25 -0.47 0.268 -0.47 H0.31 Q0.47 -0.47 0.47 -0.31 V-0.25 Z M-0.25 0.25 V0.452 Q-0.25 0.47 -0.268 0.47 H-0.31 Q-0.47 0.47 -0.47 0.31 V0.25 Z M-0.25 -0.25 V-0.452 Q-0.25 -0.47 -0.268 -0.47 H-0.31 Q-0.47 -0.47 -0.47 -0.31 V-0.25 Z",
        "width": 0.009
      },
      "texture_opacity": 0.16,
      "glyph": "cycle",
      "glyph_scale": 0.34,
      "face_colors": [
        "oklch(0.66 0.17 282)",
        "oklch(0.53 0.23 276)"
      ],
      "band_colors": [
        "oklch(0.47 0.23 276)",
        "oklch(0.41 0.21 277)",
        "oklch(0.35 0.18 278)"
      ],
      "glyph_color": "#FFFFFF",
      "glyph_side": "oklch(0.82 0.06 280)"
    }
  }
}
```

## Components

- **Primary button:** violet fill, white label in the interface sans, 12px radius.
- **Secondary button:** raised surface with a 1px line border.
- **Chat card:** raised surface, 20px radius, a title row naming the chat, and the request as an
  amber bubble with ink text.
- **Computer:** the App icon's machine drawn flat — ivory case with a hairline edge, recessed chin,
  amber screen carrying the work in progress, such as a command and its result. Capability
  chips beside the composition name Files, Shell, CLI, MCP, Skills and Computer Use.
- **Link and packets:** a link-rail band with a 6px amber line; packets are raised pills naming
  the tool, such as `file.write`.
- **Status:** green for success, red for removals, caution badge for actions awaiting confirmation.
- **Chip and code block:** ivory chip with a sans label; ink code block with ivory text and an
  amber prompt.

## Do's and Don'ts

- Do keep amber for the active path and violet for actions and links; never set amber text on a
  light surface.
- Do show both the chat and the computer whenever the link appears.
- Do draw the computer from the App icon's layers; never redraw or restyle it per surface.
- Do render every image text with the bundled OFL fonts, in both light and dark.
- Don't use gradients on cards or the computer, or rotate them.
- Don't draw clouds, globes or padlocks for the connection; the link carries it.
- Don't put text inside the App icon.

## Responsive

Breakpoints are 900px, 600px and 370px. Below 900px the hero stacks copy above the illustration, the
link becomes vertical and the computer scales down with the column. Below 600px the display size
drops to 52px (Chinese 44px); side margins are 24px, and 16px below
370px. Touch targets stay at least 44px. Controls keep visible focus, meaningful selected states,
keyboard operation and reduced-motion support.

## Iteration Guide

Change tokens here first. Regenerate icons with their generators and the organization profile and
each repository's social preview with the organization presentation toolchain, then deliver the
consumed copies through each repository's own pull request and record them in the icon's
`provenance.json`. A new component gets its own Iconography entry: a slab in the colors of the
product it serves, with a glyph that follows that product's mark. Check the App icon in every macOS
rendition, including Clear and Tinted, before delivery. The repository README lists the commands.
