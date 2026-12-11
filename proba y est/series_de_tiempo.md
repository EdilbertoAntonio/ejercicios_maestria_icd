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
En la exposición usaremos el termino ruido blanco como un proceso aleatorio puro, que tendrá media 0 y varianza $\sigma_^2$

## Caminata aleatoria
Teniendo un proceso aleatorio puro tal que, $\{Z_t : t \in \mathbb{Z}\}$ con media $\mu$ y varianza $\sigma^2$, una caminata aleatoria se forma a través de la acumulación de ${Z_t}$, es decir, que es un proceso estocástico $\{X_t : t \geq 0\}$ si inicia en $X_0 = x_0$, de tal manera que se puede expresar como: $X_t = X_{t-1} + Z_t$ (para $t = 1, 2, \dots$), tiene Media: $E(X_t) = x_0 + \mu t$ y una Varianza: $\text{Var}(X_t) = \sigma^2 t$, además su $\text{Cov}(X_s, X_t) \neq 0$ y $\rho(X_s, X_t) \neq 0$ para $s \neq t$ .
Es decir, aquí ya usamos el ruido para crear dependencia temporal 

# Funcionalidad 
Ya que sabemos que es una serie de tiempo, ahora vamos a ver porque es importante estudiarlas con los siguientes ejemplos:

- Capacidad de hacer pronósticos (forecasting): como futuros cientificos de datos debemos de tener la capacidad de dar ciertas previsiones y lo podemos hacer en la demenada de productos, mediante el historial de ventas; también se puede aplicar a los precios de estos mismos productos

- Detección de anomalias: nos ayuda también a identificar valores atípicos, es decir, datos que difieren fuertemente del resto de los datos, para posteriormente poder identificar su origen y dar una explicación, esto se puede presentar como fallos en servidores y detección de fraudes.

- Identificación de patrones: nos permiten entender la estrucutura y comportamiento que tienen nuestros datos, tales como tendencias, ciclos y/o estacionalidad, tales que son como ventas de productos o cantidad de clientes. 

# ejemplo

Para nuestro ejemplo obtuvimos la serie del el tipo de cambio del dólar estadounidense frente al peso mexicano desde el año 2000 hasta el día 9 de diciembre de 2026, descargado directamente desde el portal del Banxico, es decir, tenemos 6780 datos.

en el siguiente colab, se trabajo todo el tratamiento de los datos y de las series: "link"

Lo primero que hacemos en ver si hay algún dato nulo y si están en el tipo correcto de dato, por lo que hacemos los cambios correspondientes, seguido lo pasamos a una serie, donde el indice será la fecha del precio de cambio, y los datos serán el cambio, ahora notamos primero que no están todos los días de manera seguida, por ejemplo, se pueden observar que para el día 1, 2, 8 y 9 de enero del 2000 no existen registros, por lo que a primera instancia ya no cumpliria un requisito de las series de tiempo, ya que, no tendrían una separación equisdistante, por lo que para solucionarlo, haremos la transformación de tomar el promedio de cada mes de cada año, por ende obtendremos 324 registros, además también aprovechamos en este paso para obtener una serie que será la primera diferencia. Como datos curioso el valor más bajo que hemos registrado ha sido el 21 de mayo de 2001 con un precio de 8.94 y 25.1185 el más alto registrado fue el 24 de marzo de 2020.

Por lo tanto nos queda así nuestras series

*insertar imagen de graficas* 

Como nos interesa posteriormente dar una predicción o pronostico con los distintos modelos, por lo tanto, separaremos nuestros datos en entrenamiento y prueba, donde el entrenamiento abarcará los primeros 25 años y la prueba los últimos 2 años.
Ahí en el tamaño_test son 24 porque recordando nuestros datos están en meses por lo tanto serán 24 meses el tamaño de test

A continuación implementaremos la metodología Box - Jenkins que consiste en :

Verificación de estacionalidad.
Identificar ACF y PACF para proponer parámetros.
Estimación de AIC y BIC.
Diagnostico de residuos con Ljung - Box
Dar el pronóstico

