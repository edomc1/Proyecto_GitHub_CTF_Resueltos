# Operación Anatidae: La Huella Digital del Pato (Análisis Forense con ExifTool)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_ExifTool_Anatidae.docx`](./Informe_Resolucion_CTF_ExifTool_Anatidae.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Operación Anatidae: La Huella Digital del Pato (Análisis Forense con ExifTool) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
Se analiza forensemente la fotografía original 20261006_143910.jpg (4.266.103 bytes, 4000x3000 px) para resolver las cuatro misiones del caso Operación Anatidae: verificación temporal respecto al nombre del archivo, identificación del hardware y parámetros ópticos, geolocalización GPS en coordenadas decimales e inspección de integridad, MakerNotes, miniaturas y edición posterior, además de construir la FLAG oculta en los metadatos.

## 3. Análisis inicial
El archivo original tiene un peso de 4,26 MB (4.266.103 bytes), resolución nativa de 4000x3000 píxeles (12 MP) y hash SHA-256 700760944a02a157b80eb7cb718ce07fa26f942c7b3c734d3f2bf4a4f9133bac. Contiene un segmento APP1 EXIF (720 bytes) y un paquete APP1 XMP (3.038 bytes). Hipótesis: el volcado completo por grupos con ExifTool revelará tanto los datos físicos del smartphone y ubicación exacta como eventuales rastros de postprocesamiento.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **sha256sum** | Cálculo de resumen criptográfico SHA-256. | Garantizar la cadena de custodia de 20261006_143910.jpg. | SHA-256: 700760944a02a157b80eb7cb718c... |
| **exiftool (-a -u -g1)** | Extracción exhaustiva de etiquetas EXIF, GPS y XMP por grupos. | Auditar marcas de tiempo, cámara, lente, comentarios y edición. | Identificación de Samsung SM-S918B, Photoshop 25.0 y pista en UserComment. |
| **exiftool (-c '%.4f' -GPS:all)** | Conversión directa de coordenadas DMS a formato decimal. | Ubicar el punto geográfico exacto y cumplir el formato de 4 decimales. | Coordenadas -29.9027, -71.2520 (La Serena, Chile; altitud 25 m). |

## 5. Metodología de resolución
### Misión 1: Coincidencia Temporal (Timestamp Check)
Se contrastaron las etiquetas DateTimeOriginal, CreateDate, ModifyDate y OffsetTimeOriginal frente al nombre 20261006_143910.jpg.

```bash
exiftool -time:all -G1 -a -s 20261006_143910.jpg
```

**Interpretación:** Coincidencia exacta al segundo: DateTimeOriginal = 2026:10:06 14:39:10, CreateDate = 2026:10:06 14:39:10 y zona horaria OffsetTimeOriginal = -03:00 (hora de verano de Chile, UTC-3).

### Misión 2: Perfil del Hardware Fotográfico
Se extrajeron los descriptores físicos de cámara, lente y exposición.

```bash
exiftool -Make -Model -LensModel -FNumber -ISO -ExposureTime -FocalLength -FocalLengthIn35mmFormat 20261006_143910.jpg
```

**Interpretación:** Marca: samsung | Modelo exacto: SM-S918B (Galaxy S23 Ultra) | Lente: Samsung Galaxy S23 Ultra Rear Main Camera | Apertura: f/1.7 | ISO: 64 | Exposición: 1/500 s (0.002 s) | Focal real: 6.3 mm (equivalente a 35mm: 23 mm).

### Misión 3: Geolocalización Forense
La imagen NO fue despojada de GPS; conserva coordenadas originales en DMS que se convirtieron a grados decimales con 4 decimales.

```bash
exiftool -c '%.4f' -GPSPosition -GPSLatitude -GPSLongitude -GPSAltitude 20261006_143910.jpg
```

**Interpretación:** 29° 54' 9.72" S, 71° 15' 7.20" W (25 m s.n.m.) -> Decimal: Latitud -29.9027, Longitud -71.2520 (Parque Japonés Kokoro No Niwa, La Serena, Chile).

### Misión 4: Integridad y Minería Oculta
Se verificó la existencia de MakerNotes, miniaturas incrustadas, comentarios ocultos e historial XMP.

```bash
exiftool -a -u -g1 -MakerNotes -ThumbnailImage -PreviewImage -Software -UserComment -XMP-xmpMM:all 20261006_143910.jpg
```

**Interpretación:** No existen MakerNotes ni ThumbnailImage/PreviewImage porque la imagen fue abierta/guardada en Adobe Photoshop 25.0 (Windows) (confirmado en IFD0:Software y XMP History Software Agent, además de xmptk Image::ExifTool 13.59). El campo UserComment oculta la fórmula de la bandera: FLAG{Modelo_Latitud_Longitud_Software}.

## 6. Evidencias
![Figura 1. Extracción real con ExifTool sobre 20261006_143910.jpg (4,26 MB) mostrando hardware, GPS decimal, edición y pista UserComment.](./evidencias/12_exiftool_operacion_anatidae.png)
*Figura 1. Extracción real con ExifTool sobre 20261006_143910.jpg (4,26 MB) mostrando hardware, GPS decimal, edición y pista UserComment.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| UserComment embebido en ExifIFD (0x9286) | Misión 4 (Minería oculta) | Reveló la instrucción exacta: «Pista: FLAG{Modelo_Latitud_Longitud_Software}. Coordenadas en decimal con 4 decimales.» |

## 8. Obtención y validación de la FLAG / Hallazgos
Integrando los cuatro hallazgos forenses verificados en las misiones 1 a 4 y siguiendo el patrón descubierto en UserComment:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **1. Coincidencia Temporal** | `Exacta: 2026-10-06 14:39:10 con Offset -03:00 (UTC-3)` |
| **2. Hardware y Óptica** | `samsung SM-S918B | Samsung Galaxy S23 Ultra Rear Main Camera | f/1.7, ISO 64, 1/500 s, 23 mm (eq. 35mm)` |
| **3. Geolocalización Decimal** | `-29.9027, -71.2520 (Altitud: 25 m — Parque Japonés, La Serena)` |
| **4. Integridad y Software** | `Sin MakerNotes ni miniaturas; editada en Adobe Photoshop 25.0 (Windows)` |
| **FLAG construida (literal EXIF)** | `FLAG{SM-S918B_-29.9027_-71.2520_Adobe Photoshop 25.0 (Windows)}` |
| **FLAG construida (formato snake_case)** | `FLAG{SM-S918B_-29.9027_-71.2520_Adobe_Photoshop_25.0}` |

## 9. Análisis del proceso y mitigación técnica
Trabajar directamente sobre el archivo original de 4,26 MB sin pasar por compresión de mensajería fue determinante para preservar los bloques APP1 EXIF y XMP. La ausencia de MakerNotes de Samsung combinada con el registro XMP de Adobe Photoshop 25.0 confirma manipulación posterior a la captura. Mitigación real: eliminar metadatos sensibles antes de publicar imágenes mediante exiftool -all= archivo.jpg.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
El análisis forense de metadatos EXIF y XMP permitió reconstruir con exactitud cuándo, con qué dispositivo/lente y en qué coordenada exacta se tomó la fotografía, además de probar su paso por software de edición.
