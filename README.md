# 🗺️ Problema del Viajante de Comercio (TSP)

**Comparación entre Programación Lineal Entera y un Algoritmo Genético optimizado, implementado en Julia.**

---

## Descripción

El **Problema del Viajante de Comercio** (*Travelling Salesman Problem*, TSP) es uno de los problemas más estudiados en Optimización Combinatoria. Dado un conjunto de ciudades y las distancias entre cada par, el objetivo es encontrar el recorrido (*tour*) de menor coste que visite todas las ciudades exactamente una vez y regrese al punto de partida.

En este proyecto se resuelve una instancia de **50 ciudades** generadas aleatoriamente mediante dos enfoques distintos, comparando calidad de la solución y tiempo de cómputo:

| Método | Enfoque | Solución |
|--------|---------|----------|
| **PLE (MTZ)** | Modelo exacto de Programación Lineal Entera con restricciones de Miller–Tucker–Zemlin | Óptima (si el solver converge) |
| **Algoritmo Genético** | Metaheurística poblacional con operadores avanzados | Aproximada (muy cercana al óptimo) |

---

## Resultados

### Tour óptimo — Programación Lineal Entera (MTZ)

<p align="center">
  <img src="images/tour_mtz.png" alt="Tour obtenido con PLE (MTZ)" width="600"/>
</p>

### Tour aproximado — Algoritmo Genético

<p align="center">
  <img src="images/tour_ga.png" alt="Tour obtenido con Algoritmo Genético" width="600"/>
</p>

### Comparativa de rendimiento

| Métrica | PLE (MTZ + GLPK) | Algoritmo Genético |
|---------|------------------:|-----------------:|
| **Coste del tour** | *óptimo* | *≈ óptimo* |
| **Tiempo de ejecución** | ~60 s (límite del solver) | < 5 s |
| **Tipo de solución** | Exacta | Aproximada |

> **Nota:** los valores concretos dependen del hardware. Ejecuta el script para obtener tus propios resultados.

---

## Modelo matemático (PLE)

Se define sobre el grafo completo $G = (V, E)$ con $V = \{1, \dots, 50\}$ ciudades y costes $C_{ij}$.

**Variables de decisión:**

$$X_{ij} = \begin{cases} 1 & \text{si el arco } (i,j) \text{ forma parte del tour} \\ 0 & \text{en otro caso} \end{cases}$$

$$U_i = \text{orden de visita de la ciudad } i \text{ en el tour}$$

**Función objetivo:**

$$\min \sum_{i=1}^{N} \sum_{\substack{j=1 \\ j \neq i}}^{N} C_{ij} \cdot X_{ij}$$

**Restricciones:**

$$\sum_{\substack{j=1 \\ j \neq i}}^{N} X_{ij} = 1, \quad \forall\, i \quad \text{(sale exactamente un arco de cada ciudad)}$$

$$\sum_{\substack{i=1 \\ i \neq j}}^{N} X_{ij} = 1, \quad \forall\, j \quad \text{(llega exactamente un arco a cada ciudad)}$$

$$U_j \geq U_i + X_{ij} - (N-2)(1 - X_{ij}) + (N-3)X_{ji}, \quad \forall\, i,j \neq 1 \quad \text{(MTZ, eliminación de subtours)}$$

---

## Algoritmo Genético — Detalles

El GA implementado incorpora varias mejoras sobre un esquema básico:

1. **Población inicial híbrida:** combina tours generados con la heurística del *vecino más cercano* (Nearest Neighbor) y permutaciones aleatorias, proporcionando diversidad con una base de calidad.

2. **Selección por torneo** (tamaño 5): equilibra presión selectiva y diversidad.

3. **Order Crossover (OX):** operador de cruce específico para permutaciones que preserva el orden relativo de los genes del segundo padre. Usa un `Set` para verificación O(1).

4. **Mutación por inversión (*reversal*):** invierte un segmento aleatorio del tour. Más potente que un simple *swap*, ya que puede deshacer cruces de aristas en una sola operación.

5. **Elitismo** (10% de la población): los mejores individuos pasan directamente a la siguiente generación, garantizando convergencia monótona.

6. **Búsqueda local 2-opt:** se aplica periódicamente (cada 50 generaciones) al mejor individuo. Prueba inversiones de segmentos de forma sistemática y acepta las que reducen el coste.

---

## Estructura del proyecto

```
TSP-Julia/
├── tsp_solver.jl        # Script principal
├── images/
│   ├── tour_mtz.png     # Grafo del tour (solución exacta)
│   └── tour_ga.png      # Grafo del tour (algoritmo genético)
└── README.md
```

---

## Requisitos

- **Julia** ≥ 1.9
- Paquetes Julia (se instalan desde el script si es necesario):

```
JuMP, GLPK, Graphs, LightGraphs, LightGraphsFlows,
GraphPlot, Compose, Cairo, Colors, Printf, Random
```

---

## Ejecución

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/TSP-Julia.git
cd TSP-Julia

# Ejecutar el script
julia tsp_solver.jl
```

Las imágenes se guardan automáticamente en la carpeta `images/`.

---

## Tecnologías utilizadas

- **Julia** — lenguaje de alto rendimiento para cálculo científico
- **JuMP** — framework de modelado para optimización matemática
- **GLPK** — solver de programación lineal y entera (open source)
- **GraphPlot + Compose + Cairo** — visualización de grafos y exportación a PNG

---

## Autor

*Tu nombre* — [GitHub](https://github.com/tu-usuario) · [LinkedIn](https://linkedin.com/in/tu-perfil)

---

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
