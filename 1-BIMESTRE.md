# ALGORITMO

Un algoritmo se define como un conjunto de instrucciones o reglas definidas para ejecutar algún cálculo, bien puede ser a mano o frecuentemente a máquina. Transforma un estado inicial y una entrada en un estado final y una solución a través de pasos sucesivos.

Cuando se utiliza un algoritmo para calcular la respuesta de un problema concreto, lo normal es suponer que las reglas nos darán, si se aplican correctamente, la respuesta correcta. Por ejemplo, una acción simple y cotidiana como encender la luz de la habitación puede describirse como un conjunto ordenado de pasos, como son:

> ######################

> ¿La luz está apagada?

> **NO:** FIN

> **SÍ:** ve al paso 2

> --------

> Presiona el interruptor y vuelve al paso 1.

> ######################

Hoy en dia, la presencia o existencia de los algoritmos ha sido de mucha utilidad para la automatización digital. Los algortimos muy complejos y especializados controlan funcionamiento como de las redes sociales y el internet en general; así mismo también se usa en matemáticas y en la lógica, entre otras disciplinas.

### CARACTERÍSTICAS

Los algoritmos por lo general tienen las siguientes características

* **Secuenciales:** Deben procesarse uno a la vez, comenzando por las primeras instrucciones y avanzando hacías las últimas líneas. 

* **Precisos y específicos:** Las instrucciones deben ser directas, fáciles de seguir y menos generales posible

* **Ordenados:** Deben leerse en un orden específico para que tengan sentido.

* **Finitos:** Tienen un inicio y un fin determinados

* **Definidos:** Un mismo algoritmo debe dar siempre los mismos resultados si es alimentado por los mismos elementos. 

### PARTES DE UN ALGORITMO

Los algoritmos tienen una estructura fija, que se componen de las siguientes partes:

Input o entrada: Contiene las instrucciones iniciales

Proceso o instrucciones: Esta compuesto por las operaciones lógicas que el algoritmo ejecutará después del input

Output o salida: Son los resultados obtenidos luego del proceso

