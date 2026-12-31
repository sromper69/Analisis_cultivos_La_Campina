# Descarga de los datos

Los datos originales no se incluyen en el repositorio. Para reproducir el proyecto, descárgalos y guárdalos **en la misma carpeta que `campina.qgz`**, con los nombres indicados. El proyecto usa rutas relativas y buscará las capas ahí.

## 1. Recintos SIGPAC de Marchena (campaña 2026)

- **Fuente:** Fondo Español de Garantía Agraria (FEGA).
- **Opción A:** complemento **SIGPAC Downloader** de QGIS (*Complementos → Administrar e instalar complementos*). Provincia Sevilla → archivo `41060_rec_2026_20251215_gpkg.zip` (Marchena).
- **Opción B:** servicio ATOM de descarga por municipio del FEGA: <https://www.fega.gob.es/orig/>
- Descomprimir el `.zip` y dejar el archivo `41060_rec_2026_20251215.gpkg` junto a `campina.qgz`.
- **Licencia:** CC BY 4.0.

## 2. Términos municipales y comarcas agrarias

- **Fuente:** Datos Espaciales de Referencia de Andalucía (DERA) – IECA, Junta de Andalucía.
- **Términos municipales:** descarga en shapefile desde la web de DERA → *Descarga de información* → bloque 13 *Límites administrativos*. Descomprimir la carpeta `094-dera-13-limites-administrativos/` junto a `campina.qgz`.
- **Comarcas agrarias:** el proyecto las lee directamente del servicio WFS, no hace falta descargarlas:
  - URL: `https://www.ideandalucia.es/services/DERA_g13_limites_administrativos/wfs?`
  - Capa: `g13_10_ComarcaAgraria`
  - En QGIS, usar la **versión 1.0.0** del WFS y desmarcar *Solo solicitar objetos que se superpongan con la extensión de la vista*.

## 3. Ortofotografía PNOA (opcional, solo como fondo)

- **Fuente:** Instituto Geográfico Nacional (IGN).
- **Servicio WMS:** `https://www.ign.es/wms-inspire/pnoa-ma` (el proyecto la carga directamente, no hace falta descargarla).
- **Licencia:** CC BY 4.0.

## 4. NDVI: 
- **Fuente**: Sentinel‑2 L2A, bandas B04 (rojo) y B08 (infrarrojo cercano), fecha 5 de abril de 2026, descargadas del Copernicus Browser, con unos 18 m de píxel por el límite de descarga. Fue necesario pasar todas las capas al sistema de referencia del proyecto así como realizar correcciones geométricas de los recintos. 

- Crear una cuenta gratuita en https://dataspace.copernicus.eu.
- En el Copernicus Browser, buscar Sentinel‑2 L2A del 5/4/2026 con todo el término de Marchena en pantalla.
- Download image → Analytical: formato TIFF (32-bit float), resolución High, sistema UTM, capas Raw B04 y B08.
- Guardar las bandas en la carpeta Browser_images/ junto a campina.qgz.

## Sistema de referencia

Todas las capas se trabajan en **ETRS89 / UTM zona 30N (EPSG:25830)**.
