## DEFINICIÓN DE REQUERIMIENTOS

> 02_ReqsDefinition.md

---

### Diccionario de Lenguaje de Negocio (Opcional)

> Términos de alta relevancia dentro del contexto del negocio que participan en los procesos, funcionalidades y reglas descritas en este documento.

| Término | Definición | Observaciones |
| ------- | ---------- | ------------- |
| Club Comex | Programa de lealtad cuyas promociones administra el área de Lealtad & CRM. | Nombre usado en el documento fuente |
| Promoción Club | Beneficio de descuento o regalo aplicado a transacciones mediante un código de cupón. | |
| Promoción de volumen (4x3, 5x4) | Promoción por cantidad de piezas, parametrizada hoy directamente en cada PDV. | |
| Bonificación en NC | Compensación a Club mediante nota de crédito por el descuento aplicado en la transacción. | Mecánica pendiente de confirmar |
| PDV | Punto de venta. | Incluye Plexus, CX+ y otros sistemas ("No Plexus") |
| Concesionario | Entidad que recibe un porcentaje de bonificación por promociones. | Definición y alcance por confirmar |
| Audiencia | Parámetros de segmento, ocupación, nivel, antigüedad y consumo que determinan a qué clientes aplica una promoción. | |
| Antigüedad | Tiempo transcurrido desde la fecha de registro en Club. | |
| TyC Club | Términos y condiciones del programa Club. | |
| CAT | Sin definición en el documento fuente. | **Pendiente** |
| CB | Sin definición en el documento fuente (acumulación, canje y saldo). | **Pendiente** |
| Nivel | Sin definición en el documento fuente (parámetro de audiencia). | **Pendiente** |

---

### Matriz de Requerimientos Funcionales

> Flujo(s) e interacción de funciones, procedimientos y/o acciones requeridas para la solución.

> **Guía**

> **ID:** Nomenclatura Ejemplo `RF00`. | 
> **Nombre Módulo / Elemento:** Nombre del módulo, proceso, pantalla, integración o componente involucrado. |

> **Preexistencia y Funcionamiento Actual:** Descripción del comportamiento actual o referencia al sistema existente. |
> **Descripción:** Acción (Integrar / Modificar / Eliminar), indicando propósito(s), función(es) y objetivo(s).

> **Clasificación:** Nivel de impacto o complejidad (`Bajo`, `Medio`, `Alto`).

| ID   | Nombre Módulo / Elemento | Preexistencia y Funcionamiento Actual | Descripción                                                                          | Clasificación       |
| ---- | ------------------------ | ------------------------------------- | ------------------------------------------------------------------------------------ | ------------------- |
| RF01 | Administración centralizada de promociones Club | Promociones de volumen parametrizadas directamente en cada PDV | Integrar: módulo estándar en la plataforma LMS de Lealtad para administrar promociones Club de forma centralizada. | Alto |
| RF02 | Integración API REST con PDV y e-commerce | Sin integración de cupones Club con los PDV | Integrar: API REST para intercambiar promociones y transacciones con PDV y e-commerce. Propósito: centralizar la operación. | Alto |
| RF03 | Recepción del detalle de cupones aplicados por transacción | Plexus y CX+ no envían a Club el detalle de cupones aplicados | Integrar: recepción de cupones aplicados por transacción para lograr trazabilidad a nivel transacción y usuario. | Alto |
| RF04 | Escenario: % de descuento al total de la compra | Solo existen promociones de volumen | Integrar: descuento % al total por monto mínimo de compra o por recurrencia de compra. | Medio |
| RF05 | Escenario: % de descuento a un SKU | Solo existen promociones de volumen | Integrar: descuento % a un SKU por mínimo de volumen. | Medio |
| RF06 | Escenario: producto de regalo | Solo existen promociones de volumen | Integrar: producto sin costo al comprar X piezas (ej. compra 3 piezas de C y lleva la 4ª sin costo; compra piezas de C y lleva una de Y sin costo). | Medio |
| RF07 | Audiencia por perfil y consumo | Sin descuentos directos por cliente o segmento | Integrar: segmentación por segmento y ocupación, nivel, antigüedad, montos y tickets acumulados. | Alto |
| RF08 | Parametrización de promociones | Parametrización directa en cada PDV | Integrar: SKU participantes, sucursales, canal (físico/digital), vigencia, código de cupón, límite de usos por usuario y convivencia con otras promociones. | Medio |
| RF09 | Bonificación a concesionario | No documentado | Integrar: porcentaje de bonificación configurable por concesionario. **Alcance por confirmar.** | Medio |
| RF10 | Reporte de uso de cupones por usuario | Reportes manuales mensuales (CX+ y no Plexus) y extracción de módulo (Plexus) | Integrar: reporte de uso de cupones por usuario, para eliminar la dependencia de reportes manuales. | Medio |
| RF11 | Bonificación en nota de crédito | Extracción manual de reportes y cruce con base de transacciones Club | Integrar: bonificación en NC con base en el descuento aplicado. **Pendiente:** confirmar si el módulo genera la NC o solo entrega los datos. | Alto |
| RF12 | Ticket de compra con datos del cupón | Sin detalle documentado | Modificar: incluir últimos caracteres del cupón, descuento aplicado, acumulación y canje de CB, y saldo CB disponible. **Pendiente:** confirmar alcance. | Pendiente |

