# Segmentación Semántica Multimodal: Qué hay en la Imagen
### 🔍 Objetivo
Aplicar segmentación semántica para identificar y extraer regiones específicas dentro de una imagen, como una jirafa, usando el modelo avanzado SAM (Segment Anything Model). El objetivo es generar máscaras de segmentación, visualizarlas con contornos, y crear un GIF animado para analizar y presentar los resultados.

### Librerías utilizadas
````Python
import os
import cv2
import numpy as np
import matplotlib.pyplot as plt
from segment_anything import SamPredictor, sam_model_registry
import imageio
from PIL import Image
import torch
````
> Se utilizó el chatbot Grok para desarrollar el ejercicio, con el siguiente prompt:

> Tengo otro taller [...] el cual se trata sobre Taller - Segmentación Semántica Multimodal: Qué hay en la Imagen. [...] >Aplicar segmentación semántica para identificar y extraer regiones específicas dentro de una imagen, como personas, árboles o vehículos. Se utilizarán modelos avanzados como SAM (Segment Anything Model) o DeepLab [...]. Este es el código que tengo pero me sale este error: [FileNotFoundError para sam_vit_h.pth]. [...] Estructura este código y genera un GIF [código con directorios y GIF].

> La salida obtenida fue un código corregido en Python que resuelve los errores, organiza los resultados en directorios, y genera máscaras, contornos, y un GIF animado. La bitácora y documentación del taller son propias.

### **Desarrollo**

**Configuración del entorno y directorios**

Se crearon directorios para organizar la imagen de entrada (jirafa.png), las máscaras generadas, y los resultados visuales, asegurando una estructura clara para la entrega.  

````Python
base_dir = "2025-04-29_taller_segmentacion_semantica_sam_deeplab"
os.makedirs(f"{base_dir}/imagenes_entrada", exist_ok=True)
os.makedirs(f"{base_dir}/mascaras_salida", exist_ok=True)
os.makedirs(f"{base_dir}/resultados", exist_ok=True)
````

**Carga de la imagen y el modelo SAMS**

Se debe cargar la imagen y se pasa a formato RGB y el modelo SAM con el checkpoint `sam_vit_h_4b8939.pth`. Se debe verificar la disponibilidad de GPU, con fallback a CPU para compatibilidad.  

````Python
image_path = f"{base_dir}/imagenes_entrada/jirafa.png"
image = cv2.imread(image_path)
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
checkpoint_path = "sam_vit_h_4b8939.pth"
sam = sam_model_registry["vit_h"](checkpoint=checkpoint_path)
if torch.cuda.is_available():
    sam = sam.to("cuda")
predictor = SamPredictor(sam)
predictor.set_image(image)
````
<img src="https://github.com/user-attachments/assets/80bc2f22-f42f-42f4-83bf-f18715e5ad5d" width="400"/> <br>

**Generación de máscaras con prompt**

Se definió un punto de prompt ([300, 300]) para segmentar una región específica. SAM genera múltiples máscaras candidatas, cada una con un puntaje de confianza. 
````Python 
input_point = np.array([[300, 300]])
input_label = np.array([1])
masks, scores, _ = predictor.predict(
    point_coords=input_point,
    point_labels=input_label,
    multimask_output=True
)
````

**Visualización y guardado de máscaras**

Se dibujan los contornos (rojo, verde, azul) para cada máscara sobre la imagen original, usando `cv2.findContours`. Las máscaras binarias se guardaron en mascaras_salida/mask_{i}.png, y las visualizaciones con contornos en resultados/mask_colored_{i}.png. 

````Python 
colors = ['red', 'green', 'blue']
def draw_mask_contours(image, mask, ax, color='red'):
    contours, _ = cv2.findContours(mask.astype(np.uint8), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    for contour in contours:
        contour = contour.squeeze()
        if contour.ndim == 1:
            continue
        ax.plot(contour[:, 0], contour[:, 1], color=color, linewidth=2)

for i, (mask, score) in enumerate(zip(masks, scores)):
    mask_binary = mask.astype(np.uint8) * 255
    mask_pil = Image.fromarray(mask_binary)
    mask_pil.save(f"{base_dir}/mascaras_salida/mask_{i}.png")
    plt.figure(figsize=(10, 10))
    plt.imshow(image)
    draw_mask_contours(image, mask, plt.gca(), color=colors[i % len(colors)])
    plt.title(f"Máscara {i} (Score: {score:.3f})")
    plt.axis("off")
    plt.savefig(f"{base_dir}/resultados/mask_colored_{i}.png", bbox_inches='tight')
    plt.close()
````
<img src="https://github.com/user-attachments/assets/e5f90e6e-651d-419c-87b0-da577bfaeef1" width="400"/> <br>

<img src="https://github.com/user-attachments/assets/b0c218c9-d8de-4e8c-8d80-8368fd180790" width="400"/> <br>

<img src="https://github.com/user-attachments/assets/ccaabf1b-21ec-4bc0-b8e5-54075cbb7974" width="400"/> <br>


**Creación de un GIF**

Se generó un GIF (segmentation_process.gif) que incluye la imagen original, las máscaras coloreadas, y las máscaras binarias, usando imageio para animar el proceso de segmentación.  

````Python
gif_frames = []
target_shape = image.shape[:2]
original_frame = imageio.imread(f"{base_dir}/resultados/imagen_original.png")
gif_frames.append(prepare_image_for_gif(original_frame, target_shape))
for i in range(len(masks)):
    colored_frame = imageio.imread(f"{base_dir}/resultados/mask_colored_{i}.png")
    gif_frames.append(prepare_image_for_gif(colored_frame, target_shape))
    binary_frame = imageio.imread(f"{base_dir}/mascaras_salida/mask_{i}.png")
    gif_frames.append(prepare_image_for_gif(binary_frame, target_shape))
imageio.mimsave(f"{base_dir}/resultados/segmentation_process.gif", gif_frames, duration=1000)
````
<img src="https://github.com/user-attachments/assets/200ea257-c73a-48df-b0c5-60af5125171b" width="400"/> <br>


### Aprendizajes

En esta práctica entendí cómo SAM permite segmentar regiones específicas en imágenes usando prompts, como un punto, sin necesidad de entrenamiento previo, que es una de las ventajas de SAM contrstado con DeepLab. Aprendí a procesar las máscaras generadas, dibujar contornos con OpenCV, y visualizar resultados con Matplotlib por su simplicidad.

### Conclusiones

El taller mostró que la segmentación semántica con SAM es una herramienta poderosa para extraer regiones de interés, de forma flexible. Las máscaras generadas permiten análisis y recorte precisos, mientras que el GIF animado facilita la presentación de resultados.
