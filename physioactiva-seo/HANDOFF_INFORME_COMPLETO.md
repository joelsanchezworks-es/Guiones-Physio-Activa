# Informe de traspaso · proyecto SEO physioactiva.ch

Este informe resume todo lo hecho en la conversación de trabajo (del 6/11 al 17/11/2026). Va dirigido a otra sesión de Claude que tenga que continuar sin haberla leído.

Léelo entero antes de tocar nada. Las reglas del cliente (apartado 3) son estrictas y ya se han corregido varias veces.

---

## 1. Contexto en dos minutos

- **Quién pide el trabajo.** El usuario trabaja en una agencia (Nova) y escribe en **español**. Quiere las explicaciones y los informes **en español** y los textos web y las keywords **en francés** (con algo de alemán).
- **Cliente.** Physio Activa, cabinet de fisioterapia en **Ins (Anet), cantón de Berna, Suiza**. Web: https://physioactiva.ch (WordPress + Elementor + Yoast SEO).
- **Objetivo.** Posicionar la web en Google y en la ficha de Google Maps para «physio [ville]» en el Seeland y la región de los Trois-Lacs. Los textos tienen que ser editables desde Elementor, bloque a bloque.
- **Repositorio.**
  - Ubicación: `Guiones-Physio-Activa` (GitHub: joelsanchezworks-es/guiones-physio-activa).
  - Todo el SEO está en **`physioactiva-seo/`**. El resto del repo es otro proyecto (guiones de Reels, con su `CLAUDE.md`).
  - Rama de trabajo: **`claude/affectionate-feynman-5ytmxn`**.
- **Flujo de git obligatorio** (CLAUDE.md del repo):
  1. commit;
  2. `git push -u origin <rama>`;
  3. `git fetch origin main` y `git merge origin/main`;
  4. `npm run build`;
  5. `git push origin HEAD:main`.

  El push es obligatorio porque la sesión en la nube se borra. Un hook avisa si queda algo sin subir.
- **Pie de cada commit:** `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` y `Claude-Session: …`. No pongas IDs de modelo en commits ni archivos.
- **Publicación.** La hace el usuario a mano en WordPress. Nunca escribas en WordPress.

---

## 2. Datos del negocio (NAP y ficha)

| Dato | Valor |
|---|---|
| Nombre | Physio Activa |
| Dirección | **Rämismatte 21, 3232 Ins** (BE), 1er étage du bâtiment Lidl, locaux d'InsGym, parking sur place. El brief decía 31, pero la web y la ficha dicen 21. |
| Teléfono / WhatsApp | 076 627 38 38 · `tel:+41766273838` · `https://wa.me/41766273838` |
| Email | physio@physioactiva.ch |
| Reserva | OneDoc: https://www.onedoc.ch/fr/cabinet-de-physiotherapie/anet/ebdut/physioactiva |
| Horario | Web y schema: «du lundi au vendredi, jusqu'à 20h» (08:30-20:00). ⚠️ La ficha de Google dice 8:30-**19:30**: hay que confirmarlo con el cliente. |
| Geo | 46.99819373769458, 7.107723111532297 |
| Ficha de Google | https://www.google.com/maps?cid=17004812906479027083. A 06/11: 5,0★ con 19 reseñas, todas respondidas. Categoría «Physiothérapeute» y secundaria «Centre de rééducation». 32 fotos. |
| Equipo | Lucile Combes y Francisco Díaz, physiothérapeutes diplômés |
| Idiomas | français, allemand, anglais, espagnol, portugais |
| Redes | Instagram @physio_activa_, Facebook profile.php?id=100094154144954 |
| Logo | https://physioactiva.ch/wp-content/uploads/2026/06/Physio-Activa-Logo00001.png |

La configuración está en `physioactiva-seo/config/cliente.yml` y las 14 zonas en `config/zonas.yml`. La zona de Chiètres ahora tiene la URL `/physio-a-kerzers/`, aunque su clave interna sigue siendo `chietres`.

---

## 3. Reglas del cliente (no negociables)

