Hemos utilizado dos ficheros de texto, los cuales se encuentran dentro de la carpeta txt dentro de la carpeta código proyecto. Los ficheros utilizados se llaman: _reglas_dado_mentiroso_ y _registro_.

El primer fichero contiene un texto (que de ser deseado se podría modificar, pero desde un editor de texto) que explica las normas del juego y como jugar, para que el programa nos lea su contenido debemos utilizar la opción 'A' dentro del menú y hemos utilizado el siguiente código para que cumpla está función:

```C

archivo = fopen("txt/reglas_dado_mentiroso.txt","r");

 	    while (feof(archivo) == 0)
 	    {
 		fgets(caracter,100,archivo);
 		printf("%s",caracter);
 	    }
        fclose(archivo);

```


El segundo fichero se utiliza para recoger, almacenar y mostrar los datos de las distintas partidas, los datos que se almacenarán serán un apodo ,que es pedido al comenzar el juego, y el número de rondas que este jugador ha sido capaz de jugar. El código que hemos utilizado para conseguir que se almacenen los datos es:
```C
fp = fopen ( "txt/registro.txt", "r+" );

           printf("--ESCRIBE EL APODO(UNA PALABRA) QUE QUIERES QUE APAREZCA EN EL REGISTRO--\n");
           scanf("%49s", nombre.APODO);
           fseek(fp, 0, SEEK_END);
           fprintf(fp, "%s", "\n\n");
           fprintf(fp, nombre.APODO);
           fprintf(fp, "%s", " ---> ");
//aquí iría lo relativo al juego y justo después de esta anotación comienza la ultima parte del código usado para grabar los datos en el fichero
           fprintf(fp, "%i", registro.turno);
           fclose ( fp );
```

Si queremos que se muestren los datos que tiene este fichero almacenados lo que debemos hacer es: en el menú usar la opción 'c' y se nos mostrará dicho contenido, para que se muestre hemos utilizado un código muy similar ( por no decir identico ) al usado para que se muestre el contenido de _reglas_dado_mentiroso_:
```C
fp = fopen("txt/registro.txt","r");

 	    while (feof(fp) == 0)
 	    {
 		fgets(caracranking,100,fp);
 		printf("%s",caracranking);
 	    }
        fclose(fp);

```