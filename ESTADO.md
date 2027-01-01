# Estado de la web — Grupo Scout Kiomara

Última actualización: 01/01/2027 (desde el Mac).

**Desde el 17/12/2026 la web se lleva solo desde el Mac.** No trabajar en ella desde el PC.

## Qué es
Web del Grupo Scout Kiomara (https://gskiomara.es): un único `index.html` en GitHub Pages, con una copia en un artefacto de Claude. Detalles y reglas en `CLAUDE.md`.

## Cómo está ahora
- gskiomara.es y el artefacto tienen la misma versión de `index.html`, con el minijuego «Baja, Kiocol» (semana 32, publicado el 26/12/2026). Las noticias ya respetan los saltos de línea (listas y resumen).
- Minijuego actual: **Salta, Kiocol** hasta 200 m (semana 31, id 14), publicado el 19/12/2026.
- Edición limitada activa: **Navidad**, del 06/12/2026 al 31/01/2027 (alargada el 02/01/2027; antes acababa el 6). Halloween terminó el 05/12/2026.
- La ayuda del minijuego muestra sola la edición activa.
- Carpeta del proyecto: `Web Kiomara` en el Escritorio de OneDrive (en el Mac, `~/Library/CloudStorage/OneDrive-Personal/Desktop/Web Kiomara`). GitHub es la copia que manda.

## Hecho
- 05/12/2026: ayuda del minijuego con la edición activa en vez de "(ahora, Halloween)" fijo. Publicado "Sigue el rastro" (antes "Pilla a Kiocol", semana 28).
- 10/12/2026: notas de trabajo entre PC y Mac en `CLAUDE.md`, `AGENTS.md` y este archivo. Borrada (a la papelera) la carpeta sobrante «Mejorar diseño de la web», que era una plantilla vacía de este mismo proyecto. El Escritorio pasó a OneDrive: la carpeta está ahora en `%USERPROFILE%\OneDrive\Desktop\Web Kiomara`.
- 12/12/2026: minijuego nuevo Caracol volador (el tipo Flappy Bird) con 15 troncos en vez de 10; probado primero en el artefacto.
- 17/12/2026: primera sesión en el Mac. Carpeta completa y al día con GitHub; `git`, `git fetch` y `git pull` funcionan. `git push` no: no hay sesión de GitHub guardada.
- 19/12/2026: minijuego nuevo Salta, Kiocol (estilo Sky Jump), con la meta en 200 m.
- 22/12/2026: noticias para varias ramas a la vez (formulario de administradores). Revisión de seguridad del cambio: sin claves en el código, RLS activa en las tres tablas, una cuenta normal no puede publicar (probado y rechazado) y el texto de las noticias no se ejecuta como código.
- 23/12/2026: fecha de lo que se anuncia en las noticias («¿Cuándo es?» y «Hasta», opcionales). Columnas nuevas `evento` y `evento_fin` en la tabla `noticias` de Supabase. Comprobado que un administrador puede guardarlas y una cuenta normal no.

## Decisiones
- La web se lleva solo desde el Mac (17/12/2026).
- Subir a GitHub desde Chrome (ver `CLAUDE.md`, «Trabajo entre PC y Mac»), porque `git push` no tiene sesión ni en el PC ni en el Mac.
- No inventar cromos, nombres ni fechas: los pone el usuario.

## Pendiente / siguiente paso
- Para el siguiente minijuego: `SEMANA` a 32 y cambiar el «Ahora es …» de la ayuda.
- **Dos tops (idea del grupo, sin empezar):** top 5 de cromos, sin premio; y top 5 de puntos del minijuego: al ganar el sobre, puntos a 0 y 5 intentos, cuenta la mejor partida y el sábado el primero gana un sobre de 1 cromo. Supuesto sin confirmar: 5 intentos por semana. Necesita cambios en Supabase (hoy cada uno solo lee lo suyo) y en el aviso de privacidad, y enseñar los usuarios solo a cuentas aprobadas. Los puntos se calculan en el móvil: se pueden falsear.
- Los minijuegos se cambian normalmente los sábados por la tarde, cuando el usuario lo pida; primero en el artefacto.
- Navidad termina el 31/01/2027 (último día): sus cromos conseguidos pasan solos al baúl (comprobado en el código). No hay que hacer ni preguntar nada; si el grupo quiere otra edición, la pedirá.
- En GitHub sigue la rama `minijuego-rastro`, ya incluida en `main`; se puede borrar si el usuario quiere.
- En el Escritorio hay un `web-kiomara.zip` del 23/10/2026 (copia antigua); no se ha tocado.

## Última conversación
_(Escrita el 19/12/2026 desde el Mac. Reescríbela al terminar algo.)_
- La web se lleva solo desde el Mac; se sube con el Chrome del Mac (elegir el navegador macOS, no el Windows).
- El usuario contó la idea de los dos tops (ver «Pendiente»); se miró cómo encajaría, sin cambiar nada.
- Pidió un minijuego como el Sky Jump de Pou: empieza bajo tierra (0-20 m), pasa por un campamento en el bosque (20-50 m), el cielo (50-100 m) y las estrellas. Primero se puso el sobre a los 100 m; tras verlo en el artefacto, pidió subirlo a 200 m y publicarlo.
- Creado «Salta, Kiocol» con dibujos propios. Puntos = metros + 5 por galleta. Hay plataformas que se mueven y otras que se rompen.
- Probado en una copia local: dedo, flechas, caída, reintento, sobre de 4 cromos en la meta y récord guardado.
- Publicado en GitHub (gskiomara.es) y en el artefacto.
- ChatGPT no lo ha revisado (agotado hasta el domingo 20/12/2026 a las 12:59).
- Tras publicarlo, el usuario avisó de que Kiocol no seguía bien al dedo. Arreglado (ahora va justo debajo del dedo) y publicado en la web y en el artefacto con su visto bueno. No se tocó `SEMANA`: nadie pierde cromos, sobres ni récords.
- Comentó que en Pou se juega inclinando el móvil. Propuesto, sin hacer: un botón opcional «Jugar inclinando» (en iPhone pide permiso; en el artefacto no funciona, solo se puede probar en la web).
- 22/12: pidió que los administradores puedan poner una noticia para varias ramas a la vez, viéndolo antes. «Para quién» pasa de desplegable a botones; se guarda en la misma columna `rama`, separado por comas (sin cambios en Supabase). Probado crear y editar en una copia y puesto en el artefacto.
- Lo de inclinar el móvil y los dos tops quedan aparcados: dijo que ya está bien así.
- Publicado en la web con su visto bueno y quitado el modo de prueba del artefacto. ChatGPT lo revisó: propuso no volver a «Todo el grupo» al desmarcar todo; se descartó porque el formulario avisa de dónde saldrá.
- Mejora posible, sin hacer: poner límite de tamaño y tipo a las fotos de noticias en Supabase (solo suben administradores).
- Después vio que las noticias solo tenían fecha de publicación. Se añade la fecha de lo que se anuncia (un día o varios), sin hora ni lugar porque no los quiso. Sale arriba de la noticia en una línea discreta, solo con número y mes (pidió que no fuera una franja de color ni llevara el día de la semana), en gris con «Ya ha pasado» cuando termina, y la de publicación queda en pequeño. Probado en una copia y puesto en el artefacto.
- El texto quedó en «El 16 de enero» o «Del 23 al 24 de enero». Publicado con su visto bueno y quitado el modo de prueba del artefacto. ChatGPT lo revisó: solo avisó de que «Ya ha pasado» no cambia en una página que se queda abierta a medianoche; se descartó porque se arregla al recargar.
- Después se redactó en el chat una noticia para el Piorutas (campamento de Pioneros y Rutas); la publica el usuario. Al prepararla se vio que las listas salían en una sola línea: arreglado en la carpeta, sin publicar.
- 26/12: minijuego de snowboard «Baja, Kiocol», mucho más difícil que el anterior a petición suya: 1000 metros y 30 galletas para ganar, avalancha que persigue (la alejan las puertas y las rampas), hielo, bolas de nieve y noche con linterna. Objetos dibujados por ChatGPT; Kiocol es el dibujo original con gorro de Navidad, gafas y tabla encima, porque pidió cuidar los ojos (van en la punta de los cuernos).
- Un robot de prueba gana unas 2 de cada 3 partidas jugando muy fino, 1 de cada 3 normal y casi ninguna a lo loco. Dura alrededor de un minuto. Falta probarlo en un móvil de verdad.
- Lo probó en el artefacto y pidió subirlo tal cual. Publicado en la web. Después pidió publicar también el arreglo de los saltos de línea de las noticias, y se hizo.
- Pidió bajar un 5 % los cromos comunes y subírselo a los raros: común 65 %, raro 25 %, épico 9 %, legendario 1 % (`PROB_RAREZA` y el texto de la ayuda). Publicado en la web y en el artefacto.
- 31/12: 21 cromos nuevos (75 al 95): 11 comunes, 3 raros, 1 épico, 1 legendario y 5 de la edición de Navidad (salen hasta el 31/1/2027). Probabilidades nuevas: común 50 %, raro 30 %, épico 15 %, legendario 5 %. Publicado en la web y en el artefacto. Los cromos se piden en PNG y se convierten a webp de 500 × 707.
- «Baja, Kiocol» les pareció fácil, pero se queda así. Para el siguiente minijuego quiere algo dificilísimo; ideas habladas: escalada con cuerda, cueva con gravedad invertida, doble Kiocol, lluvia de estrellas y torre. Sin elegir ni empezar.
- 01/01/2027: animación de Año Nuevo (fuegos, «2027» y Kiocol con gorro y bengala). No se puede saltar y se relanzó para todos (clave `kiomara-feliz-2027-2`). Sale una vez por navegador hasta el 6/1 y luego deja de salir sola; en el artefacto sale en cada recarga. Publicada en la web y en el artefacto. Kiocol con gorro lo dibujó ChatGPT (`kiocol-anio.webp`). La idea de regalar un sobre se dejó.
- 02/01/2027: pidió alargar la edición limitada de Navidad hasta el 31/01/2027. Cambiada la fecha en `EDICIONES`; los cromos, sobres y códigos siguen igual. Publicado en la web y en el artefacto.
- Siguiente: elegir el próximo minijuego cuando el usuario quiera.