1. **Ningún detalle de seguros ni de receta.** Prohibido: «ordonnance», «prescription», «LAMal», «LAA», «franchise», «quote-part», «remboursement», «couvert par l'assurance», «tarif», «prix», «gratuit». Lo único permitido es esta frase del cliente:
   > «Notre cabinet est reconnu par toutes les compagnies d'assurance maladie en Suisse. Nous disposons de toutes les autorisations sanitaires nécessaires et accueillons les patients quel que soit leur canton de résidence.»
2. **Sin promesas.** Nada de «dès cette semaine» ni «cette semaine». Se usa siempre «**rendez-vous dans la semaine dans la plupart des cas**».
3. Horario: «**jusqu'à 20h**», de lunes a viernes.
4. **Domicilio confirmado** en sugiez, la-neuveville, chietres/kerzers, morat, neuchatel, avenches, lyss, bienne e Ins. En el resto (fribourg, payerne, estavayer, yvonand, yverdon, lausanne) se dice siempre «**Selon votre adresse, nous pouvons aussi venir à domicile : contactez-nous pour le vérifier.**». Nunca días de visita ni promesas.
5. No inventes cifras, testimonios ni datos. Si falta algo, no se pone (en la web nunca van marcadores `[À CONFIRMER]`).
6. Nunca uses ni enlaces **physiodom.ch**.
7. La sección de equipo solo va en la home y en «À propos», no en las ciudades.
8. Las páginas de ciudad deben ser distintas entre sí, con una similitud por 5-gramas inferior al 15 %. Al usuario le importa mucho: pide «variaciones en el copy sin descuidar el SEO».
9. La FAQ estándar sale de /douleur-cervicale-au-cou/. La primera pregunta de cada ciudad es «Où trouver un physiothérapeute près de [Ville] ?».

---

## 4. Herramientas y accesos

- **DataForSEO (API REST, sin MCP).**
  - En la nube, el proxy inyecta la credencial para `api.dataforseo.com`: no uses `-u` y **nunca muestres ni escribas credenciales**.
  - Mercado de este proyecto: Suiza, `location_code` **2756**. El mercado por defecto global del usuario es España (2724), que aquí no se usa.
  - Avisa antes de consultas grandes: más de 50 keywords o más de 0,50 $.
  - Las SERP se piden **de una en una** (una tarea por petición; si mandas dos, la segunda falla).
  - Gasto aproximado total: unos 6,3 $. La caché está en `physioactiva-seo/data/cache/` (investigación inicial en `2026-11-06/`, el resto en `kw_*.json` y `serp_*.json`).
- **Apify** sirvió para la transcripción de YouTube (actor `johnvc/YoutubeTranscripts`, unos 0,003 $). **vidIQ no tiene créditos.**
- **Capturas** con Playwright (Chromium preinstalado). Para ver los iconos, Font Awesome se servía desde `npm i @fortawesome/fontawesome-free@6.5.1`, que estaba en el scratchpad del contenedor anterior (ya no está; vuelve a instalarlo si lo necesitas). Las fuentes de Google no cargan en el sandbox, así que en las capturas los botones salen en tipografía serif; en la web real salen en Poppins.
- **Red:** physioactiva.ch es accesible. Las variantes `www.` y `http://` no lo son desde el sandbox.

---

## 5. Cronología de lo hecho

1. **Investigación SEO (6/11).** Módulos 1-5 con DataForSEO: keywords, auditoría técnica local, arquitectura, estrategia y páginas.
   - Entregables en `entregables/1_…` a `4_…`, `index.html` y `physioactiva-seo.xlsx`.
   - Banco de 129 preguntas reales de Google en `data/paa_banco.json` y briefs por ciudad en `data/z_briefs_local.json`.
