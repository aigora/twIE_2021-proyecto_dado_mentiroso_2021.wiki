Parte de la dificultad de este proyecto recaía en la capacidad del programa para responder a las apuestas hechas por el usuario. Si bien es verdad que no supone una complejidad tan amplia a simple vista, se buscó sin embargo que el programa basara sus decisiones de la misma manera que lo haría un jugador experimentado que juega al dado mentiroso en la vida real. 

Esto se logra haciendo que el programa base sus decisiones en función del cálculo de probabilidades de sucesos mediante distribuciones binomiales, ya que es un algoritmo fiable y eficaz a la hora de calcular probabilidades cuando los resultados son mutuamente excluyentes. En este caso los resultados son éxito y fracaso. Todos estos cálculos están situados dentro de un bucle do-while que engloba todas las apuestas que se realizarán durante la partida por ambos jugadores (usuario y ordenador) y se repetirá constantemente hasta que alguno de ellos decidan salir del bucle llamando mentiroso al adversario.

Ahora, es necesario diferenciar dos etapas dentro del bucle de las apuestas. La aceptación y la respuesta. La aceptación es la parte del código donde el programa comprueba si acepta la última apuesta realizada por el usuario. Esto se hace mediante la comprobación de la probabilidad de un solo suceso: Que haya al menos la cantidad de dados que el usuario apuesta entre los diez dados totales. El resultado de esta comprobación es un número real que se comparará con un umbral (definido con un #define) que fue calculado manualmente para que el programa rechace toda apuesta improbable de suceder. 
```C

c = cantidad_apostada - cantidad_de_la_IA_del_dadoapostado;

for (i = c; i < n; i++)//Calcula la probabilidad mediante una distribución binomial y en función de su resultado, se aceptará o no la apuesta
            {
                Binomial += Prop_binomial(Prop_exito, Prop_fracaso, i, n);
            }
```
Siento Prop_binomial la siguiente función:
```C
float Prop_binomial(float Exito, float Fracaso, int k, int n)
{
    return pow(Exito, k) * pow(Fracaso, n - k) * numComb(n, k);
}
```

La segunda parte del bucle es la respuesta donde se calculan y se almacenan todas las probabilidades de las acciones que podría tomar el ordenador para responder a la apuesta del usuario. De nuevo su cálculo será con probabilidad binomial solo que ahora calculará cual es la probabilidad de todas las acciones que podría realizar. Una vez se almacenan todas estas posiciones en un vector, se obtiene el número de dado y la cantidad que se apostará en función de la posición que ocupe en el vector.
```C
                vector[0] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[0], n);
                vector[1] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[0] + 1, n);
                vector[2] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[1], n);
                vector[3] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[1] + 1, n);
                vector[4] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[2], n);
                vector[5] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[2] + 1, n);
                vector[6] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[3], n);
                vector[7] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[3] + 1, n);
                vector[8] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[4], n);
                vector[9] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[4] + 1, n);
                vector[10] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[5], n);
                vector[11] = Prop_binomial(Prop_exito, Prop_fracaso, cantidad_apostada - contador_dados_IA[5] + 1, n);
```
Cada posición par del vector (0, 2, 4, 6, 8, 10) representa la apuesta de un dado con la misma cantidad que apostó el usuario, es decir, si la probabilidad ubicada en la posición 4 es la mayor de todas, el programa apostará el número 3 con la misma cantidad que apostó el usuario. Sin embargo la mayor probabilidad se ubica en la posición 5 del vector, el programa apostará el número 3 solo que con una cantidad superior a una unidad con respecto a la apostada anteriormente por el usuario.
