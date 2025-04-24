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
Como es un entorno de desarrollo nuevo, es importante explorar y a su vez identificar las herramientas principales

* Scene View: Donde se edita la escena 3D.
* Game View: Muestra cómo se verá el juego.
* Hierarchy: Lista los objetos en la escena).
* Inspector: Muestra las propiedades de los objetos seleccionados.
* Project: Contiene los archivos del proyecto (Assets).

**Crear escena 3D con cubo o esfera**

Script en C# con:
Traslación aleatoria por eje
Rotación constante con Time.deltaTime
Escala oscilante con Mathf.Sin(Time.time)

---

## Three.js con React Three Fiber

Proyecto con Vite y R3F
Animaciones con useFrame:
Trayectoria senoidal o circular
Rotación por eje
Escala suave en el tiempo
Bonus: agregar OrbitControls

---

## Processing (2D o 3D)

**Crear un sketch simple (2D o 3D)**. El sketch comienza configurando el entorno para trabajar en 3D, definiendo el tamaño de la ventana y el modo de renderizado, es decir que se configura el entorno.

````Java
void setup() {
    size(600, 600, P3D); // Ventana 3D de 600x600 píxeles
}
````
**Dibujar una figura geométrica (rect, ellipse o box)**: Como estamos en un ambiente 3d, se decide dibujar el cubo
````Java
void draw() {
    background(200); // Fondo Gris tambien se puede poner en RGB     
    translate(width/2, height/2); // Centrar
    box(100);            // Cubo de lados 100
}
````
![Pr- cube](https://github.com/user-attachments/assets/fe9621a2-84dc-45ea-9a66-5cbd1fbbbb5b)

**Transformaciones**: `translate()`, `rotate()`, `scale()`<br>
Se implementan transformaciones básicas como traslación, rotación y escalado.
```` Java
void draw() {
    background(200);
    translate(width/2, height/2); // Traslada al centro
    rotateX(frameCount * 0.01);   // Rota sobre el eje X
    rotateY(frameCount * 0.01);   // Rota sobre el eje Y
    scale(1.5);                   // Escala un 50% más grande
    box(100);                     // Dibuja el cubo
}
````
<img src="https://github.com/user-attachments/assets/a48222da-803c-4d4d-a40a-899eebcdeccc" alt="Gráfico del taller" width="350" height="280">

**Aislar transformaciones**: `pushMatrix()` y `popMatrix()` <br>
```` Java
void draw() {
    background(200);
    pushMatrix();
    translate(150, height/2, 0);
    rotateY(frameCount * 0.01);
    box(50);  // Primer cubo
    popMatrix();

    pushMatrix();
    translate(450, height/2, 0);
    rotateX(frameCount * 0.01);
    scale(1.5);
    box(75); // Segundo cubo
    popMatrix();
}
````
<img src="https://github.com/user-attachments/assets/2717c6c7-3d2a-4b11-8ab2-ba2a742a7ff8" alt="Gráfico del taller" width="370" height="280">

**Transformaciones en el tiempo**: `frameCount`, `millis()` o `sin()` <br>
Un ejemplo creativo en Processing, con un cubo que además de girar, moverse de forma ondulada y escalarse cíclicamente, cambia de color dinámicamente en función del tiempo.

```` Java
void draw() {
    background(30); // Fondo oscuro

    // Dinámicas basadas en el tiempo
    float tx = 150 * sin(frameCount * 0.02); // Movimiento ondulado en X
    float scaleFactor = 1 + 0.5 * sin(frameCount * 0.05); // Escala cíclica
    float r = abs(255 * sin(frameCount * 0.03)); // Variación de color Rojo
    float g = abs(255 * cos(frameCount * 0.03)); // Variación de color Verde
    float b = abs(255 * sin(frameCount * 0.01)); // Variación de color Azul

    // Aplicar transformaciones
    translate(width/2 + tx, height/2, 0); // Movimiento ondulado
    rotateX(frameCount * 0.02); // Rotación sobre eje X
    rotateY(frameCount * 0.01); // Rotación sobre eje Y
    scale(scaleFactor); // Escala dinámica

    // Color dinámico
    fill(r, g, b); // Color del cubo
    stroke(255); // Bordes blancos
    box(100); // Cubo con lado de 100 píxeles
}
````

<img src="https://github.com/user-attachments/assets/8e0e5902-3189-4096-8c10-1931717bc69a" alt="Gráfico del taller" width="390" height="300">



