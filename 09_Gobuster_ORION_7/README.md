# Desafío CTF: ORION-7 (Enumeración de Contenido Web con Gobuster)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Gobuster_ORION7.docx`](./Informe_Resolucion_CTF_Gobuster_ORION7.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Desafío CTF: ORION-7 (Enumeración de Contenido Web con Gobuster) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El desafío ORION-7 simula el portal público en migración de una instalación subterránea ficticia desplegada localmente en Docker (http://localhost:8080). El objetivo es descubrir recursos no enlazados dejados por el operador K. Vidal mediante enumeración externa con Gobuster y reconstruir la FLAG dividida en tres fragmentos: FLAG{fragmento1_fragmento2_fragmento3}.

## 3. Análisis inicial
El contenedor se publica exclusivamente en 127.0.0.1:8080 y las reglas exigen resolverlo desde fuera sin inspeccionar la imagen Docker. En el reconocimiento inicial, el código fuente de / contiene un comentario HTML con FLAG{n0_t4n_r4p1d0} (señuelo) y /robots.txt declara Disallow: /personal/, donde una nota de K.V. indica la existencia de una carpeta oculta sin listado de directorio que conserva un respaldo.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **curl / Navegador** | Inspección de HTML, robots.txt y cabeceras HTTP. | Efectuar reconocimiento pasivo inicial y leer recursos puntuales. | Detección de bandera señuelo, /personal/ y lectura de fragmentos. |
| **Gobuster (modo dir)** | Fuzzing y descubrimiento de directorios, extensiones y User-Agent. | Localizar rutas ocultas (/archive, config.bak y /core/console) con common.txt. | Descubrimiento completo de las 3 rutas que alojan la FLAG. |
| **SecLists (common.txt)** | Diccionario estándar de rutas web comunes. | Proveer vocabulario efectivo en inglés para las pasadas de Gobuster. | Coincidencia exacta con archive, config y console. |
| **base64** | Decodificador de texto en terminal. | Revertir el campo nota_operador hallado dentro de config.bak. | Obtención del fragmento 2, la ruta /core/ y el User-Agent SENTINEL/2.1. |

## 5. Metodología de resolución
### Etapa 0: Reconocimiento inicial y descarte de señuelo
Se inspeccionó el HTML de la portada y el archivo /robots.txt.

```bash
curl -s http://localhost:8080/ | grep 'FLAG'
curl -s http://localhost:8080/robots.txt
curl -s http://localhost:8080/personal/
```

**Interpretación:** Se descartó el señuelo FLAG{n0_t4n_r4p1d0} y se obtuvo contexto clave en /personal/: existe una carpeta oculta sin índice con un archivo de respaldo sin borrar.

### Etapa 1: Enumeración básica de directorios e interpretación de HTTP 403
Se ejecutó Gobuster en modo dir sobre la raíz empleando common.txt.

```bash
gobuster dir -u http://localhost:8080/ -w /usr/share/seclists/Discovery/Web-Content/common.txt
curl -s http://localhost:8080/archive/
```

**Interpretación:** Gobuster detectó /archive (301 -> /archive/ con código 403). Al consultar /archive/, la página personalizada 403 entregó el fragmento 1/3: n4d4.

### Etapa 2: Enumeración dirigida no recursiva con extensión de respaldo (-x bak)
Dado que Gobuster no entra recursivamente por defecto y el operador mencionó un respaldo, se lanzó una segunda pasada sobre /archive/ añadiendo -x bak.

```bash
gobuster dir -u http://localhost:8080/archive/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x bak
curl -s http://localhost:8080/archive/config.bak
```

**Interpretación:** Se descubrió /archive/config.bak (Status 200). Al decodificar nota_operador con base64 -d se obtuvo el fragmento 2/3: 3st4, además de revelar la ruta /core/ y el User-Agent requerido SENTINEL/2.1.

### Etapa 3: Enumeración con User-Agent personalizado (-a)
Sin el User-Agent del agente de monitoreo, /core/ responde 404. Se ejecutó Gobuster sobre /core/ especificando -a 'SENTINEL/2.1'.

```bash
gobuster dir -u http://localhost:8080/core/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -a "SENTINEL/2.1"
curl -s -A "SENTINEL/2.1" http://localhost:8080/core/console/
```

**Interpretación:** Gobuster descubrió /core/console (301). Al solicitar /core/console/ con curl -A 'SENTINEL/2.1' se obtuvo el fragmento 3/3: 0cult0.

## 6. Evidencias
![Figura 1. Reconocimiento inicial, hallazgo de /archive (fragmento 1: n4d4) y extracción de /archive/config.bak con -x bak (fragmento 2: 3st4).](./evidencias/13_gobuster_orion7_etapas1_2.png)
*Figura 1. Reconocimiento inicial, hallazgo de /archive (fragmento 1: n4d4) y extracción de /archive/config.bak con -x bak (fragmento 2: 3st4).*

![Figura 2. Descubrimiento de /core/console con -a 'SENTINEL/2.1' (fragmento 3: 0cult0) y ensamblado de la FLAG final.](./evidencias/14_gobuster_orion7_etapa3_flag.png)
*Figura 2. Descubrimiento de /core/console con -a 'SENTINEL/2.1' (fragmento 3: 0cult0) y ensamblado de la FLAG final.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Pista 1 y 2: Revisar robots.txt y usar common.txt | Etapas 0 y 1 | Guiaron hacia /personal/ y la detección del directorio /archive. |
| Pista 3 y 4: Leer bien el error 403 y probar extensiones con -x | Etapas 1 y 2 | Permitieron recuperar el fragmento 1 en el 403 y localizar config.bak en /archive/. |
| Pista 5: «Ustedes son lo que su User-Agent dice que son» | Etapa 3 | Confirmó el uso del parámetro -a 'SENTINEL/2.1' en Gobuster y -A en curl. |

## 8. Obtención y validación de la FLAG / Hallazgos
Uniendo en orden los tres fragmentos verificados en el servidor local http://localhost:8080:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Señuelo descartado (HTML raíz)** | `FLAG{n0_t4n_r4p1d0}` |
| **Fragmento 1 (/archive/ — HTTP 403)** | `n4d4` |
| **Fragmento 2 (/archive/config.bak — Base64)** | `3st4` |
| **Fragmento 3 (/core/console/ — User-Agent SENTINEL/2.1)** | `0cult0` |
| **FLAG FINAL VALIDADA** | `FLAG{n4d4_3st4_0cult0}` |

## 9. Análisis del proceso y mitigación técnica
El desafío ilustró tres errores graves de seguridad por oscuridad: confiar en que rutas no enlazadas no serán descubiertas, dejar archivos .bak accesibles bajo el webroot y usar el encabezado User-Agent como control de acceso. Mitigación real: no almacenar respaldos (.bak, .old, .env) dentro del directorio público de Nginx, exigir autenticación criptográfica real (mTLS, tokens o sesiones) en lugar de filtrar por User-Agent y usar páginas de error genéricas sin información sensible.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Gobuster demostró cómo combinar diccionarios estándar, búsqueda por extensiones (-x) y cabeceras personalizadas (-a) para auditar exhaustivamente la superficie expuesta de un servidor web.
