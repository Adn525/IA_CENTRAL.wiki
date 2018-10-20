Welcome to the IA_CENTRAL wiki!
Experiment 1:
Nomes move:                       Nomes Swap:                     Dos operadors:
Seed   TempsHC     Beneficis            TempsHC     Beneficis               TempsHC:         Beneficis
1234    3035       98658.18             449995      83573.89                694854           127655.69
4321    1287       87265.61             531126      79870.76                647584           111291.36  
1024    3263       98757.12             605290      80532.47                885406           121150.07
2048    2479       103474.60            728356      87689.75                1021708          121610.30
1994    2691       103906.36            677050      81745.71                700140           124134.90     
2018    2582       89145.41             398330      77012.00                887270           122833.16    
754     2640       96165.29             570369      86166.49                797864           118801.46        
5234    2184       80899.61             266829      68246.91                729969           108136.76
987     1065       78725.37             234249      75780.57                722278           106614.92    
567     2939       92610.12             464018      76995.02                915511           117404.62

Condiciones del experimento:
En este primer experimento queríamos estudiar cual es el mejor conjunto de operadores para el problema designado. Como hemos explicado anteriormente, hemos planteado dos operadores diferentes. En este experimento hemos realizado diez pruebas diferentes con diferentes "seed" de generación de números aleatorios (que serán los mismos para el resto de experimentos). En cada una de estas pruebas hemos comprobado los beneficios obtenidos y el tiempo de ejecución del algoritmo Hill Climbing. Estas pruebas han sido realizadas para cada uno de los operadores por separado y para su utilización conjunta.

Dado que los "seed" son para la generación de numeros aleatorios la elección de un u otro "seed" no tiene mayor importancia dentro del experimento. Como se puede observar hay algunos "seed" que tienen algún patrón de elección y otros que son 3-4 dígitos aleatorios. 

Que esperábamos y que hemos obtenido?
En este experimento esperábamos que se obtuvieran unos mayores beneficios (y también un mayor tiempo de ejecución) utilizando los dos operadores de manera conjunta. Por separado cada operador se encuentra con diferentes barreras que los hacen no muy buenos. El operador de swap, dada nuestra solución inicial y nuestro heurístico, es especialmente malo ya que el número de clientes asignados no varia. El operador de mover sí que va asignando a nuevos clientes, pero sus movimientos son limitados al no poder intercambiar de sitio a clientes. Como hemos visto en los resultados, se cumplen nuestras expectativas y la utilización conjunta de los operadores nos da unos beneficios mayores que su utilización por separado.

Comparaciones:

Comentarios adicionales:


