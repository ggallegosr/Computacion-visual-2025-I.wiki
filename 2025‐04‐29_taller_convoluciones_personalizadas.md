# Taller - Filtro Visual: Convoluciones Personalizadas

### 🔍 Objetivo 

Diseñar e implementar filtros personalizados en imágenes para modificar bordes, difuminar o realzar detalles. Este taller busca profundizar en el concepto de convolución y su impacto visual en el procesamiento de imágenes.

### Librerías  <br>
```Python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact, IntSlider, VBox # Seccion interactiva
import imageio
from PIL import Image
```

> Se utilizó IA (ChatGPT) para desarrollar el código, se le pasó el siguiente prompt : _Quiero que me guies en esta práctica, quiero un code comentado y limpio para lograr entender como funciona:_  , los comentarios de la bitácora son propios y documentan el funcionamiento del code.

###  **Desarrollo**

El desarrollo de este taller se dividió en dos fases principales: **implementación manual de convoluciones** y **creación de una interfaz gráfica interactiva** para manipular kernels.

### Etapa 1: Implementación manual de Convoluciones

- Se cargó una imagen en escala de grises mediante OpenCV (`cv2.imread`) para asegurar que los filtros se apliquen sobre una matriz bidimensional. <br>
![mariposaBinarizada](https://github.com/user-attachments/assets/3d1c4e6a-e5ad-433a-8705-f7f910585b15) <br>

La siguiente función aplica una operación de convolución sobre una imagen en escala de grises, usando un kernel personalizado. Una convolución es una operación matemática, que permite aplicar a la imagen  filtros como desenfoque, detección de bordes, enfoque, etc.

- Se realiza pasando una pequeña matriz (kernel o filtro) sobre cada píxel de la imagen, multiplicando la región local por el kernel y sumando los resultados.


````Python
def aplicar_convolucion_manual(img, kernel):
    """
    Aplica un filtro definido por un kernel a una imagen en escala de grises.
    
    Parámetros:
    - img: imagen de entrada (en escala de grises).
    - kernel: matriz que define el filtro (2D numpy array).

    Retorna:
    - Imagen filtrada por convolución.
    """
    h, w = img.shape
    kh, kw = kernel.shape
    pad_h, pad_w = kh // 2, kw // 2

    # Añadir bordes para evitar pérdida de información en los extremos
    img_padded = cv2.copyMakeBorder(img, pad_h, pad_h, pad_w, pad_w, cv2.BORDER_REPLICATE)

    # Crear imagen de salida vacía
    output = np.zeros_like(img)

    # Aplicar convolución pixel por pixel
    for i in range(h):
        for j in range(w):
            region = img_padded[i:i+kh, j:j+kw]
            output[i, j] = np.clip(np.sum(region * kernel), 0, 255)

    return output

````
Se utilizan 3 tipos de kernel (sharpen, blur y sobel horizontal):
````Python
# Filtro de enfoque (sharpen)
sharpen_kernel = np.array([
    [0, -1,  0],
    [-1, 5, -1],
    [0, -1,  0]
])

# Filtro de suavizado (blur)
blur_kernel = np.ones((3, 3), dtype=np.float32) / 9.0

# Filtro de detección de bordes (Sobel horizontal)
sobel_x = np.array([
    [-1, 0, 1],
    [-2, 0, 2],
    [-1, 0, 1]
])
````
Luego se procede a aplicar la convolución por cada filtro (kernel) a la imagen y a la vez se aplican los filtros de openCV para posteriormente realizar la comparativa.

<img src="https://github.com/user-attachments/assets/de912c0a-b59c-4e22-9753-cd138e00975c" width="580"/> <br>

**Cambios entre filtros** <br>
<img src="https://github.com/user-attachments/assets/1147c94f-cf49-4b56-acf5-33c7b7c4a274" width="350"/>


---
### Etapa 2 : Interfaz 

- Se genera una función para aplicar un kernel personalizado, la cual se podrá usar de forma interactiva mediante sliders `cv2.createTrackbar` para probar diferentes valores del kernel.

````Python
def aplicar_kernel(k00, k01, k02, k10, k11, k12, k20, k21, k22, divisor):
    kernel = np.array([
        [k00, k01, k02],
        [k10, k11, k12],
        [k20, k21, k22]
    ], dtype=np.float32)
    
    if divisor == 0:
        divisor = 1
    kernel /= divisor

    resultado = cv2.filter2D(img, -1, kernel)

    plt.figure(figsize=(10, 4))
    plt.subplot(1, 2, 1)
    plt.imshow(img, cmap='gray')
    plt.title("Original")
    plt.axis("off")
    
    plt.subplot(1, 2, 2)
    plt.imshow(resultado, cmap='gray')
    plt.title("Filtrada")
    plt.axis("off")
    plt.show()

# Sliders para cada valor del kernel + divisor
sliders = [
    IntSlider(min=-10, max=10, value=0, description=f'K{i}') for i in range(9)
] + [IntSlider(min=1, max=20, value=1, description='Div')]

# Mostrar interfaz interactiva
interact(
    aplicar_kernel,
    k00=sliders[0], k01=sliders[1], k02=sliders[2],
    k10=sliders[3], k11=sliders[4], k12=sliders[5],
    k20=sliders[6], k21=sliders[7], k22=sliders[8],
    divisor=sliders[9]
);
````
Se observa que se pueden cambiar los valores y con ello evidenciar la comparativa con la imagen original, el slider div se encarga de mofificar el tono de la imagen y es conveniente para que la imagen lo este tan brillante u oscura. <br>

<img src="https://github.com/user-attachments/assets/2701491d-8dd8-4162-8fd3-0b6d3fdaaf82" width="580"/>


### Aprendizajes
- Compresión de como funciona una convolución aplicando un kernel manualmente sobre cada píxel. (arrastre de la matriz)
- Se observo como la matriz de los kernels (blur, sharpen, edge) alteran visualmente una imagen.
- Se resalta la importancia del padding para evitar pérdida de bordes.


### Conclusiones
Con este ejercicio se logra entender en profundidad cómo se aplican los filtros en el procesamiento digital de imágenes, destacando el rol fundamental que tiene la convolución en tareas como suavizado, realce de bordes o detección de esquinas. La implementación manual permite visualizar cómo se procesan los píxeles uno a uno, y cómo el diseño del kernel afecta directamente el resultado. Además, integrar una interfaz interactiva potenció la exploración práctica, facilitando la comprensión del efecto de cada parámetro sobre la imagen.

