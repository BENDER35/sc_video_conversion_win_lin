# v1.0.0 — sc_video_conversion_win_lin

Primera versión pública del instalador de programas de conversión de vídeo recomendados para Windows y Linux.

## Incluye

- `install_video_conversion.sh`: instalador interactivo para Linux (apt/dnf/pacman/zypper + Flatpak + enlaces oficiales).
- `install_video_conversion.ps1`: instalador interactivo para Windows (winget + enlaces oficiales).
- Documentación en español, inglés y asturiano (README + guía didáctica).
- Espejo automático bidireccional GitHub ⇄ GitLab sin force-push y con protección contra bucles.
- Pruebas automatizadas para Linux (`bash`) y Windows (`pwsh`).
- Zip con el proyecto completo y el script de Windows también como archivo independiente en los assets.

## Uso rápido

```bash
./install_video_conversion.sh --list --lang es
./install_video_conversion.sh --dry-run --install handbrake,ffmpeg --lang es
```

```powershell
.\install_video_conversion.ps1 -List -Lang es
.\install_video_conversion.ps1 -All -DryRun -Yes -Lang es
```

## Seguridad y legalidad

Solo fuentes oficiales: repositorios de la distro, Flathub, tiendas oficiales y sitios de proyectos libres. No se incluyen cracks, claves ni instaladores modificados. El modo simulación permite revisar el plan antes de instalar.

## Requisitos de los secretos del espejo

- GitHub → GitLab: secreto de repositorio `GITLAB_TOKEN` con `write_repository`.
- GitLab → GitHub: variable de CI/CD `GH_TOKEN` con ámbito `repo`.

## Verificación

Las pruebas de PowerShell se ejecutaron con `pwsh` en modo `-DryRun`, validando catálogo, idiomas, planes de instalación y códigos de salida. El espejo se verificó comparando los SHA de ramas y etiquetas en ambos extremos.
