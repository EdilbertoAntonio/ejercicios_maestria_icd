# Que es un serie de tiempo?

Podemos definir rápidamente a una serie de tiempo como una secuencia de observaciones **ordenadas** y **equidistantes** cronológicamente sobre una o más variables de interés realizada.
Estás variables pueden ser por ejemplo desde el precio del dolar, precipitaciones, hasta las lecturas de un electrocardiograma (ECG)

*insertar imagen*

Aunque la definición anterior es una definición correcta, tenemos que definir matemáticamente que es una serie de tiempo, por lo cual la definición es que es un proceso estocastico a tiempo discreto de tal manera que $\{X_t: t \in \mathbb{Z}\}$,  aquí notamos que $X_t$ es la sucesión de variable aleatorias, mientras que $x_t$ son las realizaciones particulares de $X_t$ *citar el libro rincon de jesus*  (un proceso estocástico es una colección de variables aletaorias ordenas según un indice que suele representar el tiempo, referidas a un proceso univariante o multivariante) 
*será importante definir el proceso aleatorio puto y la caminata aleatoria?*

# Funcionalidad 
Ya que sabemos que es una serie de tiempo, ahora vamos haber porque es importante estudiarlas con los siguientes ejemplos:

- Capacidad de hacer pronósticos (forecasting): como futuros cientificos de datos debemos de tener la capacidad de dar ciertas previsiones y lo podemos hacer en la demenada de productos, mediante el historial de ventas; también se puede aplicar a los precios de estos mismos productos

- Detección de anomalias: 