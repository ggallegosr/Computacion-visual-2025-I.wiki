# Taller - De Pixels a Coordenadas: Explorando la Imagen como Matriz

### 🔍 Objetivo : <br>
Explorar transformaciones fundamentales de imágenes como inversión, cambio de color, umbralización, rotación, escalado y traducción. Este taller tiene como objetivo fortalecer el entendimiento de las operaciones básicas de manipulación de imágenes mediante OpenCV y NumPy.

###  Librerías Utilizadas
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

> El desarrollo del código fue asistido con IA (ChatGPT), solicitando guías con comentarios claros para facilitar la comprensión. La bitácora y documentación del taller son propias.

### **Desarrollo**

El taller se dividió en múltiples operaciones de procesamiento sobre una imagen de entrada, con el fin de observar visualmente los efectos de cada transformación.

1. Se carga la imagen
2. Se separan los canales RGB y se convierten a HSV (Hue, Saturation, Value), con esto se obtiene la bifurcación de los canales.

````Python
# Separar canales RGB
r, g, b = cv2.split(img)

# Convertir a HSV
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
h, s, v = cv2.split(img_hsv)
````
<img src="https://github.com/user-attachments/assets/e182176c-029c-4131-a76a-038bb093ce29" width="650"/> <br>
