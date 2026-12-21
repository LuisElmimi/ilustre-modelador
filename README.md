# Ilustre Modelador 3D

Modelador 3D por masas de **Ilustre Studio**, para PC y realidad virtual (Meta Quest), pensado para trabajar en equipo.

**Abrir:** https://luiselmimi.github.io/ilustre-modelador/

## Estado
- **Fase 1 · PC (lista):** cajas, cilindros, empujar/jalar caras, booleanos (unir, restar, intersecar), rejilla, medidas en metros, deshacer, guardar/abrir proyecto (.json) y exportar GLB.
- **Fase 2 · VR (probada en Quest):** botón *Entrar en VR* con WebXR.
- **Fase 2B · Modelar en VR (en prueba):** menú en la muñeca izquierda con Mover, Caja, Cilindro, Empujar, Duplicar, Borrar, Pintar, Restar, Unir, Deshacer, Rehacer y Apoyar; medidas flotantes junto a la mano.
- **Fase 2C · Dibujar y extruir (en prueba):** herramienta *Lápiz* (PC: `L`, VR: menú) para dibujar contornos sobre el piso, encima de piezas o sobre paredes (y en plano vertical con `H` / *Plano*), extruirlos y empujar su tapa, base o cualquier lado.
- **Fase 3 · Colaboración en vivo (en prueba):** botón *Colaborar* → crear sala y compartir el enlace. Cada quien ve el modelo, los cambios, el cursor y la selección de los demás, en PC o en VR.
- **Fase 4 · Versión pública:** pendiente.

## Controles en VR (Quest)
| Control | Acción |
|---|---|
| Láser derecho al menú de la muñeca izquierda + gatillo | Elegir herramienta |
| Gatillo | Usar la herramienta (por defecto: agarrar y mover) |
| Caja / Cilindro | Gatillo en el piso o encima de una pieza, arrastra la base, suelta, sube la mano y gatillo para crear |
| Empujar | Gatillo en una cara y jala la mano |
| Lápiz | Gatillo marca puntos; toca el primero o *Cerrar forma*; mueve la mano para extruir y gatillo para crear |
| Grip (una mano) | Arrastrar y girar toda la maqueta |
| Grip (dos manos) | Escalar la maqueta |
| A / X | Cambiar entre maqueta y escala real 1:1 |
| Stick izquierdo | Caminar |
| Stick derecho | Girar 30° |
| B / Y | Deshacer / rehacer (B cancela si estás dibujando) |

## Atajos en PC
`V` seleccionar · `B` caja · `C` cilindro · `L` lápiz · `H` plano vertical · `P` empujar/jalar · `R` girar 90° · `F` encuadrar · `Supr` borrar · `Ctrl+Z` / `Ctrl+Y` · `Ctrl+D` duplicar.
Escribe medidas en el campo **Medida** (por ejemplo `4x3` y luego `2.7`). Con el lápiz: escribe el largo de cada tramo; `Enter` cierra la forma; `Retroceso` borra el último punto; una altura negativa extruye hacia adentro (útil para vanos).

## Colaboración: cómo funciona
- Conexión directa entre navegadores (WebRTC) con [Trystero](https://github.com/dmotz/trystero); para encontrarse usa relés públicos de Nostr. No hay servidor propio ni costo.
- Si una red bloquea la conexión directa, hace falta un servidor intermedio (TURN). Crea una cuenta en [Metered](https://www.metered.ca/), copia la dirección de credenciales (`https://TU-APP.metered.live/api/v1/turn/credentials?apiKey=…`) y pégala en *Colaborar* → *¿Tu red bloquea las salas?*. Lleva una clave: se guarda solo en ese navegador y no debe subirse al repositorio.
- Cada objeto lleva un reloj; si dos personas editan lo mismo, gana el cambio más reciente.
- *Deshacer* solo deshace tus propios cambios, nunca los de otra persona.
- La sala no tiene servidor: el modelo vive en los navegadores. Si todos salen, cada quien conserva su copia local; para retomar, alguien crea la sala de nuevo con su modelo.
- Al unirte a una sala, tu modelo anterior queda respaldado en el navegador. Para recuperarlo: sal de la sala y en *Colaborar* → *Modelos respaldados* pulsa *Recuperar*. Se guardan hasta 3 modelos propios y la última copia de hasta 3 salas.

## Técnico
`index.html` + `vendor/trystero.js` (Trystero 0.27.0 empaquetado). three.js, WebXR, three-bvh-csg y fflate desde CDN. Sin servidor ni compilación.
