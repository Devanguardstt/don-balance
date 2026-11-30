# Procesos mensuales: F29, remuneraciones, honorarios y activos fijos

> Fuente: guía de Don Balance para Control Total Advance Automatizado v7.6.22, §6.7–§6.10, adaptada a la versión Lite (solo lectura): explica qué es cada paso y por qué existe, sin el detalle de operación de los formularios. Las menciones «§N» apuntan a otras secciones de esa guía; ../SKILL.md indica en qué archivo está cada una.

Los procesos mensuales están en *• Asientos › Procesos mensuales*. Corren, o los corre el Don Balance completo, solo con la aprobación del usuario: nada se contabiliza solo.

### 6.7 F29

**Qué es:** el F29 es la declaración mensual de IVA, PPM y retenciones. El módulo **no presenta ni paga**: lleva en la planilla lo que el usuario declaró en el SII y lo contabiliza. Funciona en tres pasos separados por mes, porque declarar, contabilizar y pagar son hechos distintos y pueden ocurrir en fechas distintas.

**Configuración inicial (una vez):**
- Cuentas de IVA y PPM: con el plan sugerido son 1-15-04 remanente, 2-15-04 IVA por pagar y 2-15-03 PPM por pagar.
- Primer mes que se llevará en el módulo.
- Retenciones, si el F29 trae código 48 o 151.

**Cada mes:**
1. **Registrar lo declarado.** Se guardan el tipo, el folio, la fecha de presentación y los códigos tal como se presentaron (538 débito, 504 remanente anterior, 537 total créditos, 62 PPM, 48, 151…). La planilla puede traer su estimación desde la hoja IVA Mensual para compararla; si un código difiere, el módulo pide el motivo, porque **se contabiliza lo declarado, no lo estimado**. Guardar lo declarado no contabiliza.
2. **Contabilizar.** Antes de escribir, el módulo muestra los asientos que genera: la liquidación de IVA (el débito contra el crédito del mes y el remanente), el PPM y el reajuste del remanente. Al confirmarse, el período queda «Contabilizado · Pendiente de pago».
3. **Registrar el pago.** Fecha, banco e importe (más recargos si fue fuera de plazo). Un pago menor deja el período «Pagado en parte». Si el pago ya existe como asiento manual, el módulo permite adoptarlo como pago de ese F29 para no duplicarlo.

**Estados de un período:** Sin registrar · Borrador · faltan datos · Listo para contabilizar · Contabilizado · Pendiente de pago · Pagado en parte · Pagado.

Códigos y reglas del F29: `tributacion.md` §8.1.

### 6.8 Remuneraciones

**Qué es:** el sistema **no calcula sueldos**: contabiliza remuneraciones ya calculadas por el usuario o su sistema de RRHH. Por eso se separan tres fechas:
- El **mes de la remuneración**.
- La **fecha de contabilización**, por ejemplo el 31/03.
- La **fecha de pago**, por ejemplo el 05/04 para los líquidos y el 13/04 para las cotizaciones.

**Dos caminos para llevar los importes a la planilla:**
- **Camino A, a mano:** se prepara el mes con sus trabajadores y se escriben los importes por concepto (SUELDO, GRATIF, AFP, SALUD, IMPUNICO…) en la hoja Remuneraciones.
- **Camino B, LRE:** se importa el mismo CSV del Libro de Remuneraciones Electrónico que se carga en Mi DT (o CT-REM), sin convertir. El sistema reconoce la empresa y el mes por el nombre del archivo (`<RUT>_<AAAAMM>.csv`), pide una correspondencia para los códigos que no conoce y da de alta a los trabajadores nuevos por su RUT. Importar solo deja los importes en la hoja, **sin contabilizar**.

En ambos caminos, contabilizar es un paso aparte, con revisión previa.

**Pagos:**
- Primero se pagan los líquidos.
- Luego las obligaciones (cotizaciones). El **impuesto único (48) se paga con el F29**, no aquí.
- Si un pago ya existe como asiento manual, el módulo permite adoptarlo para no duplicarlo.

**Conceptos por omisión:**

| Concepto | Naturaleza | Cuenta |
|---|---|---|
| SUELDO, GRATIF, HEXTRA, BONOS, NOIMP | Haberes | 6-11-01 |
| ASIGFAM (asignación familiar) | Recuperable | 1-13-03 |
| AFP, SALUD, AFC_T | Cotización del trabajador | 2-14-01 |
| AFC_E, SIS, MUTUAL | Aportes del empleador | Gasto 6-11-02 contra 2-14-01 |
| IMPUNICO | Impuesto único | 2-14-02 |
| ANTICIPO | Anticipo | 1-13-01 |
| DESC_AUT (otros descuentos autorizados) | Descuento | 2-14-04 |

Si la hoja cambia después de contabilizar, el estado dice «la hoja cambió: falta la diferencia».

### 6.9 Boletas de honorarios recibidas

**Qué es:** las boletas de honorarios que recibe la empresa generan un gasto, una retención que hay que declarar y un líquido por pagar. El módulo las trae del SII por archivo y las lleva por etapas.

1. **Configuración (una vez):** gasto 6-13-01, honorarios por pagar 2-13-03 y retención 151 en 2-14-03. Es la misma cuenta del 151 que usa el F29.
2. **Importar:** se carga el informe mensual de boletas recibidas del SII (.xls, .htm o .html). La vista muestra el período, los totales y cada boleta. Importar todavía no crea asientos y no repite las boletas ya importadas.
3. **Contabilizar las boletas elegidas:** la vista previa muestra el gasto bruto al Debe, y la retención y el líquido por pagar al Haber.
4. **Pago:** se registra contra la boleta, con fecha, cuenta e importe. Si el pago ya está en el Libro Diario, se asocia en vez de duplicarlo. Un pago anterior a la boleta se marca como anticipo. Un pago menor deja la boleta pagada en parte.
5. **Retención por mes:** se declara en el F29 del **mes en que se pagó** la boleta (art. 79 LIR), no del mes en que se emitió. Tasas: `tributacion.md` §8.6.

### 6.10 Activos fijos

**Qué es:** un activo fijo es un bien que se usa varios años y se desgasta, por lo que se reconoce como activo y se lleva a gasto de a poco (depreciación). **La compra del activo se registra una sola vez**, desde el RCV o con un asiento; el módulo de activos solo crea la ficha que permite depreciarlo.

| Forma de crear la ficha | Cuándo corresponde |
|---|---|
| **Desde el Diario** | La compra ya está contabilizada. Se elige la línea sin ficha y se completan descripción, categoría, mes disponible para uso, vida útil en meses y valor residual |
| **Existente al corte** | Activo anterior a llevar la contabilidad aquí. Se completan costo, depreciación acumulada al corte, mes de corte, vida restante, fecha de adquisición y vida útil total. **No se usa para compras de este año** |

**Depreciar:** el módulo calcula los meses pendientes hasta el mes elegido, muestra una vista previa y, al confirmarse, contabiliza el gasto 6-14-01 contra depreciación acumulada 1-22-01.

**Bajas y ventas:** revierten la depreciación acumulada y llevan el valor libro a resultados. También existen:
- **Cambio de estimación:** ajusta la vida restante.
- **Corregir: no era activo:** retira algo que nunca debió capitalizarse.
- **A gasto:** lleva a gasto la parte de una compra que no es activo.

Operar estos procesos en la planilla es parte del Don Balance completo, incluido con el sistema Control Total Advance Automatizado. Las decisiones contables y tributarias (vida útil, tratamiento de un gasto, régimen) son del usuario o de su contador.