En python en la libreria statsmodels.tsa.stattools, afortunadamente hay una función que nos ayuda a implementar la prueba de Dickey - Fuller Aumentada (adfuller), que nos da tanto su estadísitico como su p-valor, por lo que será aplicada a nuestras series pasadas, donde notamos que nuestra serie de cambios no se rechaza la hipotesis nula, por ende no es estacionaria, mientras que nuestra de diferencias si es estacionaria.

Ahora con el modulo de statsmodels.graphics.tsaplots podemos hacer nuestras gráficas de autocorrelación y autocorrelación parcial, **recordamos que el rezago 0 es 1 y siempre se ignora porque es la correlación consigo misma**; en las primeras 2 gráficas se encuentran estas gráficas pero con la serie del cambio por mes, como podemos observar en el ACF, la caida en muy lenta, y se mantiene por arriba de la banda de confianza, esto nos indica que la serie no es estacionaria, como lo vimos en la diapositiva anterior, y en la PACF vemos que el rezago 1 llega casi a 1, por lo tanto nos indica que el precio del dolar dependemente casi del mes pasado, mientras que los demás caen casi a 0, por lo tanto nos estan diciendo que es necesario realizar una diferenciación. *Es decir, que la serie de cambio se puede comportar como una caminata aleatoria, mientras que la diferenciación ya no*

Las gráficas de abajo, ya son las ACF y PACF con la diferenciación, gracias a estas gráficas, ya podemos empezar a elegir parámetros para nuestros modelos,en el ACF vemos que en el rezago 1, existe un pico que sobre sale de la banda de confianza, en el rezago 2 no lo logra del todo salir, por lo que $q=1$, en el PACF existen 2 picos claros, en el rezago 1 y 2, por lo que $p=1,2$,  también vemos que no existen picos importantes en el rezago 12 y 24, lo que nos indica que no hay una estacionalidad anual marcada, por último como ya habiamos mencionado en PACF del cambio pues $d=1$

Antes de conitnuar, seguimos con la prueba de Ljung box, que es una prueba utilizada en series temporales, es usada para comprobar si un grupo cualquiera de  autocorrelaciones de una serie de tiempo son diferentes de cero hasta un número determinado de rezagos, basicamente nos ayudará a ver si nuestros residuos son ruido blanco. 

recordando que buscamos que los residuos sean ruido blanco, ya que, esto nos indica que toda la información que pueda ser predecible se aprendió y se uso en el modelo y que se aprovechó, por lo tanto quedó información impredecible o sin patrones

La prueba es:
H_0: Las autocorrelaciones hasta el rezago h son iguales a cero (residuos independientes)
H_1: Al menos una autocorrelación hasta el rezago h es distinta de cero.

n es el tamaño de muestra, p_k es la autocorrelación de la muestra en el retraso k, y h es el número de retardos que se están probando, además no buscamos rechazar la hipotesis nula.

Una vez teniendo los parámetros a utilizar, ya podemos entrenar al modelo y poder dar predicciones, además de poder saber que tan bueno es el modelo y sobre si su ruido es blanco, para ello, usaremos los métodos .get_forecast(), .conf_int() para la predicción, usaremos el método .resid y función acorr_ljungbox para ver si el residuo es ruido blanco, además de evaluar cada modelo con su aic y su bic, implementado en la función 'evaluar_modelo'

en python para entrenar un modelos AR, MA, ARMA, ARIMA, hace falta sólo la función ARIMA de la libreria statsmodels.tsa.arima.model, en el arguemnto order se sigue el orden (p,d,q) entonces para un AR(p), sólo bastan con poner el valor de p y los demás ceros, de igual manera para un MA(q), para un ARMA(p,q), y de manera similar para un ARIMA(p,d,q)

