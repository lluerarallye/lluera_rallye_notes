LLUERA NOTES v39 — NAVEGACIÓN REFORZADA

CAMBIOS PRINCIPALES
- La navegación controla ahora la visibilidad de cada pantalla directamente desde JavaScript con prioridad explícita, evitando que reglas CSS de «Crear notas» bloqueen los demás menús.
- Actualizada la caché del service worker. La página principal usa red primero para evitar servir una versión HTML antigua desde caché.
- Eliminado Whisper y todo el reconocimiento automático de voz.
- Una única instancia de MediaRecorder graba simultáneamente la cámara trasera y el micrófono del teléfono.
- El GPS funciona por separado y muestra kilometraje, coordenadas, velocidad y precisión.
- La telemetría se sincroniza con el vídeo dentro de la aplicación mediante marcas de tiempo.
- Las notas se crean manualmente al revisar el vídeo: dirección, curva, referencia, kilometraje y segundo de vídeo. Referencias disponibles: Rasante, Corta, Larga, Se cierra, Se abre, No cortar, Frenar, Puente, Peligro, Cruce, Agua, Gravilla, Barro y Baches.
- La distancia entre referencias se calcula automáticamente según los kilometrajes ordenados.
- Exportación de notas en PDF mediante la función de impresión del navegador.

INSTALACIÓN
Sustituye los archivos de la versión anterior por los de este ZIP en el repositorio de GitHub Pages y espera a que se publique. En Android, abre la web desde HTTPS con Chrome. Si la PWA conserva la versión anterior, cierra la aplicación, abre la web en Chrome y recarga; el service worker tiene una nueva caché.

USO
1. Pulsa Preparar cámara + GPS y concede permisos.
2. Espera a que aparezcan coordenadas y precisión GPS.
3. Pulsa Iniciar grabación y después Detener y guardar.
4. Descarga el vídeo para conservarlo fuera de la memoria temporal de la aplicación.
5. En Crear notas, carga el vídeo si no aparece automáticamente. Pausa en cada referencia, usa la posición actual e introduce el kilometraje manual.
6. Pulsa Crear nota. La distancia desde la referencia anterior se recalcula automáticamente.
7. En PDF, genera el documento e imprime/guarda como PDF.

LIMITACIONES IMPORTANTES
- El GPS del teléfono puede perder señal o desviarse; ninguna aplicación puede garantizar una lectura continua y exacta en cualquier tramo. La app conserva el último punto válido y evita sumar saltos GPS extremos.
- El vídeo y audio no se guardan automáticamente en almacenamiento permanente: descarga el vídeo antes de cerrar o recargar la app.
- La telemetría GPS y las notas se guardan en el almacenamiento local del navegador.
- El vídeo original se graba sin superponer gráficamente el GPS. Los datos GPS aparecen como overlay dentro de la aplicación durante la grabación y la reproducción.
- No se ha probado físicamente en el Samsung del usuario. Hay que hacer una prueba estacionaria y otra en un recorrido corto antes de usarlo en un reconocimiento real.
