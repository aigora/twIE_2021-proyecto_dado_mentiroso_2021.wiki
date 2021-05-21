## Una explicación de que es cada función que se usa para el juego.

-La función que nos proporciona los dados esta definida por **randomizer**, es una función de tipo int que utiliza un rand para que nos de (valores entre 1 y 6) , de forma completamente aleatorioa los dados para jugar. Es la siguiente:
```ruby
int randomizer()
{
  
    return rand() % 6 + 1;
}
```

-La función que nos muestra en la consola el valor de los dado obtenidos es la definida por **imprime**, es una función de tipo void que gracias a un bucle for va a imprimir en pantalla el valor de los dados, que se encuentran alojados en un vector (dados_jugador1/dados_jugador2). Es la siguiente:

```ruby
void imprime(int v[], int n)
{
  int i;
  for(i = 0; i < n; i++)
    printf("%d\t",v[i]);
```

-La función utilizada para que el ordenador cuente la cantidad de dados que tiene él del valor que hemos apostado es **identificador**, esta función mirará en los dados del ordenador y se utiliza para hacer el calculo de la probabilidad y para decidir si la apuesta será realizada o si nos llamará mentirosos. Esta es la función:
```ruby
int identificador(int conta[], int n, int num_apostado)
{
    int c;
    switch(num_apostado)
    {
    case 1:
        c = conta[0];
        break;
    case 2:
        c = conta[1];
        break;
    case 3:
        c = conta[2];
        break;
    case 4:
        c = conta[3];
        break;
    case 5:
        c = conta[4];
        break;
    case 6:
        c = conta[5];
        break;
    }
    return c;
}
```


-La función que utilizamos para que el ordenador calcule la probabilidad de que lo que hayamos apostado sea verdadero o falso viene definida por **Prop_binomial**, es del tipo float. Esta calcula mediante multiplicación de potencias si debe continuar apostando o llamarnos mentirosos. La función
 es:
```ruby
float Prop_binomial(float Exito, float Fracaso, int k, int n)
{
    return pow(Exito, k) * pow(Fracaso, n - k) * numComb(n, k);
}
```
Dentro de esta función encontramos otra que es **numComb** con esta función calculamos el valor de la combinatoria, es del tipo int y es la siguiente:
```ruby
int numComb(int n, int k)
{
    return fact(n)/(fact(n - k) * fact(k));
}
```
Y dentro de esta misma encontramos **fact** que es otra función que hemos diseñado para calcular factoriales, necesarios para la realización del combinatorio, su forma es:

```ruby
int fact(int x)
{
  int res;
  if (x > 1)
    res = x * fact(x - 1);
  else
    res = 1;
  return res;
}
```

