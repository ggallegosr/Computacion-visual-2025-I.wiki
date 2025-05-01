# Importando el Mundo: Visualización y Conversión de Formatos 3D

### 🔍 Objetivo 
Comparar y convertir entre distintos formatos de modelos 3D: `.OBJ`, `.STL` y `.GLTF`, y visualizar sus diferencias en geometría y materiales. El objetivo es entender la estructura interna de los archivos 3D, su compatibilidad entre entornos, y cómo se interpretan en distintas plataformas de visualización.

🔹 Actividades por entorno <br>
Se trabajará tanto en Python como en Three.js, utilizando herramientas de análisis, conversión y visualización.

### Desarrollo Colab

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

### Aprendizaje

### Conclusiones 

