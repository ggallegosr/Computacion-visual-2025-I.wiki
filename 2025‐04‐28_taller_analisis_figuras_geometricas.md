# Análisis de Figuras Geométricas: Centroide, Área y Perímetro
Detectar formas simples (círculos, cuadrados, triángulos) en imágenes binarizadas y calcular propiedades geométricas como área, perímetro y centroide.

### 🔍 Objetivo : <br> 

#### El objetivo es desarrollar habilidades para extraer métricas relevantes de contornos detectados en imágenes procesadas.
---
### Librerías utilizadas <br>

Este taller se desarrolla en Python usando OpenCV.

```Python
import cv2 
import numpy as np
import matplotlib.pyplot as plt
```
---
### Imagen binarizada <br>
Se lee la imagen que se sube al colab mediante  `img = cv2.imread('mariposaBinarizada.jpg', cv2.IMREAD_GRAYSCALE)` y se muestra imagen. <br> 
![mariposaBinarizada](https://github.com/user-attachments/assets/d486f153-17f0-48be-a0e5-b6a7cbb0cce6)

Ahora se detectan los contornos de la imagen. 
``` Python
contours, _ = cv2.findContours(img, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```

En el siguiente bloque de código se calcula el área, perímetro y  momentos del centroide de la imagen anterior.
```Python
for cnt in contours:
    area = cv2.contourArea(cnt)     # Área
    
    perimeter = cv2.arcLength(cnt, True)  # Perímetro
    
    M = cv2.moments(cnt)     # Centroide
    if M['m00'] != 0:
        cx = int(M['m10'] / M['m00'])
        cy = int(M['m01'] / M['m00'])
    else:
        cx, cy = 0, 0
```
****
<img src="https://github.com/user-attachments/assets/6b9906e4-af60-4ef3-8fbd-980371ec616b" width="200"/>





