# Uso del ratón 
Acompañando a la parte gráfica del proyecto también podemos encontrar el uso del ratón para por ejemplo seleccionar apuestas u otras opciones.
>
El funcionamiento de este es muy sencillo. Primero empecemos con las asignaciones de las variables que utilizaremos para ello.
```C
     _Bool on = 1;  //Para alternar entre activa o desactiva la cola de eventos de SDL
      int rx,ry;     //posiciones x e y del ratón
```
Las asignaciones son pocas y bastantes simples, tenemos __Bool_, la cual nos ayudara a alternar el funcionamiento de la cola de eventos de _SDL_PollEvent(&WindowEvent)_, y la definición de las coordenadas del ratón _rx_ y _ry_.
```C
while(on)
        {
            SDL_UpdateWindowSurface(ventana);
            while(SDL_PollEvent(&windowEvent)) //Cola de eventos de SDL (Almacena los eventos como es el 
             caso de los clicks)
            {
                switch(windowEvent.type)
                {
                case SDL_QUIT: //En caso de ser evento nulo se finaliza el bucle
                    on = 0;
                    break;
                case SDL_MOUSEBUTTONDOWN: //En caso de que un evento sea un click ocurrira esta opción
                    rx = windowEvent.button.x; //Definimos las posiciones del click
                    ry = windowEvent.button.y;
                    if(((rx>=400)&&(rx<=800))&&((ry>=130)&&(ry<=255)))
                    {
                        letra = 'C';
                        on=0;
                    }
                    if(((rx>=400)&&(rx<=800))&&((ry>=440)&&(ry<=565)))
                    {
                        letra = 'M';
                        on=0;
                    }
                    if((rx<400)&&(rx>800)&&(ry<130)&&(ry>255)&&(rx<400)&&(rx>800)&&(ry<440)&&(ry>565)) 
                         //Si no se da en ningun recuadro se sigue ejecutando
                         on = 1;
                    break;
                }
            }
        }
        on = 1;
```
Para empezar expliquemos que es esto de _SDL_PollEvent_, con ella conseguimos que el programa espere los eventos detectados, si este se trata de tipo _SDL_Quit_ la cola de eventos se cierra y deja de ejecutarse, en cambio si ocurre un evento de tipo _SDL_MOUSEBUTTONDOWN_ el programa localizará sobre que zona se hizo clic y tras detectar esto verá sobre que opción realizo el clic el jugador, la localización de este es gracias a la utilización de las coordenadas de la ventana, esto se realiza con ayuda por ejemplo de _windowEvent.button_ la cual se encarga de "localizar" el clic.
>
Resumiendo todo, es como si escribieras directamente en la consola la opción que desee pero en vez de tener que escribirla solo tiene que pulsar la opción deseada y el código ya lo "escribirá" por ti.
