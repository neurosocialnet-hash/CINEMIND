# CINEMIND

**Haz una pregunta y deja que el cine te responda.**

¿Qué escena le enseñarías a alguien que tiene miedo de empezar de nuevo? CINEMIND convierte preguntas como esta en una búsqueda de escenas de películas. Elige un vídeo público de YouTube y lo acompaña con una breve reflexión en español que conecta la escena con tu pregunta.

Puedes seguir la conversación en la misma pestaña. CINEMIND tiene en cuenta los intercambios recientes e intenta evitar que vuelvas a ver el mismo vídeo.

## Cómo probar la versión 1.0 en Windows

1. Descomprime el paquete CINEMIND V1.0. Actualmente este repositorio contiene la presentación. Para ejecutar la app necesitas el paquete con los archivos del programa.
2. Instala [Python 3](https://www.python.org/downloads/windows/) con el lanzador para Windows.
3. Abre `START.bat`. Si prefieres iniciar el servidor manualmente, ejecuta `python app.py` desde la carpeta del proyecto y abre [CINEMIND en tu equipo](http://127.0.0.1:8765).
4. Introduce tus propias claves de [OpenAI](https://platform.openai.com/api-keys) y [Google Cloud](https://console.cloud.google.com/). Activa YouTube Data API v3 en tu proyecto de Google.
5. Escribe tu pregunta. También puedes usar el micrófono si el navegador lo admite.

Para detener la aplicación, cierra la ventana del servidor.

## Cómo se elige la escena

OpenAI propone búsquedas y selecciona un resultado a partir de los títulos, descripciones y canales que devuelve YouTube. CINEMIND comprueba que el vídeo sea público y permita su inserción. La selección se basa en los metadatos, por lo que el contenido puede diferir de lo esperado. Algunos vídeos tienen restricciones regionales.

## Privacidad y uso

Este prototipo funciona en local. La conversación se mantiene en la memoria de la pestaña. Las consultas se procesan mediante servicios externos sujetos a cuotas y posibles costes. Evita incluir información sensible, compartir claves o exponer el servidor a Internet.

