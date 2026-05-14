# Datasets gratis para tu proyecto TIG en Bolivia

> Lista curada de fuentes reales y publicas. Cada vez que uses una, **cita la URL y la fecha de descarga** en el informe.

---

## 1. Limites administrativos

| Fuente | URL | Contenido | Formato |
|---|---|---|---|
| GeoBolivia (oficial) | https://geo.gob.bo | Departamentos, municipios, cantones | Shapefile / WMS |
| GADM | https://gadm.org/download_country.html | Bolivia ADM0-ADM3 | Shapefile / GeoPackage |
| OpenStreetMap (boundary) | https://overpass-turbo.eu | Limites OSM + servicios | GeoJSON |

**Tip**: GeoBolivia siempre es la primera parada. Si esta ahi, esta validado.

---

## 2. Poblacion y socioeconomicos

| Fuente | URL | Contenido |
|---|---|---|
| INE Bolivia | https://www.ine.gob.bo | Censo 2012, proyecciones, mapas tematicos |
| Datos abiertos Bolivia | https://datos.gob.bo | Catalogo gubernamental |

---

## 3. Servicios (salud, educacion)

| Fuente | URL | Contenido |
|---|---|---|
| MinSalud | https://snis.minsalud.gob.bo | Establecimientos de salud |
| MinEducacion | https://siep.minedu.gob.bo | Unidades educativas |
| OpenStreetMap | overpass-turbo.eu | Hospitales, escuelas (depende de mapeo local) |

**Aviso**: estas fuentes no siempre tienen lat/lng publicas. A veces hay que geocodificar nombres.

---

## 4. Vias y transporte

- **OSM** (osm.org) — la mas completa para vialidad urbana.
- **ABC** (Administradora Boliviana de Carreteras) — red fundamental.

---

## 5. Imagenes satelitales (gratis)

| Satelite | Resolucion | Frecuencia | Acceso |
|---|---|---|---|
| Sentinel-2 (ESA) | 10m | 5 dias | Copernicus Open Hub, GEE, AWS |
| Landsat-8/9 (USGS) | 30m | 16 dias | USGS EarthExplorer, GEE |
| MODIS | 250m | diaria | NASA EarthData |
| Sentinel-1 SAR | 10m | 6-12 dias | Copernicus, GEE |
| PlanetScope | 3m | diaria | de pago (excepto programa NICFI tropical = gratis) |

**Recomendado para tesis y trabajos**: **Google Earth Engine** (https://earthengine.google.com). Gratis para academia. Vas a evitar descargar GB de datos.

---

## 6. Capas tematicas especiales

| Fuente | URL | Contenido |
|---|---|---|
| NASA FIRMS | https://firms.modaps.eosdis.nasa.gov | Focos de calor (incendios) actualizado cada 1 hora |
| Hansen Global Forest Change | https://glad.umd.edu | Perdida de bosque anual mundial |
| WorldPop | https://worldpop.org | Poblacion estimada 100m grid |
| OpenAlex / OpenStreetMap | varias | Edificaciones, lugares |
| SENAMHI | senamhi.gob.bo | Datos clima (mas dificil de acceder) |
| ANH | https://www.anh.gob.bo | Concesiones hidrocarburos |
| INRA | https://www.inra.gob.bo | Catastro rural (acceso restringido) |

---

## 7. Tile servers publicos para usar como base

| Servicio | URL | Capas |
|---|---|---|
| OpenStreetMap | tile.openstreetmap.org/{z}/{x}/{y}.png | Base raster |
| Bispace (catedra) | https://tiles.bispace.tech/catalog | Municipios, departamentos, incendios |
| Mapbox / MapTiler | requieren API key gratis | Bases mas bonitas |

---

## 8. Cosas que evitar

- **Datos comerciales sin licencia**: no descargues catastros privados sin permiso.
- **OSM para limites administrativos**: a veces estan desactualizados, mejor GeoBolivia.
- **Imagenes "lindas" sin metadata**: si no podes citar fecha y satelite, no las uses en informe.
- **Capas sin SRID claro**: si no sabes la proyeccion, no la metas a tu proyecto.

---

## 9. Como validar que un dataset publico es confiable

Checklist rapida:
1. ¿Tiene fecha de actualizacion?
2. ¿Cita la fuente original?
3. ¿Tiene metadata (autor, licencia, SRID)?
4. ¿La cobertura geografica es la que necesito?
5. ¿La escala es razonable para mi pregunta? (no usar 1:1,000,000 para responder algo a nivel barrio)

Si 3 de 5 son SI, el dato es usable. Si menos, mejor buscar otra fuente.
