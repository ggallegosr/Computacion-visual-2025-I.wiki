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
**Resultado:** Un GIF en el cual se observa a un corazón que se traslada, rota y escala dinámicamente en el plano.

<img src="https://github.com/user-attachments/assets/1ffc7ddd-88e3-453f-932b-38f1bc2299a6" alt="Gráfico del taller" width="450" height="260">

---

## Unity 
Para este ejercicio se utilizó ChatGPT para la consulta del desarrollo se le pasó el siguiente prompt.

> Necesito realizar este ejercicio, ya está Unity instalado pero no lo he usado me puedes dar la guía para desarrollar el ejercicio: 🎮 Instalación de Unity (Versión LTS) Luego Crear escena 3D con cubo o esfera y un Script en C# con:
Traslación aleatoria por eje
Rotación constante con Time.deltaTime
Escala oscilante con Mathf.Sin(Time.time)

Se crea el proyecto pero como es un entorno de desarrollo nuevo, es importante explorar y a su vez identificar las herramientas principales.

* Scene View: Donde se edita la escena 3D.
* Game View: Muestra cómo se verá el juego.
* Hierarchy: Lista los objetos en la escena.
* Inspector: Muestra las propiedades de los objetos seleccionados.
* Project: Contiene los archivos del proyecto (Assets).

Ahora se crea un objeto 3D que será un cubo y se asignan las siguientes coordenadas <br>
`Position: X=0, Y=0.5, Z=0`

La `Main Camera` se ajusta para que apunte el cubo con `Position: X=0, Y=2, Z=-5` y `Rotation: X=20` ahora se debe crear el script para animar el cubo, se crea la carpeta **Scripts** aquí se crea un scrip en C# donde irá el código de la animación.

````Csharp
using UnityEngine;
public class CubeAnimator : MonoBehaviour
{
void Update()
{
    // Rotación
    // Multiplicamos por Time.deltaTime para asegurar que la rotación sea fluida e independiente del framerate.
    transform.Rotate(30 * Time.deltaTime, 60 * Time.deltaTime, 0);

    // Mov circular
    // Uso de funciones trigonométricas 
    // t representa el tiempo transcurrido desde que comenzó el juego.
    float t = Time.time;
    float radius = 2.0f;
    transform.position = new Vector3(
        Mathf.Cos(t) * radius, // Movimiento en X
        0.5f,                  // Altura constante en Y
        Mathf.Sin(t) * radius  // Movimiento en Z
    );

    // Escalado dinámico oscilante
    // El cubo cambia de tamaño suavemente, dando un efecto de "latido" o pulso.
    // Usamos la función seno para que el valor fluctúe entre 0.7 y 1.3.
    float scale = 1 + 0.3f * Mathf.Sin(t * 2);
    transform.localScale = new Vector3(scale, scale, scale);
}
}

````
Ahora se asigna este script al cubo creado anteriormente y para evidenciar el resultado se da click en Play.


<img src="https://github.com/user-attachments/assets/c1722f44-bb21-4bb3-ac77-24c2fdbe8f25" alt="Gráfico del taller" width="600" height="380">

Lo que aprendí de este ejercicio fue cómo crear y animar un cubo en Unity utilizando transformaciones como rotación, movimiento circular y escalado oscilante. También aprendí cómo ajustar la posición, la rotación y la escala del cubo en función del tiempo para crear una animación dinámica. Al asignar el script al cubo y ejecutar la escena, vi cómo se combinan estas transformaciones para hacer que el cubo se mueva y cambie de forma de manera continua. 

---

## Three.js con React Three Fiber

Para este ejercicio se utilizó ChatGPT para la consulta del desarrollo se le pasó el siguiente prompt.

> Ayudame a hacer esto y explícame, ya todo esta instalado Three.js con React Three Fiber, Escenario:
Crear un proyecto con Vite y React Three Fiber
Agregar un objeto 3D (cubo o esfera)
Aplicar animaciones con useFrame para:
Trasladar el objeto por una trayectoria senoidal o circular
Rotarlo sobre su propio eje con incremento en cada frame
Escalarlo suavemente con una función temporal (Math.sin(clock.elapsedTime))
Bonus: incluir OrbitControls para navegar la escena


**Proyecto con Vite y R3F** : Se crea el proyecto con Vite + React y se instalan las dependencias. <br>

**Desarrollo de la animación** <br>

ChatGPT me dió un bloque de código que debí agregar dentro del archivo `App.jsx`.
````Jsx
// src/App.jsx

// Importamos componentes esenciales de React Three Fiber y Drei
import { Canvas, useFrame } from '@react-three/fiber' // Canvas crea la escena 3D y useFrame permite animaciones
import { OrbitControls } from '@react-three/drei'      // Controles para mover la cámara con el mouse
import { useRef } from 'react'                         // Hook para acceder al cubo dentro de la función

// Cubo Animación
function AnimatedCube() {
  const mesh = useRef() // Referencia al objeto 3D para manipularlo

  // Animamos el cubo en cada frame
  useFrame((state) => {
    const t = state.clock.getElapsedTime() // Tiempo desde que se cargó la escena

    // Movimiento circular en el plano XZ (como una órbita)
    const radius = 1.5
    mesh.current.position.x = Math.cos(t) * radius
    mesh.current.position.z = Math.sin(t) * radius
    mesh.current.position.y = 0 // Mantiene el cubo centrado verticalmente

    // Rotación continua en los ejes Y y X
    mesh.current.rotation.y = t * 0.5
    mesh.current.rotation.x = t * 0.3

    // Escalado oscilante
    const scale = 1 + 0.5 * Math.sin(t * 2)
    mesh.current.scale.set(scale, scale, scale)
  })

  return (
    <mesh ref={mesh}>
      {/* Cubo de dimensiones 2x2x2 */}
      <boxGeometry args={[2, 2, 2]} />
      {/* Material con color azul cielo y respuesta a la luz */}
      <meshStandardMaterial color="skyblue" />
    </mesh>
  )
}

// Componente principal que arma la escena
export default function App() {
  return (
    <Canvas
      camera={{ position: [0, 2, 5], fov: 50 }} // Cámara elevada y alejada para mejor vista
      style={{ width: '100%', height: '100%' }} // Ocupa todo el espacio disponible
    >
      {/* Luz ambiental suave */}
      <ambientLight intensity={0.5} />
      {/* Luz direccional que proyecta sombras y resalta volumen */}
      <directionalLight position={[5, 5, 5]} intensity={1} />
      
      {/* Incluimos nuestro cubo animado */}
      <AnimatedCube />

      {/* Habilitamos el control interactivo con el mouse */}
      <OrbitControls />
    </Canvas>
  )
}

````
Este código contiene un cubo que rota, se mueve en círculo y cambia de tamaño de manera suave en una escena 3D interactiva. Un extra es que se puede mover la cámara con el mouse y observar los efectos en tiempo real.

<img src="https://github.com/user-attachments/assets/c41050be-8926-49c4-a163-c5d61035bdf9" alt="Gráfico del taller" width="400" height="280">

En este ejercicio aprendí a crear una escena 3D interactiva usando React Three Fiber. Se cumplió con el objetivo de crear un cubo que rota, cambia de tamaño y se desplaza en una trayectoria circular. Usé `useRef` para referenciar el cubo, `useFrame` para animarlo en tiempo real y `OrbitControls` para controlar la cámara lo que lo hace más interactivo y divertido.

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



