# patri-basket-app

Gincana de baloncesto para regalar un vale por un partido: quiz, carrera de plataformas, tanda de tiros y pabellón final con el ticket y un GIF de la jugadora bailando.

Es una web estática (HTML + three.js desde jsDelivr), pensada para el móvil.

- `index.html`: toda la app.
- `assets/patri.json`: jugadora 3D (GLB en base64) con 8 peinados.
- `assets/player.json`: modelo de los defensores.
- `assets/CREDITOS.txt`: origen y licencias de modelos, librerías y fuentes.

Para publicarla con GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
Para probarla en local hace falta un servidor (por ejemplo `python3 -m http.server`), no basta con abrir el archivo.
