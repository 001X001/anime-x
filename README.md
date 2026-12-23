# Anime X

App web (PWA) para anotar los animes que has visto y recibir recomendaciones según tus gustos.
Hecha para Equis. Sin cuentas: tu lista se guarda en tu teléfono.

**En vivo:** https://001x001.github.io/anime-x/

## Qué trae (v2.5)

- **6,296 series únicas** en las listas (catálogo bruto de 10,468 títulos). En v1.7 también
  se amplió el catálogo con el índice maestro anime-offline-database (cedya77, release
  2026-50) restando lo ya presente y hidratando faltantes vía Tenrai (reemplazo de Jikan,
  que ya no responde): **623 series TV/ONA nuevas** con portada, capítulos, nota y géneros
  en español (140 con sinopsis traducida localmente; el resto sin sinopsis en la fuente),
  de las que 107 eran temporadas/secuelas y se juntaron a su franquicia (Cardfight!!
  Vanguard +100 capítulos, Duel Masters +57, Baki y Ghost in the Shell unificados);
  netas visibles +505. Solo series terminadas o en emisión hasta 2026, sin películas/OVAs
  ni especiales/PV/recaps. Legend of the Galactic Heroes (OVA de 110) sigue fuera de las
  listas por ser OVA, como pidió Equis; su versión Die Neue These sí está (36). En v1.7,
  auditoría profunda de unificación a petición de Equis: **unas 680 entradas sueltas
  desaparecieron** al juntar en 1 sola entrada por anime las temporadas con nombre propio,
  partes/cour, series cortas y spin-offs de serie. Ejemplos: **High School DxD** (New +
  BorN + Hero, 48 capítulos), **Digimon** (Adventure, 02, Tamers, Frontier, Data Squad,
  Fusion, tri., Appmon, Adventure 2020, Ghost Game y Beatbreak, 578), **To Love Ru**
  (Motto + Darkness + Darkness 2nd, 64), Pretty Cure/Precure (1,192), Yu-Gi-Oh! (1,242, ver v2.2 abajo),
  Naruto con Boruto y Rock Lee (1,064), Gundam (1,021), Duel Masters (920 con VS/LOST), Transformers
  (748), Dragon Ball con GT y Super Dragon Ball Heroes (715), Beyblade (655), Cardfight!!
  Vanguard (621 con Divinez/will+Dress), Bakugan (437), Aikatsu! (409), Inazuma Eleven (349), Time Bokan (347),
  Lupin III (319), Saint Seiya con Lost Canvas/Omega/Soul of Gold/Saintia Shou (304),
  Major (204), Ace of Diamond (203), My Hero Academia con Vigilantes (198), Yamishibai
  (195), Idolmaster (150), BanG Dream! (145), Love Live! (114) y cientos de secuelas con
  subtítulo (Minami-ke, Symphogear, Railgun, Non Non Biyori, Full Metal Panic!, SNAFU…).
  Base anterior: Douluo Dalu (474), JoJo (202), Magi (63), Fate (223), One Piece (1,150),
  Pokémon (1,513), Bleach, Gintama y Seven Deadly Sins (137). **Remakes con historia
  distinta siguen aparte**: Fullmetal Alchemist vs Brotherhood, Shaman King 2001 vs 2021,
  Fruits Basket 2001 vs 2019, Spice and Wolf 2024, Rurouni Kenshin 2023, Tokyo Mew Mew
  New, Urusei Yatsura 2022, Knights of the Zodiac, Dragon Ball Z Kai (recorte), Cyborg
  009/Tetsujin 28/Astro Boy en sus versiones, entre otros; también recaps (One Piece Log,
  Re:Zero Director's Cut). Solo series TV y ONA: sin películas ni OVAs en las listas
  (si ya tenías alguna marcada, sigue en «Mi lista»). Las marcas guardadas de temporadas
  sueltas migran solas a la entrada unificada, y el buscador en línea ya no deja entrar
  sueltos de franquicias unificadas.
- Pestañas: **Para ti** (recomendaciones con % y motivo, botón 🔀 Cambiar y Sorpréndeme;
  algoritmo v2.3 (base v2.2 con las mejoras de Gemini: afinidad por género suavizada
  (P-0.85N)/(P+N+1.5) para que «no me gustó» baje el género sin vetarlo, más
  penalización de clon odiado que solo castiga series casi idénticas a una odiada o de
  1-2★; pesos por estrellas con ajuste suave según tu promedio (5=+1, 4=+0.65, 3=+0.10,
  2=-0.55, 1=-1; viendo +0.55, visto sin nota +0.30, quiero +0.25); pares de géneros
  (df>=8) + IDF amortiguado con vectores normalizados L2 (0.65 simples + 0.35 pares);
  similitud entre series = géneros × cercanía de duración/año, con motivo «Porque te
  gustó X» solo si la similitud es >=0.42 y máximo 3 tarjetas con el mismo ancla en el
  top 25; época auto-apagable y penalización de duración asimétrica en log2; nota
  bayesiana con popularidad logarítmica y confianza según tus marcas (con pocas manda
  calidad/popularidad, con muchas tu gusto); diversidad MMR en el top 25 con 3 espacios
  de exploración 🌱 fuera de tu burbuja, botón Cambiar con ruido controlado y
  enfriamiento de las últimas tandas, y % calibrado con z-score y techo según confianza
  (pocas marcas ~81-85%, muchas 93-96%). Recalcula al instante al marcar),
  **Popular**, **Mi lista**, **Buscar** y **Mis gustos**. Lupa para buscar por nombre
  en el catálogo y en línea (Kitsu).
- **Novedades v2.5:** tres cosas pedidas por Equis. (1) En **Popular**, el filtro
  **«Sin lo que ya viste»** ya **no oculta los marcados «Viendo»**; sigue
  ocultando vistos, «No quiero verlo» y «No me gustó», con conteo y texto de
  ayuda ajustados, y el botón «Sin lo que quiero ver» queda igual.
  (2) **«Viendo» ya no desaparece de Mi lista**: la migración de marcas al
  cargar borraba en silencio marcas online `kitsu-N` sin franquicia o cuando
  la franquicia ya traía otra marca, «visto» le ganaba a «viendo» al juntar
  temporadas, y los extras online con marca se borraban dejando la marca
  invisible. Ahora todo se fusiona con prioridad viendo > visto > quiero >
  no me gustó > no quiero (mayor progreso y nota), importar respaldo también
  migra, y una marca sin equivalente en el catálogo se muestra en Mi lista en
  vez de esconderse. (3) **Fuera la pestaña Gratis** de la navegación (quedan
  Para ti / Popular / Mi lista / Buscar / Mis gustos); la sección «Dónde
  verlo» de la ficha y los datos de enlaces gratis legales se quedan.
- **Novedades v2.4:** en **Popular**, segundo botón interruptor **«Sin lo que quiero
  ver»** (con conteo) junto a «Sin lo que ya viste»: oculta los marcados
  «Quiero verlo» de «En tendencia ahora» y de todo el catálogo por popularidad,
  independiente del otro filtro, recuerda su estado y rellena las tandas.
- **Novedades v2.3:** corrección de Para ti tras las capturas de Equis (arriba salían
  cortitos de 2-3 min por capítulo, nota 6.6 y un solo género, con 88%): un solo
  género ya no da match perfecto (la amplitud de géneros amortigua la afinidad y la
  similitud con favoritos), la **duración por capítulo** castiga fuerte bajo 10 min
  salvo que el historial demuestre que sí ve cortos así, **calidad/popularidad pesan
  de verdad** (la nota baja ya no se encoge hacia la media ni lo desconocido se
  rescata) con **piso de calidad para el top 25** (fuera cortitos <10 min, notas
  <7.0 poco conocidas y series sin nota ni popularidad, salvo match excepcional con
  un favorito 5★), **% honesto** con techos según nota/duración/géneros (un cortito
  6.6 de un género ya no pasa de ~62%) y **motivos variados** con datos reales
  (nota, popularidad, capítulos, año) en vez de «Va con tu gusto por comedia»
  repetido. La exploración 🌱 fuera de la burbuja se reactivó (umbral ajustado).
- **Novedades v2.2:** **Yu-Gi-Oh! en 1 sola entrada** (Equis lo seguía viendo separado):
  la unificada ya traía Duel Monsters, GX, 5D's, Zexal, Zexal Second, Arc-V, VRAINS,
  SEVENS y Go Rush!!; la que quedaba suelta era la serie de **1998** (27 capítulos), que
  entró a la franquicia. Queda 1 sola Yu-Gi-Oh! con desglose por serie y **1,242
  capítulos en total** (1998: 27, Duel Monsters: 224, GX: 180, 5D's: 154, Zexal: 73,
  Zexal Second: 73, Arc-V: 148, VRAINS: 120, SEVENS: 92, Go Rush!!: 151; Go Rush!!
  traía 0 capítulos en la fuente y se corrigió a 151, terminó el 30-mar-2025). Las
  marcas guardadas de la de 1998 migran solas a la entrada única, se conservan los 9
  enlaces Gratis por temporada y el buscador ya encuentra la única entrada escribas
  «Yu-Gi-Oh», «yugioh», «Yu-Gi-Oh GX» o «5D's»; el buscador en línea no deja entrar
  sueltos de la franquicia. Películas y el ONA de 1 capítulo siguen fuera de las listas.
  Y el algoritmo de **Para ti** mejorado como se describe arriba.
- **Popular:** «En tendencia ahora» en vivo desde Kitsu y debajo **todo el catálogo de mayor a
  menor popularidad** (ranking de Kitsu), por tandas de 60 con «Ver más» y posición # en cada
  tarjeta. Botón **«Quitar lo que ya vi»** que oculta vistos, **viendo**, no quiero y no me gustó,
  rellena con los siguientes y recuerda su estado.
- **Gratis:** **218 entradas gratis legales en México: 127 completas + 91 parciales** (Pluto TV,
  Tubi, Mercado Play, Plex, YouTube oficial, **Roku Channel** —se ve en el navegador del
  teléfono sin dispositivo Roku—, **Canela TV**, **ViX** y desde v1.9 también **Runtime**), con
  filtro por servicio, orden por nota/capítulos/A–Z y enlaces directos a los capítulos (294
  enlaces en la pestaña: una franquicia muestra varios enlaces del mismo servicio, uno por
  temporada/saga); las parciales van en sección separada y etiquetada con idioma y conteo.
  Novedades v2.1 (pistas de Gemini con pensamiento alto, verificadas una por una para
  México): entraron **Chiikawa** parcial en curso (36 cortos con doblaje en inglés en su
  canal oficial internacional, sin español) y **Umayuru** (24 cortos + Pretty Gray 4 con
  subtítulos en inglés completos en PAKA TUBE! oficial, Full Gate! 12/26 en curso) como
  entradas parciales nuevas; enlaces nuevos en franquicias que ya estaban: **Beyblade
  Metal Fusion 40/51 y Metal Masters 38/51** en curso con doblaje latino en Beyblade
  Español oficial (y Beyblade X ya va en el capítulo 79) y **Gundam: The Witch from
  Mercury** completa (24 + prólogo, subtítulos en inglés, GUNDAM CHANNEL INTL con región
  Latinoamérica, ventana rotativa). No entraron, tras verificar: Yu-Gi-Oh! Español Oficial
  (solo vivos 24/7 y compilaciones recortadas; 5D's y GX no están on-demand como dijo
  Gemini), Gundam SEED/SEED Destiny/Unicorn RE:0096/Gundam X (México sin confirmar en el
  canal), Cardfight!! Vanguard y Buddyfight de Bushiroad (probables pero MX sin confirmar),
  Anime! on TMS en inglés (catálogo para EE. UU.; Rayearth y Lupin ya están por Tubi MX y
  TMS Latino) y donghua extra de Tencent/iQIYI/WeTV/YOUKU (freemium con VIP, sin serie
  completa verificada para México).
  Novedades v2.0 (pasada exhaustiva solo a **Mercado Play México**, lo gratis de Mercado
  Libre): Mercado Play es la única sección gratis de video de Mercado Libre (Mercado Clips
  y Live son comercio, Meli+ es suscripción y la renta de películas no es gratis). Se
  cruzaron las tandas REMOW/TMS 2026, el histórico Anime Onegai 2023-2024 y los retiros
  (paquete Viz dic-2026 y Lupin III Partes 4-6 el 17-dic-2026, ya fuera). Entrada nueva:
  **El Puño de la Estrella del Norte clásico** parcial en Mercado Play. Enlaces Mercado
  Play nuevos en entradas que ya estaban gratis por otro servicio: **Bartender (2006)**
  completa subtitulada, **Umamusume: Cinderella Gray** subtitulada, **Beyblade clásico**
  (51, doblaje latino original), **Yu-Gi-Oh! 5D's**, **Yowamushi Pedal** T1 doblada y nota
  actualizada de **Fate/kaleid** (T1-T3). Mercado Play no expone URL verificable por título
  para estos animes: el botón lleva al servicio con nota «busca «Título» en Mercado Play».
  Novedades v1.9 (otra pasada por ángulos nuevos: agregadores JustWatch MX, donghua oficial,
  clásicos infantiles y catálogos por género): **15 completas nuevas** — Saint Tail (43, doblaje
  latino, TMS), Heidi clásica (52, castellano), April Showers Bring May Flowers y Night Head
  Genesis (Anime Sato, subtítulos en español), donghua completo con subtítulos en español en
  Made By Bilibili Spanish (The Girl Downstairs 22, THRUD 15, La Ballena Devoradora 12, Monster
  But Wild 28, Corte: Tiempos de Guerra IA 12, Xyrin Empire 16, El primer beso 16), Dragon
  Prince Yuan (26, subs en inglés, Tencent oficial), Haigakura (13, Tubi), Ultraman Kids (26,
  Tubi) y Go Astro Boy Go! (52 en español, Runtime)— y **22 parciales nuevas** etiquetadas:
  Hajime no Ippo en Mercado Play, Marco (48/52) y La abeja Maya clásica (100) en castellano,
  Vicky el Vikingo, Doraemon y Shin-chan semanales, Hello Kitty Supercute, Street Fighter II V
  y Devil May Cry 2007 en Anime Sato, donghua parcial (Psychic Princess T2, Ling Cage, Bestias
  Fabulosas, Immortal King T1-T4, Battle Through the Heavens 1-100), Gundam AGE completa dentro
  de la franquicia Gundam, Chaotic en español, Dino Rey T2 en inglés y el bloque infantil coreano
  oficial (Super Wings, Pororo, Tayo). Enlaces extra: Rayearth completa y Kaleido Star en Tubi.
  Honesto: agregadores y FAST ya casi no dan títulos nuevos para teléfono en MX (Fawesome,
  FilmRise, Xumo y Sling bloqueados; TCL/Xiaomi/Hisense/Samsung/LG solo en tele de la marca);
  el crecimiento vino de YouTube oficial (Bilibili en español, Anime Sato, Planeta Junior).
  Novedades v1.8 (pasada profunda dic-2026): **Captain Tsubasa (2018) completa** en Pluto TV
  (52 + Junior Youth 39 = 91, doblaje latino) y **Megalobox completa** en TMS Anime Latino
  (26 con Nomad) pasan de parciales a completas; **GGo Football** (donghua, 52, audio en español)
  completa en Tubi México entra al catálogo; parciales nuevas etiquetadas: **Bakugan** en Canela TV,
  **Chibi Maruko-chan** y **La Casa Voladora** (48/52) en YouTube oficial; enlaces nuevos de
  franquicia: Pokémon Diamante y Perla (189) + Sol y Luna (146) y Yu-Gi-Oh! SEVENS (89) + VRAINS
  completas con doblaje latino en **Roku Channel** web, JoJo Partes 1-5 (152) y Yu-Gi-Oh! Duel
  Monsters (224) en Pluto TV, Lupin III Parte 5 (24) en Tubi, Beyblade Burst todas las temporadas
  (257) en español latino en YouTube oficial, Watanare en It's Anime/REMOW y Virtua Fighter en Tubi.
  Rutas revisadas y agotadas sin serie completa VOD verificable en México: Claro Video (Dragon Ball
  Super y Mazinger Z completos, pero en suscripción, no gratis), Freevee/Prime con anuncios,
  Bilibili, LG Channels y Samsung TV Plus (lineal/de tele), Runtime, MovieArk/TCL (tele), Facebook
  oficial, Toei Animation Latinoamérica (muestras, no temporadas completas confirmadas), GundamInfo
  (rotativo, Wing privatizado el 22-dic-2026) y Sato Company/Anime Sato (completitud por título
  sin confirmar todavía). Roku, Canela y Pluto no exponen URL por título: el botón lleva al
  servicio con nota de búsqueda, como Mercado Play.
  Novedades v1.6: Beyblade completo (las 3 temporadas en Tubi), Nagasarete Airantou, Tom Sawyer,
  Ronin Warriors, Mujercitas, Stellvia, Grenadier, D'Artacán, Transformers Cybertron/Armada/
  Energon, Los gatos samurai, AD Police, Tsukikage Ran, Genie Family 2020, Kill Blue completa y
  la temporada 1 de Slime con doblaje latino en el canal oficial de Kodansha en YouTube (parcial).
  Novedades v1.7 (2ª ronda de pistas de Gemini, verificadas para México): enlaces parciales nuevos de
  Beyblade Burst Evolution/Turbo completas y Beyblade X en curso en español latino (canal oficial),
  Pokémon clásico temporadas 1-7 completas y 8 en curso en español latino (Pokémon TV),
  Digimon Adventure: (2020) completa con subtítulos en español (Toei oficial) y Buddyfight T1
  completa en Tubi México. No entraron por geobloqueo o falta de confirmación MX: GundamInfo
  (SEED/X/Witch/Unicorn, inglés y temporal), Nozomi (EE.UU./Canadá), Yu-Gi-Oh! GX/5D's/ZEXAL/ARC-V
  (solo clips y stream 24/7), TMS Official en inglés (Sherlock Hound, Monster Rancher…),
  It's Anime/REMOW salvo lo ya presente por Plex, Bilibili, LG Channels y Samsung TV Plus
  (lineal/tele).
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
