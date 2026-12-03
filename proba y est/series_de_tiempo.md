# Que es una serie de tiempo?

Podemos definir rápidamente a una serie de tiempo como una secuencia de observaciones **ordenadas** y **equidistantes** cronológicamente sobre una o más variables de interés realizada.
Estás variables pueden ser por ejemplo desde el precio del dolar, precipitaciones, hasta las lecturas digitalizadas de un electrocardiograma (ECG)

*insertar imagen*

Aunque la definición anterior es una definición correcta, tenemos que definir matemáticamente que es una serie de tiempo, por lo cual la definición es que es un proceso estocastico a tiempo discreto de tal manera que $\{X_t: t \in \mathbb{Z}\}$,  aquí notamos que $X_t$ es la sucesión de variable aleatorias, mientras que $x_t$ son las realizaciones particulares de $X_t$         *citar el libro rincon de jesus* 

Ahora un proceso estocástico es una colección de variables aletaorias ordenas según un indice que suele representar el tiempo, referidas a un proceso univariante o multivariante, por ejemplo univariante el precio del dolar, y multivairante el precio del dolar junto con la tasa de interés, aunque en esta exposición nos centraremos en series univariantes

Algo muy importante en las series de tiempo es que anteriormente nosotros hemos supuesto y trabajado con variables aleatorias independientes e identicamente distribuidos (i.i.d), pero aquí lo vamos a romper ahora va haber dependencia y es lo que nos permitirá dar predicciones al futuro usando el pasado

Ahora expondré brevemente 2 modelos que nos servirán como base para entender y construir tanto las series de tiempo como sus modelos más complejos. 

## Proceso aleatorio puro (ruido)
Es un proceso estocástico tales que sus variables son independientes e idénticamente distribuidas (i.i.d.), representado por $\{Z_t : t \in \mathbb{Z}\}$, tiene Media constante: $E(Z_t) = \mu$ (frecuentemente $\mu = 0$), Varianza constante: $\text{Var}(Z_t) = \sigma^2$, Sin correlación temporal: $\text{Cov}(Z_s, Z_t) = 0$ y $\rho(Z_s, Z_t) = 0$ para $s \neq t$   
Por lo tanto aquí su pasado no nos dice nada de su futuro, es decir, impredecible.

## Caminata aleatoria
Teniendo un proceso aleatorio puro tal que, $\{Z_t : t \in \mathbb{Z}\}$ con media $\mu$ y varianza $\sigma^2$, una caminata aleatoria se forma a través de la acumulación de ${Z_t}$, es decir, que es un proceso estocástico $\{X_t : t \geq 0\}$ si inicia en $X_0 = x_0$, de tal manera que se puede expresar como: $X_t = X_{t-1} + Z_t$ (para $t = 1, 2, \dots$), tiene Media: $E(X_t) = x_0 + \mu t$ y una Varianza: $\text{Var}(X_t) = \sigma^2 t$, además su $\text{Cov}(X_s, X_t) \neq 0$ y $\rho(X_s, X_t) \neq 0$ para $s \neq t$ .
Es decir, aquí ya usamos el ruido para crear dependencia temporal 

# Funcionalidad 
Ya que sabemos que es una serie de tiempo, ahora vamos a ver porque es importante estudiarlas con los siguientes ejemplos:

- Capacidad de hacer pronósticos (forecasting): como futuros cientificos de datos debemos de tener la capacidad de dar ciertas previsiones y lo podemos hacer en la demenada de productos, mediante el historial de ventas; también se puede aplicar a los precios de estos mismos productos

- Detección de anomalias: nos ayuda también a identificar valores atípicos, es decir, datos que difieren fuertemente del resto de los datos, para posteriormente poder identificar su origen y dar una explicación, esto se puede presentar como fallos en servidores y detección de fraudes.

- Identificación de patrones: nos permiten entender la estrucutura y comportamiento que tienen nuestros datos, tales como tendencias, ciclos y/o estacionalidad, tales que son como ventas de productos o cantidad de clientes. 