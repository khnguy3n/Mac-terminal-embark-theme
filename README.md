# Embark for Terminal.app

A dark, pastel color theme for the native macOS Terminal, inspired by [Embark](https://embark-theme.github.io/).

## Screenshot
![Embark theme preview](assets/terminal.png)

## Getting Started

1. Download [Embark.terminal](./Embark.terminal) or clone this repository.
2. Open Terminal and navigate to **Terminal → Settings → Profiles**.
3. Open the action menu beneath the profiles list and select **Import**.
4. Select `Embark.terminal`.
5. Select the **Embark** profile and click **Default** to use it for new terminal windows.

Alternatively, import the profile from the command line:

```sh
open -a Terminal ./Embark.terminal
```

No additional packages or dependencies are required.

## Color Palette

The profile includes all 16 ANSI colors, along with foreground, background, cursor and selection colors.

| Color | Normal | Bright |
| --- | --- | --- |
| Black | `#100E23` | `#585273` |
| Red | `#F48FB1` | `#F02E6E` |
| Green | `#A1EFD3` | `#7FE9C3` |
| Yellow | `#FFE6B3` | `#F2B482` |
| Blue | `#91DDFF` | `#78A8FF` |
| Magenta | `#D4BFFF` | `#7676FF` |
| Cyan | `#ABF8F7` | `#63F2F1` |
| White | `#CBE3E7` | `#FFFFFF` |

| Profile setting | Hex |
| --- | --- |
| Background | `#1E1C31` |
| Foreground | `#CBE3E7` |
| Bold text | `#CBE3E7` |
| Cursor | `#A1EFD3` |
| Selection | `#3E3859` |

## Related Themes

- [Embark for iTerm2](https://github.com/embark-theme/iterm)

## Credits

Based on the [Embark color palette](https://embark-theme.github.io/#palette). All credit for the original theme goes to the Embark contributors.

This is an unofficial Terminal.app adaptation. Its ANSI color assignments differ from the iTerm2 port. The profile's property list and stored color values have been inspected, but importing it on macOS has not been tested.
