<h1 align="center"> Algoritmia Elemental</h1>


# 📘 SEMANA 1 - Algoritmia Elemental

## 🔹 1.1. Preliminares

### 📝 1.1.1. Notación
La notación es el lenguaje que permite expresar formalmente ideas en algoritmia. Algunos símbolos comunes son:

- ∧ : y (conjunción)
- ∨ : o (disyunción)
- ¬ : negación
- ⇒ : implicación
- ⇔ : equivalencia
- ∀ : para todo
- ∃ : existe

> **Ejemplo:**  
> ∀n ∈ ℕ, n(n+1)/2 = 1 + 2 + ... + n

---

### 🧩 1.1.2. Contradicción
Es una técnica de demostración indirecta. Se parte de la negación de lo que se desea probar, y se llega a una contradicción lógica.

> **Ejemplo clásico:**  
> Demostrar que √2 es irracional.  
> 1. Suponer que √2 es racional.  
> 2. Expresarlo como fracción irreducible a/b.  
> 3. Llegar a contradicción: a y b son pares ⇒ fracción no es irreducible.

---

### 🧮 1.1.3. Inducción matemática
La inducción es útil para demostrar propiedades que dependen de números naturales.

Pasos:
1. **Base**: Probar que se cumple para n = 1.
2. **Hipótesis inductiva**: Suponer que se cumple para n = k.
3. **Paso inductivo**: Probar que se cumple para n = k + 1.

> **Ejemplo:**  
> Probar que:  
> `1 + 2 + ... + n = n(n + 1)/2`

---

### ❓ 1.1.4. Problemas
1. Demostrar que `1 + 3 + 5 + ... + (2n - 1) = n^2`
2. Probar por contradicción que no existen enteros a y b tales que a^2 = 3b^2.
3. Usar inducción para demostrar que `2^n > n^2` para `n ≥ 5`.


# 📘 SEMANA 2 - Eficiencia y Caso Medio

## 🔹 1.2. Eficiencia de los algoritmos

La eficiencia mide cuántos recursos (tiempo/espacio) consume un algoritmo al procesar una entrada de tamaño `n`.

### 🔸 Tipos de complejidad temporal
- Constante: O(1)
- Lineal: O(n)
- Cuadrática: O(n²)
- Logarítmica: O(log n)
- Exponencial: O(2^n)

> **Ejemplo en pseudocódigo:**
```python
for i in range(n):
    print(i)  # O(n)
```

---

## 🔹 1.3. Caso medio

Se refiere al comportamiento promedio del algoritmo sobre todas las entradas posibles, bajo una distribución de probabilidad.

> **Ejemplo:**  
> En búsqueda secuencial en un arreglo sin ordenar:  
> - Caso mejor: O(1)  
> - Caso peor: O(n)  
> - Caso medio: O(n/2) ≈ O(n)


# 🗓️ Semana 3 - Fundamentos del Análisis de Algoritmos

## 📘 1. Fundamentos

El estudio de los algoritmos comienza con la comprensión de los fundamentos: cómo medimos la eficiencia, qué operaciones son relevantes y cómo clasificamos el rendimiento.

Se consideran dos factores principales:

- **Tiempo de ejecución (complejidad temporal)** ⏱️
- **Uso de memoria (complejidad espacial)** 💾

Estos fundamentos permiten comparar algoritmos de manera objetiva.

---

## 😱 1.4. Caso Peor

El **caso peor (worst-case)** analiza la ejecución del algoritmo en la situación más desfavorable posible. Es especialmente importante en sistemas donde el rendimiento mínimo garantizado es crítico (por ejemplo, sistemas en tiempo real).

### 📌 Ejemplo: Búsqueda lineal

Supongamos una búsqueda en un arreglo desordenado con `n` elementos.

```python
def busqueda_lineal(arr, x):
    for i in range(len(arr)):
        if arr[i] == x:
            return i
    return -1
```

- 🟢 **Mejor caso:** el elemento está al inicio → O(1)
- 🔴 **Peor caso:** el elemento está al final o no está → O(n)

### 💡 Importancia

- Permite garantizar límites superiores.
- Es útil en aplicaciones donde la predictibilidad es crucial.

---

## ⚙️ 1.5. Operación elemental

Una **operación elemental** es la unidad básica de trabajo en un algoritmo. Es una operación cuya complejidad se considera constante, es decir, toma el mismo tiempo sin importar el tamaño de la entrada.

### 🔧 Ejemplos comunes:

