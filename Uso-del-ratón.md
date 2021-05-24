# USO DEL RATÓN
Acompañando a la parte gráfica del proyecto también podemos encontrar el uso del ratón para por ejemplo seleccionar apuestas u otras opciones.
>
El funcionamiento de este es muy sencillo. Primero empecemos con las asignaciones de las variables que utilizaremos para ello.
```C
     _Bool on = 1;  //Para alternar entre activa o desactiva la cola de eventos de SDL
      int rx,ry;     //posiciones x e y del ratón
      Uint32 inicio;
```
Las asignaciones son pocas y bastante simple, tenemos __Bool_ la cual nos ayudara a alternar el funcionamiento de la cola de eventos de _SDL_PollEvent(&WindowEvent)_
