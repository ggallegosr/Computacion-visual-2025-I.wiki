## Python (Colab) 
Herramientas: 
```` Python
import matplotlib.pyplot as plt
import numpy as np
import imageio
import os
````
**Crear una figura 2D (puntos o formas):** Para formar un corazón se utilizan las siguientes ecuaciones paramétricas <br>

<img src="https://github.com/user-attachments/assets/87fbd40f-6e7f-4066-9720-83c0b81ab07b" alt="Gráfico del taller" width="360" height="80">

Aplicar transformaciones con matrices:  <br>
Se implementan tres  funciones de transformaciones usando matrices homogéneas 
*  `def translation_matrix(tx, ty)` 
*  `def rotation_matrix(theta)` 
*  `def scale_matrix(sx, sy)` 

Las transformaciones se combinan en una matriz, la cual posteriormente se aplica a cada uno de los puntos de la figura: $M = T \cdot R \cdot S$. 

**Generar Animación y Exportar como GIF**

- Se crean 100 frames y para cada frame se asignan los siguientes parámetros para la animación:
```` Python
    tx = 1.5 * np.sin(t[i])  # Traslación en x
    ty = 1.5 * np.cos(t[i])  # Traslación en y
    theta = t[i]  # Rotación
    sx = 1 + 0.5 * np.sin(t[i])  # Escala en x
    sy = 1 + 0.5 * np.cos(t[i])  # Escala en y
````

Luego se dibuja el plot con matplotlib y se le asignan sus especidicaciones como las escalas de los ejes , color de borde y relleno de la figura. Cada frame representa una imagen temporal y se combinan en un archivo .gif con la librería imageio a 30 FPS.

```` Python
    temp_file = f"frame_{i}.png"
    plt.savefig(temp_file)
    images.append(imageio.imread(temp_file))
    os.remove(temp_file)
````
**Resultdo:** Un GIF en el cual se observa a un corazón que se traslada, rota y escala dinámicamente en el plano.

<img src="https://github.com/user-attachments/assets/1ffc7ddd-88e3-453f-932b-38f1bc2299a6" alt="Gráfico del taller" width="500" height="300">

---

## Unity 

Crear escena 3D con cubo o esfera
Script en C# con:
Traslación aleatoria por eje
Rotación constante con Time.deltaTime
Escala oscilante con Mathf.Sin(Time.time)

---

### Three.js con React Three Fiber

Proyecto con Vite y R3F
Animaciones con useFrame:
Trayectoria senoidal o circular
Rotación por eje
Escala suave en el tiempo
Bonus: agregar OrbitControls

---

### Processing (2D o 3D)

Sketch con figura geométrica
Aplicar transformaciones con translate(), rotate(), scale()
Uso de pushMatrix() / popMatrix() y millis() o frameCount para animar
