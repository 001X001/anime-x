# Anime X

App web (PWA) para anotar los animes que has visto y recibir recomendaciones según tus gustos.
Hecha para Equis. Sin cuentas: tu lista se guarda en tu teléfono.

**En vivo:** https://001x001.github.io/anime-x/

## Qué trae (v1.4)

- **7,746 series únicas** en las listas (catálogo bruto de 9,841 títulos de Kitsu; las temporadas
  de una misma serie salen unificadas en una sola entrada: 496 grupos, 754 entradas fusionadas).
  Solo series TV y ONA: sin películas ni OVAs en las listas (760 películas y 584 OVAs del
  catálogo quedan fuera; si ya tenías alguna marcada, sigue en «Mi lista»).
- Pestañas: **Para ti** (recomendaciones con % y motivo, botón 🔀 Cambiar y Sorpréndeme),
  **Popular** (popular al momento, en vivo desde Kitsu trending, con respaldo local sin conexión),
  **Mi lista**, **Gratis**, **Buscar** y **Mis gustos**. Lupa para buscar por nombre en el
  catálogo y en línea (Kitsu).
- **Gratis:** series que se pueden ver completas gratis y legal en México (Pluto TV, Tubi,
  Mercado Play, Plex y YouTube oficial), con enlaces directos a los capítulos; las parciales
  van en sección separada y etiquetada.
- Tarjetas con botones **Quiero verlo** (verde) y **No quiero verlo** (rojo, oculta sin
  penalizar géneros); en la ficha: visto/viendo/quiero, estrellas, progreso y 👎 No me gustó
  (ese sí penaliza géneros).
- Descripción en español de qué trata cada anime (9,483 con descripción; traducción automática
  local de la sinopsis de Kitsu, puede tener tropiezos; 358 sin sinopsis en la fuente).
- 2,419 series sin nota en Kitsu se muestran con «—» (no se inventa nota).
- Mew flotante con corona y cadena: se arrastra, flota, parpadea y reacciona al tocarlo.
- Lista guardada en el teléfono (`localStorage`), respaldo JSON exportable/importable,
  funciona sin conexión tras la primera carga (service worker) e instalable como app.

## Datos

Catálogo armado desde la API pública de Kitsu (portadas, capítulos, duración, año, nota y
géneros traducidos al español). Los 166 originales traen sinopsis en español y opciones
gratis legales verificadas para México. Auditoría de duplicados: 1 repetido real encontrado
y quitado (Demon Slayer: El tren infinito estaba dos veces).

## Archivos

- `index.html` — toda la app (datos incluidos, ~3.1 MB)
- `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png` — PWA
