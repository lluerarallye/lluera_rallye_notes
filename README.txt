LLUERA NOTES v10 — MOTOR LOCAL DE VOZ VOSK (INTEGRACIÓN EXPERIMENTAL)

CAMBIO PRINCIPAL:
- Se sustituye SpeechRecognition / webkitSpeechRecognition del navegador por Vosk-Browser (WebAssembly).
- Utiliza el mismo flujo de audio del micrófono que ya está abierto para grabar el vídeo; no solicita un segundo micrófono.
- El audio se procesa en el dispositivo después de descargar el motor y el modelo español.
- El modelo español pequeño de Vosk ocupa aproximadamente 39 MB. La primera descarga requiere conexión; después Vosk trabaja localmente.
- La interfaz separa «Preparar reconocimiento» de «Activar voz» y no muestra «escuchando» hasta que el motor se haya cargado.

USO:
1. Abre Lluera Notes desde HTTPS y con conexión a internet la primera vez.
2. Pulsa «Preparar cámara + GPS» para conceder permisos de cámara y micrófono.
3. En Reconocimiento de voz, pulsa «Preparar reconocimiento». Espera a que descargue y cargue Vosk y el modelo español.
4. Pulsa «Activar voz».
5. Inicia el vídeo. Di «derecha tres», «izquierda gancho» o referencias.
6. Comprueba la transcripción antes de usarlo en un reconocimiento real.

COSTE Y PRIVACIDAD:
- No usa API de pago ni servidor de transcripción.
- La descarga inicial del motor y del modelo es gratuita; el tráfico de datos móviles depende de tu tarifa.
- Tras descargar el modelo, la inferencia de voz se ejecuta localmente en el teléfono.
- El script Vosk-Browser se carga desde jsDelivr y el modelo desde el servidor oficial Vosk. Se necesita internet para la primera carga, salvo que el navegador conserve la caché.

LIMITACIONES / HONESTIDAD:
- Esta integración no se ha podido ejecutar ni probar en el Samsung del usuario desde este entorno.
- El modelo pequeño de español está publicado por Vosk como modelo ligero para móviles; su precisión con ruido de motor, copiloto y rally debe validarse en carretera.
- La página oficial informa que los modelos pequeños rondan 50 MB y requieren aproximadamente 300 MB de memoria en ejecución. El modelo español pequeño figura con 39 MB. Ver https://alphacephei.com/vosk/models
- La biblioteca Vosk-Browser documenta el uso de WebAssembly, AudioBuffer y el evento de resultados. Ver https://github.com/lichess-org/vosk-browser
- La URL del paquete tar.gz del modelo debe estar disponible en el servidor Vosk. Si falla la descarga, el estado de la app mostrará el error; no simula que escucha.
- El navegador puede suspender procesos si la pantalla se apaga o la app queda en segundo plano.
- No se garantiza rendimiento en tiempo real hasta probarlo en el dispositivo.

RESTO DE FUNCIONES:
Mantiene grabación de vídeo vertical, GPS, notas, revisión de vídeo, corrección de kilometraje y exportación PDF.
- Añade botón «Poner GPS a 0.000 km»: reinicia el contador de distancia sin borrar el track GPS ni las notas ya registradas. Crea un nuevo punto de referencia a 0 km en la posición actual si el GPS tiene precisión válida. No incorpora todavía IA visual para detectar curvas.

INSTALACIÓN:
Descomprime el ZIP y sustituye los archivos de GitHub Pages por index.html, manifest.webmanifest, sw.js, lluera-logo.jpg y README.txt.
No se ha publicado automáticamente en GitHub.
