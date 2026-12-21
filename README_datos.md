# Descarga de los datos

Los datos originales no se incluyen en el repositorio. Para reproducir el proyecto, descárgalos y guárdalos en una carpeta `datos/` junto al proyecto `campina.qgz`.

## 1. Recintos SIGPAC de Marchena (campaña 2026)

- **Fuente:** Fondo Español de Garantía Agraria (FEGA).
- **Opción A:** complemento **SIGPAC Downloader** de QGIS (*Complementos → Administrar e instalar complementos*). Provincia Sevilla → archivo `41060_rec_2026_..._gpkg.zip` (Marchena).
- **Opción B:** servicio ATOM de descarga por municipio del FEGA: <https://www.fega.gob.es/orig/>
- Descomprimir el `.zip` y guardar el `.gpkg` en la carpeta `datos/`.
- **Licencia:** CC BY 4.0.

## 2. Términos municipales y comarcas agrarias

- **Fuente:** Datos Espaciales de Referencia de Andalucía (DERA) – IECA, Junta de Andalucía.
- **Servicio WFS:** `https://www.ideandalucia.es/services/DERA_g13_limites_administrativos/wfs?`
  - Capas: `g13_01_TerminoMunicipal` y `g13_10_ComarcaAgraria`
  - En QGIS, usar la **versión 1.0.0** del WFS y desmarcar *Solo solicitar objetos que se superpongan con la extensión de la vista*.
- **Alternativa:** descarga en shapefile desde la web de DERA → *Descarga de información* → bloque 13 *Límites administrativos*.

## 3. Ortofotografía PNOA (opcional, solo como fondo)

- **Fuente:** Instituto Geográfico Nacional (IGN).
- **Servicio WMS:** `https://www.ign.es/wms-inspire/pnoa-ma`
- **Licencia:** CC BY 4.0.

## Sistema de referencia

Todas las capas se trabajan en **ETRS89 / UTM zona 30N (EPSG:25830)**.
