# Physics.md
Explicación física de los resultados obtenidos con el código y su significado

BALANCE DE MASAS
El balance de masas en la plataforma es la relación de fuerzas en sus diversos apoyos. En el eje y, en el x tenemos la relación de momentos, y la componente perpendicular a la superficie de la fuerza. Es importante tener en cuenta que el mejor resultado sería una distribución homogénea del peso en los distintos apoyos.
Al utilizar los diversos métodos para calcular la ecuación llegamos a la conclusión de que los métodos iterativos no son útiles ya que no se da la convergencia que buscamos y el resultado crece hacia infinito. La razón viene de una propiedad de la matriz ligada a loa autovalores que es el radio espectral.

CALIBRCIÓN DEL MOTOR 
Para conocer la fuerza que ejerce el motor es necesario realizar una calibración ya que el sensor de voltaje se encuentra en la plataforma y para encontrar la relación entre el voltaje y la fuerza se utiliza una función matemática, en nuestro caso una regresión. La función resultante nos muestra que por cada voltio que se suministre la fuerza del motor aumentará en 12856kN, lo que dará al cohete la fuerza necesaria para su despegue. 
El hecho de que el término independiente sea negativo proviene del ajuste estadístico, no de que el motor ejerza una fuerza negativa. 

PERFIL ATMOSFÉRICO Y TEMPERATURA
El objetivo mediante la interpolación es descubrir la temperatura del cohete a altitudes desconocidas. Lo característico del perfil atmosférico es el estancamiento una vez se superan los 11 km de altitud. Al penetrar en la baja estratosfera la temperatura del cohete se mantiene constante. Esto se debe al equilibrio entre calor reflejado por la superficie y que llega mermado a la troposfera y al poco calor que llega desde arriba ya que la mayoría de la radiación UV se absorbe por el ozono en capas superiores. A los 11 km hay un punto isotérmico, las corrientes convectivas no llegan y el aire proveniente de la troposfera al llegar hasta esta altitud detiene su enfriamiento convectivo debido a la ausencia de estas corrientes. Este equilibrio isotérmico se da durante un trecho da la troposfera hasta que la radiación solar absorbida por el ozono vuelve a calentar el aire alrededor y luego al llegar a la mesosfera, la ausencia de ozono que absorba la radiación UV, hará decaer la temperatura denuevo.

BÚSQUEDA DE RÉGIMEN TRANSÓNICO
El régimen transónico aparece cuando el cohete se aproxima a la velocidad local del sonido, aproximadamente Mach 1. Dado que el cohete alcanza una velocidad máxima de 471,5 m/s, necesariamente supera Mach 1 en algún momento de su ascenso, si interpretamos su velocidad como velocidad relativa al aire. Por tanto, atraviesa el régimen transónico y entra en el supersónico. Esta transición es especialmente relevante porque aparecen cambios importantes en las ondas de choque, la resistencia aerodinámica y las cargas estructurales.
En régimen subsónico de Mach inferior a 0,8, el cohete no se encuentra con ondas de choque por parte del aire y una resistencia aerodinámica que crece regularmente.
Al aumentar la velocidad aún más y entrar en un régimen transónico aproximadamente en el segundo 10 a unos 2-3 km de altitud, se encontraría con grandes ondas de choque, nuevas vibraciones, cambios bruscos de presión y temperatura, así como una resistencia aerodinámica que podría llegar a su máximo relativo.
Este fenómeno se conoce como _drag divergence_ y está relacionado con el aumento acusado de resistencia al acercarse al régimen transónico.
El cohete incluso alcanzaría un régimen supersónico Mach superior a 1,2 en este régimen suersónico aparecen más ondas de expansión y un cono de ondas de presión tras el cohete
  
ACELERÓMETRO VIRTUAL
Físicamente, su evolución depende de la resultante del empuje, el peso y la resistencia aerodinámica. También debe considerarse que la masa del cohete disminuye a medida que consume propelente, modificando su aceleración para una misma fuerza neta.

ALTITUD DE APOGEO
La integración numérica de la curva de velocidad mediante la regla del trapecio permite estimar una altitud máxima de aproximadamente 17,35 km a los 60 segundos de vuelo. Se observa que el cohete alcanza su velocidad máxima, de unos 471,5 m/s, aproximadamente en el segundo 23. A partir de ese momento, su velocidad disminuye progresivamente, aunque continúa ganando altitud hasta alcanzar el apogeo. La velocidad máxima se da en el segundo 23, pero el cohete continua avanzando con velocidad positiva hasta su detención el segundo 60 donde alcanza su altitud máxima. 
