# Anime X

App de Equis para anotar animes vistos y recibir recomendaciones según sus gustos.

- **Para ti**: recomendaciones con % y motivo, botón «🔀 Cambiar» para traer otro conjunto de recomendados y botón «Sorpréndeme».
- **Mi lista**: vistos / viendo / quiero ver / 👎 no me gustó, progreso por capítulo y calificación con estrellas. Lo que marcas «No me gustó» deja de recomendarse (también en «Sorpréndeme») y baja esos géneros en tus gustos.
- **Buscar**: lupa para buscar por nombre en el catálogo y en la base en línea de Kitsu; filtros por género, cortos y gratis legal.
- **Mis gustos**: mapa de géneros y estadísticas.
- Cada ficha muestra portada, capítulos, duración, año, nota, sinopsis y **dónde verlo gratis legal en México** cuando está confirmado (Pluto TV, Tubi, Mercado Play, YouTube oficial). Sin enlaces piratas.

PWA en HTML/CSS/JS sin dependencias. La lista se guarda en `localStorage` del teléfono, con respaldo exportar/importar JSON. Catálogo de 4,778 animes (v1.3): 166 curados con sinopsis en español y disponibilidad gratis legal verificada en México, más 4,612 de los más populares/mejor calificados de Kitsu con portada, capítulos, año, nota, géneros en español y sinopsis breve de Kitsu.

Publicada con GitHub Pages. Para actualizar: subir los archivos y cambiar la versión de caché en `sw.js` si cambia la app.
