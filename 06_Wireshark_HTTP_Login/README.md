# Análisis de Tráfico de Red: Captura de Login HTTP No Seguro con Wireshark

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Wireshark_HTTP.docx`](./Informe_Resolucion_CTF_Wireshark_HTTP.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Análisis de Tráfico de Red: Captura de Login HTTP No Seguro con Wireshark |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El desafío consiste en levantar un servidor HTTP local de prueba (Codigo_levantar_http_local.py en el puerto 8090), capturar en vivo con Wireshark un inicio de sesión y demostrar cómo viajan expuestas las credenciales cuando no existe cifrado TLS.

## 3. Análisis inicial
El script Python levanta un formulario HTML en http://127.0.0.1:8090 que envía usuario y password mediante el método POST hacia /login sin capa SSL/TLS. Hipótesis: al capturar en la interfaz correspondiente y filtrar peticiones HTTP POST, el cuerpo application/x-www-form-urlencoded mostrará las credenciales en texto claro.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **Python http.server** | Servidor HTTP local de laboratorio (puerto 8090). | Generar tráfico controlado de autenticación en el propio equipo. | Recepción de peticiones GET / y POST /login. |
| **Wireshark** | Analizador de protocolos de red y captura de paquetes. | Inspeccionar encabezados IP, TCP, HTTP y carga útil del formulario. | Aislamiento del paquete POST y lectura directa de credenciales. |

## 5. Metodología de resolución
### Etapa 1: Inicio de captura y envío de credenciales de prueba
Se inició el servidor local en 127.0.0.1:8090, se activó la captura en Wireshark (interfaz Loopback / tarjeta activa) y se envió el formulario de login.

```bash
python3 Codigo_levantar_http_local.py
# Navegador: http://127.0.0.1:8090 -> Envío de formulario POST /login
```

**Interpretación:** Wireshark registró el handshake TCP y los paquetes HTTP correspondientes.

### Etapa 2: Filtrado y extracción del tesoro
Se aplicó un filtro de visualización para aislar únicamente el envío del formulario e inspeccionar la pestaña HTML Form URL Encoded.

```bash
Filtro Wireshark:
http.request.method == "POST"
```

**Interpretación:** Se identificaron las IPs involucradas y los campos usuario y password en texto plano.

## 6. Evidencias
![Figura 1. Paquete HTTP POST /login filtrado en Wireshark revelando usuario y contraseña en texto claro.](./evidencias/10_wireshark_http_post_login.png)
*Figura 1. Paquete HTTP POST /login filtrado en Wireshark revelando usuario y contraseña en texto claro.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Aislar el método de envío del formulario | Análisis en Wireshark | El filtro http.request.method == "POST" descartó el ruido ARP/DNS/TCP dejando solo el login. |

## 8. Obtención y validación de la FLAG / Hallazgos
Respuestas exactas a las tres interrogantes planteadas en el desafío:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **IP de Origen y Destino** | `127.0.0.1 -> 127.0.0.1 (Loopback, TCP 8090) | En LAN: IP cliente (ej. 192.168.1.x) -> IP servidor HTTP` |
| **Filtro para aislar el login** | `http.request.method == "POST"` |
| **Tesoro (Credenciales)** | `usuario = "admin"  |  password = "admin123"` |

## 9. Análisis del proceso y mitigación técnica
HTTP transmite encabezados y cuerpos POST en claro a través de la red, exponiéndolos ante cualquier captura pasiva en el mismo segmento. Mitigación real: migrar obligatoriamente a HTTPS (TLS 1.3), configurar cabeceras HSTS y redirigir todo tráfico del puerto 80 al 443.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Cualquier formulario de autenticación transmitido sobre HTTP carece de confidencialidad; el cifrado de transporte TLS es indispensable incluso en redes internas.
