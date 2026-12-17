# Voces e imágenes con IA local

> *Dos estudios de escritorio en local, uno de voces sintéticas y otro de imagen y vídeo, que funcionan en tu propia tarjeta gráfica con modelos de licencia comercial y trazabilidad completa de la licencia de cada resultado.*

![Demostración: de la idea a las imágenes, en local](docs/demo.gif)

**Qué problema resuelve**

Crear locuciones, imágenes o vídeos cortos con IA suele exigir créditos y suscripciones, y enviar textos, voces e imágenes a la nube.
Además, cuesta saber después con qué modelo y bajo qué licencia se generó cada resultado.
Estos dos estudios lo hacen todo en el propio PC y dejan constancia del modelo y la licencia de cada resultado.

Código privado; este repositorio es un escaparate.

---

## Vídeo

[▶ Ver la demostración completa (59 s)](https://ivanmm-profesional.github.io/voces-e-imagenes-ia/docs/video/voces-e-imagenes-ia.mp4) · [MP4 en el repositorio](docs/video/voces-e-imagenes-ia.mp4)

## Capturas

| | |
|---|---|
| ![Guion](docs/capturas/01-voces-guion.png) | ![Resultado de voz](docs/capturas/02-voces-resultado.png) |
| *Estudio de Voces: el guion listo para leer con «Voz demo», una voz sintética diseñada en local que no es de ninguna persona.* | *El audio generado, con su forma de onda, sus subtítulos .srt y el control de calidad que regenera los fragmentos cortados.* |
| ![Licencias](docs/capturas/03-voces-licencias.png) | ![Imágenes](docs/capturas/04-imagenes-prompt-y-resultado.png) |
| *Modo comercial: solo se usan motores cuya licencia permite el uso comercial, con su fecha de comprobación.* | *Estudio de Imágenes: un modelo local convierte una idea en español en una descripción detallada y se generan dos variantes.* |
| ![Imagen a vídeo](docs/capturas/05-imagen-a-video-borrador.png) | |
| *Imagen a vídeo: la imagen elegida se convierte en un clip de 5 s.* | |

Demostración con una voz sintética creada para la ocasión y una idea neutra. Las esperas de generación se han recortado en el vídeo: en una RTX 3080, 7 s de audio tardan unos 15 s y dos imágenes, unos 2 minutos en frío.

## Cómo funciona

- **Estudio de Voces:**
  - escribes o cargas un guion, con etiquetas de pausa, tono o velocidad, y eliges una voz;
  - el resultado es un WAV con sus subtítulos;
  - un control de calidad regenera los fragmentos que salen cortados.
- **Voces sintéticas o con permiso:**
  - «Diseñar voz» crea una voz nueva a partir de una descripción;
  - genera tres variantes y **una persona las escucha y elige** antes de guardarla;
  - para clonar una voz hay que confirmar que es propia o que su dueño ha dado permiso;
  - cada audio lleva una marca de agua inaudible de voz sintética.
- **Licencias y trazabilidad:**
  - un registro guarda cada modelo con su licencia y la fecha de comprobación;
  - con el modo comercial solo se usan motores que lo permiten;
  - cada audio se guarda con una ficha: motor, modelo, licencia, origen de la voz y ajustes.
- **Estudio de Imágenes:**
  - la idea se escribe en español y un modelo de lenguaje local la reescribe como descripción detallada, que la persona revisa antes de generar;
  - genera imágenes desde texto o a partir de imágenes de referencia;
  - también anima una imagen como vídeo, reescala vídeos y crea avatares que hablan con un audio del Estudio de Voces.
- **Todo en local, una tarea pesada a la vez:**
  - solo hay un modelo grande en la gráfica;
  - la cola se pausa si la GPU se calienta demasiado o falta memoria;
  - cada resultado guarda su descripción, su semilla y sus tiempos para poder repetirlo.

## Tecnologías

- **Base:** Python, Gradio y PyTorch con CUDA.
- **Voz:** Chatterbox (MIT), Qwen3-TTS (Apache 2.0) y faster-whisper para los subtítulos.
- **Imagen y vídeo:** ComfyUI en modo API con Z-Image Turbo, FLUX.2 klein 4B, Wan 2.2, HuMo y Real-ESRGAN, todos con licencias que permiten uso comercial.
- **Modelo de lenguaje local:** Ollama con Gemma 4 para mejorar las descripciones.
- **Audio y vídeo:** ffmpeg.

---

Más proyectos en [github.com/IvanMM-Profesional](https://github.com/IvanMM-Profesional) · [LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b)

© 2026 Iván Miura Márquez. Todos los derechos reservados.
