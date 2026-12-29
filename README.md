# Teleférico Rush

Juego arcade 3D en el navegador, hecho con Three.js y WebGL. Conduce una cabina de Mi Teleférico sobre La Paz, con el Illimani de fondo: esquiva obstáculos, recoge monedas y pasajeros, y cambia de línea en cada estación. A medida que avanzas, la velocidad aumenta. Si chocas, termina la partida.

**Juega aquí:** [https://jchelo21.github.io/teleferico-rush/](https://jchelo21.github.io/teleferico-rush/)

![Cabina amarilla de Teleférico Rush sobre La Paz con el Illimani de fondo](og-preview.jpg)

## Cómo jugar

La cabina avanza sola. Puedes moverte entre tres carriles y dos alturas.

- **Sube:** pasa por encima de los árboles.
- **Baja:** esquiva los cables elevados.
- **Cambia de carril:** los edificios y las antenas bloquean ambos niveles.
- **Puntos:** cada moneda vale 10 puntos y cada pasajero, 50.
- **Estaciones:** al llegar a cada estación cambias de línea y de color: Roja, Amarilla, Morada, Celeste y Verde.
- **Récord:** tu mejor puntaje se guarda en el navegador.

## Controles

- **Computadora:** flechas o **WASD** para moverte. **Enter** inicia o reinicia la partida y **P** la pausa.
- **Celular:** desliza el dedo a la izquierda, derecha, arriba o abajo.
- El botón de sonido permite activarlo o silenciarlo.

## Ejecutar en local

Sirve esta carpeta con un servidor web local, por ejemplo `python3 -m http.server 8000`, y abre `http://localhost:8000` en un navegador con WebGL. Three.js está incluido en la carpeta `vendor/`.

Este es un proyecto no oficial, inspirado en La Paz y Mi Teleférico.
