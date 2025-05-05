<h1 align="center">📘 Algoritmia Elemental</h1>

Bienvenido a esta wiki interactiva sobre **Algoritmia Elemental**, una introducción clara, estructurada y didáctica al mundo de los algoritmos.  
Aquí aprenderás desde qué es un algoritmo hasta cómo evaluar su eficiencia, acompañado de ejemplos, explicaciones y ejercicios.

---

## 🧾 Índice

1. [🔢 ¿Qué es un algoritmo?](#-qué-es-un-algoritmo)
2. [🧠 Tipos de algoritmos](#-tipos-de-algoritmos)
3. [💡 Ejemplos de algoritmos](#-ejemplos-de-algoritmos)
4. [📂 1. Algoritmia Elemental](#-1-algoritmia-elemental)
   - [📏 1.1 Preliminares](#-11-preliminares)
     - [🧮 1.1.1 Notación](#-111-notación)
     - [❌ 1.1.2 Contradicción](#-112-contradicción)
     - [📐 1.1.3 Inducción matemática](#-113-inducción-matemática)
     - [🧩 1.1.4 Problemas](#-114-problemas)
   - [⚙️ 1.2 Eficiencia de los algoritmos](#-12-eficiencia-de-los-algoritmos)
   - [⚖️ 1.3 Caso medio](#-13-caso-medio)
   - [📉 1.4 Caso peor](#-14-caso-peor)
   - [🔧 1.5 Operación elemental](#-15-operación-elemental)

---

## 🔢 ¿Qué es un algoritmo?

Un **algoritmo** es una secuencia ordenada y finita de pasos definidos que permite resolver un problema específico o realizar una tarea.

### 🧩 Características clave

- **Finitud**: Termina en un número finito de pasos.
- **Definición precisa**: Cada paso debe estar claramente definido.
- **Entrada y salida**: Tiene datos de entrada y produce al menos una salida.
- **Efectividad**: Cada paso puede ser ejecutado en un tiempo finito con recursos limitados.

### ✨ Ejemplo simple en pseudocódigo

```pseudo
Inicio
  Leer A, B
  Resultado = A + B
  Escribir Resultado
Fin
```

---

## 🧠 Tipos de algoritmos

### 🧱 Según la estructura de control

- **Secuencial**: Se ejecuta una instrucción tras otra.
- **Condicional**: Incluye decisiones (if-else).
- **Iterativo**: Repite acciones con bucles (for, while).

### 🧠 Según el paradigma de diseño

- **Divide y vencerás**: Divide el problema en subproblemas más pequeños.
- **Voraces (Greedy)**: Toma la mejor decisión local esperando una solución óptima global.
- **Programación dinámica**: Guarda resultados intermedios para evitar cálculos repetidos.
- **Backtracking**: Prueba y error con retroceso cuando una solución no funciona.
- **Fuerza bruta**: Prueba todas las combinaciones posibles.

---

## 💡 Ejemplos de algoritmos

### 👋 Saludo básico en Python

```python
nombre = input("¿Cómo te llamas?")
print(f"Hola, {nombre}")
```

### 🔁 Suma de los primeros 100 números

```python
suma = sum(range(1, 101))
print("La suma es:", suma)
```

---

## 📂 1. Algoritmia Elemental

### 📏 1.1 Preliminares

#### 🧮 1.1.1 Notación

En análisis algorítmico usamos:

- **O(n)**: Cota superior → "A lo sumo"
- **Ω(n)**: Cota inferior → "Al menos"
- **Θ(n)**: Cota ajustada → "Exactamente"

Esto nos permite predecir el comportamiento del algoritmo según crece la entrada.

| Algoritmo | Notación Big-O |
|----------|----------------|
| Búsqueda lineal | O(n) |
| Búsqueda binaria | O(log n) |
| Ordenamiento burbuja | O(n²) |

---

#### ❌ 1.1.2 Contradicción

Una técnica de demostración que consiste en asumir lo contrario de lo que se quiere demostrar y llegar a una contradicción lógica.

<details>
<summary>🧪 Ejemplo: √2 es irracional</summary>

1. Supongamos que √2 es racional: √2 = a/b  
2. Entonces 2 = a²/b² → a² = 2b²  
3. a debe ser par → a = 2k  
4. Entonces b también sería par  
5. Contradicción: a y b no son primos entre sí  
✅ Por lo tanto, √2 es irracional.
</details>

---

#### 📐 1.1.3 Inducción matemática

Se usa para demostrar que una propiedad P(n) es verdadera para todo n ∈ ℕ.

Pasos:
1. **Caso base**: Verificamos que se cumple para n = 1.
2. **Hipótesis inductiva**: Suponemos que P(k) es cierta.
3. **Paso inductivo**: Demostramos que P(k+1) también lo es.

<details>
<summary>🔍 Ejemplo: Suma de los primeros n enteros</summary>

Demostrar que:  
`1 + 2 + ... + n = n(n+1)/2`

**Base:** n=1 → `1 = 1(1+1)/2 = 1` ✅  
**Hipótesis:** Supongamos cierto para n=k  
**Paso inductivo:** Demostrar para n=k+1  
`1 + 2 + ... + k + (k+1) = (k(k+1)/2) + (k+1) = (k+1)(k+2)/2` ✅  
</details>

---

#### 🧩 1.1.4 Problemas

- 🔍 Demuestra por contradicción que √3 es irracional.
- 📐 Usa inducción para mostrar que `2ⁿ > n²` para `n ≥ 5`.
- 💡 Interpreta `O(n log n)` en términos prácticos.

---

### ⚙️ 1.2 Eficiencia de los algoritmos

Evalúa el uso de **tiempo** y **espacio** en función del tamaño de entrada n.

#### ⏳ Tipos de eficiencia:

- **Eficiencia temporal**: Tiempo requerido.
- **Eficiencia espacial**: Memoria requerida.

#### 📊 Complejidades comunes:

- Constante: O(1)
- Logarítmica: O(log n)
- Lineal: O(n)
- Cuadrática: O(n²)
- Exponencial: O(2ⁿ)

---

### ⚖️ 1.3 Caso medio

Describe el **comportamiento promedio** del algoritmo en una entrada aleatoria.

> Ejemplo: En una lista desordenada de tamaño `n`, una búsqueda lineal toma `n/2` pasos en promedio.

---

### 📉 1.4 Caso peor

Evalúa el **peor escenario posible**.

> Ejemplo: En el peor caso de búsqueda lineal, el elemento no está → se revisan todos los `n` elementos.

> Usamos **Big-O** para representar este caso.

---

### 🔧 1.5 Operación elemental

Unidad básica de medida: suma, comparación, asignación, etc.

Contar operaciones elementales permite estimar cuántos recursos consume un algoritmo.

> Ejemplo: En `for i in range(n): total += i`, se hacen `n` sumas = `n` operaciones elementales.

---

