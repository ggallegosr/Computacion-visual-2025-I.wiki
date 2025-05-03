# Importando el Mundo: Visualización y Conversión de Formatos 3D

### 🔍 Objetivo 
Comparar y convertir entre distintos formatos de modelos 3D: `.OBJ`, `.STL` y `.GLTF`, y visualizar sus diferencias en geometría y materiales. El objetivo es entender la estructura interna de los archivos 3D, su compatibilidad entre entornos, y cómo se interpretan en distintas plataformas de visualización.

🔹 Actividades por entorno <br>
Se trabajará tanto en Python como en Three.js, utilizando herramientas de análisis, conversión y visualización.

### **Desarrollo Colab**

1. Se instalan las dependencias necesarias y las librerías 
````Python
!pip install trimesh open3d numpy

import trimesh
import open3d as o3d
import numpy as np
import os
import shutil
from google.colab import files
````
2. Se escoge un modelo en formato `.OBJ`, `.STL` y `.GLTF`, sinceramente esto me tomó mucho tiempo porque no encontraba el mismo modelo en los 3 formatos así que le pregunté a Grok cual podría ser la solución y me sugirió descargar **Blender** para realizar el cambio de formato del modelo original que fue `.OBJ` a `.STL` y `.GLTF`.Las características principales entre los formatos son: 

**`OBJ:`**
 * Formato simple y ampliamente compatible.
 * Admite geometría (vértices, caras), texturas (con .MTL), y normales.
 * No soporta animaciones ni jerarquías complejas.

**`.STL:`**
 * Diseñado para impresión 3D, solo geometría (vértices y caras).
 * No soporta texturas, colores ni normales.
 *Limitado a superficies trianguladas.

**`.GLTF (.GLB):`**
 * Formato moderno y eficiente para 3D en tiempo real.
 * Soporta geometría, texturas, animaciones, materiales, y jerarquías.
 * Usable como .gltf (texto) o .glb (binario compacto).

