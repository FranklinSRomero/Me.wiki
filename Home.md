Welcome to the Me wiki!
# Centro De Reciclaje

> [!summary] 
> Un centro de reciclaje industrial utiliza dos chatarras de aluminio, A y B, para producir una aleación especial. La chatarra A contiene 6% de aluminio, 3% de silicio, y 4% de carbón; y la chatarra B contiene 3% de aluminio, 6% de silicio, y 3% de carbón. Los costos por tonelada de las chatarras A y B son de $100 y $80, respectivamente.
> Las especificaciones de la aleación especial requieren que:
> (1) el contenido de aluminio debe ser mínimo de 3% y máximo de 6%;
> (2) el contenido de silicio debe ser de entre 3 y 5%, y
> (3) el contenido de carbón debe ser de entre 3 y 7%.
> Determine la mezcla óptima de las chatarras que deben usarse para producir 1000 toneladas de la aleación.: 


### Paso 1: Graficar la Ecuación De la Suma De Las Chatarras
Para resolver este problema, comenzamos graficando la línea que representa todas las combinaciones posibles de las chatarras A y B que suman 1000 toneladas, es decir, el segmento de recta que une los puntos \[1000, 0\] y \[0, 1000\]. 

Esta ecuación es: \[g(x) = 1000 - x \]

```plotly
data:
  - x: [0, 1000]
    y: [1000, 0]
    type: scatter
    mode: lines
    name: "1000 toneladas de aleacion fabricadas"

layout:
  title: "caso base"
  xaxis:
    title: "Toneladas de Chatarra A"
  yaxis:
    title: "Toneladas de Chatarra B"
  showlegend: true
```

### Paso 2: Restricción De Aluminio

Podemos omitir la restricción del aluminio porque, para cualquier combinación de chatarras A y B, el porcentaje de aluminio siempre estará dentro del rango aceptado (entre 3% y 6%).
### Paso 3: Restricciones De Silicio

Ahora, graficamos las líneas que representan la región máxima y mínima del contenido de silicio permitido. La fórmula general para cualquier elemento es:

$$\%A_{elemento}*\frac{X}{1000}  + \%B_{elemento}*\frac{Y}{1000} = V_{maximo} || V_{minimo}$$
Donde $X$ representa las toneladas de la chatarra A y $Y$ las toneladas de la chatarra B
y el elemento de este caso sería el $silicio$

y se grafica esa función transformándola a su equivalente de un solo parámetro y evaluando la función en los puntos $X=0$ y $X=1000$ 

```plotly
data:
  - x: [0, 1000]
    y: [1000, 0]
    type: scatter
    mode: lines
    name: "g(x) = 1000 - x"

  - x: [0, 1000]
    y: [500, 0]
    type: scatter
    mode: lines
    name: "Restricción 1: Silicio mínimo"

  - x: [0, 1000]
    y: [833.33, 333.33]
    type: scatter
    mode: lines
    name: "Restricción 5: Silicio máximo"

layout:
  title: "Restricciones: g(x), Silicio Mínimo y Máximo"
  xaxis:
    title: "Toneladas de Chatarra A"
  yaxis:
    title: "Toneladas de Chatarra B"
  showlegend: true

```

### Paso 4: Restricciones De Carbono

Ahora, aplicamos lo mismo para la restricción de carbono, usando los límites establecidos de entre 3% y 7%:

```plotly
data:
  - x: [0, 1000]
    y: [500, 0]
    type: scatter
    mode: lines
    name: "Restricción 1: Silicio mínimo"

  - x: [0, 1000]
    y: [1000, 0]
    type: scatter
    mode: lines
    name: "g(x) = 1000 - x"

  - x: [0, 1000]
    y: [2333.33, 1000]
    type: scatter
    mode: lines
    name: "Restricción 3: Carbón máximo"

  - x: [0, 1000]
    y: [1000, -333.33]
    type: scatter
    mode: lines
    name: "Restricción 4: Carbón mínimo"

  - x: [0, 1000]
    y: [833.33, 333.33]
    type: scatter
    mode: lines
    name: "Restricción 5: Silicio máximo"

layout:
  title: "Restricciones en la Mezcla de Chatarra"
  xaxis:
    title: "Toneladas de Chatarra A"
  yaxis:
    title: "Toneladas de Chatarra B"
  showlegend: true

```

### Paso 5: Solución Gráfica Y Optimización De Costos

Al observar el gráfico, vemos que nuestras posibles soluciones se encuentran entre el punto de corte de la restricción de **silicio máximo** con la función base $g(x)$ (denotada como $\omega$) hasta el punto \[1000,0\].

