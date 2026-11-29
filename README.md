# Portafolio de Resolución de Desafíos CTF — Ciberseguridad Avanzada

Repositorio académico con los informes técnicos individuales de resolución Capture The Flag (CTF) y laboratorios prácticos de seguridad ofensiva/defensiva ejecutados exclusivamente en entornos locales, aislados y autorizados.

Cada carpeta contiene su propio **Informe Técnico en formato Word (`.docx`) estructurado íntegramente según los 11 apartados oficiales de la Pauta de Evaluación Docente (100 puntos)** junto con sus respectivas evidencias gráficas (`.png`).

---

## Estructura del Repositorio

| # | Carpeta | Desafío / Laboratorio | Herramientas Principales | Estado / Hallazgo Clave |
|---|---|---|---|---|
| 01 | `01_Strings_File_Evidencia_Perdida/` | **CTF: La evidencia perdida** (`evidence.bin`) | `file`, `strings`, `readelf`, `nm`, `xxd` | `FLAG{ELF_DESCUBIERTO}` y `FLAG{STRINGS_ENCONTRO_LA_EVIDENCIA}` |
| 02 | `02_Netcat_El_Registro_Perdido/` | **El registro perdido** (`servidor_ctf.py`) | `nc` (Netcat), `python3` | Puerto `4646/TCP` — `FLAG{consulta_el_servicio_2026}` |
| 03 | `03_Cracking_John_Hashcat/` | **Auditoría de Contraseñas** (`secreto.zip`, `h2.txt`) | `zip2john`, `john`, `hashcat` | `Panda123` (Reto 1) y `Zebras42` (Reto 2, `-m 1800 -a 3`) |
| 04 | `04_CyberChef_Criptografia/` | **Criptografía Multicapa** (3 niveles) | CyberChef (`Base64`, `Hex`, `XOR`, `Vigenère`) | 3 banderas `FLAG{...}` recuperadas |
| 05 | `05_SQL_Injection_Docker/` | **SQL Injection — 2 Niveles** (`sqli-aula2`) | Docker Compose, PHP `PDO`, MariaDB | `AULA{BUSQUEDA_ALTERADA}` y `AULA{LOGIN_SIN_CLAVE}` + remediación PDO |
| 06 | `06_Wireshark_HTTP_Login/` | **Captura de Login HTTP No Seguro** | Wireshark (`http.request.method == "POST"`) | Credenciales expuestas (`admin` / `admin123`) + mitigación TLS |
| 07 | `07_Burp_Suite_Seguridad_Web/` | **La FLAG perdida** (Proxy HTTP) | Burp Suite Community (`Proxy -> Pretty`) | Análisis de intercepción POST y consultas parametrizadas |
| 08 | `08_ExifTool_Operacion_Anatidae/` | **Operación Anatidae** (`20261006_143910.jpg`) | `exiftool`, `sha256sum` | Auditoría temporal, óptica, GPS y detección de *stripping*/recodificación |

---

## Cumplimiento de la Pauta Docente (100 pts)

Todos los documentos `.docx` incluyen de forma estandarizada:
1. **Portada** (Desafío, integrantes, asignatura, docente y fecha)
2. **Introducción**
3. **Análisis inicial** (Observaciones forenses, hashes e hipótesis)
4. **Herramientas utilizadas** (Función, justificación y resultado)
5. **Metodología de resolución** (Comandos, parámetros, salidas e interpretación)
6. **Evidencias** (Capturas integradas paso a paso)
7. **Uso de pistas**
8. **Obtención y validación de la FLAG / Hallazgos**
9. **Análisis del proceso y mitigación en entornos reales**
10. **Análisis ético y marco legal** (Uso autorizado y Ley N.º 21.459 en Chile)
11. **Conclusiones**
