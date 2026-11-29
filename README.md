# Physics.md
Explicación física de los resultados obtenidos con el código y su significado

BALANCE DE MASAS
El balance de masas en la plataforma es la relación de fuerzas en sus diversos apoyos. En el eje y, en el x tenemos la relación de momentos, y la componente perpendicular a la superficie de la fuerza. Es importante tener en cuenta que el mejor resultado sería una distribución homogénea del peso en los distintos apoyos.
Al utilizar los diversos métodos para calcular la ecuación llegamos a la conclusión de que los métodos iterativos no son útiles ya que no se da la convergencia que buscamos y el resultado crece hacia infinito. La razón viene de una propiedad de la matriz ligada a loa autovalores que es el radio espectral.

CALIBRCIÓN DEL MOTOR 
Para conocer la fuerza que ejerce el motor es necesario realizar una calibración ya que el sensor de voltaje se encuentra en la plataforma y para encontrar la relación entre el voltaje y la fuerza se utiliza una función matemática, en nuestro caso una regresión. La función resultante nos muestra que por cada voltio que se suministre la fuerza del motor aumentará en 12856kN, lo que dará al cohete la fuerza necesaria para su despegue. 
El hecho de que el término independiente sea negativo proviene del ajuste estadístico, no de que el motor ejerza una fuerza negativa. 

PERFIL ATMOSFÉRICO Y TEMPERATUR
El objetivo mediante la interpolación es descubrir la temperatura del cohete a altitudes desconocidas. Lo característico del perfil atmosférico es el estancamiento una vez se superan los 11 km de altitud. Al penetrar en la baja estratosfera la temperatura del cohete se mantiene constante. Esto se debe al equilibrio entre calor reflejado por la superficie y que llega mermado a la troposfera y al poco calor que llega desde arriba ya que la mayoría de la radiación UV se absorbe por el ozono en capas superiores. A los 11 km hay un punto isotérmico, las corrientes convectivas no llegan y el aire proveniente de la troposfera al llegar hasta esta altitud detiene su enfriamiento convectivo debido a la ausencia de estas corrientes. Este equilibrio isotérmico se da durante un trecho da la troposfera hasta que la radiación solar absorbida por el ozono vuelve a calentar el aire alrededor y luego al llegar a la mesosfera, la ausencia de ozono que absorba la radiación UV, hará decaer la temperatura denuevo.
