# Anime X

App web (PWA) para anotar los animes que has visto y recibir recomendaciones según tus gustos.
Hecha para Equis. Sin cuentas: tu lista se guarda en tu teléfono.

**En vivo:** https://001x001.github.io/anime-x/

## Qué trae (v1.5)

- **6,488 series únicas** en las listas (catálogo bruto de 9,845 títulos; auditoría profunda
  de unificación: **599 grupos**, 1,072 entradas de temporadas/arcos fusionadas en una sola
  entrada por serie). Ejemplos: Douluo Dalu (31 entradas sueltas → 1, 474 capítulos), JoJo
  (Partes 1-7, 202 capítulos), Magi (Labyrinth + Kingdom + Sinbad, 63), Fate (todas sus series
  TV/ONA en 1, 223), One Piece (1,150 capítulos por sagas), Pokémon (1,396 por etapas),
  Bleach con Thousand-Year Blood War, Gintama, Dragon Ball/Z/Super/DAIMA y Seven Deadly Sins
  con Four Knights of the Apocalypse (137 capítulos). Remakes con historia
  distinta siguen aparte. Solo series TV y ONA: sin películas ni OVAs en las listas (760
  películas, 584 OVAs y 941 especiales/cortos de 1 capítulo mal clasificados quedan fuera de
  todas las listas y del buscador en línea; si ya tenías alguna marcada, sigue en «Mi lista»). Las
  marcas guardadas de temporadas sueltas migran solas a la entrada unificada.
- Pestañas: **Para ti** (recomendaciones con % y motivo, botón 🔀 Cambiar y Sorpréndeme;
  algoritmo nuevo: las estrellas mandan, los géneros raros pesan más que los genéricos,
  se parece a tus favoritos 4-5★, nota y popularidad solo empujan, sin repetir franquicia
  en pantalla y recalcula al instante al marcar),
  **Popular**, **Mi lista**, **Gratis**, **Buscar** y **Mis gustos**. Lupa para buscar por nombre
  en el catálogo y en línea (Kitsu).
- **Popular:** «En tendencia ahora» en vivo desde Kitsu y debajo **todo el catálogo de mayor a
  menor popularidad** (ranking de Kitsu), por tandas de 60 con «Ver más» y posición # en cada
  tarjeta. Botón **«Quitar lo que ya vi»** que oculta vistos/no quiero/no me gustó y recuerda
  su estado.
- **Gratis:** **151 series gratis legales en México: 104 completas + 47 parciales** (Pluto TV,
  Tubi, Mercado Play, Plex y YouTube oficial), con filtro por servicio, orden por nota/capítulos/
  A–Z y enlaces directos a los capítulos; las parciales van en sección separada y etiquetada.
  De YouTube solo entran series completas en canales oficiales, con enlace directo al capítulo 1
  o playlist. Mercado Play no expone URL por título: el botón lleva a Mercado Play con nota de
  búsqueda. En dic-2026 el paquete Viz salió de Mercado Play; esos títulos quedaron solo en los
  servicios donde siguen (Pluto/Tubi/Plex).
- Tarjetas con 3 botones: **Ya lo vi** (azul), **Quiero verlo** (verde) y **No quiero verlo**
  (rojo, oculta sin penalizar géneros); en la ficha: visto/viendo/quiero, estrellas, progreso
  y 👎 No me gustó (ese sí penaliza géneros).
- Descripción en español de qué trata cada anime (9,483 con descripción; traducción automática
  local de la sinopsis de Kitsu, puede tener tropiezos; 358 sin sinopsis en la fuente).
- 2,419 series sin nota en Kitsu se muestran con «—» (no se inventa nota).
- Mew flotante tamaño gatito (46 px) con corona y cadena: flota, parpadea, pasea, se duerme
  tantito, se arrastra con inercia y reacciona a lo que haces (celebra «Ya lo vi»/«Quiero
  verlo», se entristece con «No quiero verlo», comenta al cambiar de pestaña).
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
