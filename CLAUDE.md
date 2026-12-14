# CLAUDE.md — Portafolio de Xavier López González

## Qué es
Web personal de Xavier López González (Almería, España): desarrollador web, Android e IA en formación.
Muestra sus proyectos, quién es, su trayectoria y cómo contactarle. Todo en español.
Repositorio: github.com/Xavierlopex/portafolio. Pensada para publicarse en Vercel o GitHub Pages directamente desde aquí.

## Estructura
```
index.html              # Toda la página: inicio, trabajo, sobre mí, trayectoria, contacto
assets/css/styles.css   # Estilos (variables arriba, una sección por bloque, móvil al final)
assets/img/             # Imágenes de los proyectos, foto y favicon
  foto.jpg              # Foto de Xavier (600x600, recortada de la que él pasó). Si falta, se ven las iniciales "XL"
  animexaltop-captura.jpg # Captura real de AnimeXalTop hecha por Xavier (recortada a 16:10)
  andarax-bi-captura.jpg # Captura real del panel BI hecha por Xavier (recortada a 16:10)
  xkipxongs-captura.jpg # Captura real de la pantalla principal (Waydroid), centrada sobre el fondo de la app a 16:10
CLAUDE.md               # Este archivo
README.md               # Presentación del repo
```
No hay framework, build ni dependencias: HTML + CSS estático. El único script es una línea que pone el año en el pie.

## Comandos
```bash
# Ver en local (desde la raíz del repo)
cd ~/portafolio && python3 -m http.server 8000   # y abrir http://localhost:8000

# Publicar en Vercel: importar el repo en vercel.com → Framework "Other", sin comando de build.
```

## Cómo se presenta cada proyecto
Inspirado en el ORDEN de la sección de trabajos de tentwright.com y de los portfolios que enlaza
(oswaldoleon.com, joshrubio.es, isabelmartinezcastro.com). No copiar su diseño ni sus textos.

Cada `<article class="work">` sigue este orden:
1. Imagen (captura real recortada a 16:10 o, si no hay, el logo real del proyecto)
2. Tipo · año (ej. `Web full-stack · IA · 2026`)
3. Nombre (`<h3>`)
4. Descripción corta (1–2 frases)
5. Tecnologías separadas por ` · `
6. Enlaces: `Ver la web →`, `Ver el código →`, `Descargar APK →` (solo los que existan)

Para añadir un proyecto: copiar un `<article class="work">` completo y cambiar sus datos.
Las capturas reales se guardan en `assets/img/` y sustituyen al logo; al poner una captura,
quitar la clase `work__img--logo` (y `work__img--light`) del `<figure>`.

## Proyectos actuales
| Proyecto | Repo | Enlace público |
|---|---|---|
| AnimeXalTop | github.com/Xavierlopex/animexaltop | https://animexaltop.ai.studio |
| Conservas del Andarax · BI | github.com/Xavierlopex/Prueba-practica-escolar | (no publicado) |
| Xkipxongs (Android) | github.com/Xavierlopex/Xkipxongs | APK en Releases v1.0 |

## Decisiones de diseño
- Tema oscuro (fondo `#0f1318`), acento turquesa `#5eead4`, detalle ámbar `#fbbf24` para tipos/años.
- Tipografías: Space Grotesk (títulos), Inter (texto), JetBrains Mono (etiquetas y detalles "de código").
- Una sola página con anclas; cabecera fija; todo funciona en móvil (las tarjetas pasan a una columna < 760 px).
- Accesible: enlace "Saltar al contenido", textos alternativos en todas las imágenes, contraste AA.

## Preferencias de Xavier (respetarlas siempre)
- **No inventar nada.** Solo datos que estén en sus repos, en su web anterior o que él haya dicho. Si falta algo, preguntarle.
- **Antes de subir nada a GitHub, decirle qué se va a subir y esperar su "sí".**
- Contacto que se muestra: gonzalezlopez.xavi@gmail.com, +34 643 763 740 y LinkedIn (linkedin.com/in/xavierlopezgonzalez).
  No usar el correo de la cuenta de GitHub.
- No destacar su experiencia de camarero/hostelería en materiales profesionales.
- La experiencia docente son **prácticas docentes** dentro de la licenciatura, no un empleo contratado.
- Usa Garuda Linux. En comandos de terminal, incluir siempre el `cd` a la carpeta.
- Commits con el correo no-reply de GitHub (`Xavierlopex@users.noreply.github.com`): su correo real es privado y GitHub rechaza el push si no.
- Cuando una tarea se repita, proponerle convertirla en skill y crearla solo si dice que sí.

## Capturas
Todas las capturas las hace Xavier (AnimeXalTop en el navegador, panel BI en AI Studio, Xkipxongs en Waydroid) y aquí solo se recortan a 16:10.
Desde el entorno de Claude no se pueden hacer: esas apps necesitan Jikan/AniList, BigQuery o Android.
