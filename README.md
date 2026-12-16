# NasheWorld — web

Página pública de **NasheWorld** (mundos, Creador y descarga), pensada para
publicarse con **GitHub Pages** (origen: raíz de este repo, rama `main`).

- `index.html` — la web completa en un solo fichero (CSS/JS inline, sin
  dependencias externas).
- `preview.png` — captura del juego para el hero.
- `worlds/*.nash` — mundos para descargar desde la página (baseplate, test,
  test-obby).
- `NasheWorld.exe` — cliente para Windows (botón de descarga).

## Notas

- En GitHub Pages (hosting estático) no hay API propia: la lista usa los
  mundos de ejemplo y el botón **Jugar** abre `nasheworld://play?name=…`
  (el runner descarga desde el `base_url` de su `web.ini` o carga el
  `.nash` local). Con tu servidor Python (`server_ejemplo.py`) la misma
  página usa `/api/worlds` y el flujo por token `POST /api/join`.
- El juego completo está en C++ (VS2022); este repo es solo la web.
