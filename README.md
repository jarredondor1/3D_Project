# Mi Casa 3D

Recorrido 3D interactivo de la casa en un lote de esquina, hecho con [Three.js](https://threejs.org/). Funciona en computadora y en celular, sin instalar nada.

## Cómo verlo

Abre `index.html` en un navegador o publícalo con GitHub Pages (Settings → Pages → rama `main`, carpeta `/`).

## Qué incluye

- Lote de esquina con calle principal y calle lateral, bordillos, postes con transformador, muros vecinos y el volcán al fondo.
- Vista exterior (esquina, fachada, aérea) y recorrido a pie por dentro.
- Toca o haz clic en el piso para caminar; arrastra para mirar; en celular hay joystick.
- Recorrido guiado por todas las habitaciones.
- Acabados por habitación: 6 tipos de piso y 6 colores de pared (se guardan en el navegador).
- Hora del día, luces interiores, quitar el techo y modo de alta calidad.

## Render

- HDRI real de Poly Haven (CC0, vía `@pmndrs/assets`) mezclado según la hora (día / atardecer) y convertido con `PMREMGenerator` en `scene.environment`.
- Temperatura de color del sol por hora (≈2300 K al amanecer/atardecer, ≈5600 K al mediodía), exposición y reflejos dinámicos.
- Materiales PBR procedurales con `normalMap` y `roughnessMap`: block con juntas hundidas y poros, repello fino, concreto con desgaste, madera barnizada, vidrio físico, pintura automotriz con clearcoat.
- Post-proceso en modo Alta calidad: `RenderPass` → `GTAOPass` (oclusión ambiental) → `UnrealBloomPass` sutil → `OutputPass`.
- Biseles en marcos, repisas, puertas, muebles y escalones.
- Árboles y arbustos reales generados con [EZ-Tree](https://github.com/dgreenheck/ez-tree) (MIT): corteza, hojas y viento; bosque lejano con impostores.
- Palmera con hojas pinnadas, volcán y cerros con relieve (barrancos, cráter, bosque y ceniza) y pickup doble cabina modelada.
- Residencial alrededor de la casa modelo: calles con bordillo amarillo, banquetas, alumbrado LED, 38 lotes numerados (algunos vendidos), parque con glorieta y juegos, muro perimetral, portón con garita, señal de ALTO, pasos de cebra, túmulos y valla de venta.
- Fuera del muro: campo, bosque y casas del pueblo.
- Gente caminando por banquetas y parque, y un asesor conversando con una visitante frente a la casa modelo: personajes y animaciones de [Mixamo](https://www.mixamo.com) (Adobe), comprimidos con glTF-Transform (meshopt + WebP).
- Pickup real: "2022 Toyota Hilux" de [BHP3D](https://sketchfab.com/3d-models/2022-toyota-hilux-82bd37c5065040098fb0b86e07fcb959) en Sketchfab, licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); simplificada y comprimida (41.6 MB → 3.3 MB). Una blanca en la cochera y otra gris de visita.
- Sin parpadeos: se separaron superficies que coincidían (z-fighting) y el plano cercano de la cámara se ajusta a la distancia.

## Medidas

Lote supuesto de 10 m × 22 m, casa de 1 nivel de 117 m² y techo de losa a 2.80 m. Se ajustan en la sección `CONFIG` de `index.html`.
