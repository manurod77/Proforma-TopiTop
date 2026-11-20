# Guía: agentes + software de diseño con CLI-Anything
MALI · Módulo 4 · Herramientas de diseño avanzadas (paramétricas, generativas, IA, XR)

## 1. Idea clave
CLI-Anything (HKUDS) envuelve programas como Blender, FreeCAD, ComfyUI o QGIS en una línea de comandos con salida JSON. Así un agente (Claude Code u otro) puede operarlos sin interfaz gráfica, y el flujo de trabajo queda **escrito, reproducible y versionable**, que es la base del diseño paramétrico.

Repo: https://github.com/HKUDS/CLI-Anything

## 2. Instalación
Requiere Python ≥ 3.10 y el software original instalado (Blender, FreeCAD…) para renderizar o ejecutar.

```bash
python3 -m venv venv && source venv/bin/activate
pip install cli-anything-hub          # gestor de CLIs
cli-hub search blender
cli-hub install blender
```
Si el registro web no es accesible (red restringida), instalar desde el repo clonado:
```bash
git clone --depth 1 https://github.com/HKUDS/CLI-Anything
pip install ./CLI-Anything/blender/agent-harness
```

## 3. Ejercicio: serie paramétrica de torres
```bash
cli-anything-blender --json scene new -n demo -o demo.json
C="cli-anything-blender --json --project demo.json"
for i in 0 1 2 3; do
  $C object add cube -n torre$i -l $i,0,0 -s 1,1,$((i+1))
done
$C object list
```
Nota: `--project` exige que el archivo ya exista; se crea antes con `scene new -o`.

**Variaciones para clase:** cambiar el número de torres, aplicar una función (seno, aleatorio con semilla) a las alturas, añadir material, luz y cámara, y renderizar con Blender instalado (`render`, `preview`).

## 4. Prompt de ejemplo para el agente
> Usa `cli-anything-blender --json`. Crea una escena y genera 12 torres en fila, con altura = 1 + 2·|sin(i·0.5)|. Añade una luz solar y una cámara isométrica. Guarda el proyecto y lista los objetos.

## 5. Otros CLIs útiles para el módulo
| Eje | CLI |
|---|---|
| Paramétrico / CAD | `freecad` |
| Generativo / IA | `comfyui`, `ollama` |
| Nube de puntos / escaneo | `cloudcompare` |
| GIS / sitio | `qgis` |
| XR / real-time | `godot` |
| Diagramas | `drawio`, `mermaid`, `inkscape` |

## 6. Criterio docente
- Pedir a los alumnos que entreguen **el script/prompt**, no solo el resultado.
- Discutir qué controla el agente y qué decide el diseñador (autoría).
- Verificar siempre la salida: el agente puede producir escenas válidas pero mal pensadas.
