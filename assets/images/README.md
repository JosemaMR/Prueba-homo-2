# Recursos visuales

Esta carpeta está preparada para incorporar las imágenes definitivas del proyecto. Actualmente no contiene fotografías ni reconstrucciones: todos los espacios de la web son placeholders CSS y no representan fósiles reales.

## Archivos previstos

| Archivo | Uso en la web | Tipo de recurso pendiente |
|---|---|---|
| `hero-hominin.jpg` | Imagen protagonista de portada | Imagen principal autorizada del proyecto |
| `postcranial-fossils.jpg` | Línea temporal, lámina 01 | Fotografía/documentación del material postcraneal, si se aporta |
| `orbital-structure.jpg` | Anatomía, lámina 01 | Detalle o ilustración anatómica documentada |
| `optic-canal.jpg` | Anatomía, lámina 02 | Detalle o ilustración anatómica documentada |
| `nasal-cavity.jpg` | Anatomía, lámina 03 | Detalle o ilustración anatómica documentada |
| `paleoenvironment.jpg` | Apartado de contexto ambiental | Recurso ambiental autorizado y debidamente identificado |
| `skull-reconstruction.jpg` | Reserva para futuras actualizaciones | Reconstrucción artística o recurso por definir; no se muestra todavía |
| `excavation-site.jpg` | Reserva para futuras actualizaciones | Fotografía de excavación por aportar; no se muestra todavía |
| `phylogenetic-diagram.svg` | Contexto evolutivo | Diagrama que se añadirá cuando exista una propuesta filogenética documentada |

## Cómo añadir una imagen

1. Copia el archivo en esta carpeta y respeta el nombre previsto o actualiza la ruta en `index.html`.
2. Sustituye el bloque `<figure class="media-placeholder">` correspondiente por un `<figure>` con `<img src="assets/images/nombre-del-archivo.jpg" ...>` y su `<figcaption>`.
3. Escribe un `alt` que describa únicamente lo que se ve, sin atribuir al material una identificación o interpretación no confirmada.
4. Añade autoría, procedencia y licencia en el apartado **Créditos de imagen**.
5. Usa `loading="lazy"` en las imágenes situadas fuera de la portada y define `width` y `height` para reducir saltos de diseño.

No presentes ilustraciones generadas como fotografías de fósiles. Identifica expresamente cualquier reconstrucción artística o imagen conceptual.
