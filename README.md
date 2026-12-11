# Lucía aprende

App web infantil y gratuita para aprender a leer en castellano, pensada para niños y niñas de unos 3 años. Todo funciona con voz, así que no hace falta saber leer para jugar.

Está hecha en un único archivo `index.html` con HTML, CSS y JavaScript puros: sin frameworks, sin dependencias y sin paso de compilación.

## Juegos

| Juego | Qué practica |
|---|---|
| **Las letras** | Las 27 letras del abecedario (ñ incluida) con un dibujo y una palabra de ejemplo |
| **¿Dónde está?** | Reconocer una letra al oír su nombre |
| **¿Por qué letra empieza?** | Relacionar una letra con palabras que empiezan por ella |
| **Escribir** | Repasar letras y números con el dedo; comprueba que se ha repasado entera |
| **Sílabas** | Sílabas directas (ma, me, mi, mo, mu…) con diez consonantes, en modo aprender o jugar |
| **Palabras** | Formar palabras de 2 y 3 sílabas (GA-TO, PE-LO-TA…) |
| **Números** | Del 0 al 10, con puntos para contar |
| **Contar** | Contar objetos tocándolos y elegir cuántos hay |
| **Colores y formas** | Diez colores y cinco formas |
| **Memoria** | Parejas de letras en tres niveles |
| **Dibujar** | Unir puntos (11 figuras) y colorear (8 dibujos y mandalas) con brocha o bote de pintura |

Cada acierto da una estrella, y cada 5 estrellas se consigue una pegatina para el álbum. Equivocarse no quita estrellas: solo da una pista.

## Zona de padres

Se abre manteniendo pulsado el engranaje de la pantalla de inicio durante 2 segundos. Permite:

- Cambiar el nombre con el que saluda la app.
- Elegir letras en mayúsculas, minúsculas o las dos.
- Elegir qué letras se practican: solo vocales, vocales + M P L S T N o todo el abecedario.
- Contar hasta 5 o hasta 10.
- Elegir la voz y su velocidad, y activar o quitar los efectos de sonido.
- Poner un límite de tiempo de juego (10, 15 o 20 minutos).
- Borrar el progreso.

## Cómo usarla

Abre `index.html` en un navegador moderno (Chrome, Safari, Edge o Firefox), en el móvil, la tableta o el ordenador.

### Publicarla con GitHub Pages

1. Sube `index.html` a la raíz del repositorio.
2. Ve a **Settings → Pages** y, en *Branch*, elige `main` y la carpeta `/ (root)`.
3. En un par de minutos estará disponible en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.
4. En el móvil, abre esa dirección y usa **Añadir a pantalla de inicio** para abrirla como una app.

## Tecnología

- **Voz:** síntesis de voz del navegador (Web Speech API). Usa preferentemente una voz `es-ES`, que se puede cambiar en la zona de padres.
- **Efectos de sonido:** generados con la Web Audio API; no hay archivos de audio.
- **Gráficos:** el personaje, los dibujos para colorear y las figuras de unir puntos son SVG y Canvas escritos en el propio código; no hay imágenes externas.
- **Trazado y coloreado:** Canvas 2D con relleno por zonas (bote de pintura) y comprobación del trazado mediante puntos de control.
- **Tipografías:** [Fredoka](https://fonts.google.com/specimen/Fredoka) y [Andika](https://fonts.google.com/specimen/Andika), cargadas desde Google Fonts. Andika está diseñada para aprender a leer: su «a» y su «g» son las que se enseñan en el colegio.
- **Progreso:** estrellas, ajustes y dibujos coloreados se guardan en el `localStorage` del navegador. Se quedan en ese dispositivo y ese navegador, y no se envía nada a ningún servidor.

## Requisitos y problemas habituales

- **No se oye la voz:** sube el volumen y quita el modo silencio. Si el dispositivo no tiene ninguna voz en español, instala una desde sus ajustes de voz o accesibilidad.
- **Sin conexión:** la app funciona sin internet, pero entonces usa tipografías de reserva.

## Privacidad

La app no recoge datos ni usa cookies ni analítica. Lo único que se guarda es el progreso, y solo en el propio navegador.
