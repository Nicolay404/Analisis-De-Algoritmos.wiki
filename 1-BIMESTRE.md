
  <h1>📚 ALGORITMOS Y ANÁLISIS</h1>

  <section>
    <h2>⚙️ ¿Qué es un algoritmo?</h2>
    <p>
      Un <strong>algoritmo</strong> es un conjunto de instrucciones o reglas definidas para ejecutar algún cálculo, ya sea manualmente o mediante una máquina. Transforma un estado inicial y una entrada en un estado final mediante pasos sucesivos.
    </p>
    <blockquote>
      <strong>Ejemplo:</strong> Encender la luz de una habitación.<br><br>
      ¿La luz está apagada?<br>
      <strong>NO:</strong> FIN<br>
      <strong>SÍ:</strong> Ve al paso 2<br>
      ——<br>
      Presiona el interruptor y vuelve al paso 1.
    </blockquote>
    <p>
      Los algoritmos permiten la automatización digital moderna y son esenciales en disciplinas como las matemáticas, la informática y la lógica. Por ejemplo, un algoritmo puede resolver problemas tan simples como ordenar una lista de números o tan complejos como predecir el clima.
    </p>
  </section>

  <section>
    <h2>✨ Características</h2>
    <ul>
      <li><strong>🔁 Secuenciales:</strong> Procesan paso a paso.</li>
      <li><strong>🎯 Precisos:</strong> Instrucciones claras y específicas.</li>
      <li><strong>🧾 Ordenados:</strong> Se siguen en un orden lógico.</li>
      <li><strong>⛔ Finitos:</strong> Tienen inicio y fin.</li>
      <li><strong>📌 Definidos:</strong> Mismos resultados con mismas entradas.</li>
    </ul>
  </section>

  <section>
    <h2>🧩 Partes de un algoritmo</h2>
    <ul>
      <li><strong>📥 Entrada (Input):</strong> Instrucciones iniciales.</li>
      <li><strong>⚙️ Proceso:</strong> Operaciones lógicas.</li>
      <li><strong>📤 Salida (Output):</strong> Resultados finales.</li>
    </ul>
<p align="center">  <img src="https://github.com/user-attachments/assets/8454721e-38df-4e67-83e6-b10d8117fa76" alt="Partes del algoritmo" width=600></p>

  </section>

  <section>
    <h2>🧠 ALGORITMIA</h2>
    <p>
      La <strong>algoritmia</strong> estudia los algoritmos, enfocándose en su diseño, análisis y aplicación para resolver problemas de manera eficiente. Es una disciplina clave en informática que busca optimizar recursos computacionales.
    </p>
  <p align="center"> 
  <img src="https://github.com/user-attachments/assets/9020c530-f3e6-4f66-a0d6-f31eaa4123db" alt="Algoritmia"  width=600> </p>
  </section>

  <section>
    <h2>🔍 Análisis de algoritmos</h2>
    <p>
      Estudia la <strong>complejidad computacional</strong>, estimando recursos como tiempo y almacenamiento. Permite comparar soluciones independientemente del lenguaje de programación utilizado.
    </p>
    <h3>📊 Tipos de casos</h3>
    <ul>
      <li><strong>🟢 Mejor caso:</strong> Mínimo número de pasos.</li>
      <li><strong>🟡 Caso promedio:</strong> Pasos esperados.</li>
      <li><strong>🔴 Peor caso:</strong> Máximo número de pasos.</li>
    </ul>

    
## 📊 Complejidad Computacional

La **complejidad computacional** se refiere al análisis del **tiempo** y **espacio** que requiere un algoritmo para ejecutarse. Esto implica medir los recursos que utiliza:

- ⏳ **Tiempo:** duración de la ejecución del algoritmo.  
- 💾 **Memoria:** cantidad de almacenamiento necesaria para completar el proceso.


---

### 📌 Ejemplo Comparativo

| Algoritmo           | Pasos en promedio |
|---------------------|-------------------|
| 🔍 Búsqueda lineal   | 28 pasos          |
| ⚡ Búsqueda binaria  | 5 pasos           |

---

