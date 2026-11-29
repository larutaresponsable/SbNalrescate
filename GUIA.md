# Cómo publicar Clave Ambiental gratis (GitHub Pages + Google Sheets)

Archivos de esta carpeta:
- `index.html`: la página web.
- `catalogo.csv`: el catálogo inicial (25 fuentes). La página lo usa si no conectas una hoja de Google.
- `GUIA.md`: esta guía.

---

## Paso 1. Publicar la página en GitHub Pages (15 min)

1. Crea una cuenta gratuita en https://github.com.
2. Pulsa **New repository**. Ponle un nombre corto, por ejemplo `clave-ambiental`, márcalo como **Public** y pulsa **Create repository**.
3. En el repositorio vacío, pulsa **uploading an existing file** y arrastra `index.html` y `catalogo.csv`. Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Branch* elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. En 1–2 minutos tu web estará en `https://TU-USUARIO.github.io/clave-ambiental/`.

Ya funciona con el catálogo de `catalogo.csv`. Los pasos 2 y 3 son para alimentarla desde una hoja de cálculo.

## Paso 2. Llevar el catálogo a Google Sheets (10 min)

1. En Google Drive, crea una hoja nueva y ve a **Archivo → Importar → Subir**, elige `catalogo.csv` y selecciona **Reemplazar hoja de cálculo**.
2. Comprueba que la primera fila tiene estas columnas (puedes reordenarlas, pero no cambiar sus nombres):
   `nombre | institucion | url | descripcion | temas | tipos | ambito | formato | nivel | acceso`
3. Ve a **Archivo → Compartir → Publicar en la web**. Elige la pestaña de tu catálogo, el formato **Valores separados por comas (.csv)** y pulsa **Publicar**.
4. Copia el enlace que aparece. Termina en `output=csv`.

## Paso 3. Conectar la hoja con la página (5 min)

1. En GitHub, abre `index.html` y pulsa el ícono del lápiz (**Edit**).
2. Busca (Ctrl+F) `CONFIGURACIÓN` y pega tu enlace entre las comillas de `hojaCSV`:
   ```
   hojaCSV:'https://docs.google.com/spreadsheets/d/e/....../pub?output=csv',
   ```
3. Pulsa **Commit changes**. Desde ahora, todo lo que añadas en la hoja aparece en la web.
   Google tarda unos **5 minutos** en refrescar la versión publicada.

Si la hoja falla o el enlace está mal, la página usa automáticamente `catalogo.csv`, así que nunca queda vacía.

## Cómo llenar la hoja

| Columna | Qué poner | Valores válidos |
|---|---|---|
| nombre | Nombre de la fuente | Texto libre (obligatorio) |
| institucion | Quién la publica | Texto libre |
| url | Enlace | Debe empezar por `https://` (obligatorio) |
| descripcion | Para qué sirve, en una frase | Texto libre |
| temas | Uno o varios, separados por comas | agua, clima, aire, suelo, biodiversidad, residuos, energia, urbano, riesgos |
| tipos | Uno o varios, separados por comas | satelital, monitoreo, estadisticas, cartografia, normativa |
| ambito | Uno | peru, latam, global |
| formato | Cómo vienen los datos | Texto libre (CSV, Raster GeoTIFF, visor web…) |
| nivel | Nivel técnico que exige | 1 (básico), 2 (intermedio), 3 (avanzado) |
| acceso | Uno | libre, registro, pago |

También acepta las etiquetas largas con tildes ("Perú", "Calidad del aire", "Intermedio", "Registro gratuito").
Las filas sin nombre o sin enlace `https://` se ignoran.

## Paso 4 (opcional). Formulario de sugerencias

1. Crea un Google Form con tres preguntas: *Nombre de la fuente*, *Enlace*, *¿Para qué sirve?*
2. Pulsa **Enviar → ícono de enlace**, copia el enlace y pégalo en `formulario:` dentro de `CONFIGURACIÓN`.
   Las respuestas llegarán a una hoja de Google; revisa cada sugerencia y, si la apruebas, cópiala al catálogo.

## Paso 5. Que Google encuentre tu web

1. Entra en https://search.google.com/search-console, pulsa **Añadir propiedad → Prefijo de la URL** y pega la dirección de tu web.
2. Para verificar que eres la dueña, elige **Etiqueta HTML**, copia la línea `<meta name="google-site-verification" ...>` y pégala en `index.html` justo debajo de `<head>`. Guarda y pulsa **Verificar**.
3. En **Inspección de URLs**, pega tu dirección y pulsa **Solicitar indexación**.
4. Comparte el enlace en LinkedIn, en tu perfil y en grupos del sector: los enlaces desde otras webs aceleran que Google la muestre.

Aparecer en los resultados suele tardar de unos días a algunas semanas.

## Más adelante: dominio propio

Si compras un dominio (p. ej. `claveambiental.pe` o `.org`), conéctalo en **Settings → Pages → Custom domain** siguiendo las instrucciones de GitHub. Todo lo demás sigue igual.
