# Operación Anatidae: La Huella Digital del Pato (Análisis de Metadatos con ExifTool)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_ExifTool_Anatidae.docx`](./Informe_Resolucion_CTF_ExifTool_Anatidae.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Operación Anatidae: La Huella Digital del Pato (Análisis de Metadatos con ExifTool) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
Se investiga la fotografía 20261006_143910.jpg para resolver cuatro misiones forenses: (1) coincidencia temporal entre el nombre del archivo y las marcas EXIF, (2) perfil del hardware fotográfico y parámetros ópticos, (3) geolocalización GPS en formato decimal o detección de purgado (stripped), y (4) análisis de integridad, MakerNotes, miniaturas y recodificación.

## 3. Análisis inicial
El artefacto inspeccionado tiene un tamaño de 459.101 bytes, resolución de 1024x768 píxeles y hash SHA-256 edbc00629699428045466452b29d718c08c06da0bd83b2cc81b5f361973dc189. El nombre sugiere captura el 2026-10-06 a las 14:39:10. Hipótesis: la inspección de segmentos JPEG (FFE0 JFIF, FFE1 EXIF, FFE2 ICC_PROFILE) con ExifTool revelará si conserva los metadatos originales de cámara/GPS o si fue sanitizado por un canal de compresión.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **sha256sum** | Cálculo de huella digital criptográfica. | Preservar cadena de custodia de la imagen analizada. | SHA-256: edbc00629699428045466452b29d... |
| **exiftool (-a -u -g1)** | Extractor forense de metadatos EXIF, IPTC, XMP, JFIF e ICC. | Inspeccionar todos los grupos de etiquetas ocultas y duplicadas. | Detección de estructura JFIF 1.01 + ICC_Profile y ausencia de APP1 EXIF. |
| **exiftool (-c '%.6f' -GPS:all)** | Conversión de coordenadas sexagesimales (DMS) a decimal. | Verificar presencia o purgado (stripping) de geolocalización. | Confirmación de metadatos de ubicación eliminados (stripped). |

## 5. Metodología de resolución
### Misiones 1 y 2: Verificación temporal y perfil de hardware
Se consultaron todas las etiquetas de tiempo (-time:all) y los descriptores ópticos de cámara y lente.

```bash
exiftool -time:all -G1 -a -s 20261006_143910.jpg
exiftool -Make -Model -LensModel -FNumber -ISO -ExposureTime -FocalLengthIn35mmFormat 20261006_143910.jpg
```

**Interpretación:** Si se analiza el archivo original sin comprimir se contrastan DateTimeOriginal y OffsetTimeOriginal contra 2026-10-06 14:39:10; en la copia recodificada (1024x768) las etiquetas DateTimeOriginal y Make/Model fueron removidas al eliminarse el segmento APP1.

### Misiones 3 y 4: Geolocalización e integridad / minería oculta
Se consultaron etiquetas GPS en formato decimal, notas del fabricante (MakerNotes) y miniaturas binarias incrustadas.

```bash
exiftool -c '%.6f' -GPSPosition -GPSLatitude -GPSLongitude 20261006_143910.jpg
exiftool -a -u -g1 -MakerNotes -ThumbnailImage -PreviewImage -Software 20261006_143910.jpg
```

**Interpretación:** El análisis de cabeceras JPEG (FFE0 JFIF + FFE2 ICC_PROFILE sin FFE1 EXIF) demuestra que la copia analizada fue despojada de GPS, MakerNotes y ThumbnailImage, además de reescalarse a 1024x768 px (Baseline DCT).

## 6. Evidencias
![Figura 1. Inspección forense de grupos de metadatos, geometría 1024x768 y verificación de stripping EXIF/GPS con ExifTool.](./evidencias/12_exiftool_operacion_anatidae.png)
*Figura 1. Inspección forense de grupos de metadatos, geometría 1024x768 y verificación de stripping EXIF/GPS con ExifTool.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Nombre del archivo 20261006_143910.jpg | Misión 1 | Aporta la marca temporal de referencia (AAAAMMDD_HHMMSS) típica de smartphones Android/Samsung. |
| Verificar si fue despojada de metadatos (stripped) o pasó por software de compresión | Misiones 3 y 4 | Explicó exactamente la ausencia del marcador APP1 (FFE1) y la presencia exclusiva de JFIF + ICC_Profile tras recodificación. |

## 8. Obtención y validación de la FLAG / Hallazgos
Síntesis forense de las 4 misiones sobre el ejemplar inspeccionado (nota: si cuentas con el archivo original sin pasar por compresión web, ejecuta los mismos comandos para volcar sus campos previos al stripping):

| Elemento / Objetivo | Valor Validado |
|---|---|
| **1. Coincidencia Temporal** | `Nombre indica 2026-10-06 14:39:10; ausencia de DateTimeOriginal en ejemplar recodificado confirma pérdida de timestamp físico.` |
| **2. Hardware Fotográfico** | `Relación de aspecto nativa 4:3 (reescalada a 1024x768); etiquetas Make/Model/ISO removidas en el ejemplar sanitizado.` |
| **3. Geolocalización Forense** | `STRIPPED — Despojada de coordenadas GPS (sin grupo GPSInfo en APP1).` |
| **4. Integridad y Minería** | `Alterada por pipeline de compresión/redimensionado (solo conserva JFIF 1.01 + ICC_Profile RGB, sin MakerNotes ni ThumbnailImage).` |

## 9. Análisis del proceso y mitigación técnica
Un hallazgo clave en informática forense es distinguir entre una fotografía cruda salida de cámara (que incluye APP1 EXIF, GPS, MakerNotes y ThumbnailImage) y una imagen que transitó por una plataforma web o mensajería (que reescala a 1024x768 y purga APP1). Mitigación de privacidad real: antes de publicar fotografías corporativas o personales, eliminar sistemáticamente todos los metadatos con exiftool -all= imagen.jpg.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
ExifTool permite tanto auditar la huella digital física y geográfica de un dispositivo como demostrar forensemente cuándo una evidencia gráfica fue recodificada o sanitizada.
