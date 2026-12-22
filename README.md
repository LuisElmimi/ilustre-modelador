# T-mod

*Team modeling* de **Ilustre Studio**: modelador 3D por masas para PC y realidad virtual (Meta Quest), pensado para trabajar en equipo. (Antes: Ilustre Modelador 3D; el repositorio y el enlace conservan el nombre anterior.)

**Abrir:** https://luiselmimi.github.io/ilustre-modelador/

## Qué hace
- **Dibujar:** cajas, cilindros y contornos con el lápiz (sobre el piso, encima de piezas, sobre paredes o en un plano vertical), con medidas escritas.
- **Empujar o jalar (extruir)** cualquier cara plana, también en piezas ya recortadas o unidas. Con *Pieza nueva*, la cara sale como una pieza aparte.
- **Combinar (X):** elige la pieza principal, pasa el puntero sobre la otra para ver el resultado y haz clic. *Restar* quita el espacio de la otra, *Unir* las hace una sola, *Intersecar* deja lo común y *Dividir* parte la principal con esa forma. *Conservar la otra pieza* evita que la que corta se borre. También funciona con varias piezas seleccionadas, desde el panel.
- **Vaciar por dentro:** cajas, cilindros y formas dibujadas quedan huecas con el grosor de pared que elijas: abiertas arriba, solo paredes o cerradas. **Separar partes sueltas** convierte en piezas los pedazos que no se tocan.
- **Orillas (K):** redondea o achaflana una orilla, todas las de una cara o las de toda la pieza, con la medida que escribas y vista previa. En los cilindros, el borde de arriba, el de abajo o los dos. Las orillas curvas de piezas ya recortadas todavía no se pueden cambiar.
- **Repetir en serie:** copias en línea (separación en X, Y y Z) o en círculo alrededor de un punto. **Espejo:** refleja lo seleccionado hacia cualquier lado, con copia o volteándolo en su lugar. Las dos muestran cómo va a quedar antes de aplicar y respetan los grupos.
- **Lápiz sobre una pieza:** hacia adentro la recorta (un vano en un muro se hace dibujando y empujando).
- **Cortar con un plano:** partir piezas en dos o quitar un lado. **Sección de vista:** corta lo que se ve sin tocar las piezas.
- **Ordenar:** grupos, ocultar, aislar, lista de piezas, imán a esquinas, centros y caras de otras piezas.
- **Ver:** vistas (planta, frente, lados, 3D), estilos (sombreado, rayos X, solo aristas), sombras, rejilla y ejes.
- **Área de trabajo:** cuadrícula de 20 m a 1 km por lado (100 m de base) en *Vista*. Las piezas no salen de ahí, y si el área se reduce, *Traer las piezas al área* rescata las que quedaron afuera. Es del proyecto: en una sala es la misma para todos.
- **Color:** 32 colores (neutros, materiales, naturaleza y acentos), cualquier otro con el botón **+**, y el color de lo que dibujas.
- **Unidades:** metros, centímetros, milímetros, pies o pulgadas.
- **VR:** maqueta sobre pedestal o escala real 1:1, con menú de pestañas en la muñeca. Dentro del visor se puede dibujar, empujar, seleccionar varias piezas, unir, restar, intersecar, cortar, agrupar, ocultar y mover la sección.
- **Colaborar:** salas con enlace; cada quien ve los cambios, el cursor y la selección de los demás, en PC o en VR.
- **Archivos:** guardado automático en el navegador, proyecto `.json` y exportación a GLB.

## Menús
- **Archivo:** nuevo, abrir, guardar proyecto, exportar GLB.
- **Vista:** vistas, estilo, sombras, ejes, tamaño de la cuadrícula y de cada cuadro, sección, piezas ocultas.
- **Controles:** estilo de navegación con el ratón (Ilustre, SketchUp/Blender, Revit, Maya/Unreal), flechas de la selección, unidades, imán, comportamiento del lápiz sobre una pieza y opciones del visor (mano del menú, giro, velocidad).
- **Atajos:** lista completa de teclas y controles del visor.

## Atajos en PC
`V` seleccionar · `B` caja · `C` cilindro · `L` lápiz · `H` plano vertical · `P` empujar/jalar · `X` combinar · `K` orillas · `W` flechas para mover · `E` girar · `Q` sin flechas · `R` girar 90° · `F` encuadrar · `Supr` borrar · `Ctrl+Z` / `Ctrl+Y` · `Ctrl+D` duplicar · `Ctrl+A` todo · `Ctrl+G` agrupar · `Ctrl+Mayús+G` desagrupar · `I` aislar · `O` ocultar · `Mayús+O` mostrar todo · `?` atajos.

Escribe medidas en el campo **Medida**, en la unidad elegida (por ejemplo `4x3` y luego `2.7`). Con el lápiz: escribe el largo de cada tramo; `Enter` cierra la forma; `Retroceso` borra el último punto; una altura negativa extruye hacia adentro. `Alt` suelta el imán un momento.

En el celular se dibuja con toques: una esquina, la opuesta y otro más arriba para la altura. Un dedo gira la vista y dos la acercan o desplazan.

