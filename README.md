# Snake React

Juego clasico de Snake hecho con React sin herramientas de build.

## Descripcion

Este proyecto usa React y Babel desde CDN para poder escribir JSX directamente en el navegador. Todo el juego esta en `index.html`, como pide la tarea.

La estructura principal esta separada en componentes:

- `Game`: controla el estado principal del juego.
- `Board`: dibuja el tablero.
- `Snake`: muestra la serpiente.
- `Food`: muestra la comida.
- `Score`: muestra el puntaje.
- `GameMessage`: muestra el estado inicial o final.

No hay backend porque el juego es completamente frontend y debe funcionar abriendo el archivo en el navegador.

## Como jugar

1. Abrir `index.html` en el navegador.
2. Presionar `Start`.
3. Mover la serpiente con las flechas del teclado o con `W`, `A`, `S`, `D`.
4. Comer la comida roja para crecer y sumar puntos.
5. Evitar chocar con las paredes o con la misma serpiente.

## Reglas implementadas

- Movimiento con teclado.
- Crecimiento al comer comida.
- Deteccion de colisiones con pared y cuerpo.
- Estado de game over.
- Boton para reiniciar.
- Puntaje visible.
- Velocidad aumenta poco a poco con el puntaje.