para modelar SARIMA existe la función SARIMAX en  statsmodels.tsa.statespace.sarimax donde aparte de traer los argumentos que ya conociamos en ARIMA que es order = (p,d,q), incorpora parametros estacional (P, D, Q)_S, en este caso se mantuvieron los parámetros del primer ARIMA en el order(2,1,1) y para los argumentos estacionales, se tomo a S=12 debido a que nuestros datos tienen el periodo de un año, es decir 12 meses, además D=0, porque vimos que en las gráficas de ACF y PACF no existe picos altos en los rezagos 12 0 24, por lo que no hay una estacionalidad clara y los demás se eligio (1,0,0) es decir, es un AR estacional, para probar si el cambio del dolar de un mes depende del mismo mes, pero del año pasado, (0,0,1) es un MA estacional para probar si el cambio de este mes depende del error o choque del mismo mes del año pasado, y (1,0,1 una mezcla de ambos) 

Primero vemos todos los modelos pasaron la prueba de ruido, el desempate más objetivo pasará al AIC y BIC, para ello notamos en nuestro resumen que el modelo con el menor AIC es el AR(2), mientras con el menor BIC es el modelo MA(1), esto nos indica que los modelos más simples fueron los que mejor puntuación tuvieron. 

Notamos que los modelos SARIMA, quedaron la fondo, ya que como podemos observarno habia una estacionalidad anual marcada tanto en las gráficas ACF y PACF, por lo que sólo añaden complejidad extra. Además notamos que ARIMA(2,1,1) y ARMA(2,1), practimente tuvieron el mismo AIC, lo que nos refuerza que son casi el mismo modelo, uno aplicado a la serie diferenciada y otro aplicando internamente la diferenciación

Yo personalmente eligiria al modelo ARIMA(2,1,1) ya que es el segundo con mejor AIC y el cuarto con mejor BIC, y no difiere enormemente de los primeros lugares, y la ventaja es que ya tiene la diferenciación interna, por lo que no habria que hacer un preprocesamiento antes, además es alto su valor p en al prueba de Ljung - box

------

Bajo H_0, Q sigue aproximadamente una distribución chi-cuadrado (χ²): en una serie sin ajuste previo usa h grados de libertad, mientras que en residuos de un modelo ARMA(p,q) suele ajustarse a h - p - q grados de libertad.

Las bandas de confianza (la franja sombreada alrededor del cero) son básicamente una prueba de hipótesis visual (por defecto al 95% de confianza, o $\alpha = 0.05$) para decidir si una autocorrelación es real o es puro azar.1. Qué están probandoPara cada rezago $k$, la banda evalúa la hipótesis nula de que no existe correlación temporal ($H_0: \rho_k = 0$):Si la barra queda DENTRO de la banda: No hay evidencia suficiente para rechazar $H_0$. Estadísticamente, esa correlación se considera cero (es solo ruido aleatorio de la muestra).Si la barra SALE de la banda: Rechazamos $H_0$. La correlación es estadísticamente significativa, lo que indica que sí hay una dependencia real en ese rezago y vale la pena considerarlo para elegir $p$ o $q$.2. Cómo se calculan (el detalle matemático)Regla general (y en la PACF): La banda se ubica aproximadamente en $\pm \frac{1.96}{\sqrt{N}}$, donde $N$ es el número de observaciones. Por eso verás que en tu PACF las bandas son líneas rectas paralelas (en tu caso, con $N \approx 300$, caen alrededor de $\pm 0.11$).Por qué en tu ACF de arriba se abre como un cono: En statsmodels, la ACF usa por defecto la fórmula de Bartlett, que calcula el error estándar acumulando las autocorrelaciones de los rezagos anteriores. Como en tu serie original del dólar las barras eran altísimas, la incertidumbre se va acumulando y la banda se ensancha hacia la derecha. En la serie diferenciada, como casi todo es cero, la banda vuelve a verse casi plana.(Un apunte útil si te preguntan: al ser un intervalo del 95%, por puro azar estadístico es normal que 1 de cada 20 barras en rezagos lejanos —como el rezago 20 o 23— apenas roce o salga un poquito de la banda sin que eso signifique que debas poner $p=20$).