[Visualización del cráneo en modelado 3D](https://drive.google.com/file/d/1fj93_9dD3fBuD4eMJ1EMK4fkzWKMVDw4/view?usp=sharing)

3. Se estructura el directorio para leer los modelos y realizar la carga de los mismos.
````Python
  # Cargar el modelo con trimesh
        model = trimesh.load(file_path, force='mesh')
        models[format_name] = model
        
  # Analizar propiedades
        vertices = model.vertices
        faces = model.faces
        normals = model.vertex_normals if hasattr(model, 'vertex_normals') else []
        num_vertices = len(vertices)
        num_faces = len(faces)
        num_normals = len(normals)
        
  # Detectar vértices duplicados
        unique_vertices, counts = np.unique(vertices, axis=0, return_counts=True)
        num_duplicates = len(vertices) - len(unique_vertices)
````
4. Luego se calculan las métricas de cada modelo, se calculan vértices, caras, normales y vértices duplicados, aparte de la comparación entre los modelos. <br>
<img src="https://github.com/user-attachments/assets/1526cc54-1774-4805-ad39-e70037bf02c9" width="200"/> <br>
<img src="https://github.com/user-attachments/assets/2b11d116-36e1-41d7-a091-842ef41eeed7" width="500"/> <br>



5. Para el apartado de visualización lo intenté con la librería `open3d` sin embargo, tuve inconvenientes por lo que colab no es un entorno gráfico y el problema residió en 

````
[Open3D WARNING] GLFW Error: Failed to detect any supported platform0;m
[Open3D WARNING] GLFW initialized for headless rendering.0;m
[Open3D WARNING] GLFW Error: OSMesa: Library not found0;m
[Open3D WARNING] Failed to create window0;m
[Open3D WARNING] [DrawGeometries] Failed creating OpenGL window.0;m
[Open3D WARNING] GLFW initialized for headless rendering.0;m
[Open3D WARNING] GLFW Error: OSMesa: Library not found0;m
[Open3D WARNING] Failed to create window0;m
[Open3D WARNING] [DrawGeometries] Failed creating OpenGL window.0;m
[Open3D WARNING] GLFW initialized for headless rendering.0;m
[Open3D WARNING] GLFW Error: OSMesa: Library not found0;m
[Open3D WARNING] Failed to create window0;m
[Open3D WARNING] [DrawGeometries] Failed creating OpenGL window.0;m
````

---

### **Desarrollo Three.js**

1. Para visualizar los modelos 3D en un entorno web, se creó un proyecto usando Vite. El proyecto se inicializó con el siguiente comando:
````Python
npm create vite@latest SkullViewerNEW -- --template react
````

* Esto generó una estructura básica de proyecto con React, incluyendo las carpetas `src/` y `public/`, y archivos como `package.json` y `vite.config.js`.


2. Se instalaron las dependencias necesarias para trabajar con Three.js y React Three Fiber, que permiten integrar y visualizar modelos 3D en React:
````Python
npm install three @react-three/fiber @react-three/drei
````

* `three`: Librería principal para gráficos 3D.
* `@react-three/fiber`: Integración de Three.js con React.
*` @react-three/drei`: Utilidades y componentes adicionales para Three.js.


3.Los modelos 3D (`12140_Skull_v3_L2.obj`, `12140_Skull_v3_L2.mtl`, `skull.stl`, `skull.glb`) se colocaron en la carpeta `public/models/`. Esto permite que Vite los pueda reconocer como estáticos accesibles en la URL `/models/`. 


4.Ahora se debe desarrollar el componente principal en `src/App.jsx` para visualizar los modelos 3D y permitir cambiar entre formatos (OBJ, STL, GLTF) mediante un selector. Hubo problemas iniciales con la pantalla en blanco y errores de importación:

* **Errores de Importación**: Inicialmente, se intentó importar `OBJLoader` y `STLLoader` desde @react-three/drei, pero estos no eran exportados directamente. Con ayuda de Grok, se corrigió importándolos desde `three/examples/jsm/loaders/OBJLoader` y `three/examples/jsm/loaders/STLLoader`.

Con este ajuste el código `App.jsx` permite cargar y visualizar los modelos, con controles de órbita y un conteo de vértices para análisis. A continuación, el código corregido:

````Python
import { useState } from 'react';
import { Canvas } from '@react-three/fiber';
import { OrbitControls, useGLTF } from '@react-three/drei';
import { useLoader } from '@react-three/fiber';
import { OBJLoader } from 'three/examples/jsm/loaders/OBJLoader';
import { STLLoader } from 'three/examples/jsm/loaders/STLLoader';

function Model({ format }) {
  let model;
  const modelPaths = {
    OBJ: '/models/12140_Skull_v3_L2.obj',
    STL: '/models/skull.stl',
    GLTF: '/models/skull.glb',
  };

  console.log(`Cargando modelo para el formato: ${format}`);
````

5. Se  inicia el servidor de desarrollo y para visualizar los modelos en el navegador:
````bash
npm install
npm run dev
````

**Resultado de cada modelo** <br>

`OBJ`
![image](https://github.com/user-attachments/assets/9a380131-aba8-4ae5-9c68-a982bf14800e)

`SLT`
![image](https://github.com/user-attachments/assets/a2a8d6d2-24bb-45c6-ba7c-7fe7a7b73a92)


`GLTF` --> Este formato si muestra las texturas que están contenidas en el archivo `Skull.jpg`
![image](https://github.com/user-attachments/assets/c84b70dd-e008-4b8f-8376-2cc71aa25e0a)



### Aprendizaje
El trabajo con los formatos 3D (OBJ, STL y GLTF) resultó un desafío simporatnte y a la vez entretenido, especialmente al enfrentar las limitaciones y diferencias entre ellos, como la falta de soporte de texturas en STL o la complejidad jerárquica de GLTF, lo que requirió un aprendizaje profundo para adaptarme a cada uno. Usar Blender para convertir los modelos fue un obstáculo inicial debido a la curva de aprendizaje, pero se convirtió en una herramienta clave para estandarizar los formatos, mientras que la integración con Three.js y React Three Fiber a través de Vite presentó retos adicionales al resolver errores de importación, destacando la importancia de la depuración en la consola (aquí pude reconocer el error) y la gestión de activos estáticos.

### Conclusiones 
 A pesar de las dificultades, este proyecto demostró que combinar entornos como Colab para análisis y reconocimiento, Blender para conversión y Three.js para visualización permite un flujo de trabajo complementario y efectivo, consolidando mi comprensión de los formatos 3D de forma inicial y reforzando la necesidad de dominar las dependencias.
