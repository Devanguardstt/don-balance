# Conexión inicial: qué es un conector de lectura y cómo confirmarlo

> Parte de solo lectura de la conexión inicial. Etiquetas: **Verificado** (probado) · **Documentado** · **Pendiente**. Don Balance Lite no necesita ninguna conexión: funciona con lo que el usuario pega o comparte en la conversación. El conector de lectura es opcional.

## 1. Qué se puede conectar y para qué

| Pieza | Para qué en la versión Lite | Quién la instala |
|---|---|---|
| **Conector de Google Sheets** | Leer rangos de la planilla que el usuario indica, para explicar lo que contienen. Don Balance Lite lo usa solo para leer | El usuario |
| **Skill** | El conocimiento de la planilla | El usuario |

Sin conector, el usuario puede pegar celdas, adjuntar un archivo exportado o describir lo que ve. Para explicar y enseñar, alcanza.

## 2. Antes de conectar

- Lo que Don Balance Lite lee se **procesa en la nube** por Claude y por los servicios conectados. No se promete privacidad, cifrado ni retención que no estén verificados.
- Conviene compartir solo los rangos necesarios y evitar RUTs, sueldos y datos de clientes cuando la pregunta no los requiere.
- La skill nunca pide ni usa contraseñas, claves del SII ni datos de tarjetas.

## 3. Prueba para confirmar que la lectura funciona

| Prueba | Cómo | Resultado esperado |
|---|---|---|
| Menús | Con la planilla abierta, esperar ~10 s | Se ven los cinco menús «•» (si solo se ve «• Configuración»: `primer-uso.md`) |
| Conector (lectura) | Pedir la lista de hojas y leer `Config!C8:C10` | Lista de hojas; razón social y RUT |

Si la lectura falla, el usuario puede pegar los valores en la conversación y se sigue igual.

## 4. Qué tener a mano para una consulta

- La pregunta concreta: qué quiere entender o revisar.
- Si aplica, los valores de la planilla que quiera discutir: un asiento, un total, un código del F29, un mensaje de error.
- El régimen tributario de la empresa (Config C15), si la pregunta es tributaria.

Las acciones sobre la planilla (contabilizar, importar, corregir, correr los procesos del mes) son del Don Balance completo, incluido con el sistema Control Total Advance Automatizado.