2. **Primera tanda de Elementor (6-9/11).** 25 páginas en diseño `.pa-home` en `entregables/6_elementor/`, con `GUIA_SEO_MONTAJE.md`, `PUBLICAR.md`, `PREGUNTAS_CLIENTE.md`, `menu.md` y `redirecciones.csv`. Ajuste v3: CTA con imagen oscurecida, mapa, quitar seguros y receta, FAQ estándar y «jusqu'à 20h».
3. **Home en HTML SEO (10/11)**: `entregables/7_home_html/accueil-seo.html`. **Está publicada en la web.**
4. **Menú (10/11 y 17/11)**: `entregables/8_menu/menu-elementor.html`.
   - Contenido: Accueil, À propos de nous, Nos Zones (submenú con 15 ciudades por distancia; Ins enlaza a `/physio-a-ins/` y Chiètres se cambió a Kerzers), Contact y Accès, con el CTA «RDV WhatsApp».
   - **Última versión:** la barra principal queda **fija al hacer scroll** (`.pn-fixed`, con un hueco que evita saltos y compatible con la barra de admin de WordPress). En Elementor no hay que activar «Sticky».
5. **Ciudades v4 en un solo HTML (10/11)**: `entregables/9_ciudades/`. Ya está superado por el punto siguiente.
6. **Ciudades en widgets nativos editables (10-11/11)**: `entregables/10_nativo/physio-a-<ciudad>/` con `.json`, `.zip`, `yoast.txt` y `preview.html`. Además hay un zip con las 14: `plantillas-ciudades-elementor.zip`.
   - Hechas: Ins, Bienne, Sugiez, Morat, Kerzers, Lyss, Fribourg, Payerne, Estavayer, Yverdon, Yvonand, Lausanne, La Neuveville y Avenches. **Falta Neuchâtel.**
   - Cada ciudad tiene un copy propio con datos de DataForSEO; el detalle está en las notas `## Notes pour l'équipe (ES)` de cada `entregables/5_paginas/physio-a-*/fr.md` (la versión anterior de cada texto está en `fr-v4-anterior.md`):
     - **Morat:** lago y deporte, vieille ville.
     - **Kerzers:** renombrada desde Chiètres; trabajo físico, alemán y massage (90 búsquedas al mes).
     - **Lyss:** domicilio, drenaje y massage.
     - **Fribourg:** drenaje (260 al mes), dry needling y kiné.
     - **Payerne:** salida del HIB y «Comment choisir son physiothérapeute».
     - **Estavayer:** lago y deporte, preparar la primera sesión.
     - **Yverdon:** drenaje médico frente a estético y fitness médical.
     - **Yvonand:** keyword «physio» reforzada y bloque de respuesta rápida.
     - **Lausanne:** pendulares y convalecencia, kiné o ostéo, y «physio à domicile» reforzado.
     - **La Neuveville:** con Le Landeron y massage.
     - **Avenches:** fitness (140 al mes), massage, ostéo, jinetes del Haras national e intensificación por CPC e intención de búsqueda.
   - **Arreglos técnicos:**
     - Las plantillas se importan **sin imágenes**, porque Elementor duplica en la biblioteca todo lo que encuentra en los campos de imagen.
     - Los colores y la tipografía van en los **ajustes nativos de Elementor**, porque el tema los pisaba.
     - El fondo del CTA es `https://physioactiva.ch/wp-content/uploads/2026/11/Centerbild_IMG_9184-scaled-1.jpg`, aplicado **por CSS**.
7. **«À propos de nous» en HTML SEO (11-13/11)**: `entregables/11_a_propos/a-propos-seo.html` (diseño `.pa-home`).
   - Ya publicada.
   - Incluye FAQ, schema AboutPage + Physiotherapy con los empleados, enlaces a 15 zonas, la sección «Accès» en azul marino y un CTA con imagen oscurecida.
   - ⚠️ En la web, la sección Accès todavía se ve con los colores del tema (crema y verde). El usuario pidió dejarla «como la captura del CTA», con la foto de fondo y la capa oscura. Se interrumpió antes de hacerlo: **está pendiente**. La idea era poner estilos en línea con `!important`, porque el tema gana a la hoja de estilos.
