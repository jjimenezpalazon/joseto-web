# joseto-web

Web personal de José Tomás Jiménez Palazón (Joseto), Product Manager.

**En producción:** https://joseto-web.vercel.app

Una sola página en HTML, CSS y JS puro, sin frameworks ni build: todo está en `index.html` (más `privacidad.html`). Es código abierto: puedes usarlo como base para tu propia web.

## Ramas y entornos

- `staging` → entorno de pruebas en Vercel (URL de preview de la rama, protegida con login de Vercel). Aquí van todos los cambios. Añade `?prod` a la URL para ver cómo quedará en producción.
- `main` → producción (https://joseto-web.vercel.app). Solo entra lo revisado en staging, mediante pull request de `staging` a `main`.

En producción, el botón del CV, el vídeo de la portada y las fotos de Contacto solo aparecen cuando existen sus archivos (mientras no hay vídeo, la portada muestra la ventana «mi-2026-en-datos»). En staging y en local se ven siempre.

## Archivos que se añaden a mano

- `cv.pdf`: CV exportado desde Canva.
- `video.mp4` (vertical 9:16, < 10 MB) y `poster.jpg`: vídeo de presentación de la portada.
- `foto-1.jpg`, `foto-2.jpg`, `foto-3.jpg` (verticales 4:5, < 300 KB): fotos de Contacto.

## Ver en local

Abre `index.html` en el navegador, o sirve la carpeta:

```sh
python3 -m http.server 8000
```

## Privacidad

- La web no usa cookies y no hace peticiones a terceros: las fuentes se sirven desde `fonts/`.
- La medición con Amplitude solo se carga si el visitante la acepta en el banner propio. En staging y en local no se envía nada (los eventos salen en la consola).

## Licencia

- **Código** (HTML, CSS y JavaScript): [MIT](LICENSE).
- **Contenido personal: no se puede reutilizar.** Los textos, el CV, las fotos, el vídeo y mi imagen personal son míos y no están cubiertos por la licencia MIT. Si usas este repo como base, sustitúyelos por los tuyos.
- **Fuentes** (`fonts/`): Instrument Sans y JetBrains Mono, bajo la [SIL Open Font License 1.1](fonts/OFL-InstrumentSans.txt).
