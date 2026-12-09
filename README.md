# Prueba de un reconocedor de voz que corre en el navegador

Página de prueba: lee un texto en voz alta y la página muestra qué palabras leyó bien, cuáles cambió y cuáles
omitió. La voz se convierte en texto **dentro del navegador**, con un modelo de voz en español que se descarga una
vez (unos 40 MB). No envía audio ni texto a ningún servidor y no guarda nada.

Sirve para comprobar si funciona en tabletas, iPad, Chromebook, celulares y distintos navegadores.

## Componentes de terceros (licencia Apache 2.0, texto en `LICENSE-APACHE-2.0.txt`)

- `vosk.js`: [vosk-browser](https://github.com/ccoreilly/vosk-browser) 0.0.8, sin cambios.
- `modelo-es.tar.gz`: modelo `vosk-model-small-es-0.42` de [Vosk](https://alphacephei.com/vosk/models)
  (© 2022-2050 AC Technologies LLC), sin cambios, empaquetado en .tar.gz.