- Comparaciones (`==`, `<`, `>`)
- Asignaciones (`=`, `+=`)
- Acceso a elementos en un arreglo (`arr[i]`)
- Operaciones aritméticas (`+`, `-`, `*`, `/`)

### 🧠 ¿Por qué son importantes?

- Sirven como base para contar operaciones totales.
- Permiten construir funciones de complejidad como `T(n)`, que indica cuántas operaciones elementales se ejecutan en función del tamaño `n`.

### 📌 Ejemplo

```python
suma = 0
for i in range(n):
    suma += i
```

Contamos:
- `n` iteraciones
- `n` sumas
- Total: O(n) operaciones elementales

---

## 🧮 Conclusión

Comprender el caso peor y las operaciones elementales permite analizar algoritmos con mayor precisión y establecer una base para estudios más avanzados como análisis promedio, amortizado o recurrencias.



---


# 📘 SEMANA 5 - Notación Omega, Theta y Asintótica Condicional

## 🔹 2.2. Notación Omega (Ω)
Representa la cota inferior del crecimiento:

> f(n) ∈ Ω(g(n)) ⇔ ∃ c > 0 y n₀ tal que ∀ n ≥ n₀, f(n) ≥ c·g(n)

## 🔹 2.3. Notación Theta (Θ)
Describe una cota ajustada (superior e inferior):

> f(n) ∈ Θ(g(n)) ⇔ f(n) ∈ O(g(n)) ∧ f(n) ∈ Ω(g(n))

> **Ejemplo:**  
> Si `f(n) = 3n + 2`, entonces `f(n) ∈ Θ(n)`

## 🔹 2.4. Notación asintótica condicional
Se refiere al análisis asintótico de algoritmos bajo supuestos específicos.

> **Ejemplo:**  
> QuickSort:  
> - Caso medio (con entradas aleatorias): O(n log n)  
> - Peor caso (lista ordenada): O(n²)


# 📘 SEMANA 6 - Estructuras de Control

## 🔹 3.1. Estructuras de control

El tiempo de ejecución de un algoritmo está fuertemente influenciado por sus estructuras de control: secuencias, decisiones y bucles.

---

## ▶️ Estructuras Secuenciales

Las instrucciones se ejecutan una tras otra.

### 🧪 Ejemplo en Java:
```java
int a = 10;
int b = 5;
int suma = a + b;
System.out.println("Suma: " + suma);  // Complejidad: O(1)
```

---

## 🔁 Estructuras Iterativas

Se repiten instrucciones. La complejidad depende del número de iteraciones y del contenido del cuerpo del bucle.

### 🔸 Bucle simple:
```java
for (int i = 0; i < n; i++) {
    System.out.println(i);  // O(n)
}
```

### 🔸 Bucle anidado:
```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        System.out.println(i + "," + j);  // O(n^2)
    }
}
```

### 🔸 Bucle con incremento logarítmico:
```java
for (int i = 1; i < n; i *= 2) {
    System.out.println(i);  // O(log n)
}
```

---

## 🔀 Estructuras Condicionales

Controlan el flujo de acuerdo a condiciones booleanas.

### 🔸 Ejemplo:
```java
if (x > 0) {
    System.out.println("Positivo");  // O(1)
} else {
    System.out.println("No positivo");  // O(1)
}
```

En análisis, se toma el **camino más costoso**:  
`O(max(cost_if, cost_else))`

---

## 🧠 Combinación de estructuras

Un algoritmo real usualmente mezcla varios tipos de estructuras.

### 🔸 Ejemplo completo:
```java
public static void analizar(int[] array) {
    int suma = 0;
    for (int i = 0; i < array.length; i++) {   // O(n)
        if (array[i] % 2 == 0) {               // O(1)
            suma += array[i];                 // O(1)
        }
    }
    System.out.println("Suma de pares: " + suma);  // O(1)
}
```
Complejidad total: **O(n)**

---

## 🧮 Resumen de complejidades comunes

| Estructura        | Complejidad |
|-------------------|-------------|
| Secuencial        | O(1)        |
| Bucle simple      | O(n)        |
| Bucle anidado     | O(n²)       |
| Bucle logarítmico | O(log n)    |
| Combinaciones     | Depende del caso |

---

## ✅ Buenas prácticas

- Evitar bucles anidados innecesarios.
- Usar estructuras condicionales claras.
- Analizar siempre el caso más costoso.

# 📚 Semana 7 - Análisis de Algoritmos

## 🧠 3. Análisis de algoritmos

