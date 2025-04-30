# Segmentando el Mundo: Binarización y Reconocimiento de Formas

### 🔍 Objetivo 
Aplicar técnicas básicas de segmentación en imágenes mediante umbralización y detección de formas simples. El objetivo es comprender cómo identificar regiones de interés en imágenes mediante procesos de binarización y análisis morfológico.


### Librerías utilizadas <br>

```Python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

Se utilizó al chatbot Grok para desarrollar el ejercicio, se le pasó el siguiente prompt:

> Quiero que me guíes en el desarrollo de este ejercicio : Herramientas: opencv-python, numpy, matplotlib
> * Cargar una imagen en escala de grises.
> * Realizar segmentación binaria aplicando:
> * Umbral fijo (cv2.threshold).
> * Umbral adaptativo (cv2.adaptiveThreshold).
> * Detectar contornos con cv2.findContours().
> * Dibujar los contornos sobre la imagen original.
> * Calcular y visualizar:
> * Centro de masa de cada forma detectada (cv2.moments()).
> * Bounding boxes (cv2.boundingRect()).
> * Mostrar métricas básicas: número de formas detectadas, área promedio, perímetro promedio.

La salida que se obtuvo fue el código en python para desarrollar el ejercicio.

La bitácora y documentación del taller son propias.

### **Desarrollo**

1.Se carga una imagen en escala de grises para simplificar el procesamiento y enfocarse en las intensidades de los píxeles.  
````Python
image = cv2.imread('sample_image.jpg', cv2.IMREAD_GRAYSCALE)
````

<img src="https://github.com/user-attachments/assets/8b0f9486-6a40-4767-b9ab-90df034db6a8" width="300"/> <br>
 
2. Se aplicaron dos técnicas de segmentación binaria: umbral fijo y umbral adaptativo. El umbral fijo usa un valor constante (127), mientras que el adaptativo ajusta el umbral según las regiones locales de la imagen.  

````Python
# Umbral fijo
_, thresh_fixed = cv2.threshold(image, 127, 255, cv2.THRESH_BINARY)

# Umbral adaptativo
thresh_adaptive = cv2.adaptiveThreshold(image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
````
 

3. Se realiza la detección de contornos en la imagen segmentada con umbral fijo utilizando cv2.findContours. Luego, se dibujaron los contornos (en verde), los centros de masa (puntos rojos) y los bounding boxes (rectángulos azules) sobre una copia en color de la imagen original. 


````Python 
contours, _ = cv2.findContours(thresh_fixed, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
image_contours = cv2.cvtColor(image, cv2.COLOR_GRAY2BGR)
for contour in contours:
    area = cv2.contourArea(contour)
    if area > 100:
        cv2.drawContours(image_contours, [contour], -1, (0, 255, 0), 2)
        M = cv2.moments(contour)
        if M["m00"] != 0:
            cX = int(M["m10"] / M["m00"])
            cY = int(M["m01"] / M["m00"])
            cv2.circle(image_contours, (cX, cY), 5, (255, 0, 0), -1)
        x, y, w, h = cv2.boundingRect(contour)
        cv2.rectangle(image_contours, (x, y), (x + w, y + h), (0, 0, 255), 2)
````

4.Se generan las métricas del número de formas detectadas, área promedio y perímetro promedio de los contornos. Estas métricas se imprimieron en consola y los resultados visuales se guardaron en una imagen con subgráficos.  

````
Número de formas detectadas: 8
Área promedio: 726.94 píxeles
Perímetro promedio: 314.29 píxeles
````

En la imagen se observa cómo los contornos resaltan las formas detectadas, los centros de masa indican el punto central de cada forma, y los bounding boxes encierran las regiones ocupadas por las formas. 


<img src="https://github.com/user-attachments/assets/9016f76b-f2ce-4fa8-b2bd-175ac69b09fa" width="650"/> <br>


### Aprendizajes

En esta práctica entendí cómo funciona la segmentación binaria, comparando el umbral fijo, que usa un valor global, con el umbral adaptativo, que se ajusta a variaciones locales como su nombre lo indica. Aprendí a detectar contornos con cv2.findContours y a calcular propiedades como área, perímetro, centros de masa y bounding boxes. 

### Conclusiones

Comprendí que el procesamiento de imágenes convierte matrices en información útil. La segmentación binaria aísla objetos, y la detección de contornos permite analizar formas con precisión. Calcular métricas como área y perímetro es clave para aplicaciones como reconocimiento de objetos. Esta práctica mostró cómo OpenCV y NumPy facilitan transformar datos en resultados visuales y cuantitativos. Resulta interesante poder segmentar la información de la imagen para poder detectar otras características o componentes.

