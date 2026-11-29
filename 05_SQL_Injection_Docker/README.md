# Laboratorio SQL Injection de Dos Niveles (Docker + PHP PDO + MariaDB)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_SQL_Injection.docx`](./Informe_Resolucion_CTF_SQL_Injection.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Laboratorio SQL Injection de Dos Niveles (Docker + PHP PDO + MariaDB) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El laboratorio despliega mediante Docker Compose una aplicación PHP 8.3 y MariaDB 11.4 estrictamente en localhost (127.0.0.1:8080) para analizar dos vulnerabilidades clásicas de inyección SQL (alteración de filtro WHERE/LIKE en catálogo y omisión de autenticación) y contrastarlas con consultas preparadas PDO.

## 3. Análisis inicial
El contenedor web se comunica por red privada con MariaDB usando un usuario lab_app con permiso exclusivo de SELECT sobre datos ficticios. Cada nivel ofrece dos formularios paralelos: Consulta vulnerable (concatenación directa) y Consulta protegida (PDO parametrizado + bcrypt).

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **Docker Compose** | Orquestación aislada de contenedores web y db. | Ejecutar el entorno vulnerable solo en 127.0.0.1:8080. | Servicios levantados sin exposición externa. |
| **Navegador / Inspector SQL** | Interacción con formularios e inspección del SQL generado. | Comparar el comportamiento entre concatenación y parámetros. | Obtención de las 2 banderas didácticas y validación segura. |
| **PHP PDO + password_verify** | Mecanismo defensivo de parametrización y hash. | Demostrar cómo separar código SQL de los datos del usuario. | Bloqueo total de la inyección y acceso válido con visitante. |

## 5. Metodología de resolución
### Nivel 1: El catálogo (?nivel=1)
Se probó primero la búsqueda normal ('Python') y luego se introdujo una entrada diseñada para cerrar la comilla de LIKE, añadir una tautología booleana y comentar el filtro AND publico = 1.

```bash
Entrada probada en ambos modos:
%' OR 1=1 -- -
```

**Interpretación:** En modo vulnerable expuso «Memorando interno del aula» (publico=0) y entregó AULA{BUSQUEDA_ALTERADA}. En modo protegido devolvió 0 resultados.

### Nivel 2: La puerta sin contraseña (?nivel=2)
Se ingresó el nombre de usuario cerrando el literal SQL e iniciando un comentario de línea en MariaDB para ignorar la comparación de clave.

```bash
Usuario: coordinador' -- -
Contraseña: cualquier_valor
(Control legítimo en modo protegido: visitante / Practica2026!)
```

**Interpretación:** En modo vulnerable concedió acceso simulado como Coordinador (AULA{LOGIN_SIN_CLAVE}); en modo protegido denegó el intento alterado y aceptó visitante / Practica2026!.

## 6. Evidencias
![Figura 1. Nivel 1: Registro interno revelado en modo vulnerable frente a ausencia de resultados en PDO.](./evidencias/08_sqli_nivel1_comparacion.png)
*Figura 1. Nivel 1: Registro interno revelado en modo vulnerable frente a ausencia de resultados en PDO.*

![Figura 2. Nivel 2: Acceso simulado en modo vulnerable frente a rechazo seguro en modo protegido.](./evidencias/09_sqli_nivel2_comparacion.png)
*Figura 2. Nivel 2: Acceso simulado en modo vulnerable frente a rechazo seguro en modo protegido.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Revisar LIKE y publico = 1 en el acordeón SQL | Nivel 1 | Mostró cómo la comilla simple y OR 1=1 alteraban la precedencia lógica. |
| Uso de comentarios de línea en MariaDB (-- -) | Niveles 1 y 2 | Permitió comentar el resto de la cláusula WHERE sin errores de sintaxis. |

## 8. Obtención y validación de la FLAG / Hallazgos
Las dos banderas didácticas se obtuvieron exclusivamente en los formularios vulnerables locales:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Nivel 1 (El catálogo)** | `AULA{BUSQUEDA_ALTERADA}` |
| **Nivel 2 (El acceso)** | `AULA{LOGIN_SIN_CLAVE}` |

## 9. Análisis del proceso y mitigación técnica
El contraste lado a lado evidencia que el fallo radica en mezclar datos no confiables con instrucciones SQL. Mitigación real: usar siempre sentencias preparadas (PDO::prepare con ATTR_EMULATE_PREPARES = false), verificar contraseñas con bcrypt/Argon2id (password_verify) y aplicar mínimo privilegio en la cuenta de base de datos.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Las consultas parametrizadas fijan la estructura sintáctica del SQL antes de recibir los datos, neutralizando por completo la inyección de operadores y comentarios.
