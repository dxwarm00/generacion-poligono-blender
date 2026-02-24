# Práctica 1 – Generación de un polígono 2D en Blender mediante scripting

## Objetivo
Crear un polígono regular utilizando Python dentro de Blender.



---

## Paso 1 – Abrir el editor de scripting

Abrir Blender y cambiar al espacio de trabajo **Scripting**.

<img width="1366" height="704" alt="imagen_2026-02-23_205846681" src="https://github.com/user-attachments/assets/728e78b0-2e30-401a-a900-60dc3da3f3c4" />

<img width="1366" height="700" alt="image" src="https://github.com/user-attachments/assets/2ede1e54-060d-46f6-a16a-3d15aba9271c" />

---

## Paso 2 – Importar módulos necesarios

Se importan los módulos `bpy` y `math`, necesarios para manipular objetos y realizar cálculos matemáticos.

```python
import bpy
import math
```
---

## Paso 3 – Definir la función para crear el polígono

Se define una función llamada `crear_poligono_2d` que recibe:
- `nombre`: nombre del objeto.
- `lados`: número de lados del polígono.
- `radio`: tamaño del polígono.

```python
def crear_poligono_2d(nombre, lados, radio):

    malla = bpy.data.meshes.new(nombre)
    objeto = bpy.data.objects.new(nombre, malla)
    
    bpy.context.collection.objects.link(objeto)
    
    vertices = []
    aristas = []
```
---

## Paso 4 – Generar los vértices usando trigonometría

Se calcula la posición de cada vértice usando las funciones coseno y seno.

Fórmula utilizada:

x = radio * cos(ángulo)  
y = radio * sin(ángulo)

```python
for i in range(lados):
    angulo = 2 * math.pi * i / lados
    x = radio * math.cos(angulo)
    y = radio * math.sin(angulo)
    vertices.append((x, y, 0))
```

## Paso 5 – Crear las aristas y generar la malla

Se conectan los vértices para formar el polígono y se actualiza la malla en Blender.

```python
for i in range(lados):
    aristas.append((i, (i + 1) % lados))

malla.from_pydata(vertices, aristas, [])
malla.update()
```
---

## Paso 6 – Limpiar la escena y ejecutar la función

Antes de crear el polígono, se eliminan los objetos existentes en la escena.

```python
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete(use_global=False)

crear_poligono_2d("poligono2D", lados=6, radio=5)
```

---

## Parámetros modificables

- Cambiando `lados=6` se puede generar cualquier polígono:
  - 3 → triángulo
  - 4 → cuadrado
  - 8 → octágono

- Modificando `radio=5` se altera el tamaño del polígono.

---

## Resultado

```python
import bpy
import math 

def crear_poligono_2d(nombre, lados, radio):

    malla = bpy.data.meshes.new(nombre)
    objeto = bpy.data.objects.new(nombre, malla)
    
    bpy.context.collection.objects.link(objeto)
    
    vertices = []
    aristas = []
    
    for i in range (lados):
        angulo = 2 * math.pi * i / lados
        x = radio * math.cos(angulo)
        y = radio * math.sin(angulo)
        vertices.append((x, y, 0))
        
    for i in range(lados):
        aristas.append((i, (i + 1) % lados))
    
    #caras=[list(range(lados))]   
    malla.from_pydata(vertices, aristas, [])
    malla.update()
    
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete(use_global=False)
    
crear_poligono_2d("poligono2D", lados=6, radio=5)
```

Se generó automáticamente un polígono regular de 6 lados mediante scripting en Blender.

<img width="1124" height="597" alt="image" src="https://github.com/user-attachments/assets/171d50de-ad6f-4c24-9394-026609539a08" />


