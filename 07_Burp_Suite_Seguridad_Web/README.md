# La FLAG perdida (Seguridad Web y Auditoría HTTP con Burp Suite)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Burp_Suite.docx`](./Informe_Resolucion_CTF_Burp_Suite.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | La FLAG perdida (Seguridad Web y Auditoría HTTP con Burp Suite) |
| **Integrantes** | Eduardo Manzano Castillo |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 04-11-2026 |

## 2. Introducción
El desafío «La FLAG perdida» evalúa la auditoría del proceso de autenticación de un portal web de laboratorio mediante el proxy de intercepción Burp Suite Community Edition, verificando cómo la manipulación de parámetros HTTP POST en tránsito expone una vulnerabilidad de falta de parametrización SQL y permite recuperar la bandera oculta.

## 3. Análisis inicial
El portal dispone de un formulario de acceso con dos campos obligatorios (username y password) enviado por HTTP POST hacia index.php. Hipótesis: al capturar la solicitud POST con Proxy -> Intercept y analizar sus parámetros en la vista Pretty antes de que lleguen al servidor, se comprobará si el backend concatena directamente el campo username en la sentencia SQL.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **Burp Suite Community (Proxy)** | Proxy HTTP local de intercepción y edición de peticiones. | Capturar la solicitud POST /index.php antes de enviarla al backend. | Intercepción y modificación exitosa del parámetro username en Pretty. |
| **Navegador integrado de Burp** | Cliente Chromium preconfigurado hacia el proxy de Burp. | Navegar al portal del laboratorio y visualizar la respuesta tras Forward. | Visualización de «Acceso Concedido» y obtención de la FLAG oficial. |

## 5. Metodología de resolución
### Etapa 1: Carga del portal y captura del envío HTTP POST
Se abrió el navegador desde Proxy -> Open browser, se cargó el formulario de acceso y se activó Intercept on para detener el envío de credenciales aleatorias de prueba.

```text
1. Proxy -> Open browser -> Cargar formulario de acceso
2. Ingresar credenciales de prueba y activar 'Intercept on'
```

**Interpretación:** Burp Suite detuvo la petición POST hacia index.php mostrando sus cabeceras y el cuerpo application/x-www-form-urlencoded.

### Etapa 2: Modificación del parámetro en vista Pretty y Forward
En la subpestaña Pretty del panel Request se modificó el valor del campo username aplicando una condición booleana verdadera seguida de comentario SQL, y se presionó Forward / Intercept off.

```text
Parámetro modificado en Pretty (línea 16 del Request):
username='+or+1=1--+-&password=1234
```

**Interpretación:** El servidor procesó la consulta concatenada sin verificar la contraseña, respondiendo «Acceso Concedido» y mostrando la bandera CTF{PHP_SQLi_Byp4ss_M4st3r}.

## 6. Evidencias
![Figura 1. Intercepción de la petición POST en la pestaña Pretty de Burp Suite Community modificando el parámetro username.](./evidencias/11a_burp_intercept_post.png)
*Figura 1. Intercepción de la petición POST en la pestaña Pretty de Burp Suite Community modificando el parámetro username.*

![Figura 2. Respuesta «Acceso Concedido» en el navegador integrado de Burp Suite revelando CTF{PHP_SQLi_Byp4ss_M4st3r}.](./evidencias/11b_burp_flag_obtenida.png)
*Figura 2. Respuesta «Acceso Concedido» en el navegador integrado de Burp Suite revelando CTF{PHP_SQLi_Byp4ss_M4st3r}.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Pista 1: Activar el interceptar después de abrir la URL HTTP | Inicio de la captura | Evitó interceptar peticiones previas del navegador y aisló directamente el POST del login. |
| Pista 2 y 3: Editar en PRETTY dentro de PROXY la condición booleana | Edición del cuerpo POST | Confirmó la sintaxis exacta sobre el campo username codificado para formularios URL-encoded. |

## 8. Obtención y validación de la FLAG / Hallazgos
Tras reenviar (Forward) la solicitud modificada desde Burp Suite, el portal confirmó acceso autorizado y desplegó la bandera en pantalla:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Vulnerabilidad demostrada** | `Inyección SQL por concatenación directa en parámetro POST username` |
| **FLAG validada** | `CTF{PHP_SQLi_Byp4ss_M4st3r}` |

## 9. Análisis del proceso y mitigación técnica
El ejercicio comprueba empíricamente que las restricciones del lado cliente carecen de valor defensivo frente a un proxy interceptor como Burp Suite. Mitigación real: implementar obligatoriamente consultas preparadas (PDO::prepare() con parámetros vinculados), validar credenciales en el servidor mediante password_verify() sobre hashes bcrypt/Argon2id y cifrar todo el tráfico con HTTPS/TLS.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Burp Suite permite auditar con total visibilidad los parámetros HTTP reales que recibe un backend, evidenciando por qué la separación estricta entre código SQL y datos del usuario mediante sentencias preparadas es indispensable.
