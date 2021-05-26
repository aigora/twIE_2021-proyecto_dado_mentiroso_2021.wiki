
## Descarga
* Claramente para poder jugar a este proyecto deberá tener instalado Code::Blocks antes. Para ello lo podrá descargar desde su página oficial: [página oficial Code::Blocks](https://www.codeblocks.org/downloads/binaries/)

* Una vez descargado e instalado Code::Blocks siguiendo los pasos que te muestra el propio programa pasaremos a la descarga de la librería SDL, para esto al igual que antes la descargaremos desde la pagina oficial:
[página oficial librería SDL](http://libsdl.org/download-2.0.php)

* Una vez en esta página debemos dirigirnos a la sección donde dice _Development Libraries_ y descargamos aquella que viene acompañado del término MinGW.


***

## Instalación

Una vez descargada procedemos a su instalación. Primero deberá copiar o mover el archivo descargado a la carpeta del proyecto ( Dentro de "0- CÓDIGO PROYECTO" ), después deberá introducirse en la carpeta "x86_64-w64-mingw32", entrar en "bin" y de ahí copiar el archivo "SDL2.dll" y pegarlo fuera de la carpeta de SDL, es decir dentro de "0- CÓDIGO PROYECTO" ( Asegúrese de que lo ha copiado y pegado no movido ni cortado ).

Para la instalación correcta se deberá seguir estos pasos ( Es posible que en algunas pestañas se encuentre ya otras ubicaciones, no crearán problema a la hora de añadir las suyas pero si surge algún problema elimine estas ubicaciones ):

  1. Dentro de Code::Blocks en la barra que dice "Management" deberá hacer clic 
     derecho en el proyecto y le da a "Properties".
  2. Después se dirige abajo de la ventana emergente que ha aparecido y le da a  "Project's build options..." y a "Search directories".
  3. Una vez aquí, en la pestaña de "Compiler" añadimos la ubicación de nuestra carpeta "include" que se encuentra dentro de la carpeta SDL en "x86_64-w64-mingw32".
  4. A continuación vamos a la pestaña "Linker" y añadimos la ubicación de nuestra carpeta "lib" que se encuentra dentro de la carpeta SDL en "x86_64-w64-mingw32".
  5. Por último nos movemos a la pestaña "Linker settings" y en "Other linker options" añadimos lo siguiente: -lmingw32 -lSDL2main -lSDL2

Y así es como se realiza la instalación de la librería SDL en nuestro proyecto.

Adjuntamos un vídeo del cual nos hemos guiado para la instalación de esta librería:
[vídeo de guía](https://www.youtube.com/watch?v=Gj3iXwvKmUY&t=1s)

***

## TEST SDL

Junto a nuestro proyecto hay adjuntado un archivo denominado **TEST SDL** . Para poder utilizarlo es tan sencillo como abrir el archivo **PROYECTO TEST SDL**, una vez abierto, lo compila y ejecuta, si le aparece una ventana blanca que al cabo de unos segundos se cierra eso significa que la instalación de la librería SDL ha sido un éxito, en cambio, si no ocurre esto por favor diríjase al inicio de esta página y vuelva a realizar la instalación desde 0.


