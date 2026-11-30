# GB Estúdio

https://rochaslara.github.io/GB-estudio/

Three tools on one page, switched from the top bar:

- **Colchetes**: animated words framed by brackets, exported as GIF, video or PNG
- **Imagem**: a bracket window that cuts between details of a photo, opens to show the whole picture and closes again; exported as GIF, video or PNG, with the photo or with the window transparent (to put a photo behind it in Google Slides)
- **Chart Atelier**: charts in the deck's visual language (columns, capsules, pills, donut, pie, gauge, line, big number), exported as PNG

`index.html` is the finished page, served by GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).

Shortcuts: Alt + 1–3 switches tools; `#colchetes`, `#graficos` and `#imagem` link straight to one.

## Editing

Each tool's source lives in `src/` (`colchetes.html`, `graficos.html`, `imagem.html`, plus `shell.html` for the top bar). After changing one, run `python3 build.py` to regenerate `index.html`.