---

### Matriz de Reglas de Negocio

> Restricciones, validaciones y lógicas obligatorias que deben cumplirse dentro de la operación del negocio.

> **Guía**

> **ID:** Nomenclatura `NE00`. |
> **Nombre de la Regla:** Título representativo de la regla de negocio. |
> **Descripción Detallada de la Regla:** Explicación completa de la restricción, validación o comportamiento obligatorio.

| ID   | Nombre de la Regla | Descripción Detallada de la Regla |
| ---- | ------------------ | --------------------------------- |
| NE01 | Bonificación según descuento aplicado | Confirmado (principio): la bonificación en NC corresponde al descuento aplicado en la transacción. **Pendiente:** mecánica de cálculo. |
| NE02 | Límite de usos por usuario | Cada promoción define un límite de usos por usuario. **Pendiente:** valor por promoción. |
| NE03 | Vigencia | Cada promoción define su vigencia. **Propuesta:** no aplicar fuera de ese periodo. |
| NE04 | Canal y sucursales participantes | Cada promoción define su canal (físico/digital) y sus sucursales participantes. |
| NE05 | Ventanas de acumulado para audiencia | Montos acumulados de 12, 6, 3 y 1 mes; tickets del mes, trimestre, año y últimos 12 meses. **Pendiente:** diferencia entre "últimos 12 meses" y "12 meses naturales". |
| NE06 | Convivencia entre promociones | Cada promoción define con cuáles otras promociones convive. **Pendiente:** reglas de convivencia. |
| NE07 | Una promoción por producto | No aplicar dos promociones a un mismo producto. **Pendiente:** el documento lo indica como ideal, no como obligatorio. |
| NE08 | Devoluciones y cancelaciones | Se rigen por TyC Club y CAT. **Pendiente:** CAT sin definición. |

---

### Matriz de Requerimientos No Funcionales

> Características de calidad y restricciones técnicas que debe cumplir la solución.

> **Guía**

> Categoria: Disponibilidad | Ejemplo :Tiempo de actividad esperado (*uptime*) y ventanas de mantenimiento.   

> Categoria: Escalabilidad: | Ejemplo :Capacidad para soportar el crecimiento de usuarios o carga de trabajo.  

> Categoria: Seguridad: | Ejemplo :Protección de la confidencialidad, integridad y disponibilidad de la información y del sistema. 

> Categoria: Trazabilidad: | Ejemplo : Monitoreo, auditoría y registro de eventos, transacciones y cambios relevantes.                

| Categoría | Requerimiento |
| --------- | ------------- |
| Disponibilidad | **Pendiente:** porcentaje de disponibilidad y horarios de mantenimiento (no documentados). |
| Escalabilidad | Confirmado: la infraestructura LMS debe soportar requests y responses de integración. **Pendiente:** volúmenes de usuarios, transacciones y almacenamiento. |
| Seguridad | **Pendiente:** autenticación y autorización de APIs, cifrado y normativa de protección de datos. |
| Trazabilidad | Confirmado: trazabilidad de promociones a nivel transacción y usuario, y reportes de uso de cupones por usuario. |

#### Disponibilidad

> Definir porcentaje de disponibilidad esperado.
> Especificar horarios permitidos para mantenimiento.

- **Pendiente:** porcentaje de disponibilidad esperado (no documentado).
- **Pendiente:** horarios permitidos para mantenimiento (no documentados).

#### Escalabilidad

> Definir capacidad proyectada de crecimiento.
> Considerar usuarios concurrentes, volumen de transacciones y almacenamiento.

- Confirmado: el LMS debe soportar requests y responses de integración con PDV y e-commerce.
- **Pendiente:** usuarios concurrentes, volumen de transacciones y almacenamiento proyectados.

#### Seguridad

> Definir autenticación, autorización, cifrado y gestión de accesos.
> Considerar cumplimiento normativo y protección de datos.

- **Pendiente:** mecanismo de autenticación y autorización de las APIs REST.
- **Pendiente:** cifrado y normativa de protección de datos para perfiles de socios (ocupación, antigüedad, consumo).

#### Trazabilidad

> Registrar eventos relevantes para auditoría.
> Mantener histórico de operaciones y cambios realizados.

- Confirmado: trazabilidad de la aplicación de promociones a nivel transacción y a nivel usuario.
- **Pendiente:** registro de auditoría de cambios en la parametrización de promociones (no documentado).

---