![image](https://github.com/user-attachments/assets/8454721e-38df-4e67-83e6-b10d8117fa76)

***

# ALGORITMIA

La algoritmia es la disciplina que estudia los algoritmos, enfocándose en su diseño, análisis y aplicación. Es el campo que explora cómo crear procedimientos eficientes para resolver problemas, siendo fundamental en ciencias de la computación.

![image](https://github.com/user-attachments/assets/9020c530-f3e6-4f66-a0d6-f31eaa4123db)

***

# ANALISIS DE ALGORITMOS

El análisis de algoritmos, término acuñado por Donald Knuth, busca determinar la complejidad computacional de un algoritmo, estimando recursos como tiempo (complejidad temporal) y almacenamiento (complejidad espacial). La complejidad temporal relaciona el tamaño de la entrada con los pasos realizados, mientras que la espacial mide ubicaciones de almacenamiento usadas. Diferentes algoritmos pueden resolver el mismo problema, y se estudian independientemente del lenguaje o máquina

### Tipos de casos analizados:

* **Mejor caso:** Mínimo número de pasos (cota inferior, curva verde).

* **Caso promedio:** Número esperado de pasos.

* **Peor caso:** Máximo número de pasos (cota superior, curva roja).

La relevancia radica en evitar algoritmos ineficientes que impacten el rendimiento, especialmente en aplicaciones en tiempo real, según textos como The Art of Computer Programming de Knuth.


| Aspecto     | Detalles                 |
|:------------|:-------------------------|
| Definición  | Proceso de encontrar complejidad computacional, estimando tiempo y espacio. |
| Recursos principales    | Tiempo (temporal) y almacenamiento (espacial).      |
| Casos analizados  | Mejor, promedio, peor; análisis asintótico para grandes entradas. |
| Ejemplo numérico  | Búsqueda lineal: 28 pasos; binaria: 5 pasos. |
| Relevancia | Evitar ineficiencias en rendimiento, crítico en aplicaciones en tiempo real. |

***

# TIPOS DE ANÁLISIS

Los tipos de análisis dentro del análisis de algoritmos incluyen:

* **Complejidad temporal:** Mide el tiempo de ejecución en función del tamaño de la entrada, como contar pasos en un algoritmo de ordenamiento.

* **Complejidad espacial:** Evalúa el espacio de memoria usado, como el almacenamiento para variables en un programa.

* **Análisis de correctitud:** Verifica que el algoritmo produce la salida correcta para todas las entradas, esencial para garantizar fiabilidad.

* **Análisis asintótico:** Estudia comportamiento para entradas grandes, usando notaciones como O, ω, θ

***

# 1 ALGORITMIA ELEMENTAL

La algoritmia elemental cubre conceptos básicos y algoritmos simples, como eficiencia, análisis de casos promedio y peor, y operaciones elementales. Incluye algoritmos como búsqueda lineal, binaria y métodos de ordenamiento básicos, ideales para introducción

***

# 1.1 PRELIMINARES

Los preliminares en algoritmia son los conceptos básicos necesarios, como definición de algoritmo, representación en pseudocódigo o diagramas de flujo, y nociones matemáticas fundamentales. Incluyen análisis del problema, diseño y pruebas

***

# 1.1.1 NOTACIÓN

La notación en análisis de algoritmos se refiere principalmente a notación asintótica, usada para describir crecimiento de funciones. Incluye:

* **O grande (O):** Cota superior, como O(n²) para ordenamiento por inserción.
* **Omega (ω):** Cota inferior, como ω(n) para búsquedas mínimas.
* **Theta (θ):** Cota ajustada, como θ(n log n) para mergesort.

![Notacion de Algoritmo](https://i.ytimg.com/vi/Qui-iOPdhLI/maxresdefault.jpg)

***

# 1.1.2 CONTRADICIÓN

La contradicción es una técnica de demostración que asume lo contrario de una afirmación para mostrar que lleva a un error, usada en matemáticas y ciencias de la computación para probar correctitud. Ejemplo: Asumir que un número es no primo y encontrar factores lleva a contradicción, probando que es primo.
***

# 1.1.3 INDUCIÓN MATEMÁTICA

La inducción matemática prueba afirmaciones para todos los números naturales, con caso base (verdadero para n=1) y paso inductivo (si verdadero para k, también para k+1). Ejemplo: Probar suma de primeros n números es n(n+1)/2.


***

# 1.2 EFICIENCIA DE LOS ALGORITMOS

Se refiere a qué tan bien se utiliza los recursos computacionales para resolver un problema, principalmente en términos de tiempo de ejecución y uso de memoria. Un algoritmo eficiente es aquel que cumple su función con el menor consumo posible de estos recursos, optimizando tanto la rapidez como el espacio requerido para su ejecución.

Conceptos clave sobre eficiencia

* **Tiempo de ejecución:** Se mide generalmente contando el número de operaciones elementales que realiza el algoritmo en función del tamaño de la entrada. Esto permite estimar cuánto tiempo tomará resolver un problema con diferentes volúmenes de datos

* **Uso de memoria:** Se refiere a la cantidad de espacio en memoria que el algoritmo necesita para funcionar, incluyendo variables, estructuras de datos, y almacenamiento temporal. 

* **Complejidad computacional:** Es una forma de expresar la eficiencia en términos matemáticos, usando notaciones asintóticas (O, Θ, Ω) que describen cómo crece el tiempo o espacio requerido conforme aumenta el tamaño de la entrada

**Puede ser:**

_Teórico: Se determina matemáticamente la cantidad de recursos que el algoritmo utilizará, sin necesidad de implementarlo._

_Empírico: Se mide el tiempo y espacio consumidos al ejecutar el algoritmo en un computador con datos de prueba_


# 1.3 CASO MEDIO 

Describe el comportamiento esperado del algoritmo cuando se enfrenta a una entrada "típica", es decir, sin un patrón especial que favorezca o perjudique su desempeño.

* El caso promedio considera una distribución de probabilidad sobre todas las posibles entradas de tamaño n.

* Se define una variable aleatoria Xn que representa el tiempo de ejecución del algoritmo para una entrada específica w de tamaño n.

**Importancia**

* Proporciona una medida más realista del rendimiento del algoritmo en situaciones comunes, en contraste con el caso peor (más pesimista) o el caso mejor (más optimista)

* Es útil para entender cómo se comportará el algoritmo en la práctica, cuando las entradas no siguen un patrón extremo.

**--> Ejemplo:**

En algoritmos de ordenamiento como la inserción directa, el caso promedio se refiere a la situación en la que los datos están desordenados sin un patrón particular, y el análisis del número esperado de comparaciones y movimientos se realiza bajo esta suposición

# BIBLIOGRAFIAS


Equipo editorial, Etecé. (2024, 25 noviembre). Algoritmo en Informática - Concepto, partes y ejemplos. Concepto. https://concepto.de/algoritmo-en-informatica/

colaboradores de Wikipedia. (2024b, enero 11). Análisis de algoritmos. Wikipedia, la Enciclopedia Libre. https://es.wikipedia.org/wiki/An%C3%A1lisis_de_algoritmos

Vega, A. (s. f.). TemA2. Algoritmia elemental. Resumen. Scribd. https://es.scribd.com/document/214313367/Tema2-Algoritmia-Elemental-Resumen

colaboradores de Wikipedia. (2024d, diciembre 26). Contradicción. Wikipedia, la Enciclopedia Libre. https://es.wikipedia.org/wiki/Contradicci%C3%B3n

colaboradores de Wikipedia. (2024c, noviembre 5). Inducción matemática. Wikipedia, la Enciclopedia Libre. https://es.wikipedia.org/wiki/Inducci%C3%B3n_matem%C3%A1tica

colaboradores de Wikipedia. (2022, 6 diciembre). Casos peor, mejor y promedio. Wikipedia, la Enciclopedia Libre. https://es.wikipedia.org/wiki/Casos_peor,_mejor_y_promedio

colaboradores de Wikipedia. (2025, 29 enero). Eficiencia algorítmica. Wikipedia, la Enciclopedia Libre. https://es.wikipedia.org/wiki/Eficiencia_algor%C3%ADtmica
