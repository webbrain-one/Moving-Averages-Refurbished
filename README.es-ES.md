

# ![logo](images/Pine.png "Pine")

## Medias Móviles Revisadas

## Resumen 💊

Esta es una colección de indicadores de medias móviles.
Está desarrollado en PineScript para la plataforma de análisis técnico de **TradingView**.

## Motivación 💊

Para utilizar los diferentes tipos de medias móviles (por ejemplo: simple, exponencial, etc.), es necesario insertar cada indicador por separado.

Esto puede resultar tedioso, ya que requiere la inclusión o eliminación de los indicadores cada vez que quieras realizar un cambio.

Básicamente, lo que hace este script es permitir el uso dinámico de estos indicadores.
Es decir, es posible elegir el tipo de media móvil según sea necesario, facilitando la comparación y la creación de configuraciones.

## Precaución 💊

Ningún indicador técnico es 100% preciso, ya que a veces pueden generar señales falsas.

Nunca debes confiar en un solo indicador y siempre deberías utilizar una variedad de ellos al tomar decisiones de trading.

---

## Cómo usar esta herramienta 💊

Simplemente elige el tipo deseado, como se muestra en la figura.
En total son catorce medias móviles.
También existe la posibilidad de elegir el tipo individual de cada uno.

![alt](images/10-Params_1.png)

---

## Definiciones 💊

### 1. Medias Móviles 📈

La media móvil (MA) es un indicador basado en el precio con retraso (o reactivo) que muestra el precio promedio de un título durante un período de tiempo definido.
Una media móvil es una buena forma de evaluar el momento actual, confirmar tendencias y establecer zonas de soporte y resistencia.
Esencialmente, las medias móviles suavizan el "ruido" al intentar interpretar los gráficos.
El ruido está compuesto por fluctuaciones de precio y volumen.
Dado que una media móvil es un indicador con retraso y reacciona a eventos que ya han ocurrido, no se utiliza como indicador predictivo, sino como indicador interpretativo, empleado para confirmaciones y análisis.
De hecho, las medias móviles son la base de varias otras herramientas conocidas de análisis técnico, como las bandas de Bollinger y el MACD.

### 2. Media Móvil Simple (SMA) 📈

La Media Móvil Simple es una media móvil aritmética calculada sumando los precios recientes y dividiéndolos luego por el número de períodos de tiempo en el cálculo.
Este promedio es una media móvil no ponderada, lo que significa que cada día en el conjunto de datos tiene igual importancia y el mismo peso.
Aunque es antiguo, es un indicador muy eficiente para demostrar soportes y resistencias, así como si el mercado tiene una tendencia alcista, bajista o lateral.

![alt](images/01-Simple.png)

### Media Móvil Exponencial (EMA) 📈

La Media Móvil Exponencial (EMA) es un tipo específico de media móvil que hace hincapié en la importancia de los datos e información más recientes del mercado.
Es exponencial, ponderando los precios más recientes más que los menos recientes.

Aunque el uso de la Media Móvil Exponencial tiene muchas ventajas al analizar las tendencias del mercado,
también es incierto si el uso de los puntos de datos más recientes afecta realmente el análisis técnico y de mercado.
Además, la EMA se basa en datos históricos como base para operar y, dado que las noticias, eventos y otra información pueden cambiar rápidamente, el indicador puede malinterpretar esta información al ponderar los precios actuales más altos de lo que fueron cuando realmente ocurrió el evento.

![alt](images/02-Exponential.png)

### Media Móvil Doblemente Exponencial (DEMA) 📈

La Media Móvil Doblemente Exponencial es un indicador técnico que utiliza dos medias móviles para ayudar a confirmar tendencias alcistas cuando el precio se mueve por encima del promedio y tendencias bajistas cuando el precio se mueve por debajo del promedio. Un cambio de tendencia podría estar ocurriendo cuando el precio se mueve en una dirección alejándose del promedio. Además, las medias móviles pueden utilizarse para señalar zonas de soporte y/o resistencia.

La DEMA tiene una respuesta más rápida en comparación con las EMAs tradicionales y puede utilizarse de las mismas maneras. Recuerda que si estás usando DEMA, reacciona más rápido, por lo que deberías planificar tus estrategias en torno a esta información; pueden ser necesarias alteraciones.

Las medias móviles tradicionales son útiles para identificar tendencias en los mercados, pero no proporcionan muchos datos cuando los precios son erráticos o no son suaves. Cuando el precio cruza la media móvil o la DEMA, es difícil determinar los resultados y decidir cuándo una operación será rentable.

Por esta razón, es excelente combinar la DEMA con otros indicadores técnicos o con otras herramientas de análisis de precio y/o fundamental. Al combinar la DEMA, los inversores y traders pueden determinar mejor las tendencias del mercado manteniendo la perspectiva general, sin obsesionarse con las limitaciones o enfocarse en un solo indicador.

