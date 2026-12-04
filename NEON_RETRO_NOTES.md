# Neon Retro development patch

Based on PE5PVB TEF6686_ESP32 v2.20.12.

## Neon Retro theme (theme index 17)

- Adds a selectable phosphor-green-on-black theme; the original 17 themes are retained.
- Uses a dedicated 280 x 50 PS sprite, leaving the original PS sprite dimensions and drawing path intact for other themes.
- Draws the station name centered with the currently selected FREQFONT family. The display refreshes on station-name changes and RDS lock/dropout changes; long PS is used when enabled.
- Centers the main FM/OIRT and AM frequency in the existing frequency sprite for this theme only.
- Moves the existing Stereo and RDS bitmap indicators to opposite sides of the top line.
- Hides PI/ID/PS/RT/PTY labels and the main-screen PI value in Neon Retro; PI and RDS details remain available in the advanced/statistics views and in the underlying receiver data.
- Reuses the existing signal-strength segment meter, centers it, and suppresses the numeric signal readout in Neon Retro.
- Keeps the battery and tuning-mode indicators on their existing drawing paths.
- Pins PlatformIO Espressif32 to 6.6.0, as used in the prior build workaround.

## Important limitations / validation

- This is a **development source package**, not a ready-to-flash firmware.
- No PlatformIO compiler is installed in this environment, so a firmware build has not been run here.
- No physical TEF6686 receiver test has been performed. Verify the GitHub Actions build before flashing; do not mix its binaries with support files from a different firmware package.
- The green palette is defined in `doTheme()`; this patch does not add a separate RGB color-picker setting for the Neon Retro palette.
- Sensitivity controls are intentionally unchanged.
