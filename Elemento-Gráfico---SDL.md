
# TEST SDL

Antes de realizar la parte gráfica del proyecto se creo un código el cual serviría de prueba a todos los integrantes del equipo para comprobar la correcta instalación de la librería SDL. 
> 
Tras finalizar el proyecto, este código se transformo para poder ponerlo en disposición de todo aquel que quiera jugar a nuestro juego y así comprobar que ha instalado correctamente la Librería SDL.
> 
El funcionamiento de este es muy sencillo, además junto al código hay una serie de comentarios explicándolo.
> 
Si requiere mas información acerca de como instalar y usar este **TEST** diríjase a la página de la wiki de [[Descarga e instalación de la librería SDL]]
***

# Elemento Gráfico SDL

Antes de pasar a explicar las funciones primero se debe hablar de las asignaciones a punteros previas para el funcionamiento y de la creación de la ventana gráfica utilizada.
> 
En la parte de asignaciones en **2.1-Codigo juego** encontramos una serie de elementos como:
> 
1. SDL_Window --> Sirve para definir la ventana gráfica que posteriormente se abrirá.
> 
2. SDL_Surface --> Sirve para asignar a puntero la capacidad de almacenar imágenes.
> 
3. SDL_Rect --> Estructura propia de SDL la cual sirve para asignar a un puntero la capacidad de almacenar una posición (X,Y) además de almacenar el ancho de una imagen (W) y su altura (H).

```C
    SDL_Window *ventana=NULL;
    SDL_Surface *Dado[5]={NULL};
    SDL_Surface *Dadoia[5]={NULL};
    SDL_Surface *fondo=NULL;
    SDL_Surface *windowSurface=NULL;
    //Otras muchas variables SDL_Surface han sido asignadas dentro de las funciones para evitar conflictos. 

    SDL_Rect locdado;
    SDL_Rect locdadoia;
    SDL_Rect locmesa;
    SDL_Rect loccant;
    SDL_Rect locapdado;
    SDL_Rect loctextocant;
    SDL_Rect loctextodado;
    SDL_Rect locapostar;
    SDL_Rect locmentiroso;
    SDL_Rect lochistodado;
    SDL_Rect lochistodadoia;
    SDL_Rect locapuestaia;
    SDL_Rect loctextoapuestaia;

    if(SDL_Init(SDL_INIT_EVERYTHING)<0)//Comprobamos que SDL se inicia correctamente
    {
        printf("ERROR AL INICIAR LA LIBERIA DE SDL2\n");
        exit(-1);
    }

    //Abrimos la ventana que vamos a usar
    ventana = SDL_CreateWindow("DADO MENTIROSO",
                               SDL_WINDOWPOS_CENTERED,
                               SDL_WINDOWPOS_CENTERED,
                               anchu, altu,
                               SDL_WINDOW_ALLOW_HIGHDPI);

    windowSurface = SDL_GetWindowSurface(ventana);
    if(ventana==NULL)//Comprobamos que se abre correctamente la ventana
    {
        printf("ERROR AL ABRIR LA VENTANA EMERGENTE\n");
        exit(-1);
    }
```
Una vez creada la ventana con la cuál mostraremos el juego en cuestión utilizaremos una serie de funciones para el desarrollo visual del juego.

```C
void crearfondo(SDL_Surface *fondo,SDL_Surface *windowSurface);
void tusdados(SDL_Surface *windowSurface, SDL_Rect locdado,int dados_jugador1[],SDL_Window *ventana,SDL_Surface *Dado[5]);
void mesa(SDL_Surface *windowSurface, SDL_Rect locmesa,SDL_Window *ventana);
void apostarcant(SDL_Surface *windowSurface, SDL_Rect loccant,SDL_Rect loctextocant,SDL_Window *ventana);
void apostardado(SDL_Surface *windowSurface, SDL_Rect locapdado,SDL_Rect loctextodado,SDL_Window *ventana);
void aposmenti(SDL_Surface *windowSurface, SDL_Rect locapostar, SDL_Rect locmentiroso,SDL_Window *ventana);
void victoria(SDL_Surface *fondo, SDL_Surface *windowSurface,SDL_Window *ventana);
void derrota(SDL_Surface *fondo, SDL_Surface *windowSurface,SDL_Window *ventana);
void mentiroso(SDL_Surface *fondo, SDL_Surface *windowSurface,SDL_Window *ventana, int h);
void dadosia(SDL_Surface *windowSurface,int dados_jugador2[],SDL_Surface *dadosia[5],SDL_Rect locdadoia,SDL_Window *ventana);
void apostaria(SDL_Surface *windowSurface,int cantidad_apostada, int num_dado_apostado, SDL_Rect locapuestaia,SDL_Rect loctextoapuestaia, SDL_Window *ventana);
int histodados(SDL_Surface *windowSurface,int cantidad_apostada,int num_dado_apostado,SDL_Rect lochistodado,SDL_Window *ventana);
int histodadosia(SDL_Surface *windowSurface,int cantidad_apostada,int num_dado_apostado,SDL_Rect lochistodadoia,SDL_Window *ventana);
```
Estas funciones por ejemplo son las funciones las cuales están definidas en **2.0-Libreria de fundiones**.
>
Aquí hay funciones tanto para cargar y actualizar el fondo, mostrar los dados de los jugadores y la ia, mostrar la imagen de derrota y victoria, etc...
>
Para explicar de manera sencilla el funcionamiento de una de las funciones podemos tomar como ejemplo la función **mesa**.
```C
void mesa(SDL_Surface *windowSurface, SDL_Rect locmesa,SDL_Window *ventana)
{
    SDL_Surface *mesa=NULL;

    mesa = SDL_LoadBMP("IMG/MESA.bmp");
    locmesa.x = 257;
    locmesa.y = 0;
    locmesa.w = mesa->w;
    locmesa.h = mesa->h;
    SDL_BlitSurface(mesa,NULL,windowSurface,&locmesa);
    SDL_UpdateWindowSurface(ventana);
}
```
En esta función primero definimos el puntero que almacenera la imagen con _SDL_Surface_ , después cargamos la imagen _MESA.bmp_ en el puntero, posteriormente definimos la posición x e y donde se colocara dicha imagen, definimos la anchura la cual será la misma que la imagen _MESA_ al igual que ocurre con la altura de esta y por ultimo cargamos la imagen, le asignamos la posición establecida con _SDL_BlitSurface_ y actualizamos la ventana con _SDL_UpdateWindowSurface_ y así hacemos visual la imagen cargada.
>
En algunas funciones también podemos encontrar herramientas como _SDL_Delay_ o _Sleep_, estas herramientas sirven para que el programa espere la cantidad de tiempo establecida antes de ejecutar la función siguiente, con esto conseguimos darle un poco mas de movimiento a la hora de mostrar los dados.
```C

    SDL_Delay(400);
    Sleep(3000);
```
También cabe destacar unas últimas funciones las cuales se encargan de liberar punteros, estas se llaman _SDL_FreeSurface_, trabajan igual que los _free()_ simples de punteros, de hecho se utilizan de la misma forma.
```C
    SDL_FreeSurface(dadoapuesta);
```

Por último para cerrar la ventana y liberar toda la memoria utilizada usamos las funciones _SDL_DestroyWindow_ y _SDL_Quit_. 
```C
    SDL_DestroyWindow(ventana);
    SDL_Quit();
```
