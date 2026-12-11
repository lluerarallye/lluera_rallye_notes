# Lluera Notes — MVP v1

Aplicación web progresiva independiente para tomar notas durante reconocimientos.

## Publicación en GitHub Pages
1. Crea un repositorio nuevo, por ejemplo `lluera-notes`.
2. Sube `index.html`, `manifest.webmanifest` y `sw.js` a la raíz de la rama `main`.
3. En Settings → Pages, selecciona Deploy from a branch, `main` y `/ (root)`.
4. Abre la URL HTTPS desde Chrome en Android y usa «Añadir a pantalla de inicio».

## Uso
1. Abre en HTTPS. Permite cámara, micrófono y ubicación.
2. Pulsa «Preparar cámara y GPS».
3. Inicia grabación. El vídeo incluye el audio y el kilometraje superpuesto.
4. Nico selecciona tipo/indicación y pulsa «Marcar referencia».
5. Detén la grabación: el navegador descarga un archivo WebM.
6. Revisa las referencias, edita km/texto y exporta CSV/TXT/JSON.

## Límites importantes de esta primera versión
- El GPS suma distancias entre posiciones con precisión declarada de 30 m o mejor y filtra saltos grandes. No sustituye a un tripmaster calibrado.
- Las marcas guardan el segundo transcurrido de la grabación, no insertan capítulos dentro del vídeo.
- Las referencias se guardan en el almacenamiento local del navegador. Exporta una copia JSON periódicamente.
- El vídeo se descarga al detener la grabación; no se guarda dentro de la app.\n- El archivo final se genera en vertical 9:16. La aplicación no fuerza la pantalla en horizontal ni gira la imagen.\n- El vídeo muestra distancia acumulada y coordenadas GPS (latitud/longitud), junto con la precisión estimada.
- No se garantiza grabación con pantalla bloqueada ni compatibilidad idéntica en todos los navegadores.
- La orientación horizontal se solicita cuando el navegador lo permite. Si no, gira físicamente el móvil.
- Probar cámara, audio, GPS y duración de grabación en el Samsung antes de usarlo en un reconocimiento real.
