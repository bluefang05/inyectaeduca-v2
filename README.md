# InyectaEduca v2 — Laboratorio de enfermería

Evolución independiente de InyectaEduca 3D. La carpeta `salud_inyectaeduca_3d` y su publicación anterior se conservan sin cambios.

## Abrir

Abrir `index.html` en Edge, Chrome o Firefox. No requiere servidor, CDN ni instalación. Los recursos gráficos están incluidos. La lectura en voz alta depende de las voces disponibles en el navegador y el sistema; algunas voces pueden requerir conexión.

## Módulos

- Intradérmica: relación piel–dermis, depósito superficial y cuidados específicos del producto.
- Intramuscular: selección individual del dispositivo, trayectoria de referencia y tejido diana.
- Intravenosa periférica: diferencia entre introductor y catéter, asepsia, funcionalidad y vigilancia.
- Montaje de una infusión: prescripción, inspección de solución comercial estéril, equipo, cebado, conexión y vigilancia.

Cada módulo incluye seis etapas, un modelo 3D esquemático, observaciones y errores, materiales, una pregunta con retroalimentación y una lista de comprobación. El módulo de infusión añade un ejercicio aritmético de mL/h y gotas/min con factor del equipo seleccionable. Los resultados no seleccionan tratamiento ni completan una prescripción.

Controles: giro del modelo, corte, animación activada por el usuario, tema claro/oscuro, lectura por etapa, velocidad, pausa, detener e impresión de la guía completa del módulo. Los enlaces con fragmento abren cada módulo: `index.html#id`, `#im`, `#iv`, `#suero`.

`clasico.html` conserva una copia exacta de la versión anterior con sus controles y vía subcutánea. Sus medidas y casos son representaciones didácticas, no prescripciones ni parámetros universales.

## Alcance clínico

Para revisión docente y práctica supervisada, pendiente de validación clínica local. No acredita competencias. Los modelos no tienen escala anatómica; no trasladar sus ángulos de representación IV ni sus distancias a una persona. No incluye preparación de mezclas, pediatría, accesos centrales ni reanimación. «Suero» significa una solución comercial estéril prescrita, no una preparación casera.

La sección de referencias del laboratorio incluye fuentes OMS, CDC y NICE consultadas el 2 de diciembre de 2026. Su inclusión no implica aval institucional. Antes del uso docente formal se requiere revisión del contenido y adecuación al protocolo del centro.

## Recursos

- `index.html`, `enfermeria.css`, `enfermeria.js`: laboratorio nuevo.
- `three.local.js`: Three.js r147 extraído del recurso ya incluido en el simulador anterior; conserva el aviso de licencia MIT y copyright de sus autores.
- `clasico.html`: copia del simulador previo.
- `netlify.toml`: configuración estática para un despliegue independiente. Esta carpeta no está vinculada al sitio anterior.

No se guardan datos clínicos, respuestas ni datos personales. Solo se guarda la preferencia de tema cuando el navegador lo permite.

## Verificación

Comprobación local satisfactoria mediante `scripts/verificar_inyecta_v2.cjs`: cuatro módulos y 24 etapas; estados y geometría de modelos; aritmética y entradas inválidas; existencia de controles y recursos; identidad exacta de la copia clásica respecto al original. Comprobación de sintaxis JavaScript satisfactoria.

La ejecución del navegador para revisión visual quedó bloqueada por el entorno. No se confirmó la apariencia final en escritorio o móvil ni la reproducción de voces reales. El guion `scripts/verificar_inyecta_v2.py` queda disponible para esas comprobaciones en un entorno que permita iniciar Edge con Playwright.
