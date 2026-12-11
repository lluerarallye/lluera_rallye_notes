LLUERA NOTES v8 — VÍDEO EN LA APP Y EXPORTACIÓN SOLO PDF

CAMBIOS SOLICITADOS:
- La exportación final de las notas es únicamente PDF. Se ha quitado la exportación GPX, CSV y JSON de la interfaz.
- Al detener la grabación, el vídeo NO se descarga automáticamente.
- Al terminar, el vídeo aparece dentro de la aplicación con controles para reproducirlo.
- El botón «Descargar vídeo» permite descargarlo solo cuando el usuario lo decide.
- El vídeo de la sesión se vincula también al visor de segunda pasada para saltar al instante asociado a cada nota.
- Si se vuelve a abrir la aplicación más tarde, se puede cargar manualmente un vídeo anterior desde el selector de vídeo de la segunda pasada.

FUNCIONES CONSERVADAS:
- Grabación vertical 9:16 con cámara trasera y audio.
- GPS, distancia acumulada, coordenadas y precisión.
- Reconocimiento de voz si el navegador lo soporta.
- Nomenclatura Lluera D/I y G/2/3/4/5.
- Asociación aproximada al cambio de rumbo GPS anterior a la voz.
- Referencias adicionales asociadas a la última curva.
- Segunda pasada: revisar vídeo, saltar a cada nota, editar km, dirección, curva y referencias, marcar revisada.
- Guardado local de notas y track.

CÓMO EXPORTAR EL PDF:
1. Abre la pestaña Exportar.
2. Pulsa «Exportar notas en PDF».
3. En el diálogo de impresión de Android/Chrome, elige «Guardar como PDF» y guarda el documento.

IMPORTANTE:
- El PDF se genera mediante la función de impresión del navegador; Android/Chrome debe ofrecer «Guardar como PDF».
- El vídeo se mantiene en memoria de la página mientras la app siga abierta. Si cierras o recargas la app, el objeto temporal puede perderse; descarga el vídeo si quieres conservarlo fuera de la sesión.
- No se utiliza API ni servicio de pago.
- Esta versión todavía no incorpora IA visual local. La detección automática de curvas sigue siendo una heurística GPS.
- El reconocimiento de voz del navegador puede requerir conexión y no se garantiza completamente offline.
- No se ha probado en carretera ni validado en el Samsung del usuario.

INSTALACIÓN:
1. Descomprime el ZIP.
2. Sustituye los archivos anteriores de GitHub Pages por index.html, manifest.webmanifest, sw.js, lluera-logo.jpg y README.txt.
3. Abre la URL HTTPS. Cierra la PWA anterior y vuelve a abrirla. Si mantiene la caché antigua, limpia los datos del sitio o reinstala la PWA.
No se ha publicado automáticamente en GitHub.
