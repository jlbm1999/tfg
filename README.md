<div align="center">

# ⚛️ Algoritmos cuánticos sobre grafos

**Un invariante cuántico para el problema del isomorfismo de grafos, simulado con QSimov**

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![QSimov](https://img.shields.io/badge/simulador-QSimov-6f42c1)
![Quirk](https://img.shields.io/badge/prototipo-Quirk-0aa)
![TFG](https://img.shields.io/badge/TFG-UCLM%20·%20ESII%20Albacete-b31b1b)
![Año](https://img.shields.io/badge/año-2022-lightgrey)

Trabajo Fin de Grado · Grado en Ingeniería Informática (Computación)<br>
Escuela Superior de Ingeniería Informática de Albacete · Universidad de Castilla-La Mancha

</div>

---

## 🧩 El problema

Dos grafos son **isomorfos** cuando son el mismo grafo con los vértices renombrados. Decidirlo es uno de los problemas más curiosos de la informática teórica. Está en NP, pero no se sabe si es NP-completo ni si está en P. El mejor algoritmo clásico conocido (Babai, 2016) es cuasipolinómico.

Una forma práctica de atacarlo es mediante **invariantes**: propiedades que coinciden siempre en grafos isomorfos. Si dos grafos dan valores distintos, seguro que **no** son isomorfos. Un ejemplo clásico es el espectro de la matriz de adyacencia, pero existen grafos *coespectrales* que no son isomorfos, el más pequeño con solo 5 vértices.

Este proyecto implementa y evalúa un **invariante cuántico** basado en la propuesta de *Mills et al., «Quantum invariants and the graph isomorphism problem» (Phys. Rev. A, 2019)*.

## 💡 La idea en una imagen

Cada qubit del registro del grafo representa un vértice. Al aplicar Hadamard a todos ellos, el registro pasa a contener a la vez **los 2ⁿ subconjuntos de vértices**. Después, por cada arista *(i, j)* se añade una rotación de fase controlada entre los qubits *i* y *j*. Así, cada subconjunto *S* acumula una fase proporcional al **número de aristas del subgrafo inducido por S**:

$$
|S\rangle \;\longmapsto\; e^{\,i\,\theta\, e(S)}\;|S\rangle, \qquad \theta = \tfrac{2\pi}{2^{r}}
$$

donde *e(S)* es el número de aristas del subgrafo inducido por *S*.

Esa información está en la **fase** y no se puede medir directamente. Para recuperarla se usa **estimación de fase cuántica (QPE)**: el «oráculo» del grafo se aplica de forma controlada desde un registro auxiliar de *t* qubits, y después la **QFT inversa** pasa las fases a probabilidades medibles.

```mermaid
flowchart LR
    A["|0⟩^n<br/>registro del grafo"] --> H1[H^⊗n]
    B["|0⟩^t<br/>registro de estimación"] --> H2[H^⊗t]
    H1 --> O["Oráculo M controlado<br/>M, M², M⁴, … M^(2^(t-1))"]
    H2 --> O
    O --> Q["QFT⁻¹<br/>(solo estimación)"]
    Q --> R["📊 Histograma<br/>P(k) = #{S : e(S) ≡ k} / 2ⁿ"]
```

El resultado es un **histograma**: para cada valor *k*, la fracción de subgrafos inducidos que tienen *k* aristas. Renombrar los vértices solo cambia el orden de los subconjuntos, nunca cuántos hay de cada tipo, así que **dos grafos isomorfos producen exactamente el mismo histograma**.

> ⚠️ Es un invariante: es una condición **necesaria pero no suficiente**. Si los histogramas difieren, los grafos no son isomorfos. Si coinciden, son *candidatos* a serlo.

## 🔬 Qué se hizo

1. **Prototipo visual en [Quirk](https://algassert.com/quirk)**: codificación manual de grafos pequeños para validar la idea.
2. **Implementación automática en [QSimov](https://github.com/Mowstyl/QSimov)**: un framework de computación cuántica desarrollado en la UCLM. El código construye el oráculo y el circuito QPE completo a partir de cualquier matriz de adyacencia. Como parte del trabajo, la QFT y su inversa se incorporaron a QSimov.
3. **Dos modos de medida:**
   - **Simulador**: lee el vector de estado directamente y obtiene probabilidades exactas en una sola ejecución.
   - **«Realista»**: mide el registro de estimación miles de veces, como en un ordenador cuántico real, y estima las frecuencias.
4. **Batería de experimentos** con grafos exhaustivos, grafos clásicos, grafos aleatorios y grafos «duros» (cuadrados latinos y sistemas triples de Steiner).

## 📈 Resultados destacados

| Experimento | Resultado |
|---|---|
| Todos los grafos de **4 vértices** (2⁶ = 64) | Quedan separados en las **11** clases de isomorfismo correctas |
| Todos los grafos de **5 vértices** (2¹⁰ = 1024) | Quedan separados en las **34** clases correctas, incluido el par coespectral que el espectro **no** distingue |
| **Petersen** vs **prisma pentagonal** (10 vértices, 15 aristas, ambos 3-regulares) | Histogramas distintos, así que **no isomorfos** |
| Grafos «duros» Latin-2/3 y STS-7/9 | Simulables hasta 12 vértices |

**Coste de la simulación** (modo simulador, grafos aleatorios):

| Vértices | 3–7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|
| Tiempo | < 3 s | ~1 min | ~2,5 min | ~7 min | ~1 h 12 min | ~4 h 55 min |

Simular cada qubit adicional duplica el tamaño del vector de estado. Este crecimiento exponencial es un límite de la simulación clásica, no del circuito.

## 🗂️ Estructura del repositorio

```
tfg/
├── circuitos.py   # Oráculo, circuito QPE, ejecución y lector DIMACS
├── utils.py       # Formateo de resultados, generación de grafos, matrices de ejemplo
├── main.py        # Script de ejecución de experimentos
└── grafos/
    ├── latin/     # Grafos de cuadrados latinos (latin-n: n² vértices)
    └── sts/       # Grafos de sistemas triples de Steiner (sts-v)
```

### Funciones principales

| Función | Qué hace |
|---|---|
| `circuitos.getCircuit(matrix, puerta)` | Construye el **oráculo**: una rotación de fase controlada por cada arista |
| `circuitos.phaseAlgorithm(matrix, exact)` | Monta el circuito completo: Hadamards, potencias controladas del oráculo y QFT⁻¹ |
| `circuitos.executeCircuit(matrix, simulator, iterations)` | Ejecuta el circuito y devuelve el histograma, exacto o muestreado |
| `circuitos.readGraphFile(path)` | Lee un grafo en formato **DIMACS** (`p edge N M` / `e u v`) |
| `utils.getAllMatrices(n)` | Genera todos los grafos de *n* vértices (experimentos exhaustivos) |

## 🚀 Uso

**Requisitos:** Python 3.10 y [QSimov](https://github.com/Mowstyl/QSimov) con sus dependencias (NumPy). Sigue las instrucciones de instalación de su repositorio. El código se escribió en 2022 con la API de QSimov de entonces (`Drewom`, `QCircuit`, `QGate`).

```python
import circuitos as ct

# Desde un fichero DIMACS
m = ct.readGraphFile("grafos/latin/latin-2")
print(ct.executeCircuit(m, True, 1))      # modo simulador: probabilidades exactas

# O a mano: matriz triangular superior, fila a fila, empezando en la diagonal
ciclo4 = [[0, 1, 0, 1],
             [0, 1, 0],
                [0, 1],
                   [0]]
print(ct.executeCircuit(ciclo4, False, 2000))   # modo «realista»: 2000 medidas
```

La salida asocia cada valor *k* del registro de estimación con su porcentaje. Si dos grafos dan listas diferentes, **no son isomorfos**.

## ⚖️ Limitaciones

- **Invariante, no decisor.** Que dos histogramas coincidan no demuestra el isomorfismo.
- **Tamaño del registro de estimación.** El código calcula *t* y el ángulo θ a partir del número de vértices, no del de aristas. En grafos densos, los recuentos de aristas dan la vuelta y se solapan (por ejemplo, en K₅ el subgrafo completo, con 10 aristas, aparece en el valor 2). El histograma sigue siendo un invariante válido, pero pierde capacidad para distinguir grafos.
- **Coste de simulación exponencial.** Por encima de ~12 vértices los tiempos se vuelven prohibitivos en un ordenador personal.
- **Muestreo.** En el modo «realista», distinguir histogramas que difieren en 1/2ⁿ exige muchísimas medidas. Por eso los experimentos se hicieron en modo simulador.

## 🔭 Trabajo futuro

- Ampliar el estudio exhaustivo a grafos de 6 o más vértices.
- Comparar pares de grafos fuertemente regulares **no isomorfos con los mismos parámetros**, que es donde fallan los invariantes clásicos.
- Dimensionar el registro de estimación según el número de aristas para evitar ese solapamiento.
- Ejecutar los circuitos en hardware cuántico real.

## 📚 Referencias

- P. W. Mills et al. *Quantum invariants and the graph isomorphism problem*. Phys. Rev. A **100**, 052317 (2019).
- L. Babai. *Graph isomorphism in quasipolynomial time* (2016).
- M. A. Nielsen e I. L. Chuang. *Quantum Computation and Quantum Information*. Cambridge University Press (2000).
- H. I. de la Cruz Calvo. [QSimov](https://github.com/Mowstyl/QSimov): framework de computación cuántica.
- C. Gidney. [Quirk](https://algassert.com/quirk): simulador cuántico en el navegador.

## 👤 Autoría

**José Luis Bernáldez Morales** · Julio de 2022<br>
Tutores: Fernando Cuartero Gómez y Hernán Indíbil de la Cruz Calvo

La memoria completa **no se publica en este repositorio**.

Si usas o citas este trabajo:

```bibtex
@thesis{bernaldez2022grafos,
  author = {Bernáldez Morales, José Luis},
  title  = {Algoritmos cuánticos sobre grafos},
  type   = {Trabajo Fin de Grado},
  school = {Escuela Superior de Ingeniería Informática, Universidad de Castilla-La Mancha},
  year   = {2022},
  month  = {7}
}
```

© 2022 José Luis Bernáldez Morales. Todos los derechos reservados.
