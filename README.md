# TARAREO MUSIC — Prototipo 0.1

Primera versión experimental de la aplicación independiente TARAREO MUSIC.

## Qué incluye
- Grabación de audio desde el micrófono del navegador.
- Detección experimental de tono y notas.
- Visualización de la melodía detectada.
- Reproducción sintetizada.
- Acompañamiento musical básico.
- Exportación WAV.

## Ejecutar en GitHub Codespaces
1. Crea un repositorio nuevo llamado `TarareoMusic`.
2. Sube `index.html`, `README.md` y la carpeta `.devcontainer`.
3. Abre el repositorio en GitHub Codespaces.
4. En la terminal ejecuta:

   ```bash
   python3 -m http.server 8000
   ```

5. En la pestaña **Ports**, abre el puerto `8000` en el navegador.
6. Acepta el permiso de micrófono cuando el navegador lo solicite.

El micrófono requiere un contexto seguro (HTTPS o localhost). La URL de vista previa de Codespaces normalmente se sirve mediante HTTPS.

## Limitaciones conocidas de esta versión
- El reconocimiento de notas es experimental y puede confundirse con ruido, reverberación o notas muy breves.
- La composición usa síntesis sencilla y reglas musicales básicas; no es todavía un sistema generativo avanzado.
- El audio se procesa localmente en el navegador.

## Siguiente etapa
Probar con grabaciones reales y mejorar la detección de notas, la segmentación y la afinación antes de ampliar el motor de acompañamiento.
