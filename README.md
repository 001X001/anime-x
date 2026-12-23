# Anime X

App web (PWA) para anotar los animes que has visto y recibir recomendaciones según tus gustos.
Hecha para Equis. Sin cuentas: tu lista se guarda en tu teléfono.

**En vivo:** https://001x001.github.io/anime-x/

## Qué trae (v1.6)

- **6,488 series únicas** en las listas (catálogo bruto de 9,845 títulos; auditoría profunda
  de unificación: **599 grupos**, 1,072 entradas de temporadas/arcos fusionadas en una sola
  entrada por serie). Ejemplos: Douluo Dalu (31 entradas sueltas → 1, 474 capítulos), JoJo
  (Partes 1-7, 202 capítulos), Magi (Labyrinth + Kingdom + Sinbad, 63), Fate (todas sus series
  TV/ONA en 1, 223), One Piece (1,150 capítulos por sagas), Pokémon (1,502: etapas principales + Chronicles, Generations, Twilight Wings, Evolutions, Concierge, Arceus Chronicles, Hisuian Snow, Paldean Winds, Mystery Dungeon y cortos; ya no sale ningún Pokémon suelto),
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
  tarjeta. Botón **«Quitar lo que ya vi»** que oculta vistos, **viendo**, no quiero y no me gustó,
  rellena con los siguientes y recuerda su estado.
- **Gratis:** **187 series gratis legales en México: 125 completas + 62 parciales** (Pluto TV,
  Tubi, Mercado Play, Plex y YouTube oficial), con filtro por servicio, orden por nota/capítulos/
  A–Z y enlaces directos a los capítulos; las parciales van en sección separada y etiquetada.
  Novedades v1.6: Beyblade completo (las 3 temporadas en Tubi), Nagasarete Airantou, Tom Sawyer,
  Ronin Warriors, Mujercitas, Stellvia, Grenadier, D'Artacán, Transformers Cybertron/Armada/
  Energon, Los gatos samurai, AD Police, Tsukikage Ran, Genie Family 2020, Kill Blue completa y
  la temporada 1 de Slime con doblaje latino en el canal oficial de Kodansha en YouTube (parcial).
  Pistas de Gemini verificadas: Runtime TV, Rakuten Viki, ViX y TV pública no tienen anime
  completo VOD en México; D.Gray-man no está en TMS Anime Latino; Gundam en YouTube es rotativo
  sin vigencia confirmada en México.
  De YouTube solo entran series completas en canales oficiales, con enlace directo al capítulo 1
  o playlist. Mercado Play no expone URL por título: el botón lleva a Mercado Play con nota de
  búsqueda. En dic-2026 el paquete Viz salió de Mercado Play; esos títulos quedaron solo en los
  servicios donde siguen (Pluto/Tubi/Plex).
- Tarjetas con 4 botones en dos filas: **Ya lo vi** (azul) y **Viendo** (dorado), **Quiero
  verlo** (verde) y **No quiero verlo** (rojo, oculta sin penalizar géneros); en la ficha:
  visto/viendo/quiero, estrellas, progreso y 👎 No me gustó (ese sí penaliza géneros).
- Descripción en español de qué trata cada anime; en v1.6 se tradujeron las 73 sinopsis que
  quedaban en inglés o mezcladas, ninguna ficha dice solo «Anime» como género, la serie del
  ejemplo de Equis (Seitokai ni mo Ana wa Aru!, 2026) entró al catálogo con sinopsis y géneros
  en español, y lo que venga en vivo de Kitsu ya no sale en inglés crudo. Portadas: ninguna
  serie del catálogo sin imagen (Kill Blue consiguió portada) y fallback morado con título si
  una imagen falla.
- 2,419 series sin nota en Kitsu se muestran con «—» (no se inventa nota).
- Mew flotante tamaño gatito (46 px) con corona y cadena, con el **mismo movimiento que los
  gatitos Beerus y Nana de Mi Control Calórico**: pasea solo a puntos al azar de toda la
  pantalla a 40-70 px/s en curva Bézier, se gira con pausa, descansa pausas ponderadas o hace
  un comportamiento, se arrastra manteniendo presionado 250 ms, parpadea, se duerme tantito y
  reacciona a lo que haces.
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
