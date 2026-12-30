# lirio-voces

Voces descargables de la app Lirio. Cada archivo `.lirv` es una voz completa (todas las frases de las meditaciones guiadas), que la app baja cuando alguien la elige en Ajustes.

- `v1/voz-<id>.lirv`: un archivo por voz. El formato está en el repositorio de la app (`movil/src/dominio/voz/paquete.ts`).
- La app las pide a `https://raw.githubusercontent.com/studioscyberia/lirio-voces/main/v1/`.
- Si cambia el texto de una frase, se regraba y se sube una carpeta nueva (`v2/`), para no romper las versiones instaladas.
