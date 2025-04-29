#  Análisis de Figuras Geométricas: Centroide, Área y Perímetro

Este trabajo surge como parte de una solicitud práctica para procesar una imagen binarizada con figuras simples (círculo, cuadrado, triángulo) y aplicar técnicas de visión por computador que permitan identificar los contornos, calcular métricas geométricas y clasificar las figuras.

---
### 🔍 Objetivo <br>
Desarrollar habilidades en el procesamiento de imágenes usando Python y OpenCV para:

- Detectar contornos de figuras en imágenes binarizadas.
- Calcular el área, perímetro y centroide de cada figura.
- Clasificar la forma de las figuras (círculo, cuadrado, triángulo).

---
### Librerías utilizadas <br>

Este taller se desarrolla en Python usando OpenCV.

```Python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import imageio.v2 as imageio
import os
```
---
### Imagen binarizada creada desde cero <br>
Para garantizar la disponibilidad de la imagen y tener control total sobre las figuras, se genera una imagen sintética con un círculo, un cuadrado y un triángulo, todos con sombreado para simular profundidad. Se definen las características de cada figura, como resultado se obtiene: 

<img src="https://github.com/user-attachments/assets/bd3cba99-de78-4dbf-8cf9-9329f991f51b" width="310"/>

### **Contornos de las figuras y calculo del área, perímetro y centroide**
Ahora se detectan los contornos de cada figura y se resaltan de color verde. 
``` Python
# 2. Buscar contornos sobre la imagen binaria
contours, _ = cv2.findContours(binary, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```

En el siguiente bloque de código se calcula el área, perímetro y  momentos del centroide por cada figura.
```Python
# 4. Calcular métricas
for cnt in contours:
    area = cv2.contourArea(cnt)
    perimeter = cv2.arcLength(cnt, True)
    
    M = cv2.moments(cnt)
    if M['m00'] != 0:
        cx = int(M['m10'] / M['m00'])
        cy = int(M['m01'] / M['m00'])
    else:
        cx, cy = 0, 0
```
****
### **Clasificación de figuras**
Las figuras se clasifican según el número de vértices: 
```Python
# 5. Clasificación de figuras
img_final = img_metricas.copy()
for cnt in contours:
    M = cv2.moments(cnt) # Momento del centroide
    if M['m00'] != 0:
        cx = int(M['m10'] / M['m00'])
        cy = int(M['m01'] / M['m00'])
    else:
        cx, cy = 0, 0

    approx = cv2.approxPolyDP(cnt, 0.02 * cv2.arcLength(cnt, True), True)
    num_vertices = len(approx) # Número de vértices de la figura

    shape = "Desconocido"
    if num_vertices == 3:
        shape = "Triangulo"
    elif num_vertices == 4:
        # Determinar si cuadrado o rectángulo midiendo lados
        x, y, w, h = cv2.boundingRect(approx)
        aspect_ratio = float(w) / h
        shape = "Cuadrado" if 0.95 <= aspect_ratio <= 1.05 else "Rectangulo"
    elif num_vertices == 5:
        shape = "Pentagono"
    elif num_vertices == 6:
        shape = "Hexagono"
    else:
        area = cv2.contourArea(cnt)
        perimeter = cv2.arcLength(cnt, True)
        if perimeter != 0:
            circularity = 4 * np.pi * (area / (perimeter * perimeter))
            if circularity > 0.75:
                shape = "Circulo"

    cv2.putText(img_final, shape, (cx - 50, cy + 30), cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 0, 255), 1)
```
Durante la ejecución se van guardando los frames del desarrollo de la imagen, es decir identificar contornos y métricas, con lo cual se logr el siguiente **GIF**. 

<img src="https://github.com/user-attachments/assets/4936dade-88db-47ff-a5a5-c2224bfd88dc" width="610"/>

### **Aprendizajes**
 
Una de las principales dificultades fue lograr una binarización adecuada en una imagen que incluye sombras, ya que estas introducen niveles de gris que pueden dificultar la detección precisa de contornos, lo que fue un reto porque no me permitió seguir de forma ágil a la etapa de clasificación. Para resolverlo, ajusté los niveles de desenfoque y contraste al momento de generar la imagen, y experimenté con distintos umbrales hasta obtener resultados estables.

Otra dificultad fue clasificar correctamente los contornos cuando la figura no es perfecta (por ejemplo, los bordes ligeramente irregulares del triángulo debido a las sombras). Esto me obligó a usar medidas adicionales como la circularidad y a entender mejor los criterios que permiten distinguir figuras con más precisión.

---
### **Conclusiones**
 
Durante el desarrollo de esta actividad, pude afianzar mis conocimientos en el uso de OpenCV y el procesamiento de imágenes en escala de grises. El trabajo con figuras geométricas me permitió comprender de forma práctica cómo funcionan funciones como `findContours`, `moments`, y `approxPolyDP`, las cuales son fundamentales para la segmentación y análisis de formas.

En general, la práctica me ayudó a conectar conceptos teóricos con soluciones computacionales concretas y a ver cómo detalles visuales como el grosor del contorno o la iluminación influyen en el análisis automático de imágenes.





