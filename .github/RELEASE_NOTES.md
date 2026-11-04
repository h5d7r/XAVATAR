XAVATAR v1.2.0 refreshes the web interface, adds square and circular avatar shape selection before creating or installing, and streamlines system and browser notifications on port **4002**.

### New in v1.2.0

- **Square or circular avatars:** choose **Square** or **Circle** before creating an avatar package, creating & installing, or installing directly (including when installing saved packages from the Library). Both the PNG files (`avatar.png`, `picture.png`) and all 8 mipmapped DXT5 `.dds` textures (`avatar64.dds` through `avatar440.dds`) are generated with smooth circular alpha masking when **Circle** is selected.
- **Refreshed web UI:** updated dark theme, streamlined text across all 11 languages, and live square/circle crop & preview indicators.
- **Improved notifications:** startup notifications now report `XAVATAR v1.2.0 Listening on <PS4-IP>:4002` directly, and web interface notifications use a clean floating toast pill.

### Downloads

- **XAVATAR.elf** — run the studio directly.
- **XAVATAR-installer.elf** — install `/data/payloads/XAVATAR.elf`, back up an existing version, and start the studio.
- **SHA256SUMS.txt** — download checksums.

Send one ELF to a compatible PS4 payload loader, then open `http://YOUR-PS4-IP:4002` from a device on the same network. No frontend-file transfer is required. Sign out and back in after installing an avatar to refresh it. Use **Stop service** to close port 4002.

### Validation

Native payload and installer builds pass. Local checks cover square and circular avatar generation and library installation, the image-link flow, avatar notification export, the automatic GitHub update check, library upload/download/deletion, package validation, filename collisions, installed-profile preservation, PS4 language mapping and fallbacks, and all 11 languages on desktop and mobile. Physical PS4 verification is still required for firmware/loader behavior, outbound link fetching over HTTPS on the console, actual notification icon rendering, and visible avatar refresh.
