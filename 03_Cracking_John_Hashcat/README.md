# Auditoría de Contraseñas en Kali Linux (John the Ripper y Hashcat)

> **Documento Word descargable (formato oficial):** [`Informe_Resolucion_CTF_Cracking_John_Hashcat.docx`](./Informe_Resolucion_CTF_Cracking_John_Hashcat.docx)

## 1. Portada
| Campo Oficial de la Pauta | Información del Equipo |
|---|---|
| **Nombre del desafío** | Auditoría de Contraseñas en Kali Linux (John the Ripper y Hashcat) |
| **Integrantes** | Eduardo *(completar apellidos / equipo)* |
| **Curso / Asignatura** | Ciberseguridad Avanzada — Ethical Hacking |
| **Fecha** | 28-11-2026 |

## 2. Introducción
El laboratorio consta de dos retos complementarios: (1) extraer y recuperar mediante ataque de diccionario con John the Ripper la clave de un archivo comprimido protegido (secreto.zip), y (2) recuperar sin diccionario una contraseña corporativa almacenada en h2.txt aplicando un ataque de máscara en Hashcat.

## 3. Análisis inicial
Se reciben secreto.zip, el diccionario rockyou.txt y el archivo h2.txt cuyo contenido inicia con $6$k1SbrWS.VbIKRJhn$..., además de la política corporativa conocida: 1 mayúscula + 5 minúsculas + 2 dígitos. Hipótesis: secreto.zip emplea una clave común presente en rockyou.txt, mientras que $6$ corresponde a sha512crypt (modo 1800 en Hashcat) vulnerable a máscara reducida.

## 4. Herramientas utilizadas
| Herramienta | Función | Motivo de selección | Resultado obtenido |
|---|---|---|---|
| **zip2john** | Extractor de metadatos criptográficos de archivos ZIP. | Convertir la cabecera de secreto.zip a formato leíble por John. | Hash PKZIP extraído exitosamente en hash.txt. |
| **John the Ripper** | Auditor de contraseñas basado en CPU con autodetección. | Ejecutar ataque de diccionario con rockyou.txt sobre hash.txt. | Contraseña Panda123 recuperada en segundos. |
| **Hashcat** | Motor de auditoría acelerado por paralelismo GPU. | Ejecutar ataque de máscara (-a 3) sobre sha512crypt (-m 1800). | Contraseña Zebras42 recuperada sin diccionario. |

## 5. Metodología de resolución
### Reto 1: Extracción y diccionario sobre secreto.zip
Se extrajo el hash con zip2john y se procesó con John empleando rockyou.txt.

```bash
zip2john secreto.zip > hash.txt
john --wordlist=rockyou.txt hash.txt
john --show hash.txt
```

**Interpretación:** Se obtuvo Panda123, permitiendo leer nota.txt («Nota confidencial del curso de ciberseguridad.»).

### Reto 2: Identificación de hash $6$ y ataque de máscara
El prefijo $6$ identifica sha512crypt (-m 1800). La política se tradujo a la máscara ?u?l?l?l?l?l?d?d.

```bash
hashcat -m 1800 -a 3 h2.txt '?u?l?l?l?l?l?d?d'
hashcat -m 1800 h2.txt --show
```

**Interpretación:** La máscara acotó las combinaciones a 26 * 26^5 * 10^2, hallando Zebras42.

## 6. Evidencias
![Figura 1. Recuperación de Panda123 con John the Ripper y de Zebras42 con Hashcat (-m 1800 -a 3).](./evidencias/06_cracking_john_hashcat.png)
*Figura 1. Recuperación de Panda123 con John the Ripper y de Zebras42 con Hashcat (-m 1800 -a 3).*

## 7. Uso de pistas
| Pista utilizada | Momento de uso | Forma en que ayudó a continuar |
|---|---|---|
| Usar utilidades *2john y diccionario rockyou.txt | Reto 1 | Permitió transformar el ZIP a texto hash y hallar la clave común. |
| Traducir política a ?u?l?l?l?l?l?d?d y revisar -m para el hash | Reto 2 | Guió la selección exacta de -a 3 y la verificación del modo -m 1800 para $6$. |

## 8. Obtención y validación de la FLAG / Hallazgos
Ambas credenciales fueron validadas contra sus respectivos artefactos criptográficos:

| Elemento / Objetivo | Valor Validado |
|---|---|
| **Reto 1 (secreto.zip)** | `Panda123` |
| **Reto 2 (h2.txt — sha512crypt)** | `Zebras42` |

## 9. Análisis del proceso y mitigación técnica
Un punto crítico fue verificar el contenido real de h2.txt ($6$ = modo 1800, sha512crypt) en lugar de asumir MD5 (-m 0). Mitigación real: usar cifrado AES-256 en archivos comprimidos, reemplazar políticas predecibles por passphrases largas (>=15 caracteres) y emplear Argon2id o bcrypt.

## 10. Análisis ético
Todas las pruebas descritas en este informe se ejecutaron estrictamente sobre el escenario académico aislado y autorizado por el docente. Aplicar técnicas de inspección forense, auditoría de contraseñas, intercepción HTTP o enumeración de servicios sobre infraestructura ajena sin consentimiento expreso y por escrito constituye un ilícito penal sancionado en Chile por la **Ley N.º 21.459 sobre Delitos Informáticos**.

## 11. Conclusiones
Las contraseñas basadas en palabras de diccionario o patrones corporativos rígidos son recuperables rápidamente cuando el atacante conoce la estructura; la entropía real depende de la longitud e impredecibilidad.
