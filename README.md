# Bajas de precio en venta

**English:** Asking-price cuts in Colombian for-sale listings

Datos abiertos (CC BY 4.0) de [Aptología](https://www.aptologia.com). Este repositorio copia el dataset tal como se publica en la página original:

**https://www.aptologia.com/estudios/temas/bajas-precio-venta**

42 CSV, 612 filas. Corte noviembre de 2026. Metodología: https://www.aptologia.com/datos/metodologia

Cita sugerida: Aptología (2026). Bajas de precio en venta [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/temas/bajas-precio-venta. Licencia CC BY 4.0.

Contacto: mauro@aptologia.com

---

# Bajas de precio en venta

**English:** Asking-price cuts in Colombian for-sale listings

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/estudios/temas/bajas-precio-venta](https://www.aptologia.com/estudios/temas/bajas-precio-venta)**

## Descripción (ES)
¿Cuántos avisos de venta bajan de precio? Avisos de venta vigentes publicados desde el 14 de octubre de 2026 (cuando empezó el registro diario de precios) con al menos 21 días desde su primer precio. Cobertura: país, ciudad, barrio. Fuente: Avisos recopilados por Aptología.

- Cobertura geográfica: Colombia
- Cobertura temporal / corte: 2026-11-14
- Archivos: 42 CSV (612 filas en total)
- Variables: `estudio`, `nivel`, `lugar`, `nombre`, `segmento`, `pct_bajaron`, `rebaja_mediana`, `pct_subieron`, `avisos`, `avisos_bajaron`

## Description (EN)
Asking-price cuts in Colombian for-sale listings. Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/estudios/temas/bajas-precio-venta

## Metodología / Methodology
- Avisos de arriendo y venta recorridos cada noche en los principales portales e inmobiliarias de Colombia; un mismo inmueble publicado varias veces cuenta una sola vez (dirección, área, precio y huella de fotos).
- Es **precio pedido**, no precio firmado; el arriendo se toma sin administración cuando el aviso la separa. Se descartan precios o áreas imposibles.
- Se usa la **mediana**, no el promedio. Cada cifra trae `n`. Un lugar solo aparece con datos suficientes (15+ avisos por barrio; mínimos declarados en el catastro).
- Catastro: UAECD (Bogotá), IGAC (catastro multipropósito) y catastros de Medellín, Cartagena, Bucaramanga, Pereira y Floridablanca. Nunca se publican datos de un predio o propietario: solo agregados.
- No mide el precio final negociado, los inmuebles sin aviso en internet ni el estado de cada inmueble.
- Metodología completa: https://www.aptologia.com/datos/metodologia

## Archivos y fuente exacta / Files and exact source
| Archivo | URL de origen en aptologia.com | Nota de la fuente |
|---|---|---|
| `data/bajas-precio-venta.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__armenia.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/armenia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__barranquilla.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/barranquilla | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__bello.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/bello | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__bucaramanga.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/bucaramanga | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__cajica.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/cajica | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__cali.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/cali | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__cartagena.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/cartagena | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__chia.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/chia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__cota.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/cota | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__cucuta.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/cucuta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__el-retiro.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/el-retiro | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__envigado.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/envigado | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__floridablanca.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/floridablanca | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__funza.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/funza | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__fusagasuga.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/fusagasuga | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__girardot.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/girardot | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__ibague.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/ibague | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__itagui.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/itagui | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__jamundi.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/jamundi | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__la-calera.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/la-calera | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__la-ceja.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/la-ceja | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__la-estrella.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/la-estrella | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__la-mesa.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/la-mesa | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__madrid.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/madrid | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__manizales.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/manizales | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__medellin.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/medellin | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__mosquera.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/mosquera | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__palmira.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/palmira | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__pasto.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/pasto | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__pereira.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/pereira | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__ricaurte.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/ricaurte | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__rionegro.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/rionegro | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__sabaneta.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/sabaneta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__santa-marta.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/santa-marta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__soacha.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/soacha | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__tocancipa.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/tocancipa | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__tunja.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/tunja | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__villavicencio.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/villavicencio | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__villeta.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/villeta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__yumbo.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/yumbo | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/bajas-precio-venta__zipaquira.csv` | https://www.aptologia.com/estudios/temas/csv/bajas-precio-venta/zipaquira | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/estudios/temas/bajas-precio-venta.

## Cita sugerida / Suggested citation
Aptología (2026). Bajas de precio en venta [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/temas/bajas-precio-venta. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/estudios/temas/bajas-precio-venta
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com
