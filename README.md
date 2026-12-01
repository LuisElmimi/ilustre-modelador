# Ilustre Modelador 3D

Modelador 3D por masas de **Ilustre Studio**, para PC y realidad virtual (Meta Quest), pensado para trabajar en equipo.

**Abrir:** https://luiselmimi.github.io/ilustre-modelador/

## Estado
- **Fase 1 · PC (lista):** cajas, cilindros, empujar/jalar caras, booleanos (unir, restar, intersecar), rejilla, medidas en metros, deshacer, guardar/abrir proyecto (.json) y exportar GLB.
- **Fase 2 · VR (en prueba):** botón *Entrar en VR* con WebXR.
- **Fase 3 · Colaboración en vivo:** pendiente.
- **Fase 4 · Versión pública:** pendiente.

## Controles en VR (Quest)
| Control | Acción |
|---|---|
| Gatillo | Agarrar y mover una pieza con el láser |
| Grip (una mano) | Arrastrar y girar toda la maqueta |
| Grip (dos manos) | Escalar la maqueta |
| A / X | Cambiar entre maqueta y escala real 1:1 |
| Stick izquierdo | Caminar |
| Stick derecho | Girar 30° |
| B / Y | Deshacer / rehacer |

## Atajos en PC
`V` seleccionar · `B` caja · `C` cilindro · `P` empujar/jalar · `R` girar 90° · `F` encuadrar · `Supr` borrar · `Ctrl+Z` / `Ctrl+Y` · `Ctrl+D` duplicar.
Escribe medidas en el campo **Medida** (por ejemplo `4x3` y luego `2.7`).

## Técnico
Un solo archivo `index.html`: three.js, WebXR, three-bvh-csg y fflate desde CDN. Sin servidor ni compilación.