Reducir el retraso puede ser beneficioso en algunos casos, como si hay una reversión en el precio real. Puede ayudar a un trader a salir rápidamente y antes de que ocurran pérdidas importantes. Sin embargo, un retraso reducido también puede dar lugar a algo llamado sobreoperación; cuando un indicador proporciona demasiadas señales a un trader a la vez. Un indicador con menos retraso también es más susceptible de reaccionar a pequeños cambios en el precio que normalmente no tendrían un gran efecto. Así que recuerda que el retraso puede ser bueno en ocasiones, pero en otras realmente puede estorbar. Corresponde al trader decidir si el retraso es algo que desea o necesita de su indicador.

![alt](images/03-DoubleExponential.png)

### Media Móvil Triple Exponencial (TEMA) 📈

El indicador de Media Móvil Triple Exponencial (EMA) se creó para facilitar que los traders determinen la fortaleza o debilidad sin el retraso tradicional asociado con las medias móviles regulares (MA). Para lograr esto, la Triple EMA toma múltiples EMAs de la EMA original y luego resta el retraso del resultado.

Aunque la Triple EMA es conocida por muchos traders como un gran indicador para reducir el retraso, aún tiene sus fallos, como ocurre con cualquier otro indicador. Las MA, por ejemplo, son muy útiles en mercados con tendencia, cuando la dirección del precio es particularmente fuerte. Cuando las tendencias son erráticas y la dirección del precio es débil, las MA y la Triple EMA también pueden generar señales falsas a medida que el precio fluctúa y la dirección es inestable.

La Media Móvil Triple Exponencial reduce el retraso, suaviza las fluctuaciones de precios y es una alternativa a otras medias móviles debido a su cálculo diferente. Su cálculo toma múltiples EMAs de la EMA original y luego resta el retraso del resultado.

![alt](images/04-TripleExponential.png)

### Media Móvil Ponderada Exponencial (WMA) 📈

El promedio ponderado es cualquier media que multiplica factores para proporcionar diferentes pesos para diferentes datos.
En el análisis técnico, la media móvil ponderada representa, específicamente, el valor de pesos que disminuyen aritméticamente.
Así, en un día X, el último día de la WMA tiene peso X, el penúltimo día tiene peso X-1 y así sucesivamente hasta el día 0.

La media móvil ponderada se utiliza para "resolver" el problema de los pesos iguales.
Este indicador se calcula mediante la suma de todos los precios de cierre de un determinado período y multiplicándolos por la suma de los valores (pesos) de cada día.
Por ejemplo, para un promedio ponderado de cinco días, el precio de cierre de hoy se multiplicará por cinco, el de ayer por cuatro y así sucesivamente hasta alcanzar el primer día del período.
Estos valores se suman y se dividen por la suma de los multiplicadores.

![alt](images/05-Weighted.png)

### Media Móvil Suavizada 📈

La Media Móvil Suavizada compara los precios recientes con los históricos y se asegura de que sean ponderados y considerados por igual.
El cálculo de este indicador no hace referencia a un período específico o fijo, sino que utiliza todos los datos disponibles en la serie para el análisis. La Media Móvil Suavizada difiere de la Media Móvil Exponencial (EMA) porque generalmente se utiliza con un período de tiempo más largo.

La Media Móvil Suavizada compara los precios recientes con los históricos y garantiza que se analicen con igual peso. El indicador no se refiere a un período fijo al calcular los resultados, sino que utiliza todos los datos disponibles y no elimina puntos de datos específicos una vez que han superado un umbral de tiempo específico.

![alt](images/06-Smothed.png)

### Media Móvil de Mínimos Cuadrados 📈

La Media Móvil de Mínimos Cuadrados también se conoce como media móvil de regresión lineal.
La regresión lineal móvil puede parecerse a una media móvil, pero difiere en su cálculo.
Las medias móviles se calculan utilizando un promedio de precios de cierre, como ocurre con las medias móviles simples (SMA).
Alternativamente, pueden calcularse asignando mayores pesos a los precios más recientes y pesos proporcionalmente menores a los precios más lejanos en el pasado, para luego promediarlos juntos (en este caso, la forma más común es la media móvil exponencial, o EMA).

La regresión lineal móvil toma una serie continua de puntos finales de la línea de regresión lineal y los une.

Basado en estas diferentes metodologías, la regresión lineal móvil tiende a ajustarse mucho más al precio que las medias móviles de la misma periodicidad.

![alt](images/07-LeastSquares.png)

### Media Móvil Hull 📈

