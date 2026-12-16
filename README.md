# Cine AR

Aplicación web progresiva para buscar películas y series, consultar en qué plataformas están disponibles en Argentina y llevar una colección personal de títulos vistos y pendientes.

La aplicación consume la API de [The Movie Database (TMDb)](https://www.themoviedb.org/) directamente desde el navegador. No cuenta con backend ni base de datos propia: la información personal se conserva localmente en cada navegador.

## Características

- Búsqueda de películas, series o ambos tipos de contenido.
- Resultados en español argentino y exclusión de títulos todavía no estrenados.
- Disponibilidad en Argentina, agrupada por streaming, gratis, con anuncios, alquiler y compra.
- Selección de plataformas propias para destacar qué títulos están incluidos en las suscripciones del usuario.
- Vista de detalle con sinopsis, géneros, duración o temporadas, calificación TMDb, reparto y tráiler de YouTube cuando está disponible.
- Listas **Ya vi** y **Quiero ver**; las entradas vistas admiten una puntuación de 1 a 5 y etiquetas.
- Filtros y ordenamientos para resultados, diario y pendientes.
- Exportación e importación de respaldos JSON.
- Tema claro, oscuro o según el sistema.
- Soporte PWA: manifiesto, iconos y caché offline del shell de la aplicación.

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Interfaz | HTML5, CSS3 y JavaScript moderno (ES Modules) |
| Datos externos | [TMDb API v3](https://developer.themoviedb.org/reference/intro/getting-started) |
| Persistencia | Web Storage (`localStorage`) |
| Aplicación instalable | Web App Manifest y Service Worker (Cache API) |
| Recursos multimedia | Imágenes de TMDb y enlaces a YouTube para los tráileres |

No se requieren Node.js, npm, un framework ni una base de datos para ejecutar el proyecto.

## Requisitos

- Un navegador moderno con soporte para ES Modules, `localStorage` y Service Workers.
- Una cuenta gratuita de TMDb y un **API Read Access Token**.
- Un servidor HTTP local o un hosting estático. No se debe abrir `index.html` con `file://`, porque el Service Worker y algunas capacidades del navegador requieren HTTP/HTTPS.

## Puesta en marcha

1. Cloná el repositorio y entrá en la carpeta del proyecto.

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd buscador-peli
   ```

2. Creá el archivo de configuración local a partir del ejemplo:

   ```bash
   cp config.example.js config.js
   ```

   `config.js` está ignorado por Git. Aunque la credencial operativa se guarda desde la interfaz, el archivo debe existir para que el Service Worker pueda precachear el shell correctamente.

3. Iniciá un servidor estático. Por ejemplo, con Python 3:

   ```bash
   python3 -m http.server 8080
   ```

4. Abrí [http://localhost:8080](http://localhost:8080).

5. En **Configuración y mis servicios → Conexión con TMDb**, pegá el *API Read Access Token* generado en [la configuración de API de TMDb](https://www.themoviedb.org/settings/api) y seleccioná **Guardar en este dispositivo**.

El token se guarda únicamente en el `localStorage` del navegador actual. La versión actual toma el token utilizado por la app desde el campo de configuración de la interfaz; `config.js` se mantiene como archivo local del shell de la PWA y no reemplaza ese paso.

## API utilizada

La integración se implementa en [`js/api/tmdb.js`](js/api/tmdb.js) y se autentica mediante el encabezado HTTP:

```http
Authorization: Bearer <TMDB_READ_ACCESS_TOKEN>
Accept: application/json
```

| Funcionalidad | Endpoint de TMDb | Uso en Cine AR |
| --- | --- | --- |
| Buscar | `GET /search/multi`, `GET /search/movie` o `GET /search/tv` | Busca por texto con `language=es-AR`; muestra hasta 8 resultados estrenados. |
| Detalle | `GET /movie/{id}` o `GET /tv/{id}` | Solicita `append_to_response=credits,videos` para mostrar reparto y tráiler. |
| Disponibilidad | `GET /movie/{id}/watch/providers` o `GET /tv/{id}/watch/providers` | Obtiene los proveedores de la región `AR`. |

Las imágenes se cargan desde `https://image.tmdb.org/t/p/` usando tamaños `w92`, `w185` o `w342`. La API de TMDb es la fuente de metadatos y disponibilidad; estos datos pueden variar según la región y el momento de consulta.

> TMDb exige atribución. La aplicación la incluye en el pie de página. Este producto utiliza la API de TMDb, pero no está respaldado ni certificado por TMDb.

## Privacidad y seguridad

- No hay servidor intermedio: el token se envía desde el navegador directamente a TMDb.
- No incluyas un token real en archivos versionados ni lo publiques en un sitio público sin un backend que lo proteja.
- Las listas, preferencias, plataformas seleccionadas y token se almacenan en el dispositivo bajo claves `cinear_*` de `localStorage`.
- Borrar los datos del sitio en el navegador elimina esos datos locales. Usá **Exportar respaldo** para conservar una copia.

## Persistencia y respaldos

Los datos personales se almacenan de forma local:

| Clave | Contenido |
| --- | --- |
| `cinear_diary` | Títulos vistos, puntuación, etiquetas y proveedores guardados. |
| `cinear_watchlist` | Títulos pendientes y proveedores guardados. |
| `cinear_my_services` | Plataformas de streaming seleccionadas. |
| `cinear_tmdb_token` | Token de acceso de TMDb. |
| `cinear_theme` | Preferencia de tema. |

El archivo de respaldo tiene el formato `cine-ar-backup`, versión `1`, e incluye las listas **Ya vi**, **Quiero ver** y las plataformas seleccionadas. Al importarlo, se combinan los registros por tipo e identificador de TMDb; los registros coincidentes se actualizan con los datos del archivo.

## Estructura del proyecto

```text
.
├── index.html                 # Estructura de la interfaz
├── styles.css                 # Estilos responsive y temas
├── app.js                     # Orquestación e inicialización
├── config.example.js          # Plantilla de configuración local
├── manifest.webmanifest       # Metadatos de la PWA
├── sw.js                      # Caché del shell y modo offline
├── icons/                     # Iconos de instalación
└── js/
    ├── api/tmdb.js            # Cliente de TMDb
    ├── services/              # Storage, proveedores, tema y backups
    ├── ui/                    # Vistas, pestañas y diálogos
    └── utils/                 # Formateo y portapapeles
```

## Desarrollo

El proyecto no incluye un proceso de compilación ni pruebas automatizadas. Durante el desarrollo, servilo siempre mediante HTTP y recargá la página luego de modificar los módulos.

Si cambiás archivos que el Service Worker precachea, incrementá la constante `CACHE` de [`sw.js`](sw.js) para que los clientes reciban la nueva versión del shell. En las herramientas de desarrollo del navegador podés desregistrar el Service Worker o vaciar el almacenamiento del sitio para probar un estado limpio.

## Limitaciones conocidas

- La disponibilidad depende de TMDb y puede no reflejar cambios inmediatos de cada plataforma.
- El catálogo de plataformas destacadas está orientado a Argentina y se define en `js/services/providers.js`.
- La aplicación funciona offline para recursos previamente cacheados, pero buscar y actualizar detalles requiere conexión a TMDb.
- Al ser una app sin backend, no existe sincronización entre dispositivos ni recuperación remota de las listas.

## Créditos

Los datos, imágenes y disponibilidad de películas y series son provistos por [TMDb](https://www.themoviedb.org/). Los tráileres, cuando existen, enlazan a YouTube.
