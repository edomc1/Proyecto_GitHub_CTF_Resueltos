# Desafíos CTF: Criptografía y Deofuscación con CyberChef

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_CyberChef.docx`](./Informe_Resolucion_CTF_CyberChef.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Desafíos CTF: Criptografía y Deofuscación con CyberChef |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El reto comprende tres cadenas interceptadas con niveles crecientes de dificultad (Fácil, Medio y Difícil). El objetivo es identificar las capas de codificación y cifrado en CyberChef para recuperar las tres banderas con formato estándar FLAG{...}.

## 3. Análisis inicial
Se observan tres entradas: (1) cadena alfanumérica terminada en '=' (típico Base64), (2) cadena Base64 acompañada de la palabra clave CYBER, y (3) cadena de 64 caracteres compuesta exclusivamente por dígitos 0-9 y letras A-F (Hexadecimal).

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **CyberChef (From Base64 / From Hex)** | Decodificadores de capas de transporte. | Revertir representaciones ASCII a sus bytes subyacentes. | Exposición de los textos cifrados intermedios. |
| **CyberChef (XOR / XOR Brute Force)** | Operación lógica bit a bit con soporte de crib (FLAG{). | Recuperar claves XOR cortas de 1 y 2 bytes. | Obtención de las banderas de los niveles 1 y 3. |
| **CyberChef (Vigenère Decode)** | Descifrado polialfabético clásico. | Aplicar la clave adjunta CYBER en el nivel 2. | Obtención directa de la bandera del nivel 2. |

## 5. Metodología de resolución
### Desafío 1 (Nivel Fácil): Base64 + XOR de 1 byte
Se decodificó Base64 y se dedujo la clave XOR comparando los primeros bytes con el prefijo conocido FLAG{ (0x04 ^ 0x46 = 0x42 = 'B').

```bash
Recipe: From Base64 -> XOR (Key: 'B' UTF8 / 0x42 Hex)
```

**Interpretación:** La operación reveló limpiamente FLAG{cyb3r_ch3f_m4st3r}.

### Desafío 2 (Nivel Medio): Base64 + Vigenère
Al aplicar From Base64 emergió HJBK{m1i3l3s3_q4jv3p}, conservando llaves y números. Se aplicó Vigenère Decode con clave CYBER.

```bash
Recipe: From Base64 -> Vigenère Decode (Key: 'CYBER')
```

**Interpretación:** Se obtuvo FLAG{v1g3n3r3_m4st3r}.

### Desafío 3 (Nivel Difícil): Hex + Base64 + XOR repetido
Se peló primero Hex, obteniendo una cadena Base64; al decodificarla se aplicó texto plano conocido contra FLAG{ revelando la clave repetida de 2 bytes 'KE' (0x4b45).

```bash
Recipe: From Hex -> From Base64 -> XOR (Key: 'KE' UTF8)
```

**Interpretación:** Se recuperó FLAG{mult1_l4y3r_h4ck3r}.

## 6. Evidencias
![Figura 1. Entradas, recetas exactas de transformación y banderas obtenidas en los tres desafíos.](./evidencias/07_cyberchef_tres_niveles.png)
*Figura 1. Entradas, recetas exactas de transformación y banderas obtenidas en los tres desafíos.*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| «El símbolo al final (=) indica cómo empezar; piensa en operaciones lógicas» | Desafío 1 | Confirmó Base64 seguido de XOR. |
| «Quita la capa de transporte, luego cifrado clásico polialfabético» | Desafío 2 | Orientó From Base64 + Vigenère con la clave CYBER. |
| «Observa el alfabeto (0-9, A-F) y pela varias capas antes de una clave corta» | Desafío 3 | Guió la secuencia Hex -> Base64 -> XOR de 2 bytes. |

## 8. Obtención y validación de la FLAG / Hallazgos
Las tres banderas cumplen el formato estándar FLAG{...} y fueron verificadas de extremo a extremo:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Desafío 1 (Fácil)** | `FLAG{cyb3r_ch3f_m4st3r}` |
| **Desafío 2 (Medio)** | `FLAG{v1g3n3r3_m4st3r}` |
| **Desafío 3 (Difícil)** | `FLAG{mult1_l4y3r_h4ck3r}` |

## 9. Análisis del proceso y mitigación técnica
El ataque de texto plano conocido (cribbing con 'FLAG{') permitió deducir matemáticamente las claves XOR ('B' y 'KE') sin adivinación. Mitigación real: no confundir codificación (Base64/Hex) ni XOR de clave corta con cifrado real; utilizar AES-256-GCM o ChaCha20-Poly1305.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Apilar múltiples capas de codificación y cifrados clásicos no aporta seguridad criptográfica real frente a un análisis estructurado.
