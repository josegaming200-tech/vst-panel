# VST Panel: interfaz de plugins VST 2.x en un panel de OBS

Version modificada de obs-vst (OBS Studio, GPL-2.0 o posterior). Agrega el filtro
"VST 2.x en panel", que convive con el VST 2.x original de OBS.
Requiere OBS 31.1.1 o superior. Windows x64 y macOS (Intel y Apple Silicon).

## Compilar con GitHub (no hace falta instalar Visual Studio ni Xcode)
1. Crea una cuenta en github.com e instala GitHub Desktop.
2. En GitHub Desktop: File > New repository, nombre `vst-panel`.
3. Copia TODO el contenido de este zip dentro de esa carpeta, incluida `.github`
   (esta oculta; en Mac se ve con Cmd+Shift+punto).
4. "Commit to main" y luego "Publish repository".
5. En la web del repositorio, abre la pestana Actions y espera a que termine.
6. Entra a la ejecucion y descarga, en "Artifacts", el de windows-x64 y el de macos.
   Si algo sale en rojo, copia el texto del error y pasamelo.

## Instalar (con OBS cerrado)
- Windows: descomprime y copia la carpeta `vst-panel` en
  `C:\ProgramData\obs-studio\plugins\`
- macOS: copia `vst-panel.plugin` (o ejecuta el .pkg) en
  `~/Library/Application Support/obs-studio/plugins/`
  Si macOS lo bloquea por no estar firmado, en Terminal:
  `xattr -dr com.apple.quarantine ~/Library/Application\ Support/obs-studio/plugins/vst-panel.plugin`

## Usar
1. Fuente de audio > Filtros > + > "VST 2.x en panel".
2. Elige el plugin. Su interfaz aparece en un panel flotante.
3. Arrastralo para acoplarlo, igual que Escenas o el Mezclador.
4. Si lo cierras con la X, vuelve a mostrarlo desde el menu Paneles (Docks).

## Que probar
- Mover controles y confirmar que cambia el sonido.
- Acoplar y desacoplar el panel varias veces.
- Reiniciar OBS: debe volver el panel con sus ajustes.
- Quitar el filtro: el panel debe desaparecer.
- Cambiar de coleccion de escenas y cerrar OBS sin errores.
