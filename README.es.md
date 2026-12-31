# Lucía aprende

[English](README.md) · **Español**

App web infantil y gratuita para aprender a leer en castellano, pensada para niños y niñas de unos 3 años. Todo funciona con voz, así que no hace falta saber leer para jugar.

Al abrirla se elige quién juega: **Lucía** o **Lucas**. Cada uno tiene su propio dibujo, su nombre y su progreso (estrellas, regalos y dibujos coloreados). Para cambiar de jugador, toca su dibujo en la pantalla de inicio.

Está hecha en un único archivo `index.html` con HTML, CSS y JavaScript puros: sin frameworks, sin dependencias y sin paso de compilación.

## Juegos

| Juego | Qué practica |
|---|---|
| **Las letras** | Las 27 letras del abecedario (ñ incluida) con un dibujo y una palabra de ejemplo (D de dinosaurio) |
| **¿Dónde está?** | Reconocer una letra al oír su nombre |
| **¿Por qué letra empieza?** | Relacionar una letra con palabras que empiezan por ella |
| **Escribir** | Repasar todo el abecedario y los números del 0 al 20 con el dedo; comprueba que se ha repasado entera |
| **Sílabas** | Sílabas directas (ma, me, mi, mo, mu…) con diez consonantes, en modo aprender o jugar |
| **Palabras** | Formar palabras de 2 y 3 sílabas (GA-TO, PE-LO-TA…) |
| **Números** | Del 0 al 20, con puntos para contar, en modo aprender o jugar |
| **Contar** | Contar hasta 20 objetos (dinosaurios incluidos) tocándolos y elegir cuántos hay |
| **Colores y formas** | Diez colores y cinco formas |
| **Memoria** | Parejas de letras, números o 8 tipos de dinosaurio, en tres niveles |
| **Dibujar** | *Dibujo mágico*: se elige uno de 14 dibujos (gato, perro, conejo, unicornio, dos dinosaurios, tortuga, búho, mariposa, pez, pulpo, coche, cohete y helicóptero) y se repasa parte a parte. El propio dibujo cobra vida en una pantalla de juego, donde sigue el dedo y tiene tres botones de acción propios (saltar, bailar, rugir, despegar…). *Unir puntos*: 13 figuras de hasta 20 puntos, dinosaurio incluido. *Colorear*: 10 dibujos (el niño o la niña, dinosaurios, mandalas…) con brocha o bote de pintura |
| **Nube** | Una gatita a la que se le arrastran los regalos que se ganan jugando. Hay 47, y con cada uno hace algo: come, baila, viaja en tren, despega en cohete, cambia de color, se convierte en rana… |

Cada acierto da una estrella, y cada 5 estrellas se consigue un regalo para Nube. Al terminar un dibujo también se gana uno. Equivocarse no quita estrellas: solo da una pista.

## Zona de padres

Se abre manteniendo pulsado el engranaje de la pantalla de inicio durante 2 segundos. Permite:

- Cambiar el nombre con el que saluda la app (cada perfil tiene sus propios ajustes).
- Elegir letras en mayúsculas, minúsculas o las dos.
- Elegir qué letras se practican: solo vocales, vocales + M P L S T N o todo el abecedario. Afecta a «¿Por qué letra empieza?», Palabras y Memoria; los demás juegos usan siempre todas sus letras.
- Elegir hasta qué número se practica: 5, 10 o 20.
- Elegir la voz y su velocidad, y activar o quitar los efectos de sonido.
- Poner un límite de tiempo de juego (10, 15 o 20 minutos).
- Borrar el progreso.

## Cómo usarla

Abre `index.html` en un navegador moderno (Chrome, Safari, Edge o Firefox), en el móvil, la tableta o el ordenador.

### Publicarla con GitHub Pages

1. Sube `index.html`, `favicon.ico` y `apple-touch-icon.png` a la raíz del repositorio.
2. Ve a **Settings → Pages** y, en *Branch*, elige `main` y la carpeta `/ (root)`.
3. En un par de minutos estará disponible en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.
4. En el móvil, abre esa dirección y usa **Añadir a pantalla de inicio** para abrirla como una app.

## Tecnología

- **Voz:** síntesis de voz del navegador (Web Speech API). Usa preferentemente una voz `es-ES`, que se puede cambiar en la zona de padres.
- **Efectos de sonido y música:** generados con la Web Audio API (maullidos, rugidos, canción…); no hay archivos de audio.
- **Gráficos:** los personajes, los dinosaurios, los dibujos para colorear y las figuras de unir puntos son SVG y Canvas escritos en el propio código; no hay imágenes externas.
- **Animación del Dibujo mágico:** un pequeño motor de marionetas hecho desde cero dobla en tiempo real los propios trazos del niño sobre un esqueleto, con muelles, inercia, gravedad y patas que pisan. Sin librerías de físicas.
- **Trazado y coloreado:** Canvas 2D con relleno por zonas (bote de pintura) y comprobación del trazado mediante puntos de control.
- **Tipografías:** [Fredoka](https://fonts.google.com/specimen/Fredoka) y [Andika](https://fonts.google.com/specimen/Andika), cargadas desde Google Fonts. Andika está diseñada para aprender a leer: su «a» y su «g» son las que se enseñan en el colegio.
- **Progreso:** estrellas, regalos, ajustes y dibujos coloreados se guardan, por separado para cada jugador, en el `localStorage` del navegador. Se quedan en ese dispositivo y ese navegador, y no se envía nada a ningún servidor.

## Requisitos y problemas habituales

- **No se oye la voz:** sube el volumen y quita el modo silencio. Si el dispositivo no tiene ninguna voz en español, instala una desde sus ajustes de voz o accesibilidad.
- **Sin conexión:** si descargas `index.html` y lo abres en el dispositivo, funciona sin internet, con tipografías de reserva.

## Privacidad

La app no recoge datos ni usa cookies ni analítica. Lo único que se guarda es el progreso, y solo en el propio navegador. La única conexión externa del código es la carga de las tipografías desde Google Fonts.

## Licencia

[Apache 2.0](LICENSE)
