# CTF: La evidencia perdida (Análisis estático: file y strings)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Strings_File.docx`](./Informe_Resolucion_CTF_Strings_File.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | CTF: La evidencia perdida (Análisis estático: file y strings) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
Se analiza el artefacto evidence.bin recuperado de un laboratorio, bajo la restricción estricta de emplear únicamente análisis estático en Linux sin ejecutar el archivo, con el objetivo de determinar su verdadero formato y recuperar las dos banderas ocultas (FLAG 1 y FLAG 2).

## 3. Análisis inicial
El archivo recibido posee extensión genérica .bin, tamaño de 16.672 bytes y hash SHA-256 70d732c7a394a3472374200ffdf33970a9b04e30a50ca7787d8aad6aa4ecdc85. La nota del investigador advierte que la extensión puede mentir. Hipótesis: corresponde a un binario compilado renombrado cuyas secciones de solo lectura contienen las banderas.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **sha256sum / xxd** | Integridad criptográfica y lectura de magic bytes. | Confirmar cabecera binaria sin ejecutar el archivo. | Magic bytes 7f 45 4c 46 (.ELF) verificados. |
| **file** | Identificación de formato real mediante libmagic. | Resolver la Fase 1 descubriendo la arquitectura del archivo. | ELF 64-bit LSB PIE executable (x86-64), not stripped. |
| **readelf / nm** | Inspección de cabeceras ELF y tabla de símbolos. | Localizar nombres de variables globales compiladas. | Símbolos phase1, decoy2 y final_flag detectados. |
| **strings / grep** | Extracción y filtrado de cadenas imprimibles con offset. | Recuperar texto en .rodata y descartar señuelos. | Obtención exacta de FLAG 1 y FLAG 2. |

## 5. Metodología de resolución
### Fase 1: Verificación de magic bytes e identificación ELF
Se calculó el hash SHA-256 y se inspeccionó la firma mágica del binario.

```bash
sha256sum evidence.bin
xxd -g 1 -l 16 evidence.bin
file evidence.bin
```

**Interpretación:** El archivo no es un flujo de datos arbitrario sino un ejecutable Linux ELF64 PIE sin strippear.

### Fase 2: Inspección de símbolos y extracción de cadenas (.rodata)
Se listaron los símbolos y se volcaron las cadenas con su desplazamiento hexadecimal.

```bash
nm -n evidence.bin | grep -E 'decoy|phase1|final_flag'
strings -n 4 -t x evidence.bin | grep 'FLAG{' | grep -v -E 'SENUELO|no_es_la'
```

**Interpretación:** Se descartaron 3 señuelos previos y se aislaron las dos banderas reales en .rodata.

## 6. Evidencias
![Figura 1. Identificación de cabecera ELF64 mediante xxd y file.](./evidencias/01_evidencia_fase1_file.png)
*Figura 1. Identificación de cabecera ELF64 mediante xxd y file.*

![Figura 2. Inspección de cabecera ELF y tabla de símbolos con readelf y nm.](./evidencias/02_evidencia_cabecera_simbolos.png)
*Figura 2. Inspección de cabecera ELF y tabla de símbolos con readelf y nm.*

![Figura 3. Volcado de sección .rodata mostrando metadatos, señuelos y FLAGS.](./evidencias/03_evidencia_fase2_strings.png)
*Figura 3. Volcado de sección .rodata mostrando metadatos, señuelos y FLAGS.*

![Figura 4. Validación filtrada de FLAG 1 y FLAG 2.](./evidencias/04_evidencia_flags_validadas.png)
*Figura 4. Validación filtrada de FLAG 1 y FLAG 2.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| «La extensión puede mentir...» | Inicio Fase 1 | Motivó el uso inmediato de file y xxd sobre los primeros bytes. |
| «Herramientas principales: file y strings» | Fase 1 y Fase 2 | Confirmó la ruta de resolución estática sin necesidad de ejecución. |
| «Sigue buscando entre las strings» | Lectura de .rodata | Permitió superar los 3 señuelos hasta hallar FLAG_FINAL en 0x2210. |

## 8. Obtención y validación de la FLAG / Hallazgos
Las banderas se encontraron en la sección .rodata del ejecutable ELF64, respaldadas por los símbolos phase1 y final_flag:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **FLAG 1 (offset 0x212c)** | `FLAG{ELF_DESCUBIERTO}` |
| **FLAG 2 (offset 0x2210)** | `FLAG{STRINGS_ENCONTRO_LA_EVIDENCIA}` |

## 9. Análisis del proceso y mitigación técnica
La principal dificultad radicó en discriminar las tres cadenas señuelo colocadas antes de las respuestas reales. Combinar strings -t x con nm resultó óptimo. Mitigación real: evitar secretos hardcodeados en el código fuente (CWE-798), usar gestores de secretos en tiempo de ejecución y compilar binarios de producción con strip --strip-all.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
El desafío demostró que las extensiones no definen el formato real de un artefacto y que el análisis estático con file, readelf y strings permite extraer evidencia crítica sin comprometer el entorno por ejecución de binarios desconocidos.