## Controles en VR (Quest)
| Control | Acción |
|---|---|
| Láser al menú de la muñeca + gatillo | Elegir pestaña (*Crear*, *Editar*, *Detalle*, *Color*, *Ver*, *Ajustes*) y herramienta; *Mover*, *Seleccionar*, *Deshacer* y *Rehacer* siempre están a la mano |
| Gatillo | Usar la herramienta (por defecto: agarrar y mover; mueve el grupo completo) |
| Caja / Cilindro | Gatillo en el piso o encima de una pieza, arrastra la base, suelta, sube la mano y gatillo para crear |
| Empujar | Gatillo en una cara plana de cualquier pieza y jala la mano |
| Lápiz | Gatillo marca puntos; toca el primero o *Cerrar forma*; mueve la mano para extruir y gatillo para crear |
| Seleccionar | Gatillo suma o quita piezas; luego *Unir*, *Restar*, *Intersecar*, *Dividir*, *Agrupar*, *Ocultar* o *Aislar* actúan sobre ellas |
| Restar, Unir, Intersecar, Dividir | Gatillo en la principal y luego en la otra; se puede seguir con más piezas |
| Vaciar | Gatillo en una caja, cilindro o forma: queda hueca y abierta arriba |
| Orillas | Apunta cerca de una orilla: se marca en rosa; gatillo para aplicarla. Tipo, medida y alcance están en la misma pestaña |
| Repetir | Gatillo en la pieza. *En círculo* pide un segundo gatillo en el piso, que será el centro |
| Espejo | Gatillo en la pieza. Las direcciones (derecha, al fondo…) son las de quien trae el visor |
| Cortar | El plano sigue al láser; gatillo parte la pieza. *Corte* cambia la dirección |
| Mover sección | Mantén el gatillo y desliza la mano |
| Grip (una mano) | Arrastrar y girar toda la maqueta |
| Grip (dos manos) | Escalar la maqueta |
| A / X | Cambiar entre maqueta y escala real 1:1 |
| Stick de la mano del menú | Caminar |
| Stick de la otra mano | Girar (30°, 45° o suave) |
| B / Y | Deshacer / rehacer (B cancela o borra el último punto) |

## Colaboración: cómo funciona
- Conexión directa entre navegadores (WebRTC) con [Trystero](https://github.com/dmotz/trystero); para encontrarse usa relés públicos de Nostr. No hay servidor propio ni costo.
- Si una red bloquea la conexión directa, hace falta un servidor intermedio (TURN). Crea una cuenta en [Metered](https://www.metered.ca/), copia la dirección de credenciales (`https://TU-APP.metered.live/api/v1/turn/credentials?apiKey=…`) y pégala en *Colaborar* → *¿Tu red bloquea las salas?*. Lleva una clave: se guarda solo en ese navegador y no debe subirse al repositorio.
- *Colaborar* → **Probar mi red** dice si este equipo permite la conexión directa y si el servidor intermedio responde.
- Cada pieza lleva un reloj; si dos personas editan lo mismo, gana el cambio más reciente. *Deshacer* solo deshace tus propios cambios.
- **Mensajes ligeros:** mover o girar manda solo la posición, no la geometría.
- **Reparación automática:** cada pocos segundos las personas comparan un resumen de versiones y se mandan lo que a alguien le falte.
- **Reenvío:** lo que llega se reenvía a los demás, así que si dos personas no logran conectarse entre sí, se ven a través de una tercera.
- **Reconexión:** al recuperar internet, con *Reconectar* o al recargar dentro de la misma sala, tu copia se fusiona con la de los demás en vez de reemplazarse.
- La sala no tiene servidor: el modelo vive en los navegadores. Si todos salen, cada quien conserva su copia; *Volver a la sala…* la reabre con el mismo código.
- Al unirte a una sala distinta, tu modelo anterior queda respaldado en el navegador (*Colaborar* → *Modelos respaldados*). Se guardan hasta 3 modelos propios y la última copia de hasta 3 salas.

## Técnico
`index.html` + `vendor/trystero.js` (Trystero 0.27.0 empaquetado). three.js 0.160 (OrbitControls, TransformControls, WebXR), three-bvh-csg y fflate desde CDN. Sin servidor ni compilación.

- Área: mensaje `area` con versión, igual que las piezas (gana el más reciente); quien trae una versión anterior de la app lo ignora sin romperse.
- Modelo: lista plana de piezas (`box`, `cyl`, `prism`, `mesh`) con `id`, posición, giro, color y, si aplica, grupo `g`.
- Cambios: instantáneas superficiales por gesto; los arreglos (`p`, `pts`) nunca se modifican en sitio.
- Dibujo: solo se redibuja mientras algo cambia (en VR siempre).
- Booleanas: la pieza que se suma o se resta se infla 0.03 mm para evitar caras en el mismo plano, y al terminar se juntan los triángulos coplanares (`simplifyTris`); si el volumen cambiara, se conserva la malla original.
- `solve` revisa que cada booleana quede cerrada (la suma de las áreas con dirección da cero). Si falta una cara, repite la operación con las piezas giradas a otro ángulo.
- Orillas: `faceRuns` saca los tramos rectos del contorno de una cara y `edgeCutter` arma la cuña que se resta (o se suma, en esquinas hacia adentro). Donde dos orillas se encuentran, las cuñas terminan en diagonal.
- Extruir una cara: `regionOf` junta los triángulos del mismo plano, `regionSolid` los vuelve un sólido y se suma o se resta con una booleana, sin perder el giro de la pieza.
- Todo lo que llega de fuera (archivo, guardado o red) pasa por `validObj`, `okId` y `okV` antes de tocar el modelo.
- Pruebas manuales: `#debug` expone `window.__ilustre`; `#local` usa un canal local entre pestañas en vez de WebRTC (`#store=`, `#me=` y `#block=` separan pestañas y simulan enlaces bloqueados).
