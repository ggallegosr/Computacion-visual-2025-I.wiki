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

1. Se carga la imagen.<br>
<img src="https://github.com/user-attachments/assets/e4497e1e-5012-4ddd-be64-8d5997da24f1" width="350"/> <br>

2. Se separan los canales RGB y se convierten a HSV (Hue, Saturation, Value), con esto se obtiene la bifurcación de los canales.

````Python
# Separar canales RGB
r, g, b = cv2.split(img)

# Convertir a HSV
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
h, s, v = cv2.split(img_hsv)
````
<img src="https://github.com/user-attachments/assets/e182176c-029c-4131-a76a-038bb093ce29" width="650"/> <br>

3. Ahora se modifica la imagen, primero se delimita una región y se le cambia el color a esa zona por el color verde. Además se sustituye una región de la imagen por otra parte.

````Python
# Cambiar el color de un área rectangular:
# Definir las coordenadas de la región
x1, y1 = 100, 100
x2, y2 = 200, 200

region = img[y1:y2, x1:x2].copy()

# Cambiar color a 
img[y1:y2, x1:x2] = [0, 255, 183]  # amarillo

# Sustituir una región por otra parte de la imagen:
# Copiar una región de la imagen y pegarla en otra posición

img[y1+200:y2+200, x1-300:x2-300] = region
````
En la imagen se observa como se cambio una zona por color verde en la parte izquierda y en la parte derecha se tomo una región superior, en este caso del cielo y se reemplazó por otra zona más abajo en ese mismo lado.<br>

<img src="https://github.com/user-attachments/assets/bea6032c-4fbe-4440-8016-bacb85628a89" width="450"/> <br>

4. Se calcula y se visualiza el histograma de intensidades, esta gráfica es una herramienta fundamental en el procesamiento de imágenes que permite analizar la distribución de intensidades de los píxeles.

<img src="https://github.com/user-attachments/assets/3931e628-f971-45a9-93c2-0af192abdd2a" width="450"/> <br>

5. Como última modificación se realiza el ajuste manual del brillo y contraste.

````Python
alpha = 1.2  # Contraste
beta = 20    # Brillo
img_adjusted = cv2.convertScaleAbs(img, alpha=alpha, beta=beta)
````

<img src="https://github.com/user-attachments/assets/704937a8-72ed-4169-81b2-b358e5555932" width="450"/> <br>

### Aprendizajes
Los aprendizajes a destacar de esta práctica son los siguientes:

-Se logra entender la estructura matricial basada en los canales BGR (o RGB) y HSV.

- Manipular regiones específicas de una imagen utilizando técnicas de slicing de matrices y a la vez poder modificar áreas seleccionadas.

- Visualizar y analizar el histograma de intensidades, entendiendo cómo se distribuyen los niveles de gris en una imagen y cómo esa distribución se relaciona con el contraste o la luminosidad general.

### Conclusiones

Esta práctica permitió comprender que las imágenes digitales no son más que matrices numéricas manipulables desde el código, y que técnicas simples como el acceso a canales o el slicing pueden tener aplicaciones visuales muy potentes. El análisis del histograma aportó una visión cuantitativa útil para interpretar características visuales como el brillo o el contraste. 