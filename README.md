# ConversorIA

Convierte tus archivos a Markdown en el navegador. Aplicación web de un solo fichero (antes «Conversor a Markdown»).

**Usar la app:** https://fborrasumh.github.io/conversor/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21423393.svg)](https://doi.org/10.5281/zenodo.21423393)

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- Convierte hasta 20 archivos por cola, cada uno por separado, a Markdown: Word (.docx), PDF, PowerPoint (.pptx, con notas del ponente), Excel (.xlsx/.xls, una tabla por hoja), HTML, CSV/TSV, JSON, XML, texto, Markdown, código fuente (en bloque con su lenguaje) e imágenes (incrustadas o, con OCR, como texto).
- PDF: extrae el texto página a página; si apenas tiene texto (un escaneo), aplica OCR automáticamente. Se puede forzar el OCR y elegir los idiomas del texto (12) y cuántas páginas se procesan en paralelo.
- Si la conversión especializada falla, por defecto muestra el archivo como texto plano con un aviso; también hay modo estricto y modo «siempre texto plano», y se pueden reintentar los errores.
- Editor de Markdown con vista previa, copia y descarga; descarga de todos en .zip, fusionados en un solo .md o uno por uno. Pegar con Ctrl+V: archivos a la cola, HTML convertido a Markdown y texto al editor.
- Cola reordenable (arrastrando o por nombre, tamaño o estado), historial de las últimas 20 tandas con búsqueda, y un ejemplo que funciona sin internet.

## Sin IA

Pese al nombre, ConversorIA no usa ningún modelo de IA ni necesita clave: toda la conversión la hace el código en tu navegador.

## Privacidad

Tus archivos no se suben a ningún servidor. La cola, las ediciones y el historial se guardan solo en este navegador (IndexedDB). Desde internet solo se descarga el programa: los lectores de Word, PDF, Excel, PowerPoint y HTML (cdnjs / jsDelivr) la primera vez que abres uno de esos formatos, y el motor de OCR Tesseract.js con sus datos de idioma (unos 10-20 MB por idioma la primera vez). La política de seguridad de la página impide cualquier otra conexión.

## Límites

- El OCR puede equivocarse, sobre todo con escaneos de baja calidad, columnas o tablas: revisa siempre el resultado.
- Las tablas pierden celdas combinadas y formatos; los PDF pierden la maquetación (títulos, columnas) y las imágenes incrustadas; en Word se conservan títulos, listas, negritas, enlaces y tablas.
- Los CSV se leen con coma; los separados por punto y coma quedan en una sola columna.
- Sin conexión solo se convierten los formatos que no necesitan lector externo (texto, Markdown, CSV/TSV, JSON, XML, código e imágenes sin OCR).
- Los archivos originales no se guardan: tras recargar la página, para reintentar un error hay que volver a subir el archivo.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. (2026). *ConversorIA* (v2.0.0) [Software]. https://doi.org/10.5281/zenodo.21423393

## Licencia

MIT. Véase [LICENSE](LICENSE).