Debido a que la chatarra B es más barata por $\$20$ dólares por tonelada en comparación con la chatarra A, la mejor solución será la que minimice el uso de chatarra A y maximice el uso de chatarra B. En otras palabras, queremos encontrar el punto que maximice el uso de B, lo cual corresponde al punto de corte $\omega$.

### Solución Final:
El punto óptimo para la mezcla de chatarras ocurre en el punto de intersección de la restricción de **silicio máximo** con la recta (g(x) = 1000 - x), lo cual nos da: 
- $(X_A = 666.67 \text{ toneladas de chatarra A})$
- $(X_B = 333.33 \text{ toneladas de chatarra B})$
Esta combinación minimiza el costo total, asegurando que la mezcla cumpla con todas las especificaciones. 
El costo total será: 
$$\text{Costo total} = 100 \times 666.67 + 80 \times 333.33 = 66667 + 26666.4 = 93333.4 \text{ dólares}$$
Por lo tanto, el costo total para producir las 1000 toneladas de la aleación será de **$93,333.4 dólares**.


-----
# ChemLabs

> [!summary] 
> ChemLabs utiliza las materias primas I y II para producir dos soluciones de limpieza doméstica, A y B. Las disponibilidades diarias de las materias primas I y II son de 150 y 145 unidades, respectivamente. Una unidad de solución A consume 0.5 unidades de la materia prima I, y 0.6 unidades de la materia prima II, mientras que una unidad de la solución B consume 0.5 unidades de la materia prima I, y 0.4 unidades de la materia prima II. Las utilidades por unidad de las soluciones A y B son de $8 y $10, respectivamente. La demanda diaria de la solución A es de entre 30 y 150 unidades, y la de la solución B va de 40 a 200 unidades.
>
> Determine las cantidades de producción óptimas de A y B.

### Paso 1: Definición De Las Variables Y Restricciones

Sea:
- $x_A$ : cantidad de la solución A producida
- $x_B$: cantidad de la solución B producida

**Restricciones de materias primas:**

1. Para la materia prima I:

$$0.5x_A + 0.5x_B \leq 150$$

2. Para la materia prima II:

$$0.6x_A + 0.4x_B \leq 145$$
**Demandas de las soluciones:**

1. Demanda de la solución A:
$$30 \leq x_A \leq 150$$
2. Demanda de la solución B:
$$40 \leq x_B \leq 200$$
### Paso 2: Función Objetivo

Queremos maximizar la utilidad total. Las utilidades por unidad de A y B son $8 y $10, respectivamente. Por lo tanto, la función objetivo es:

$$\text{Maximizar} \ Z = 8x_A + 10x_B$$
### Paso 3: Graficar Las Restricciones

A continuación, graficamos las restricciones de la disponibilidad de las materias primas y las demandas de los productos A y B:

```plotly
data:
  - x: [30, 150]
    y: [40, 40]
    type: scatter
    mode: lines
    name: "Demanda mínima B"

  - x: [30, 150]
    y: [200, 200]
    type: scatter
    mode: lines
    name: "Demanda máxima B"

  - x: [30, 150]
    y: [80, 0]
    type: scatter
    mode: lines
    name: "Materia Prima I"

  - x: [30, 150]
    y: [145, 0]
    type: scatter
    mode: lines
    name: "Materia Prima II"

layout:
  title: "Restricciones en la Producción de A y B"
  xaxis:
    title: "Unidades de Solución A"
  yaxis:
    title: "Unidades de Solución B"
  showlegend: true
  ```

### Paso 4: Solución Gráfica

Observando el gráfico, las posibles combinaciones de producción de A y B que cumplen con todas las restricciones están delimitadas por las intersecciones de las líneas. Para encontrar el punto óptimo, evaluamos la función objetivo en los vértices del área factible. Los vértices son:

- $x_A = 30, x_B = 200$
- $x_A = 150, x_B = 80$
- $x_A = 150, x_B = 0$

Sustituyendo los valores en la función objetivo $Z = 8x_A + 10x_B$ :

1. Para $x_A = 30, x_B = 200$:
$Z = 8(30) + 10(200) = 240 + 2000 = 2240$

2. Para $x_A = 150, x_B = 80$:
$Z = 8(150) + 10(80) = 1200 + 800 = 2000$

3. Para $x_A = 150, x_B = 0$:
$Z = 8(150) + 10(0) = 1200$


### Paso 5: Solución Final

El valor máximo de $Z$ se alcanza en el vértice $x_A = 30, x_B = 200$, donde $Z = 2240$. Esto indica que la solución óptima es producir:

- $30$ unidades de la solución A
- $200$ unidades de la solución B

El beneficio máximo que ChemLabs puede obtener es de **$2240**.
