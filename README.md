# Agricultura en la Campiña sevillana con datos abiertos

Proyecto de análisis territorial de los usos del suelo agrario en la comarca agraria de **La Campiña** (Sevilla), con datos abiertos y software libre (QGIS). Esta primera fase se centra en el término municipal de **Marchena**.

![Mapa de usos del suelo de Marchena](salidas/Usos_del_suelo_Marchena_2026.png)
![Ndvi primavera](salidas/ndvi_marchena_primavera.png)
---

## Objetivo

Describir cómo se distribuye el suelo agrario en la Campiña sevillana a partir de fuentes oficiales y abiertas, y sentar la base de un análisis posterior con imágenes de satélite (NDVI) y series climáticas.

Preguntas de esta primera fase:

- ¿Qué superficie ocupa cada uso del suelo en el término de Marchena?
- ¿Qué peso tiene Marchena dentro de su comarca agraria?
- ¿Qué nos indica el NDVI sobre los distintos usos del suelo en primavera? ¿Y en verano?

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
|  Sentinel‑2 L2A, bandas B04 (rojo) y B08 (infrarrojo cercano) fecha 5 de abril de 2026 | Copernicus Browser | [Copernicus Browser](https://browser.dataspace.copernicus.eu/?zoom=5&lat=50.16282&lng=20.78613&demSource3D=%22MAPZEN%22&cloudCoverage=30&dateMode=SINGLE&panel=layers) |

Los datos originales no se incluyen en el repositorio por su tamaño. En [`README_datos.md`](README_datos.md) se explica cómo descargarlos. Todos son datos abiertos; al reutilizarlos hay que citar la fuente según las condiciones de cada organismo (SIGPAC y PNOA se publican con licencia CC BY 4.0).

**Sistema de referencia:** ETRS89 / UTM zona 30N (EPSG:25830).
**Limitaciones sobre NDVI** : resolución de 18 m, una sola fecha, y desviación típica sin ponderar.

## Metodología

1. **Preparación del proyecto** en QGIS 3.44 LTR con SRC EPSG:25830.
2. **Límites administrativos:** carga de términos municipales y comarcas agrarias desde el servicio WFS de DERA (versión 1.0.0) y selección de la comarca agraria de La Campiña.
3. **Recintos SIGPAC:** descarga de los recintos de Marchena (campaña 2026) y clasificación por el campo `uso_sigpac`.
4. **Agrupación de usos** en cinco categorías para facilitar la lectura (expresión completa en [`resultados/clasificacion_suelos.txt`](resultados/clasificacion_suelos.txt)):

   | Categoría | Códigos SIGPAC |
   |---|---|
   | Olivar (con o sin otros cultivos) | OV, OF, OC, FL, VO |
   | Tierra arable e invernaderos | TA, TH, IV |
   | Frutales, viñedos y otros cultivos | OP, FS, FY, VI, CI, CF, CS, CV, FF, FV, VF |
   | Elementos naturales o paisajísticos | PS, PR, PA, FO, AG, EP, MT |
   | No agrario | CA, ED, ZU, IM y resto |

5. **Cálculo de superficies:** área de cada recinto en hectáreas (`$area / 10000`) y suma por uso con *Estadísticas por categorías*.
6. **Porcentajes:** peso de cada uso sobre el total del término (`"sum" / sum("sum") * 100`), y peso de Marchena sobre la superficie de la comarca agraria.
7. **Composición cartográfica:** mapa con leyenda, escala, norte y fuentes, exportado a PDF y PNG.
8. **NDVI de Marchena**: Con las bandas B04 y B08 descargadas previamente se construye el NDVI. Posteriormente, se extrae el NDVI para el municipio de Marchena mediante [´calculadora ráster´]. Además, fue necesario realizar una **reproyección** a EPSG:25830 de algunas capas y **corrección de geometrías** del SIGPAC. Finalmente, se filtraron recintos de al menos 0,5 ha para calcular el NDVI ponderado por superficie por grupo de uso, así como la obtención de algunas estadísticas descriptivas.

## Resultados
### Usos del suelo (SIGPAC 2026)

| Uso del suelo | Superficie (ha) | % del término |
|---|---:|---:|---:|---:|---:|
| Tierra arable e invernaderos | 20.958 | 55,3 % |  
| Olivar (con o sin otros cultivos) | 13.634 | 36,0 % |  
| No agrario (caminos, zonas urbanas, improductivo) | 2.039 | 5,4 % |
| Elementos naturales o paisajísticos | 733 | 1,9 % | 
| Frutales, viñedos y otros cultivos | 508 | 1,3 % |
| **Total (recintos SIGPAC)** | **37.872** | **100 %** |

El total de los recintos SIGPAC (37.872 ha) difiere menos de un 0,1 % de la superficie del término municipal según DERA (37.904 ha).

- Tierra arable y olivar suman cerca del **91 %** del término municipal de Marchena.
- Marchena supone en torno al **7 %** de la superficie de la comarca agraria de La Campiña.

### NDVI de primavera por grupo de uso (Sentinel‑2, 5 de abril de 2026)

| Uso del suelo | NDVI ponderado | Desv. típica | Recintos |
|---|---:|---:|---:|
| Tierra arable e invernaderos | 0,416 | 0,24 | 4.638 |
| Olivar (con o sin otros cultivos) | 0,426 | 0,12 | 3.634 |
| No agrario (caminos, zonas urbanas, improductivo) | 0,314 | 0,13 | 584 |
| Elementos naturales o paisajísticos | 0,595 | 0,15 | 237 |
| Frutales, viñedos y otros cultivos | 0,531 | 0,15 | 123 |

NDVI medio de cada grupo ponderado por la superficie de los recintos. Desviación típica entre recintos, sin ponderar. Solo se incluyen los recintos de al menos 0,5 ha con píxeles de NDVI.

El **NDVI medio** de Tierra arables es parecido al de olivar entorno al 0,42. Sin embargo, la tierra arable presenta una mayor dispersión, esto es debido a que a principios de abril todavía hay cultivos que se encuentran sin cultivar, mientras que otros floren los primeros cereales. El cultivo del olivo tiene una menor dispersión porque se mantiene homogéneo (hoja perenne) todo el año sin dejar la floración de o tras especies en sus proximidades.

También cabe destacar como el **NDVI medio** de las zonas naturales y de los cultivos con frutales superan el 0,5. Esto significa que estas zonas son más densas en vegetación y por ende, buena actividad fotosintética. En contra, las zonas no agrarias el **NDVI medio** se ubica en el 0,31, es decir, vegetación dispersa o escasa. Esto ultimo tiene sentido pues estamos hablando de edificaciones, caminos, carreteras...etc.

Las tablas completas están en la carpeta [`resultados/`](resultados/): `estadisticas_usos_del_suelo_marchena.csv` contiene los 24.298 recintos SIGPAC de Marchena con su uso y superficie en hectáreas. 

## Estructura del repositorio

```
├── README.md
├── README_datos.md
├── campina.qgz
├── salidas/
│   ├── Usos_del_suelo_Marchena_2026.png
│   ├── Usos_del_suelo_Marchena_2026.pdf
|   ├── ndvi_marchena_primavera.png
|   └── ndvi_marchena_primavera.pdf
└── resultados/
    ├── estadisticas_usos_del_suelo_marchena.csv
    ├── comarcas_agrarias.csv
    ├── resumen_marchena.txt
    ├── clasificacion_suelos.txt
    ├── ndvi_por_grupo.csv
    └── ndvi_resumen.txt
```

Para abrir el proyecto de QGIS, descarga los datos según [`README_datos.md`](README_datos.md) y respeta esta estructura de carpetas (el proyecto usa rutas relativas).

## Próximos pasos

- [ ] Teledetección: series de **NDVI** con imágenes Sentinel‑2 (Copernicus) sobre parcelas de olivar y tierra arable. De forma análoga para agosto.
- [ ] Clima: datos diarios de la Red de Información Agroclimática de Andalucía (RIA) y su relación con el vigor de la vegetación.
- [ ] Análisis estadístico en **R** y publicación de un informe reproducible.


## Herramientas

- QGIS 3.44 LTR
- Copernicus Browser

## Autor

**Saúl** · [LinkedIn](https://www.linkedin.com/in/saul-romero-1342263b5) · diciembre de 2026