Este análisis es relevante porque permite **optimizar el rendimiento** de los algoritmos, asegurando que sean **más rápidos** y **eficientes** en el uso de recursos. 🚀

  </section>

  <section>
    <h2>🔎 Tipos de análisis</h2>
    <ul>
      <li><strong>⏱️ Complejidad temporal:</strong> Relación con el tamaño de entrada.</li>
      <li><strong>🧠 Complejidad espacial:</strong> Memoria usada.</li>
      <li><strong>✅ Correctitud:</strong> Verifica salidas correctas.</li>
      <li><strong>📈 Asintótico:</strong> Comportamiento con entradas grandes.</li>
    </ul>
  </section>

  <section>
    <h2>🌱 1. Algoritmia elemental</h2>
    <p>
      Introduce conceptos básicos como eficiencia, análisis de casos y algoritmos simples (búsqueda lineal, binaria, ordenamientos). Por ejemplo, la búsqueda lineal recorre todos los elementos hasta encontrar el objetivo, mientras que la búsqueda binaria divide el espacio de búsqueda a la mitad en cada paso, siendo más eficiente en listas ordenadas.
    </p>
  </section>

  <section>
    <h2>📌 1.1 Preliminares</h2>
    <ul>
      <li>Definición de algoritmo</li>
      <li>Representación: pseudocódigo, diagramas de flujo</li>
      <li>Análisis del problema, diseño y prueba</li>
    </ul>
  </section>

  <section>
    <h2>🔤 1.1.1 Notación</h2>
    <ul>
      <li><strong>O grande (O):</strong> Cota superior. Representa el peor caso de crecimiento, ignorando constantes y términos menores. Ejemplo: O(n²) para un algoritmo que realiza operaciones cuadráticas.</li>
      <li><strong>Omega (ω):</strong> Cota inferior. Indica el mejor caso de crecimiento. Ejemplo: ω(n) para un algoritmo que al menos recorre una lista una vez.</li>
      <li><strong>Theta (θ):</strong> Cota ajustada. Describe un crecimiento exacto, combinando O y ω. Ejemplo: θ(n log n) para algoritmos como Quicksort en el caso promedio.</li>
    </ul>
   <p align="center">  <img src="https://i.ytimg.com/vi/Qui-iOPdhLI/maxresdefault.jpg" alt="Notación asintótica" width=600> </p>
  </section>

  <section>
    <h2>🚫 1.1.2 Contradicción</h2>
    <p>
      Técnica para demostrar afirmaciones asumiendo lo contrario y llegando a un error lógico. Por ejemplo, para demostrar que √2 es irracional, se asume que es racional (√2 = a/b) y se llega a una contradicción al mostrar que a y b deben ser ambos pares, lo que es imposible.
    </p>
  </section>

  <section>
    <h2>📐 1.1.3 Inducción matemática</h2>
    <p>
      Técnica de prueba que utiliza un caso base y un paso inductivo. Ejemplo clásico: Probar que <code>1 + 2 + ... + n = n(n+1)/2</code>.
    </p>
    <p>
      <strong>Caso base:</strong> Para n = 1, 1 = 1(1+1)/2 = 1. Se cumple.<br>
      <strong>Paso inductivo:</strong> Asumimos que es cierto para n = k, es decir, 1 + 2 + ... + k = k(k+1)/2. Para n = k+1, sumamos k+1 a ambos lados: 1 + 2 + ... + k + (k+1) = k(k+1)/2 + (k+1) = (k+1)(k+2)/2. Se cumple.<br>
      Por lo tanto, la fórmula es válida para todo n.
    </p>
  </section>

  <section>
    <h2>⚡ 1.2 Eficiencia de los algoritmos</h2>
    <ul>
      <li><strong>⏳ Tiempo de ejecución:</strong> Operaciones según entrada. Por ejemplo, un algoritmo O(n) tarda el doble si la entrada se duplica.</li>
      <li><strong>💾 Uso de memoria:</strong> Variables, estructuras, temporales. Un algoritmo recursivo puede usar más memoria debido a la pila de llamadas.</li>
      <li><strong>📊 Complejidad computacional:</strong> Representación matemática de la eficiencia, como O(log n) para búsqueda binaria.</li>
    </ul>
    <p><strong>Métodos:</strong> Teórico (matemático) y empírico (con pruebas reales). El análisis teórico predice el comportamiento, mientras que el empírico mide tiempos reales en hardware específico.</p>
  </section>

  <section>
    <h2>⚖️ 1.3 Caso medio</h2>
    <p>
      Comportamiento esperado ante entradas sin patrón específico.
    </p>
    <ul>
      <li>Describe ejecución típica considerando probabilidades.</li>
      <li>Importante para una visión más realista.</li>
    </ul>
    <p>
      <strong>Ejemplo:</strong> En ordenamiento por inserción, el caso promedio considera una lista aleatoria sin orden predefinido, con una complejidad de O(n²), mientras que el mejor caso (lista ya ordenada) es O(n).
    </p>
  </section>

  <section>
    <h2>📚 Bibliografía</h2>
    <ul>
      <li>Etecé (2024). <em>Algoritmo en Informática</em>. Concepto. https://concepto.de/algoritmo-en-informatica/</li>
      <li>Wikipedia (2024). <em>Análisis de algoritmos</em>. https://es.wikipedia.org/wiki/An%C3%A1lisis_de_algoritmos</li>
      <li>Vega, A. <em>Algoritmia elemental</em>. Scribd. https://es.scribd.com/document/214313367/Tema2-Algoritmia-Elemental-Resumen</li>
      <li>Wikipedia (2024). <em>Contradicción</em>. https://es.wikipedia.org/wiki/Contradicci%C3%B3n</li>
      <li>Wikipedia (2024). <em>Inducción matemática</em>. https://es.wikipedia.org/wiki/Inducci%C3%B3n_matem%C3%A1tica</li>
      <li>Wikipedia (2022). <em>Casos peor, mejor y promedio</em>. https://es.wikipedia.org/wiki/Casos_peor,_mejor_y_promedio</li>
      <li>Wikipedia (2025). <em>Eficiencia algorítmica</em>. https://es.wikipedia.org/wiki/Eficiencia_algor%C3%ADtmica</li>
    </ul>
  </section>
</body>
</html>