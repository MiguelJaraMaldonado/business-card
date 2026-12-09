# Tarjeta de presentación digital (GitHub Pages)

## Archivos

| Archivo | Para qué sirve | ¿Tocarlo? |
|---|---|---|
| `_data/contacto.yml` | Tus datos (nombre, teléfono, email, redes, color, foto) | **Sí, es el único** |
| `index.html` | La página de la tarjeta | No |
| `contacto.vcf` | El botón «Guardar contacto» (se rellena solo con tus datos) | No |
| `qrcode.js` | Genera el QR dentro de la página (MIT, Kazuhiko Arase) | No |
| `_config.yml` | Configuración mínima de Jekyll | No |
| `foto.jpg` | Opcional: tu foto cuadrada | Si quieres |

## Publicar (una sola vez)

1. En GitHub: **New repository** → nombre, p. ej. `tarjeta` → **Public** → Create.
2. **Add file → Upload files** → arrastra todo el contenido de esta carpeta
   (incluida la carpeta `_data`) → Commit.
3. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*,
   Branch = `main` / `(root)` → Save.
4. En 1–2 minutos estará en `https://TU-USUARIO.github.io/tarjeta/`.
5. Abre la tarjeta → **Mostrar QR** → descarga el **SVG** (para imprenta) o el **PNG**.

> Si llamas al repositorio `TU-USUARIO.github.io`, la URL será la raíz:
> `https://TU-USUARIO.github.io/`.

## Actualizar los datos

Abre `_data/contacto.yml` en GitHub → icono del lápiz → cambia lo que quieras → Commit.
La página y el contacto descargable se actualizan solos; **el QR y el enlace no cambian**.

## Para que el enlace no cambie nunca

- No renombres el repositorio ni tu usuario de GitHub.
- No borres el repositorio ni lo pases a privado (en cuentas gratuitas, Pages solo funciona con repos públicos).