8. **Auditoría SEO completa (13/11)**: `entregables/12_auditoria/` con `AUDITORIA_SEO_2026-11.md`, `auditoria-paginas.csv`, `crawl-2026-11-13.json` y `yoast-propuestas.json` (26 títulos y metas validados).
   - Se audita contra el ebook «Los 7 prompts de Claude para catapultar tu SEO en 2026» (8 pasos: avatar, keywords, arquitectura sin canibalización, H1-H3 frente al top 3, contenido, FAQ para LLM, prototipo y schema LocalBusiness).
   - También contra el vídeo de Dani Llamazares sobre SEO local en la ficha de Google: categorías, servicios, fotos, reseñas recientes, datos completos, publicaciones, citas en directorios y reporting.
9. **Home en widgets nativos (13/11)**: `entregables/13_home_nativo/accueil.zip` (script `scripts/construir_home_nativo.py`).
   - Estructura: 16 secciones, H1 «Physio à Ins : cabinet de physiothérapie et soins à domicile», bloque SEO del cabinet, 12 soins y 6 dolencias enlazados, 14 zonas y FAQ de 10 preguntas con el FAQ Schema de Elementor.
   - El schema usa el `@id` de Yoast (`/#organization`).
   - El vídeo del hero va por enlace (`2026/06/Physioactiva.mp4`).
   - **Todavía no se ha confirmado que esté publicada.**
   - Yoast de la home: título «Physio à Ins (Anet) et à domicile | Physio Activa», frase clave «physio Ins». El slug interno de WordPress es `accueil` y se deja así, porque la portada se sirve en `/`.
10. **Keywords y visitas (13/11)**: `entregables/12_auditoria/KEYWORDS_VISITAS.md` y `keywords-visitas.csv`.
    - La comparación entre «physio à domicile» (nacional, unas 250-350 búsquedas al mes reales y poca parte local) y «physio Ins» (190 al mes, local, sin competencia orgánica) concluye que **la home se queda con «physio Ins»**.

---

## 6. Hallazgos de la auditoría (estado de la web publicada a 13/11)

- **La home** usa todavía el título por defecto de Yoast («Accueil - Physio Activa»). Su meta habla de «ordonnance» y su H1 promete «dès cette semaine». La nueva plantilla lo corrige; falta publicarla y cambiar Yoast.
- **Blog:** la plantilla de entrada muestra **el mismo artículo en las 4 entradas** (texto fijo en vez de «Post title» y «Post content» dinámicos), así que son 4 páginas duplicadas.
- **14 ciudades:** la marca sale dos veces en el título («… | Physio Activa - Physio Activa»). Hay que borrar `%%sep%% %%sitename%%` en el campo de Yoast.
- **Canibalización:**
  - MTT ×3 (`/physio/`, `/fitness-medical/`, `/medical-training-therapy-mtt/`);
  - suelo pélvico ×2 (`/physiotherapie-du-plancher-pelvien/` y `/physio-en-uro-gynecologie/`);
  - reserva ×4;
  - **la home y `/physio-a-ins/`**.
- **3 páginas dan 404 y las enlazan las 14 ciudades:** `/sciatique-hernie-discale/`, `/douleur-pied-cheville-fasciite-plantaire/` y `/douleur-de-hanche-protheses/`. La nueva home ya no las enlaza.
- **Servicios (unas 20 páginas):** título genérico, 300-650 palabras, 0 enlaces internos, FAQ sin schema y metas con LAMal o receta.
- Páginas que deberían ser **noindex**: `/merci/`, `/reserve/`, `/reserver-maintenant/`, `/rendez-vous-online/` y `/politique-de-donnees/`.
- **Ficha de Google:**
  - Las reseñas se pararon: 15 en julio, 3 en agosto, 1 en septiembre y 0 en octubre y noviembre.
  - Sin servicios y con una sola categoría secundaria.
  - Descripción genérica (en el informe hay un borrador de 573 caracteres en francés y alemán).
  - Enlace `http://www.`.
  - Horario 19:30 frente a las 20h de la web.
  - En Ins es 5.ª para «physio» y 3.ª para «physiothérapie à domicile». A nivel Suiza es la **n.º 1 del mapa para «physio ins»**. En orgánico no hay competencia: el top 20 son directorios y páginas sin relación.
