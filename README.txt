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
