## Explicación de como funciona el menú y que se hace en él.

Cuando se inicia el programa se mostrará en la consola un mensaje de bienvenida y seguidamente, mediante un bucle do-while, se mostrarán las opciones que tiene el menú. Dentro de este bucle se usará un switch-case para así poder elegir las opciones.

-Opción A: 

Está opción muestra las reglas del dado mentiroso que se encuentran alojadas en el fichero _reglas_dado_mentiroso_ alojado en la carpeta txt.
El código usado en esta función es el siguiente:
```ruby
case 'A':
       case 'a':
           archivo = fopen("txt/reglas_dado_mentiroso.txt","r");

 	    while (feof(archivo) == 0)
 	    {
 		fgets(caracter,100,archivo);
 		printf("%s",caracter);
 	    }
        fclose(archivo);

           printf("\n\n-----| Escriba 'volver' y posteriormente pulse 'enter' para volver al menu anterior |-----\n\n");
           scanf(" %6s", volver);//Una forma un poco "casera" de hacer esperar al programa hasta que la persona pulse "una tecla" (en este caso mediante una palabra).
           break;
```

-Opción B: 

Mediante está opción se comienza el juego, una vez comenzado el juego se abrirá una nueva ventana que nos permitirá jugar usando el ratón y de una manera mucho más grafica.
El código usado es:
```ruby

 case 'B':
       case 'b':
           fp = fopen ( "txt/registro.txt", "r+" );

           printf("--ESCRIBE EL APODO(UNA PALABRA) QUE QUIERES QUE APAREZCA EN EL REGISTRO--\n");
           scanf("%49s", nombre.APODO);
           fseek(fp, 0, SEEK_END);
           fprintf(fp, "%s", "\n\n");
           fprintf(fp, nombre.APODO);
           fprintf(fp, "%s", " ---> ");

           printf("Jugar contra una IA\n\n");

           registro.turno = JUGADORIA();//Aquí es donde se llama a la función para comenzar el juego

           printf("\n\n-----| Escriba 'volver' y posteriormente pulse 'enter' para volver al menu anterior |-----\n\n");
           fprintf(fp, "%i", registro.turno);
           scanf(" %6s", volver);
           fclose ( fp );

           break;

```
Para anotar en el registro el apodo y las rondas alcanzadas hemos utilizado la estructura:

```ruby
//Estructura ranking
typedef struct {

char APODO[50];
int turno;

}ranking;
```

-Opción C: 

Mediante esta opción accederemos al registro de partidas del juego. Este registro esta alojado en un fichero llamado _registro_ dentro de la carpeta txt. Antes de comenzar una partida el programa nos pide un apodo que es el que aparecerá en el registro junto con el número de rondas que se hallan jugado.
El código usado es:
```ruby
case 'c':
       case 'C':
        printf("\n********************| Este es el registro de partidas de los jugadores |********************\n\n");
       fp = fopen("txt/registro.txt","r");

 	    while (feof(fp) == 0)
 	    {
 		fgets(caracranking,100,fp);
 		printf("%s",caracranking);
 	    }
        fclose(fp);


        printf("\n\n-----| Escriba 'volver' y posteriormente pulse 'enter' para volver al menu anterior |-----\n\n");
        scanf(" %6s", volver);
        break;
```
-Opción D: 

Mediante esta opción se finaliza el bucle do-while y se sale de programa
 