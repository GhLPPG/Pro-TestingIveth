## CRITERIOS DE ACEPTACIÓN

>  03_AcceptCriteria.md

---

### Escenarios "Happy Path"

> Ruta ideal sin errores para comprobar que la funcionalidad principal cumple correctamente su propósito y objetivos esperados.

> **Guía**

> **ID:** Nomenclatura `EH00`.
> Los escenarios deben representar el flujo exitoso esperado.
> Deben validar que el usuario logra completar el objetivo principal de la funcionalidad.
> La redacción debe seguir el formato:

| ID   | Descripción |
| ---- | ----------- |
| EH01 | Dado que Lealtad & CRM crea una promoción Club con SKU, sucursales, canal, vigencia y código de cupón, cuando la guarda, entonces queda disponible en su vigencia. *(RF01, RF08, NE03, NE04)* |
| EH02 | Dado que un PDV envía una transacción con cupón aplicado, cuando la API REST la recibe, entonces queda registrado el detalle del cupón por transacción y usuario. *(RF02, RF03, Trazabilidad)* |
| EH03 | Dado que existen usos de cupones registrados, cuando se genera el reporte por usuario, entonces muestra los usos sin extracción manual. *(RF10)* |
| EH04 | Dado que una promoción de % al total con monto mínimo, cuando la compra alcanza el monto, entonces aplica el % de descuento. *(RF04)* |
| EH05 | Dado que una promoción de % a SKU con volumen mínimo, cuando se alcanza el volumen, entonces aplica el % al SKU. *(RF05)* |
| EH06 | Dado que una promoción de producto de regalo, cuando se compran X piezas, entonces el producto indicado se entrega sin costo. *(RF06)* |
| EH07 | Dado que un socio cumple la audiencia configurada, cuando realiza una compra, entonces la promoción le aplica. *(RF07)* |
| EH08 | Dado que Lealtad & CRM configura un porcentaje de bonificación para un concesionario, cuando guarda la configuración, entonces el porcentaje queda asociado a ese concesionario. *(RF09; alcance por confirmar)* |
| EH09 | Dado que una transacción con promoción Club aplicada, cuando se genera la bonificación, entonces la bonificación en nota de crédito corresponde al descuento aplicado. *(RF11, NE01; mecánica de cálculo y generación de NC pendientes)* |
| EH10 | Dado que una transacción con cupón aplicado, cuando se emite el ticket, entonces muestra los últimos caracteres del cupón y el descuento aplicado. *(RF12; alcance pendiente de confirmar)* |
| EH11 | Dado que un socio cumple la recurrencia de compra configurada, cuando realiza una compra, entonces se aplica el % de descuento al total. *(RF04)* |

---

### Escenarios "UnHappy Path"

> Ruta con posibles errores, validaciones o excepciones para comprobar el comportamiento de la funcionalidad ante situaciones no ideales.

> **Guía**

> **ID:** Nomenclatura `EU00`.
> Los escenarios deben representar errores funcionales, validaciones, restricciones o excepciones de negocio.
> Deben validar que el sistema responde de forma controlada y consistente ante condiciones inesperadas.
> La redacción debe seguir el formato:

| ID   | Descripción |
| ---- | ----------- |
| EU01 | Dado que la promoción está fuera de vigencia, cuando se intenta aplicar, entonces no se aplica. *(NE03, propuesta)* |
| EU02 | Dado que la transacción es de un canal o sucursal no participante, cuando se intenta aplicar, entonces no se aplica. *(NE04)* |
| EU03 | Dado que el usuario alcanzó el límite de usos, cuando intenta usar el cupón, entonces se rechaza. *(NE02; valor pendiente)* |
| EU04 | Dado que el socio no cumple la audiencia, cuando intenta usar el cupón, entonces no se aplica. *(RF07)* |
| EU05 | Dado que dos promociones no son convivientes, cuando se intentan aplicar al mismo producto, entonces solo se aplica una. *(NE06, NE07; reglas pendientes)* |

---

### Criterios de Rechazo

> Definir las condiciones que impedirán la aceptación formal de la funcionalidad, módulo o entrega.

| ID   | Condición de Rechazo | Impacto |
| ---- | -------------------- | ------- |
| CR01 | No cumple requerimientos funcionales aprobados. | Alto |
| CR02 | Incumple reglas de negocio (NE01–NE08). | Alto |
| CR03 | No entrega el reporte de uso de cupones por usuario (RF10). | Medio |
| CR04 | Vulnerabilidades críticas o altas en las APIs REST (seguridad pendiente de definir). | Alto |
| CR05 | Evidencia de pruebas insuficiente o inconsistente. | Medio |

> **Guía**

> Una funcionalidad podrá ser rechazada cuando ocurra cualquiera de las siguientes situaciones:

> No cumple con uno o más requerimientos funcionales aprobados.

> Incumple una o más reglas de negocio definidas.

> Presenta errores críticos que impidan la operación normal.

> No satisface los criterios de aceptación establecidos.

> No cumple los requerimientos no funcionales acordados.

> Presenta vulnerabilidades de seguridad consideradas críticas o altas.

> La evidencia de pruebas es insuficiente o inconsistente.

> Existen discrepancias entre el comportamiento esperado y el comportamiento observado.

---