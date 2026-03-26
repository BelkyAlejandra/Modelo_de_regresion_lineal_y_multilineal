# Modelo_de_regresion_lineal_y_multilineal

### Contexto y planteamiento del problema

Los datos presentados en este proyecto muestran la cantidad de dinero que se invierten en publicidad en diferentes medios, a saberse: televisión, radio y periódico. 
Además, se tienen las ventas obtenidas.

El objetivo de este proyecto consistió en estudiar, si la publicidad en esos medios explicaba el comportamiento de las ventas. Y, en caso de ser así, buscar cuál era el medio de publicidad que más generaba ventas, y cuál menos.

Para resolver este problema, se utilizó modelos de regresión lineal simple para cada variable, para estudiar el poder predictivo de cada una por separado utilizando este modelo.
Después, se implementó un modelo multilineal para estudiar el poder predicitivo de todas las variables juntas para con las ventas.


### Conclusiones

Se encontró que por sí sola, la telvisión tenía mayor predicitivilidad frente a las ventas con un coeficiente de determinación R²=67.
Al realizar el modelo multilineal, se encontró que considerar todos los medios de publicidad en el modelo arrojaba un coeficiente de determinación R²=0.899. Esto implica que los medios de publicidad juntos son suficientes para explicar la variabilidad en las ventas.
El modelo obtenido  fue el siguiente: 

0.044TV + 0.189RADIO + 0.002Newpaper ≈ SALES

El coeficiente de radio es el mayor de todos, por tanto la radio es el medio que más produce ventas. Y el aporte del newspaper es casi que imperceptible en las ventas. 