El análisis de algoritmos es una técnica utilizada para describir y comparar la eficiencia de algoritmos. Se centra principalmente en:

- ⏱️ **Tiempo de ejecución:** cuánto tarda el algoritmo en completarse.
- 💾 **Uso de memoria:** cuánta memoria consume.
- 📈 **Escalabilidad:** cómo se comporta el algoritmo cuando aumentan los datos de entrada.

Tipos de análisis:

- 😱 **Caso peor (worst-case):** el tiempo máximo que puede tardar.
- 😊 **Caso mejor (best-case):** el tiempo mínimo que puede tardar.
- 😐 **Caso medio (average-case):** el tiempo promedio esperado para una entrada aleatoria.
- 🔁 **Análisis amortizado:** analiza el costo promedio por operación a lo largo de una secuencia.

---

## 📊 3.2. Análisis del caso medio

El análisis del caso medio intenta estimar el tiempo de ejecución promedio de un algoritmo, suponiendo una distribución de probabilidades sobre todas las entradas posibles.

### 📌 Ejemplo: Búsqueda lineal

Para un arreglo desordenado con `n` elementos, el algoritmo de búsqueda lineal tiene:

- ✅ **Mejor caso:** el elemento está en la primera posición → **O(1)**
- ❌ **Peor caso:** el elemento no está en el arreglo → **O(n)**
- ⚖️ **Caso medio:** el elemento está en una posición aleatoria → **O(n/2) = O(n)**

### 🔍 Consideraciones

- Requiere supuestos razonables sobre la distribución de las entradas.
- Puede no reflejar el comportamiento en aplicaciones del mundo real.
- Más útil en algoritmos que se usan con datos aleatorios o variados.

---

## ⚙️ 3.3. Análisis amortizado

El análisis amortizado analiza el tiempo promedio por operación en el peor caso de una secuencia de operaciones.

### 🧮 Métodos principales:

1. 📐 **Método agregado:** calcula el costo total y lo divide entre el número de operaciones.
2. 💳 **Método contable:** asigna un "crédito" por operación, guardando para operaciones futuras.
3. 🔋 **Método del potencial:** usa una función potencial para representar "energía" almacenada.

### 📌 Ejemplo: vector dinámico

Al agregar elementos a un arreglo dinámico como `ArrayList`, ocasionalmente hay que redimensionarlo. Aunque una redimensión es costosa, el análisis amortizado muestra que el costo promedio por inserción sigue siendo **O(1)**.

---

## 📐 3.4. Recurrencias

Una recurrencia es una ecuación que define una función en términos de su valor en entradas más pequeñas.

### 📌 Ejemplo: Mergesort

```
T(n) = 2T(n/2) + cn
```

- `2T(n/2)` → llamadas recursivas
- `cn` → combinación

### 🔧 Métodos para resolver recurrencias:

1. 🧩 **Sustitución:** conjetura y prueba por inducción.
2. 🌳 **Árbol de recurrencia:** visualiza el tiempo total por nivel.
3. 📏 **Teorema Maestro (Master Theorem):** fórmula general para:

```
T(n) = aT(n/b) + f(n)
```

#### ✅ Casos del Teorema Maestro

- Si `f(n) = O(n^log_b(a - ε))`, entonces `T(n) = Θ(n^log_b(a))`
- Si `f(n) = Θ(n^log_b(a))`, entonces `T(n) = Θ(n^log_b(a) * log n)`
- Si `f(n) = Ω(n^log_b(a + ε))` (y condición técnica), entonces `T(n) = Θ(f(n))`

### 📌 Ejemplo aplicado:

```
T(n) = 2T(n/2) + n
a = 2, b = 2, f(n) = n
→ log_b(a) = log_2(2) = 1 → f(n) = Θ(n^1)

→ Caso 2 → T(n) = Θ(n log n)
```

---
# 📚 Semana 9 - Algoritmos Voraces

## ⚙️ 1. Algoritmos Voraces

Los algoritmos voraces se utilizan para resolver problemas de optimización. En cada paso, toman la mejor decisión local posible con la esperanza de encontrar una solución óptima global. Son simples y eficientes, aunque no siempre garantizan una solución perfecta.

### ✨ 1.1 Características de los Algoritmos Voraces
- ✅ Toman decisiones óptimas locales en cada etapa.
- 🔁 No reconsideran decisiones pasadas.
- 🚀 Generalmente tienen una complejidad baja.
- ❗ Requieren prueba de optimalidad para asegurar que la solución es correcta.