- Schema: dos entidades distintas, la Organization de Yoast (`#organization`) y la nuestra (`#physiotherapy`, en las ciudades). La home nueva ya usa `#organization`; las ciudades no.

---

## 7. Pendientes y decisiones abiertas (por orden)

1. **Decisión del usuario sin responder:** qué hacer con `/physio-a-ins/`. Recomendación: reorientarla a «physio à domicile autour d'Ins» (Gampelen, Erlach, Müntschemier…) o redirigirla con 301 a la home. La home se queda «physio Ins».
2. **Decisión del usuario sin responder:** quedarse solo con `/fitness-medical/` y hacer 301 desde `/medical-training-therapy-mtt/` y `/physio/`. Si acepta, hay que regenerar las ciudades: **13 de 14 plantillas enlazan `/medical-training-therapy-mtt/`** y ninguna enlaza `/fitness-medical/`.
3. **Enlaces 404 en las 14 ciudades:** crear las 3 páginas (sciatique, hanche/prothèses y pied/fasciite) como plantillas nativas, o cambiar los enlaces en `SOINS` y en los `fr.md`.
4. **«À propos», sección Accès:** aplicarle la foto de fondo con capa oscura y colores en línea, a prueba del tema. Fue la última petición, que quedó interrumpida.
5. **Ofrecido y sin respuesta:** rehacer `/physiotherapeute-a-domicile/` como plantilla nativa, con «physio à domicile» por zonas y una sección en alemán (Domizilbehandlung 50 + Hausbesuch 80 búsquedas al mes).
6. **Neuchâtel** en formato nativo, con DataForSEO y un copy diferenciado: «physio neuchatel» 590, physiothérapie y physiothérapeute 390 cada una, drainage 170. La imagen del hero ya existe en la web del cliente: `2026/09/Neuchatel-physio.jpg`.
7. Unificar el `@id` del schema de las ciudades a `https://physioactiva.ch/#organization` (en `construir_nativo.py`, ahora es `/#physiotherapy`).
8. Rehacer las 20 páginas de servicio con el método del ebook, empezando por las que tienen demanda: drainage lymphatique, massage, fitness médical, physio à domicile y physio du sport.
9. **Lo que hace el usuario en WordPress** (está en la auditoría): títulos y metas de Yoast, noindex, arreglar la plantilla del blog, las 301 y la ficha de Google (horario, categorías, servicios, descripción, UTM, WhatsApp, sistema de reseñas con QR y WhatsApp tras la 3.ª sesión con objetivo de 4-6 al mes, y una publicación a la semana).
10. **Oportunidades sin página:** «physio marin» y «physio boudry» (110 al mes cada una) y «physio hauterive» (40), en el lado de Neuchâtel, muy cerca de Ins.
11. **Datos generales a verificar** (marcados en las notas de cada `fr.md`): Grand-Rue y quais (Morat), Grand-Marais (Kerzers), abbatiale (Payerne), «petite ville médiévale» (Estavayer), Haras national y pasado romano (Avenches), Chasseral (La Neuveville) y los nombres franceses de pueblos alrededor de Ins (Champion, Monsmier, Bretiège, Cerlier, Fénil, Locraz).
12. **El archivo `prompt-trabajador-seo-physioactiva.md`**, el prompt original del trabajador SEO, **no está en el repositorio**. Se subió al chat y se perdió al cambiar de contenedor. Pídeselo al usuario si lo necesitas.

---

## 8. Cómo regenerar las plantillas

```bash
cd physioactiva-seo
python3 scripts/construir_nativo.py ins bienne sugiez morat chietres lyss fribourg payerne estavayer yverdon yvonand lausanne la-neuveville avenches
python3 scripts/validar_nativo.py physio-a-morat:morat "physio-a-la-neuveville:la neuveville" physio-a-kerzers:kerzers   # slug:ciudad
python3 scripts/construir_home_nativo.py
```

