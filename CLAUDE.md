# Web del Grupo Scout Kiomara

Notas para Claude Code (y otros asistentes). Ojo: este archivo, `AGENTS.md` y `ESTADO.md` son públicos en gskiomara.es (todo lo del repo se publica): nada de datos personales ni claves.

Al empezar una sesión, lee también `ESTADO.md` (qué se hizo, qué falta y siguiente paso).

## Cómo trabajar con el usuario
- Respuestas cortas, en español y sin tecnicismos.
- Cambios pequeños (un texto, un color): sin capturas ni comprobación visual.
- No hacer copias de seguridad aparte: si algo no gusta, se recupera del historial de git.
- No inventar datos (nombres, fechas, cifras); si algo no está verificado, avisar.
- "Ponlo en la web" = guardar en `main` de GitHub y comprobar que gskiomara.es ya tiene el cambio. Si cambia `index.html`, actualizar también el artefacto.
- Al terminar algo, actualizar `ESTADO.md` sin que lo pida y subirlo a GitHub.

## Trabajo entre PC y Mac
- El usuario alterna PC (Windows) y MacBook. La carpeta del proyecto es `Web Kiomara` dentro del Escritorio de OneDrive (PC: `%USERPROFILE%\OneDrive\Desktop\Web Kiomara`), que se sincroniza entre los dos. Nunca guardar nada en `%USERPROFILE%\Desktop` (ya no se usa).
- Aun así, **GitHub es la copia que manda** (es lo que se publica). Al empezar: `git status` y `git pull`; si la carpeta no estuviera, clonar `https://github.com/ibanezcanellesdimas-hue/kiomara-web`. Al terminar: que todo quede subido a `main`. No trabajar a la vez en los dos ordenadores (OneDrive puede liar la carpeta `.git`).
- Este proyecto no necesita Python ni node: es HTML estático. Si algún día hace falta un entorno, va en `%USERPROFILE%\Entornos\kiomara-web` (fuera del Escritorio), nunca dentro ni con uniones o symlinks.
- **Subir a GitHub**: en el PC, `git push` no tiene sesión iniciada (la ventana de inicio de sesión se cierra sola) y el usuario no quiere hacerlo en la terminal. Se sube desde su **Chrome** (Claude in Chrome), donde sí tiene la sesión de GitHub: `github.com/ibanezcanellesdimas-hue/kiomara-web/upload/main` → subir los archivos cambiados → "Commit directly to the main branch". Después `git fetch` + `git reset --hard origin/main` para que la copia local quede igual. `git fetch`/`pull` sí funcionan sin sesión (el repo es público).
- **Desde el 17/12/2026 la web se lleva solo desde el Mac.** Ahí `git fetch`/`pull` funcionan, pero `git push` no tiene sesión: usar el mismo método con el Chrome del Mac (elegir el navegador macOS si también sale el de Windows).

## Dónde está la web (hay dos copias, actualizar las dos)
1. **GitHub Pages**: repo `ibanezcanellesdimas-hue/kiomara-web`, rama `main` → https://gskiomara.es (dominio en DonDominio, cuenta del grupo; renovación manual, caduca el 26/11/2027). Tarda 1-2 minutos en publicarse.
2. **Artefacto de Claude** (público): https://claude.ai/artifact/TShGjK8XfXoFvePzuJyMEq — el mismo `index.html`. Se actualiza con las herramientas de artefactos (`edit_version`); al ser público hay que indicar `shared_live: "public"` y su título.

Todo está en un único `index.html` (HTML + CSS + JS). Imágenes en `fotos/`, `cromos/`, iconos en `iconos/`, sonido en `sonidos/`, PDFs en `docs/`.

## Partes importantes
- **Minijuego semanal**: lista `RETOS_LOCALES` y funciones `pintarXxx` (Wordle, Laberinto, Caracol volador, Pilla a Kiocol, Memoria, Atrapa, Mochila, Rastro). Normalmente se cambia los sábados por la tarde, cuando el usuario lo pide en el momento. Primero se pone en el artefacto para probarlo y, cuando el usuario da el visto bueno, en GitHub. Subir `SEMANA` en 1 empieza un minijuego nuevo y reinicia los intentos de todos (los cromos se conservan). No cambia solo por fechas: hay que hacerlo a mano. La ayuda ("Ahora es …") también se cambia a mano. Al ganar se abre un sobre de 4 cromos.
- **Ediciones limitadas** (`EDICIONES`, con fechas `desde`/`hasta`, hora del dispositivo de cada uno): mientras una está activa, cada cromo del sobre tiene un 15 % de ser de esa edición; al terminar, sus cromos dejan de salir y sus códigos secretos dejan de funcionar. La ayuda muestra sola "(ahora, <edición>)" o nada (`pintarEdicionAhora`). Los cromos conseguidos de una edición terminada pasan solos al «Baúl de ediciones limitadas», al final del álbum. Las ediciones nuevas las decide y las pide el grupo: no proponerlas ni recordarlas.
- **Cromos**: claves `kiomara-cromos-5`, `kiomara-sobre-diario-5`, `kiomara-codigos-usados-2`. Cambiar el nombre de la clave reinicia el progreso de todo el mundo (también en la nube).
- **Cuentas** del minijuego en Supabase (proyecto `uoykpdkacurkfgibvrap`, solo en gskiomara.es, no dentro del artefacto). El progreso se guarda como JSON con las mismas claves que localStorage. El kraal aprueba las cuentas.
- **Lobatos**: huella grande con 4 dedos (Bagheera, Baloo, Kaa, Hermano Gris) que se giran; la almohadilla suena `sonidos/aullido.mp3`.
- **Rutas**: muro de pañoletas, todas a la misma altura para que los nombres queden alineados.
- **Google**: Search Console verificado, `sitemap.xml` y `robots.txt`, favicon y JSON-LD de la organización en el `<head>`.
- Si se cambian cookies o datos guardados, actualizar la tabla de cookies y el aviso de privacidad.

## Qué puede aportar ChatGPT aquí
- Ideas y variantes de minijuegos nuevos, y revisar el código de un minijuego antes de publicarlo.
- Revisar textos (ortografía, que se entiendan para familias y chavales).
- Criticar el diseño con capturas de antes y después.
- No: inventar nombres, fechas o fotos de personas del grupo.
