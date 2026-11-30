# Renta, cierre y apertura: conceptos

> Fuente: guía de Don Balance para Control Total Advance Automatizado v7.6.22, §6.11, adaptada a la versión Lite (solo lectura): explica qué es cada etapa y por qué existe. Las menciones «§N» apuntan a otras secciones de esa guía; ../SKILL.md indica en qué archivo está cada una.

### 6.11 Renta y cierre

El módulo está en *• Asientos › Procesos anuales › Renta y cierre del ejercicio…*. Reúne en un solo lugar lo que hace falta para pasar del año contable a la renta anual. Sus etapas son: **Resumen → Régimen y revisión → Base tributaria → PPM y créditos → Determinación → Impuesto y cierre → Declaraciones**.

1. **Resumen:** muestra qué falta antes de poder determinar la renta. Permite partir de las clasificaciones del año anterior para revisarlas, en vez de empezar de cero.
2. **Régimen y revisión:** confirma el régimen de la empresa (Config C15) y lista las observaciones que cambian el resultado: cuentas sin clasificar, movimientos que no forman la base, tasa vacía o distinta. Importa porque el régimen define la base y la tasa.
3. **Base tributaria:** cada cuenta y origen debe estar clasificado para saber si entra o no a la base imponible. El sistema deduce lo que puede y deja el resto a decisión del usuario o del contador. Existe un detalle por cuenta en CSV para revisarlo con calma.
4. **PPM y créditos:** los PPM pagados salen del F29 y del libro y son crédito contra el impuesto anual (`tributacion.md` §8.2). Otros créditos (donaciones, contribuciones, SENCE y similares) se suman si corresponden.
5. **Determinación:** calcula la renta líquida imponible y el impuesto. Guardar los antecedentes **no contabiliza**: es solo un respaldo de las respuestas.
6. **Impuesto y cierre:** hay tres cosas distintas.
   - El **asiento del impuesto** al 31-12 reconoce el gasto y la deuda con el SII.
   - El **cierre del ejercicio** escribe la fecha de cierre en Config C49 y bloquea esas fechas en todos los módulos, para que nadie modifique un año ya cerrado. Se puede reabrir con un motivo.
   - Con el año cerrado se prepara la hoja «Apertura AAAA», que lleva los saldos finales al año siguiente.
7. **Declaraciones:** el módulo prepara el Balance de 8 columnas (PDF) y la planilla de apoyo de la DJ 1887 (CSV), y deja registrar la fecha y el folio de lo presentado. **No presenta nada en el SII.**

**Apertura del año siguiente, en concepto:** los saldos al cierre pasan al libro del año nuevo como un asiento de apertura, para que el balance parta con los mismos saldos con que terminó el año. Los documentos pendientes de cobro y pago pasan a CxC y CxP. Antes de registrar la apertura existe una vista previa que comprueba la empresa y las cuentas.

| Etapa | Qué deja registrado |
|---|---|
| PDF de la determinación | Solo un archivo en Drive |
| Guardar antecedentes | Respuestas en una hoja técnica. No contabiliza |
| Registrar el impuesto | Un asiento al 31-12. Con el año abierto se puede eliminar y volver a registrar |
| Cerrar el ejercicio | La fecha de cierre (C49). No contabiliza |
| Registrar la apertura | El asiento de apertura en el libro del año siguiente |

El **pago del impuesto anual** se registra en el año en que se paga, como un egreso desde la cuenta de impuesto por pagar, no en el año que se cierra.

Registrar el impuesto, cerrar y abrir son tareas del Don Balance completo, incluido con el sistema Control Total Advance Automatizado. Las decisiones tributarias (régimen, clasificación de cuentas, créditos) son del usuario o de su contador.
