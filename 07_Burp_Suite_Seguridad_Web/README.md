# Auditoría de Autenticación HTTP mediante Proxy Interceptor (Burp Suite)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Burp_Suite.docx`](./Informe_Resolucion_CTF_Burp_Suite.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Auditoría de Autenticación HTTP mediante Proxy Interceptor (Burp Suite) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El desafío «La FLAG perdida» plantea examinar mediante Burp Suite Community Edition el flujo HTTP POST de un panel de acceso de laboratorio para comprender cómo un proxy local intercepta parámetros enviados por el navegador y por qué el backend no debe concatenar el campo username en consultas SQL.

## 3. Análisis inicial
El portal presenta un formulario con dos campos obligatorios (usuario y contraseña) sobre HTTP. Hipótesis: al activar Proxy -> Intercept antes de enviar el formulario, es posible inspeccionar la petición POST en la pestaña Pretty y verificar si el servidor parametriza adecuadamente la entrada.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **Burp Suite Community (Proxy)** | Proxy HTTP/HTTPS local de intercepción. | Detener y analizar la petición POST entre navegador y aplicación. | Visualización estructurada de cabeceras y parámetros en Pretty. |
| **Chromium integrado de Burp** | Navegador preconfigurado hacia el listener local 127.0.0.1:8080. | Encaminar el tráfico de prueba sin alterar la configuración del sistema. | Captura limpia de la solicitud de inicio de sesión. |

## 5. Metodología de resolución
### Etapa 1: Carga de página y activación de intercepción
Se abrió el navegador integrado desde Proxy -> Open browser, se cargó el formulario inicial y posteriormente se activó Intercept is on.

```bash
Flujo en interfaz: Proxy -> Intercept -> Open Browser -> Activar 'Intercept is on' tras cargar el formulario
```

**Interpretación:** Activar el interceptor después de cargar la vista inicial evita capturar recursos estáticos innecesarios.

### Etapa 2: Inspección de la petición POST en vista Pretty
Se ingresó un usuario de prueba, se identificó la solicitud POST interceptada y se revisó el parámetro username en la subpestaña Pretty.

```bash
Vista Pretty: inspección del cuerpo application/x-www-form-urlencoded (username y password)
```

**Interpretación:** Cuando el servidor concatena username directamente en SQL sin consultas preparadas, un comentario SQL anula la verificación posterior.

## 6. Evidencias
![Figura 1. Interfaz Proxy -> Intercept -> Pretty en Burp Suite Community inspeccionando la petición POST.](./evidencias/11_burp_proxy_intercept_demo.png)
*Figura 1. Interfaz Proxy -> Intercept -> Pretty en Burp Suite Community inspeccionando la petición POST.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Pista 1: Activar interceptar después de abrir la URL | Inicio de la prueba | Permitió capturar directamente el POST del formulario sin tráfico previo. |
| Pista 2: Interceptar a través de PRETTY en PROXY | Edición/inspección del request | Facilitó leer claramente los pares clave-valor del cuerpo HTTP. |

## 8. Obtención y validación de la FLAG / Hallazgos
Registro para completar con la cadena devuelta por la instancia del docente durante la sesión de laboratorio:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Mecanismo auditado** | `Falta de parametrización SQL en petición HTTP POST interceptada por Proxy` |
| **Formato de bandera del reto** | `CTF{[Completar_Flag_Obtenida_En_Sesion_Local]}` |

## 9. Análisis del proceso y mitigación técnica
El ejercicio demuestra que cualquier validación en el cliente (HTML/JavaScript) es evitable porque las peticiones HTTP pueden modificarse en tránsito con un proxy local. Mitigación real: utilizar consultas preparadas (Prepared Statements / PDO) en el servidor, hashing bcrypt/Argon2id y transporte HTTPS.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
La seguridad de la autenticación debe residir íntegramente en el backend mediante sentencias SQL parametrizadas y nunca asumir que los datos provenientes del navegador llegan intactos.
