# Agricultura en la Campiña sevillana con datos abiertos

Proyecto de análisis territorial de los usos del suelo agrario en la comarca agraria de **La Campiña** (Sevilla), con datos abiertos y software libre (QGIS). Esta primera fase se centra en el término municipal de **Marchena**.

![Mapa de usos del suelo de Marchena](salidas/Usos_del_suelo_Marchena_2026.png)

---

## Objetivo

Describir cómo se distribuye el suelo agrario en la Campiña sevillana a partir de fuentes oficiales y abiertas, y sentar la base de un análisis posterior con imágenes de satélite (NDVI) y series climáticas.

Preguntas de esta primera fase:



- ¿Qué superficie ocupa cada uso del suelo en el término de Marchena?
- ¿Qué peso tiene Marchena dentro de su comarca agraria?

## Zona de estudio

- **Comarca:** La Campiña (comarca agraria, provincia de Sevilla), según la delimitación de los Datos Espaciales de Referencia de Andalucía (DERA).
- **Municipio analizado:** Marchena (unas 37.900 ha).
- **Contexto:** Andalucía se divide en 55 comarcas agrarias; Marchena representa en torno al 7 % de la superficie de La Campiña.

## Datos y fuentes

| Datos | Fuente | Acceso |
|---|---|---|
| Recintos SIGPAC 2026 (usos del suelo agrario) | FEGA – Ministerio de Agricultura, Pesca y Alimentación | Servicio ATOM de descarga por municipio / complemento *SIGPAC Downloader* de QGIS |
| Términos municipales y comarcas agrarias | DERA – Instituto de Estadística y Cartografía de Andalucía (IECA) | Servicio WFS `DERA_g13_limites_administrativos` |
| Ortofotografía PNOA | Instituto Geográfico Nacional (IGN) | Servicio WMS `https://www.ign.es/wms-inspire/pnoa-ma` |

Los datos originales no se incluyen en el repositorio por su tamaño. En [`datos/README_datos.md`](datos/README_datos.md) se explica cómo descargarlos. Todos son datos abiertos; al reutilizarlos hay que citar la fuente según las condiciones de cada organismo (SIGPAC y PNOA se publican con licencia CC BY 4.0).

**Sistema de referencia:** ETRS89 / UTM zona 30N (EPSG:25830).

## Metodología

1. **Preparación del proyecto** en QGIS 3.44 LTR con SRC EPSG:25830.
2. **Límites administrativos:** carga de términos municipales y comarcas agrarias desde el servicio WFS de DERA (versión 1.0.0) y selección de la comarca agraria de La Campiña.
3. **Recintos SIGPAC:** descarga de los recintos de Marchena (campaña 2026) y clasificación por el campo `uso_sigpac`.
4. **Agrupación de usos** en cinco categorías para facilitar la lectura:

   | Categoría | Códigos SIGPAC |
   |---|---|
   | Olivar | OV, OF, OC |
   | Herbáceos (tierra arable) | TA, TH |
   | Otros leñosos | OP, FS, FY, VI, CI |
   | Pastos y forestal | PS, PR, PA, FO |
   | No agrario | CA, ED, ZU, IM, AG y resto |

5. **Cálculo de superficies:** área de cada recinto en hectáreas (`$area / 10000`) y suma por uso con *Estadísticas por categorías*.
6. **Porcentajes:** peso de cada uso sobre el total del término (`"sum" / sum("sum") * 100`), y peso de Marchena sobre la superficie de la comarca agraria.
7. **Composición cartográfica:** mapa con leyenda, escala, norte y fuentes, exportado a PDF y PNG.

## Resultados

| Uso del suelo | Superficie (ha) | % del término |
|---|---|---|
| Tierra arable | _completar desde `resultados/usos_marchena.csv`_ | 55,3 % |
| Olivar | _completar desde `resultados/usos_marchena.csv`_ | 36 % |
| Otros usos (otros cultivos, espacios naturales, zonas urbanas) | _completar_ | 9 % |
| **Total** | **~37.900** | **100 %** |

- Tierra arable y olivar suman cerca del **91 %** del término municipal de Marchena.
- Marchena supone en torno al **7 %** de la superficie de la comarca agraria de La Campiña.

Las tablas completas están en la carpeta [`resultados/`](resultados/).

## Estructura del repositorio

```
├── README.md
├── salidas/
│   ├── Usos_del_suelo_Marchena_2026.png
│   └── Usos_del_suelo_Marchena_2026.pdf
├── resultados/
│   ├── comarcas_agrarias.csv
|   ├── estadisticas_marchena.csv
|   ├── clasificacion_suelos.txt
│   └── resumen_marchena.txt

└── campina.qgz
└── datos/
    └── README_datos.md
```

Para abrir el proyecto de QGIS, descarga los datos según `datos/README_datos.md` y respeta esta estructura de carpetas (el proyecto usa rutas relativas).

## Próximos pasos

- [ ] Teledetección: series de **NDVI** con imágenes Sentinel‑2 (Copernicus) sobre parcelas de olivar y tierra arable.
- [ ] Clima: datos diarios de la Red de Información Agroclimática de Andalucía (RIA) y su relación con el vigor de la vegetación.
- [ ] Análisis estadístico en **R** y publicación de un informe reproducible.


## Herramientas

- QGIS 3.44 LTR

## Autor

**Saúl** · [LinkedIn](www.linkedin.com/in/saul-romero-1342263b5) · diciembre de 2026
