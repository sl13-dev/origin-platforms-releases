# Origin Platforms — builds e instaladores

Aquí solo se compilan y guardan los instaladores de **Origin Platforms**
(Linux y Windows). El **código fuente está en el repositorio privado**
[`sl13-dev/origin-platforms`](https://github.com/sl13-dev/origin-platforms):
este repositorio es público pero no contiene el código.

## Compilar

El flujo `.github/workflows/build.yml` se lanza a mano (`workflow_dispatch`) con
el hash completo de un commit del repositorio privado:

```bash
gh workflow run build.yml --repo sl13-dev/origin-platforms-releases \
  -f commit=<hash-completo>
```

Descarga ese commit con una *deploy key* de solo lectura (`SOURCE_DEPLOY_KEY`),
compila la app en Linux x64, Linux ARM64 y Windows x64, y deja los instaladores
en un *draft release* `build-<run id>` (y como artefactos de la ejecución).

Los instaladores generados son `.deb`/`.AppImage` en Linux y `*-setup.exe`
(NSIS) en Windows.
