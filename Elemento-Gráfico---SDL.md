
***

# TEST SDL

Antes de realizar la parte gráfica del proyecto se creo un código el cual serviría de prueba a todos los integrantes del equipo para comprobar la correcta instalación de la librería SDL. 
> 
Tras finalizar el proyecto, este código se transformo para poder ponerlo en disposición de todo aquel que quiera jugar a nuestro juego y así comprobar que ha instalado correctamente la Librería SDL.
> 
El funcionamiento de este es muy sencillo, además junto al código hay una serie de comentarios explicándolo.
> 
Si requiere mas información acerca de como instalar y usar este **TEST** diríjase a la pagina de la wiki de **INSTALACIÓN SDL**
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