### 🧩 1.2 Grafos No Dirigidos
- Se usan en problemas como el Árbol de Recubrimiento Mínimo (MST).
- 🔧 Algoritmos clásicos:
  - **Prim:** elige el vértice más cercano al árbol ya construido.
  - **Kruskal:** ordena las aristas y añade las de menor peso sin formar ciclos.
- 🔍 Aplicaciones: diseño de redes, conexiones eléctricas, minimización de costos.

---

# 📚 Semana 10 - Algoritmos Voraces (Continuación)

## 🔁 1. Algoritmos Voraces

### 🧭 1.1 Grafos Dirigidos
- Los arcos tienen dirección: de un nodo a otro.
- 🎯 Problemas clásicos:
  - **Dijkstra:** encuentra el camino más corto desde una fuente a todos los nodos (solo pesos positivos).
  - **Bellman-Ford:** permite pesos negativos, aunque es más lento.
- 🌐 Aplicaciones: navegación GPS, análisis de redes, rutas más cortas.

---

# 📚 Semana 11 - Algoritmos Divide y Vencerás

## 🔨 1. Algoritmos Divide y Vencerás

Esta técnica divide el problema en subproblemas más pequeños, los resuelve de forma recursiva y luego combina los resultados. Es muy efectiva en algoritmos recursivos y estructuras ordenadas.

### 🔍 1.1 Búsqueda Binaria
- 💡 Utilizada en arreglos ordenados.
- Paso a paso:
  1. Verifica el elemento central.
  2. Elimina la mitad que no contiene el objetivo.
  3. Repite sobre la mitad restante.
- 🧠 Complejidad: **O(log n)**
- ❗ Condición: el arreglo debe estar previamente ordenado.

---

# 📚 Semana 12 - Algoritmos Divide y Vencerás

## 🔎 1. Algoritmos Divide y Vencerás

### 🔍 1.1 Búsqueda Binaria (Revisión)
- Se implementa de forma iterativa o recursiva.
- Es uno de los algoritmos más eficientes para búsqueda en estructuras ordenadas.

### 📦 1.2 Ordenación
- Métodos que aplican divide y vencerás para ordenar datos.
- ✂️ **Mergesort:**
  - Divide el arreglo en mitades.
  - Ordena recursivamente cada mitad.
  - Combina los resultados.
- ⚡ **Quicksort:**
  - Elige un pivote.
  - Divide en elementos menores y mayores que el pivote.
  - Ordena recursivamente.
- ⏱️ Complejidad promedio: **O(n log n)**

---

# 📚 Semana 13 - Algoritmos Divide y Vencerás (III)

## 🧠 1. Algoritmos Divide y Vencerás

### 🧮 1.2 Mediana
- Encuentra la mediana de un conjunto de datos de forma eficiente.
- 🔍 Algoritmo de mediana de medianas tiene complejidad lineal en el peor caso.
- Utilizado como subrutina en algoritmos de selección.

### ✖️ 1.3 Multiplicación de Matrices
- Multiplicación clásica: **O(n³)**
- 📉 Algoritmo de Strassen:
  - Divide matrices en submatrices.
  - Realiza menos multiplicaciones.
  - Complejidad: **O(n^2.81)**

---

# 📚 Semana 14 - Algoritmos Probabilistas

## 🎲 1. Algoritmos Probabilistas

Utilizan aleatoriedad para decidir los pasos que se deben tomar. A menudo son más rápidos y sencillos que sus equivalentes deterministas.

### ⏳ 1.2 Tiempo Esperado
- Se analiza el tiempo promedio de ejecución.
- Útil cuando el análisis del peor caso no es representativo.
- Considera la probabilidad de cada camino de ejecución.

### 🧮 1.3 Algoritmos Numéricos
- Aplican técnicas probabilísticas en problemas numéricos.
- Ejemplo: cálculo aproximado de pi usando el método Monte Carlo.

---

# 📚 Semana 15 - Algoritmos Probabilistas (II)

## 🎲 1. Algoritmos Probabilistas

### 🔢 1.2 Algoritmos de Monte Carlo
- Utilizan aleatoriedad y devuelven una respuesta con cierta probabilidad de error.
- Cuanto más tiempo se ejecutan, menor es la probabilidad de error.
- 🌟 Ejemplo: Test de primalidad de Miller-Rabin.
- 🧠 Se diferencian de los Algoritmos de Las Vegas (que siempre dan la respuesta correcta, pero con tiempo aleatorio).

---