La Media Móvil Hull (HMA) es un indicador de tendencia direccional. Captura el estado actual del mercado y utiliza la acción reciente de los precios para determinar si las condiciones son alcistas o bajistas en relación con los datos históricos.

La Hull difiere de indicadores de tendencia más tradicionales como la Media Móvil Exponencial (EMA) y la Media Móvil Simple (SMA). Está diseñada para reducir el retraso que a menudo se asocia con esas MA, proporcionando una señal más rápida en un plano visual más suave.

La Media Móvil Hull (HMA) es una media móvil rápida y suave que es distinta por su propia naturaleza. La HMA intenta eliminar el retraso en su totalidad, mientras mejora simultáneamente el suavizado.

![alt](images/08-Hull.png)

### Media Móvil Arnaud Legoux (ALMA) 📈

La ALMA es una herramienta de análisis técnico que busca ofrecer a inversores y traders una señal de trading más confiable al reducir el ruido que puede interferir con las medias móviles tradicionales. Elimina las pequeñas fluctuaciones en el precio de un activo para hacer que la tendencia sea más clara.

La ALMA reduce el retraso de precios y crea una línea más suave que otras medias móviles. En lugar de una media móvil directa para un cierto período, aplica una media móvil dos veces: de izquierda a derecha y de derecha a izquierda.

La ALMA es un indicador técnico relativamente nuevo, ya que muchos de ellos se desarrollaron durante la década de 1970, pero rápidamente se ha hecho popular. Arnaud Legoux y Dimitrios Kouzis Loukas desarrollaron esta media en 2009 al buscar abordar las debilidades de las medias móviles simples (SMA) y exponenciales (EMA). Se inspiraron en los filtros Gaussianos, que eliminan detalles y ruido para crear una imagen suave.

Legoux y Kouzis Loukas se propusieron proporcionar un indicador adelantado, ya que las SMA, EMA y Medias Móviles Suavizadas (SMMAs) se consideran indicadores rezagados.

![alt](images/09-ALMA.png)

Lista de todas las medias móviles:

1. Media Móvil Exponencial
2. Media Móvil Simple
3. Media Móvil Relativa
4. Media Móvil Ponderada
5. Media Móvil Suavizada Dinámica de Ehlers
6. Media Móvil Doblemente Exponencial
7. Media Móvil Triple Exponencial
8. Media Móvil Suavizada
9. Media Móvil Hull
10. Media Móvil Adaptativa Fractal
11. Media Móvil Adaptativa de Kaufman
12. Media Móvil Ajustada a la Volatilidad
13. Media Móvil Jurik
14. Media Móvil Exponencial Optimizada
15. Media Móvil Hull Exponencial
16. Media Móvil Arnaud Legoux
17. Media Móvil Exponencial Ponderada por Coeficiente de Variación
18. Media Móvil Ponderada por Coeficiente de Variación
19. * Media Móvil Adaptativa Fractal Modificada de Ehlrs
20. Media Móvil Triangular Exponencial
21. Media Móvil de Mínimos Cuadrados
22. Media Móvil RSI
23. Media Móvil Triangular Simple
24. Media Móvil Hull Triple
25. Promedio Dinámico de Índice Variable
26. Media Móvil Ponderada por Volumen
27. Media Móvil Exponencial Cero-Desfase
28. Media Móvil Simple Cero-Desfase
29. Media Móvil Ponderada por Volumen Elástica
30. Tillson T3
31. Media Móvil Geométrica
32. Media Móvil Welles Wilder
33. Media Móvil Ajustada
34. Media Móvil Correctiva
35. Media Móvil Desviación Exponencial
36. Rango EMA
37. Media Móvil Ponderada por Seno
38. TABLA de Media Móvil Adaptativa
39. Media Móvil Adaptativa de Seguimiento
40. Media Móvil Adaptativa de Kaufman basada en Hilbert
41. Mediana
42. * VWAP
43. * VWAP Rodante
44. Media Móvil Simple Triangular
45. Media Móvil Exponencial Triangular
46. Correlación de Precio Media Móvil
47. Media Móvil Exponencial Regularizada
48. Media Móvil de Repulsión
49. * Media Móvil Ponderada Simétricamente

* promedios de período fijo

### Donaciones

- BTC: 1PnerhP2C5xeGXxAkhxQX4rYrBUguGe1yh
- LTC: LMhAfkzJoUHHWfFCcMnnQ4jdV4Vi9WZG3W
- Stellar: GCPONJ5OX7KSEHBNPB2SKJZJGYSXTRN7ORYQXW443BLEFLS72ZVYISG2
- Zcash: t1THe8JvsYqt7bmbFWkFpjssJhJLka6VAhk
- Tron: TSVnEgtoYhRMwiRYfDFC51XfGNSpxse2yz
