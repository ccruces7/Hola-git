# Guía rápida de edición — Sitio Flor'ale

Todo lo que se cambia está al **inicio del `<script>`** en `index.html`, en el bloque marcado **ZONA EDITABLE**. No hace falta tocar el HTML ni el CSS.

## 1. `CONFIG` (datos generales)

| Campo | Qué es | Ejemplo |
|---|---|---|
| `isPreview` | Muestra el aviso "Boceto de vista previa". Ponlo en `false` al publicar. | `false` |
| `brand` | Nombre comercial | `"Flor'ale"` |
| `logo` | Ruta del logotipo (vacío = espacio reservado) | `"img/logo.png"` |
| `tagline` / `heroText` | Frase y texto de la portada | — |
| `heroImage` | Foto principal de la portada | `"img/portada.jpg"` |
| `whatsapp` | Número con lada internacional, **solo dígitos** (vacío = modo demo) | `"52XXXXXXXXXX"` |
| `colors` | Paleta de la marca en hex; toda la página se repinta sola | `accent: "#C2185B"` |
| `address`, `phone`, `instagram` | Datos de contacto | — |
| `hours` | Horarios: `["Día", "Horario"]` | `["Sábado", "9:00 – 17:00"]` |
| `zones` | Zonas de envío | `["Centro", "Norte"]` |
| `mapsEmbedUrl` | Google Maps → Compartir → **Insertar un mapa** → copia solo el valor de `src="..."` | — |
| `mapsLink` | Enlace de "Cómo llegar" (Google Maps → Compartir → Copiar vínculo) | — |

## 2. `OCASIONES`
Categorías del filtro. Cada una tiene `id` (sin espacios ni acentos), `nombre` y `foto`.

## 3. `CATALOGO`
Un bloque por arreglo:
- `nombre`, `flores`, `descripcion`, `etiqueta` (opcional, ej. "Nuevo").
- `ocasiones`: lista de `id` de OCASIONES, ej. `["cumpleanos", "detalles"]`.
- `precios`: `{ clasico: 890, deluxe: 1290, grand: 1790 }`. Usa `null` si no existe ese tamaño.
- `foto` y `fotoAlt` (la segunda aparece al pasar el cursor): ruta propia (`"img/rosas.jpg"`) o ID de Unsplash.

## Fotos
Crea una carpeta `img/` junto a `index.html`, guarda ahí las fotos (de preferencia en JPG o WebP de 1000–1400 px de ancho) y escribe su ruta en los campos `foto`.

## Antes de publicar la versión final
1. `CONFIG.isPreview = false`
2. Borra la línea `<meta name="robots" content="noindex, nofollow" />` del `<head>`.
3. Revisa que `whatsapp` tenga el número real y prueba un botón de pedido.
