# Web del Grupo Scout Kiomara

Notas para Claude Code (y otros asistentes). Ojo: este archivo es público en gskiomara.es/CLAUDE.md, no pongas datos personales ni claves.

## Cómo trabajar con el usuario
- Respuestas cortas y en español.
- Cambios pequeños (un texto, un color): sin capturas ni comprobación visual.
- No hacer copias de seguridad aparte: si algo no gusta, se recupera del historial de git.
- No inventar datos (nombres, fechas, cifras); si algo no está verificado, avisar.
- "Ponlo en la web" = commit + push a `main` y comprobar que la versión publicada ya tiene el cambio.

## Dónde está la web (hay dos copias, actualizar las dos)
1. **GitHub Pages**: repo `ibanezcanellesdimas-hue/kiomara-web`, rama `main` → https://gskiomara.es (dominio en DonDominio, cuenta del grupo; renovación manual, caduca el 26/11/2027).
2. **Artefacto de Claude** (público): https://claude.ai/artifact/TShGjK8XfXoFvePzuJyMEq — se publica el mismo `index.html`.

Todo está en un único `index.html` (HTML + CSS + JS). Imágenes en `fotos/`, `cromos/`, iconos en `iconos/`, sonido en `sonidos/`, PDFs en `docs/`.

## Partes importantes
- **Minijuego semanal**: lista `RETOS_LOCALES` y funciones `pintarXxx` (Wordle, Laberinto, Caracol volador, Pilla a Kiocol, Memoria, Atrapa, Mochila, Rastro). Subir `SEMANA` en 1 empieza un minijuego nuevo y reinicia los intentos de todos. Al ganar se abre un sobre de 4 cromos.
- **Cromos**: claves `kiomara-cromos-5`, `kiomara-sobre-diario-5`, `kiomara-codigos-usados-2`. Cambiar el nombre de la clave reinicia el progreso de todo el mundo (también en la nube).
- **Cuentas** del minijuego en Supabase (proyecto `uoykpdkacurkfgibvrap`, solo en gskiomara.es, no dentro del artefacto). El progreso se guarda como JSON con las mismas claves que localStorage. El kraal aprueba las cuentas.
- **Lobatos**: huella grande con 4 dedos (Bagheera, Baloo, Kaa, Hermano Gris) que se giran; la almohadilla suena `sonidos/aullido.mp3`.
- **Rutas**: muro de pañoletas, todas a la misma altura para que los nombres queden alineados.
- **Google**: Search Console verificado, `sitemap.xml` y `robots.txt`, favicon y JSON-LD de la organización en el `<head>`.
- Si se cambian cookies o datos guardados, actualizar la tabla de cookies y el aviso de privacidad.

## Pendiente
- Rama `minijuego-rastro`: minijuego nuevo **Sigue el rastro** (tipo "Simón dice" con las 4 ramas, ganar en la ronda 8, `SEMANA = 29`). Ya está en el artefacto, pero NO en gskiomara.es hasta que el usuario lo pida.
- En la ayuda del minijuego pone "edición limitada (ahora, Halloween)": preguntar si se cambia.
