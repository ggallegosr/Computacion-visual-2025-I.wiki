# Rasterización desde Cero: Dibujando con Algoritmos Clásicos
Comprender e implementar los **algoritmos clásicos de rasterización** para líneas, círculos y triángulos, entendiendo cómo se construyen imágenes píxel a píxel en una pantalla.

### **¿Qué es la rasterización?** 
La rasterización es el proceso por el que se convierte un primitivo en una imagen bidimensional. Cada punto de esta imagen contiene información como datos de color, profundidad y textura. Un punto y su información asociada se denominan fragmento.[1]

### 🔍 Objetivo : <br> 
El objetivo es desarrollar una base sólida sobre cómo se generan primitivas gráficas sin usar librerías de alto nivel.

### Librerías utilizadas

```Python
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image, ImageDraw

```
###  Dibujar una línea con el algoritmo de Bresenham <br>

Este algoritmo optimiza el dibujo de líneas en una cuadrícula de píxeles usando solo sumas, restas y comparaciones. Calcula el error de forma incremental para decidir en cada paso si movernos en la dirección x o y, logrando una línea eficiente y de alta calidad sin operaciones de punto flotante.

```Python
def bresenham(x0, y0, x1, y1):
    dx = abs(x1 - x0)
    dy = abs(y1 - y0)
    sx = 1 if x0 < x1 else -1
    sy = 1 if y0 < y1 else -1
    err = dx - dy

    while True:
        pixels[x0, y0] = (255, 0, 0)
        if x0 == x1 and y0 == y1:
            break
        e2 = 2 * err
        if e2 > -dy:
            err -= dy
            x0 += sx
        if e2 < dx:
            err += dx
            y0 += sy

bresenham(20, 20, 180, 120)
```
**Resultado - linea.png**<br>
![linea](https://github.com/user-attachments/assets/85b8295d-795f-4efc-a55e-e55b13cdd799)

---

### Dibujar un círculo con el algoritmo de punto medio <br>
Basado en la simetría de los círculos, este algoritmo decide si el siguiente píxel está dentro o fuera del círculo usando una función de decisión. Solo usa sumas y restas para determinar los puntos, replicándolos en los ocho octantes del círculo para eficiencia.

```Python
def midpoint_circle(x0, y0, radius):
    x = radius
    y = 0
    p = 1 - radius

    while x >= y:
        for dx, dy in [(x, y), (y, x), (-x, y), (-y, x), (-x, -y), (-y, -x), (x, -y), (y, -x)]:
            if 0 <= x0 + dx < width and 0 <= y0 + dy < height:
                pixels[x0 + dx, y0 + dy] = (0, 0, 255)
        y += 1
        if p <= 0:
            p = p + 2*y + 1
        else:
            x -= 1
            p = p + 2*y - 2*x + 1

midpoint_circle(100, 100, 40)
```
**Resultado - circulo.png**<br>
![circulo](https://github.com/user-attachments/assets/882cdd24-70db-4582-80a6-d304055a2248)

---
### Rellenar un triángulo (simple rasterización por scanline) <br>
Se implementa un método de barrido por líneas horizontales `scanlines` que rellena los píxeles entre los bordes interpolados del triángulo. Primero se ordenan los vértices por coordenada y, mediante interpolación lineal, se dibuja cada línea del triángulo desde el borde izquierdo al derecho.

```Python
def fill_triangle(p1, p2, p3):
    # ordenar por y
    pts = sorted([p1, p2, p3], key=lambda p: p[1])
    (x1, y1), (x2, y2), (x3, y3) = pts

    def interpolate(y0, y1, x0, x1):
        if y1 - y0 == 0: return []
        return [int(x0 + (x1 - x0) * (y - y0) / (y1 - y0)) for y in range(y0, y1)]

    x12 = interpolate(y1, y2, x1, x2)
    x23 = interpolate(y2, y3, x2, x3)
    x13 = interpolate(y1, y3, x1, x3)

    x_left = x12 + x23
    for y, xl, xr in zip(range(y1, y3), x13, x_left):
        for x in range(min(xl, xr), max(xl, xr)):
            if 0 <= x < width and 0 <= y < height:
                pixels[x, y] = (0, 255, 0)

fill_triangle((30, 50), (100, 150), (160, 60))
```
**Resultado - triangulo.png**<br>
![triangulo](https://github.com/user-attachments/assets/adc2c7a8-4e3a-4269-bdd7-0a77f582566b)

---
### Análisis <br>
Cada algoritmo de rasterización presenta ventajas y limitaciones dependiendo de la figura que se desea dibujar, en el mismo orden que se comentan los algoritmos se destaca sus ventajas:

* Velocidad:
El algoritmo de Bresenham es extremadamente rápido para líneas porque solo utiliza operaciones enteras (sumas y restas), evitando cálculos de punto flotante. Es ideal para hardware limitado o gráficos en tiempo real.

* Precisión:
El algoritmo de punto medio para círculos logra una alta precisión al aprovechar la simetría de la figura. Sin embargo, puede tener ligeros errores de redondeo en radios grandes si no se maneja adecuadamente.

* Complejidad:
El rellenado de triángulos por scanline es más complejo porque involucra ordenar vértices e interpolar valores, pero es un método eficiente y escalable, especialmente como base para renderizados más avanzados en gráficos 3D.

---
### Aprendizaje <br>

#### Implementar estos algoritmos desde cero permite comprender cómo los gráficos se forman a partir de decisiones muy simples a nivel de píxel, pero también muestra que optimizaciones como evitar flotantes o aprovechar la simetría son fundamentales para lograr rendimiento y calidad en los sistemas gráficos.
---
## Referencias
1.Stevewhims. (s. f.). Rasterizar - Win32 apps. Microsoft Learn. https://learn.microsoft.com/es-es/windows/win32/opengl/rasterizing 
