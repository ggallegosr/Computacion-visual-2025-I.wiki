## Objetivo
Explorar conceptos fundamentales de transformaciones geométricas (traslación, rotación y escala) en distintos entornos de programación visual. Cada implementación debe mostrar un objeto o escena básica con transformaciones estáticas y animadas en función del tiempo.

## Desarrollo del Taller


### Python (Colab / Jupyter Notebook) --> Herramientas: matplotlib, numpy, imageio

#### Crear una figura 2D (puntos o formas) : Para formar un corazón se utilizan las siguientes ecuaciones paramétricas

![](2025-04-15_taller1_transformaciones/images/Corazon.gif)

![Figura Corazón](2025-04-15_taller1_transformaciones/images/Corazon.gif)



Aplicar transformaciones con matrices
Generar animación y exportar como GIF


### Unity 

Crear escena 3D con cubo o esfera
Script en C# con:
Traslación aleatoria por eje
Rotación constante con Time.deltaTime
Escala oscilante con Mathf.Sin(Time.time)

### Three.js con React Three Fiber


Proyecto con Vite y R3F
Animaciones con useFrame:
Trayectoria senoidal o circular
Rotación por eje
Escala suave en el tiempo
Bonus: agregar OrbitControls

### Processing (2D o 3D)

Sketch con figura geométrica
Aplicar transformaciones con translate(), rotate(), scale()
Uso de pushMatrix() / popMatrix() y millis() o frameCount para animar
