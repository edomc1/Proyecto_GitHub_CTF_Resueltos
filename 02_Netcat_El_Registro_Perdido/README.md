# Desafío «El registro perdido» (Enumeración e interacción TCP con Netcat)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Netcat.docx`](./Informe_Resolucion_CTF_Netcat.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Desafío «El registro perdido» (Enumeración e interacción TCP con Netcat) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El desafío plantea descubrir un servicio de texto local ejecutándose en 127.0.0.1 dentro del rango autorizado de puertos TCP 4644–4648 y dialogar con su protocolo mediante Netcat para localizar un registro lógico y obtener la FLAG.

## 3. Análisis inicial
Se dispone de servidor_ctf.py (iniciado en Terminal A con --modo reto) y un alcance estrictamente acotado a localhost (127.0.0.1) en los puertos TCP 4644 al 4648, con cierre por inactividad a los 15 segundos. Hipótesis: un barrido TCP rápido con nc -nvz revelará el único puerto en escucha y el banner inicial guiará los comandos válidos.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **Python 3** | Ejecución del servidor local del laboratorio. | Levantar la instancia aislada en Terminal A. | Servicio activo en 127.0.0.1. |
| **Netcat (nc -nvz)** | Escaneo ligero de puertos TCP sin envío de payload. | Determinar qué puerto entre 4644 y 4648 acepta conexiones. | Puerto 4646/TCP identificado como abierto. |
| **Netcat (nc interactivo)** | Cliente TCP de texto plano. | Interactuar en tiempo real con el protocolo del servicio. | Enumeración de registro.txt y lectura de la FLAG. |

## 5. Metodología de resolución
### Etapa 1: Descubrimiento de puerto TCP activo
En la Terminal B se comprobó la conectividad TCP sobre el rango permitido sin resolución DNS (-n), modo verboso (-v), zero-I/O (-z) y espera de 1 segundo (-w 1).

```bash
nc -nvz -w 1 127.0.0.1 4644-4648
```

**Interpretación:** Los puertos 4644, 4645, 4647 y 4648 devolvieron Connection refused; únicamente el puerto 4646 respondió succeeded.

### Etapa 2: Interacción con el protocolo del servicio
Se abrió sesión TCP contra el puerto 4646 consultando primero la ayuda e información disponible.

```bash
nc -n -w 15 127.0.0.1 4646
AYUDA
INFO
LEER registro.txt
SALIR
```

**Interpretación:** AYUDA listó la sintaxis; INFO reveló el archivo lógico registro.txt y LEER registro.txt entregó la bandera oficial.

## 6. Evidencias
![Figura 1. Escaneo de rango 4644-4648, conexión al puerto 4646 y recuperación de la FLAG con Netcat.](./evidencias/05_netcat_servidor_y_cliente.png)
*Figura 1. Escaneo de rango 4644-4648, conexión al puerto 4646 y recuperación de la FLAG con Netcat.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| «Antes de buscar el archivo, escucha lo que dice el servicio» | Al conectar al puerto 4646 | El banner inicial indicó escribir AYUDA para conocer los comandos soportados. |
| «La ayuda del propio servicio describe el protocolo» | Tras enviar AYUDA | Permitió descubrir INFO y la sintaxis exacta LEER <nombre>. |

## 8. Obtención y validación de la FLAG / Hallazgos
La bandera fue devuelta por el socket TCP 127.0.0.1:4646 al ejecutar el comando LEER registro.txt:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Puerto TCP detectado** | `4646 (en 127.0.0.1)` |
| **FLAG validada** | `FLAG{consulta_el_servicio_2026}` |

## 9. Análisis del proceso y mitigación técnica
El timeout de 15 segundos exigía enviar los comandos con rapidez y sin errores tipográficos. Mitigación real: exigir autenticación antes de permitir comandos INFO/LEER, cifrar el transporte mediante TLS y filtrar el acceso de red con firewall.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Netcat demostró ser una herramienta versátil para verificar disponibilidad de puertos TCP y auditar protocolos de aplicación basados en texto de manera transparente y controlada.
