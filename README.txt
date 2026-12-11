LLUERA NOTES v15 — MOTOR WHISPER LOCAL (PRUEBA DE INTEGRACIÓN)

Esta versión sustituye Vosk por Transformers.js + Whisper tiny multilingüe (ONNX), ejecutado localmente en el navegador.

INSTALACIÓN
1. Sustituye los archivos de tu GitHub Pages por los de esta carpeta.
2. Mantén juntos index.html, sw.js, manifest.webmanifest y lluera-logo.jpg.
3. Abre la PWA con conexión a Internet la primera vez.
4. Pulsa Preparar cámara + GPS.
5. Pulsa Preparar Whisper y espera a que indique que está preparado. La descarga puede ser grande y tardar.
6. Pulsa Activar voz. Di una frase corta como “derecha tres”. La transcripción se procesa en fragmentos de unos 5 segundos.

PRIVACIDAD Y COSTE
El audio se procesa en el dispositivo; el motor y el modelo se descargan desde CDN/Hugging Face la primera vez. No hay API de pago ni servidor propio.

LIMITACIONES IMPORTANTES
- Esta integración no se ha podido ejecutar aquí en un Samsung real ni descargar el modelo desde este entorno. Por tanto, es una versión de prueba técnica, no una versión certificada como funcional.
- Whisper tiny puede tardar más que el tiempo real y exigir bastante memoria. Si el móvil se queda sin memoria o el navegador cierra la pestaña, reduce la duración de la sesión o detén el reconocimiento.
- El fragmento se procesa después de acumular unos 5 segundos; no es transcripción instantánea.
- La asociación de voz con la curva sigue siendo una heurística GPS y requiere revisión en segunda pasada.
- El vídeo conserva su grabación de audio original aunque el reconocimiento falle.


V16 - CORRECCIÓN DE TRANSCRIPCIÓN
- Corrige el error: WhisperFeatureExtractor esperaba Float32Array y recibía un objeto.
- Las llamadas al pipeline entregan ahora directamente el Float32Array remuestreado a 16 kHz, según la API de Transformers.js.
- Se actualiza la caché del service worker para forzar la nueva versión.
- Mantiene la cámara, GPS a cero, notas, pantalla compacta y resto de funciones.
- Requiere probar descarga/modelo y transcripción real en el Samsung; no se ha podido probar físicamente en el dispositivo.


V17 - AJUSTE DE PANTALLA DE GRABACIÓN
- Aumenta la columna de cámara a aproximadamente el 40% del ancho móvil.
- Aumenta la altura de la vista previa hasta el 49% de la altura de pantalla.
- Reduce tamaño, relleno y tipografía de botones, estadísticas y controles.
- Mantiene la distribución compacta, el GPS a cero y la integración Whisper de v16.
- La disposición debe verificarse visualmente en el teléfono; no se ha probado físicamente en Samsung.


V18 - DIAGNÓSTICO Y NORMALIZACIÓN DE AUDIO
- Actualiza Transformers.js a 3.8.1, cuya documentación ASR acepta Float32Array/Float64Array.
- Fuerza una copia Float32Array del mismo contexto JS antes de llamar al pipeline.
- Normaliza también el fragmento final al detener el reconocimiento.
- El estado muestra tipo y número de muestras enviados a Whisper para facilitar diagnóstico.
- No se ha podido probar la transcripción real en el Samsung; debe validarse en el dispositivo.


V19 - AUDIO WAV Y CÁMARA PRIORITARIA
- Whisper recibe cada fragmento como WAV local mediante URL de objeto; evita el camino de entrada Float32Array que seguía produciendo el error en el teléfono.
- Revoca las URLs temporales después de transcribir.
- La cámara ocupa ahora el 58% del ancho móvil y hasta el 67% de la altura disponible.
- Reduce drásticamente tamaño, padding y altura de los botones.
- Corrige la lista de precaché del service worker y cambia la caché a v19.
- No se ha podido validar la transcripción ni el aspecto visual en el Samsung; es necesaria prueba real.


V20 - GRABACIÓN DIRECTA DE CÁMARA
- Se elimina canvas.captureStream como fuente de vídeo de la grabación.
- MediaRecorder graba directamente las pistas originales de cámara y micrófono.
- La vista previa llama explícitamente a video.play() y comprueba que la cámara entregue dimensiones reales.
- El GPS y las notas siguen guardándose en la aplicación, pero en esta versión no se incrustan sobre el archivo de vídeo; se prioriza recuperar vídeo estable.
- Se mantiene la integración Whisper de v19 (entrada WAV temporal); la transcripción todavía requiere validación real en el Samsung.
- Se actualiza la caché a v20.
