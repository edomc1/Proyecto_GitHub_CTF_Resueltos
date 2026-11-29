# Portafolio Completo de Resolución de Desafíos CTF (9/9) — Ciberseguridad Avanzada

Repositorio académico con la totalidad de los **9 desafíos Capture The Flag (CTF) y laboratorios prácticos** del curso resueltos, verificados y documentados en entornos locales, aislados y autorizados.

Cada carpeta contiene:
- **Informe renderizado en GitHub (`README.md`)** con las capturas incrustadas para revisión directa en el navegador.
- **Informe Técnico descargable en Word (`.docx`)** estructurado íntegramente según los **11 apartados oficiales de la Pauta de Evaluación Docente (100 puntos)**.
- **Carpeta `evidencias/`** con todas las capturas en formato `.png`.

---

## Índice General de Desafíos (9/9)

| # | Desafío / Carpeta | Herramientas Principales | Hallazgo / Bandera Validada |
|---|---|---|---|
| 01 | [**CTF: La evidencia perdida (`evidence.bin`)**](./01_Strings_File_Evidencia_Perdida/) | `file`, `strings`, `readelf`, `nm`, `xxd` | `FLAG{ELF_DESCUBIERTO}` y `FLAG{STRINGS_ENCONTRO_LA_EVIDENCIA}` |
| 02 | [**El registro perdido (`servidor_ctf.py`)**](./02_Netcat_El_Registro_Perdido/) | `nc` (Netcat), `python3` | Puerto `4646/TCP` — `FLAG{consulta_el_servicio_2026}` |
| 03 | [**Auditoría de Contraseñas (`secreto.zip` y `h2.txt`)**](./03_Cracking_John_Hashcat/) | `zip2john`, `john`, `hashcat` | `Panda123` y `Zebras42` (`-m 1800 -a 3`) |
| 04 | [**Criptografía Multicapa con CyberChef**](./04_CyberChef_Criptografia/) | CyberChef (`Base64`, `Hex`, `XOR`, `Vigenère`) | `FLAG{cyb3r_ch3f_m4st3r}`, `FLAG{v1g3n3r3_m4st3r}`, `FLAG{mult1_l4y3r_h4ck3r}` |
| 05 | [**SQL Injection — 2 Niveles (`sqli-aula2`)**](./05_SQL_Injection_Docker/) | Docker Compose, PHP `PDO`, MariaDB | `AULA{BUSQUEDA_ALTERADA}` y `AULA{LOGIN_SIN_CLAVE}` |
| 06 | [**Captura de Login HTTP No Seguro**](./06_Wireshark_HTTP_Login/) | Wireshark (`http.request.method == "POST"`) | Credenciales `admin` / `admin123` + mitigación TLS |
| 07 | [**La FLAG perdida (Proxy HTTP)**](./07_Burp_Suite_Seguridad_Web/) | Burp Suite Community (`Proxy -> Pretty`) | Auditoría de petición `POST` y remediación `PDO` |
| 08 | [**Operación Anatidae (`20261006_143910.jpg`)**](./08_ExifTool_Operacion_Anatidae/) | `exiftool`, `sha256sum` | `SM-S918B`, `-29.9027, -71.2520`, `Adobe Photoshop 25.0 (Windows)` |
| 09 | [**ORION-7 (`Gobuster`)**](./09_Gobuster_ORION_7/) | `gobuster` (`dir`, `-x bak`, `-a`), `curl`, `base64` | `FLAG{n4d4_3st4_0cult0}` |

---

## Estructura Evaluativa Aplicada (Pauta Oficial — 100 pts)

1. **Portada** · 2. **Introducción** · 3. **Análisis inicial** · 4. **Herramientas utilizadas** · 5. **Metodología de resolución** · 6. **Evidencias** · 7. **Uso de pistas** · 8. **Obtención y validación de la FLAG** · 9. **Análisis del proceso y mitigación** · 10. **Análisis ético (Ley 21.459)** · 11. **Conclusiones**.
