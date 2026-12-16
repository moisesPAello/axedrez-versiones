# 0.3.0-beta.11 · Clases de pieza

*2026-11-04* · **[Descargar](https://github.com/moisesPAello/axedrez-versiones/releases/tag/v0.3.0-beta.11)**

Con tantas piezas de otros juegos, las cartas de conversión dejaban de servir: pedían un caballo o un alfil justo cuando tu ejército ya no los tenía. Ahora cada pieza tiene una **clase**, y las cartas piden una clase en vez de una pieza.

## Las clases

- **Peón, ligera, menor, mayor y superior**, según lo que vale cada pieza.
- Una carta que pide **una pieza menor** acepta cualquier menor: un caballo, un alfil, un caballo del xiangqi o una cebra. Los soldados y los peones de otros juegos cuentan como peón.
- Pieza menor por alfil y por caballo, Pieza menor y dos peones por una torre, Una pieza menor por tres peones y Cañón ahora piden una clase. Las cartas de un juego en particular siguen pidiendo su pieza.
- *Cañón por alfil* sale de la tienda: con las clases repetía la de Cañón.

## En la tienda y el Almanaque

- "Pieza menor" y las demás clases son enlaces en los textos: abren una ventanita con las piezas de esa clase.
- El Almanaque se puede ver **por juego o por clase**, y la ficha de cada pieza dice su clase.
- Si te falta la pieza que pide una carta, la tienda te dice cuál ("Te falta: caballo.").

**En el navegador:** juega en https://axedrez.moisespaello.dev, siempre con la última versión. Entra con tu correo de la prueba y el código que te llega.

**Para descargar:** el `.apk` en Android, o el `.zip` de Windows o Linux, en *Assets* al final de la release. Los «Source code» que agrega GitHub son las notas de este repo, no el juego. Windows avisa que no está firmado: toca «Más información» y después «Ejecutar de todos modos».
