# OU Themes

GTK3 / XFCE themes, icon sets, window borders and matching wallpapers for
**OU Linux (Orang Utan Linux)**.

## Themes

| Archive | Theme | Look |
|---|---|---|
| `ou-utopia.tar.gz` | OU-Utopia | Bright utopian forest-city, orange/amber accents |
| `canopy-city.tar.gz` | Canopy-City | Dark green forest-city |
| `canopy-city-blue.tar.gz` | Canopy-City-Blue | Dark blue forest-city |

## Install

Extract the archive, then run the installers from inside the extracted folder:

```sh
tar -xzf ou-utopia.tar.gz
cd ou-utopia
./install.sh          # as your normal user, inside the XFCE session
sudo ./install-login.sh   # LightDM GTK greeter
```

The same applies to the Canopy City archives. `install-login.sh` accepts a screen
shape argument (`16x9`, `16x10`, `4x3`, `5x4`) if the login badge is misplaced.

The themes install GTK, icon and xfwm4 variants plus desktop and login wallpapers.
Choose them in **OU Setting → Theme**, which applies all of them together (GTK,
icons, window decorations and theme-provided wallpapers).

## Notes

- `ou-utopia.tar.gz` includes the dark desktop right-click menu with white text;
  the other archives use their original menu styling.
- GTK4/libadwaita and Qt applications are not styled. Icons not drawn by a theme
  come from a fallback icon set.
- The wallpaper images are AI-generated; confirm the intended license before
  public redistribution.