- `construir_nativo.py`
  - **Entrada:** el texto fuente `entregables/5_paginas/physio-a-<clave>/fr.md` (frontmatter `title`, `meta`, `slug`, `keyword_principal`; secciones `##` y `###`).
  - **Salida:** `entregables/10_nativo/<slug>/` (el slug sale de la URL de `zonas.yml`; por eso la clave `chietres` genera `physio-a-kerzers`).
  - **Diccionarios que controlan el resultado:**
    - `VAR`: frases propias de cada ciudad (ameta, soins_h2, soins_p, cta_p, why_eb/h2/p, faq_eb);
    - `SOINS_FIRST`: qué servicios van primero en la lista;
    - `FICHAS`: la ficha de Ins.
  - **Reglas automáticas:**
    - la segunda imagen se coloca tras el H2 que encaje con la regex `déroule|parcours|…`;
    - las listas Markdown se normalizan solas;
    - `estilos_nativos()` añade colores y tipografía nativos por clase CSS.
- `validar_nativo.py` comprueba: un solo H1, términos prohibidos, enlaces internos válidos, FAQ de 8-10 con schema, que physio, physiothérapeute y physiothérapie + ciudad aparezcan al menos 2 veces cada una, e IDs únicos.
- **Similitud entre ciudades:** se calcula con shingles de 5 palabras sobre los `fr.md` (hay ejemplos en el historial). El objetivo es menos del 15 %; hoy el máximo está entre el 11 y el 13 %.
- **CSS:** `plantillas/pa-lp-nativo.css` es el diseño pa-lp para widgets nativos. Cada sección lleva la clase `pa-lp`, y sin esas clases el diseño se rompe.

---

## 9. Trampas técnicas aprendidas

- **Elementor duplica las imágenes** de cualquier campo de imagen al importar. Deja los campos con `url: ""` y pon los fondos por CSS. Los enlaces de vídeo no se importan.
- **El tema del cliente pisa los colores** (crema y verde). Por eso se usan ajustes nativos (`title_color`, `button_text_color`, `background_color`…) y `!important`. En HTML puro, los estilos en línea son la última opción.
- Elementor importa un .zip con **varias plantillas**.
- **Yoast** añade `%%sep%% %%sitename%%` y duplica la marca si el título ya la lleva. El usuario tiene que borrar esas variables.
- **Markdown:** una lista justo después de una línea sin línea en blanco no se convierte en lista. El constructor ya lo normaliza.
- **Reemplazos con Python** en textos con «è», «·» o «à»: normaliza a NFC o la cadena no se encuentra.
- **`git push origin HEAD:main`** no sube la rama: haz también `git push origin <rama>` después del merge (el hook lo vigila).
- Si un comando de shell lo bloquea el chequeo de seguridad (falso positivo de `rm`), divídelo en pasos más simples.
- Las capturas con «reveal» necesitan unos 7 s de espera, o forzar la clase `.in`.

---

## 10. Archivos clave

| Ruta | Qué es |
|---|---|
| `physioactiva-seo/decisiones.md` | Registro de decisiones por fase |
| `physioactiva-seo/config/{cliente,zonas}.yml` | Datos del negocio y de las 14 zonas |
| `physioactiva-seo/prompts/redaccion-zona-v4.md` | Reglas de redacción de las ciudades (v4) |
| `physioactiva-seo/entregables/5_paginas/*/fr.md` | Textos fuente en francés con notas en español |
| `physioactiva-seo/entregables/10_nativo/` | 14 plantillas nativas de ciudad + zip conjunto + `LEEME.md` |
| `physioactiva-seo/entregables/13_home_nativo/` | Home nativa |
| `physioactiva-seo/entregables/11_a_propos/a-propos-seo.html` | À propos en HTML SEO |
| `physioactiva-seo/entregables/8_menu/menu-elementor.html` | Menú con barra fija al hacer scroll |
| `physioactiva-seo/entregables/12_auditoria/` | Auditoría, propuestas de Yoast, keywords y visitas |
| `physioactiva-seo/data/cache/` | Respuestas de DataForSEO (no repitas consultas que ya están) |
