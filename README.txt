LLUERA NOTES v21 — GRABACIÓN PRIMERO, TRANSCRIPCIÓN DESPUÉS

- Durante el tramo solo se graban cámara y micrófono con MediaRecorder.
- No se ejecuta Whisper ni procesamiento de audio durante la grabación.
- El GPS se registra en paralelo como telemetría con marcas de tiempo.
- Al reproducir el vídeo dentro de la aplicación, distancia y coordenadas se muestran sincronizadas.
- Tras guardar vídeo y audio, pulsa «Transcribir audio guardado y crear notas».
- Whisper se descarga y ejecuta únicamente después de la grabación.
- Revisa las notas y expórtalas a PDF desde la pestaña Exportar.
- La telemetría GPS se puede descargar como JSON.

IMPORTANTE
El archivo WebM descargado es la grabación original de cámara y micrófono. La capa GPS se muestra sincronizada al reproducir dentro de Lluera Notes, pero no se incrusta físicamente en el archivo descargado. La telemetría puede descargarse por separado en JSON.

INSTALACIÓN
1. Descomprime el ZIP.
2. Sustituye en GitHub Pages index.html, sw.js, manifest.webmanifest y lluera-logo.jpg.
3. Abre la PWA desde HTTPS en Chrome.
4. Pulsa «Preparar cámara + GPS» y concede cámara, micrófono y ubicación.
5. Graba y detén. Espera a que aparezca «Vídeo y audio guardados».
6. Solo entonces pulsa «Transcribir audio guardado y crear notas».
7. Revisa las notas y exporta el PDF.

PRIVACIDAD Y COSTE
No se envía audio a un servicio de transcripción de pago. La biblioteca y el modelo se descargan desde CDN/Hugging Face cuando se solicita el procesamiento; el audio se procesa en el navegador.

VALIDACIÓN
No se ha podido probar físicamente en el Samsung. Antes de un reconocimiento real, haz una prueba estacionaria de 30–60 segundos y comprueba vídeo, sonido, GPS, reproducción sincronizada y transcripción. No usar en competición hasta validar la continuidad de grabación, precisión GPS y exportación.
