# FORMATO ÚNICO DE REQUERIMIENTOS Y DISEÑO DE SOLUCIÓN

> "00_FURDS.md" - 
>  Formato Único de Requerimientos y Diseño de Solución

------------------------------------------------------------

## HISTORIA DE USUARIO
> 01_UserHistory.md
### HISTORIA Y PROPOSITO
>Definir el problema / necesidad desde la perspectiva del usuario 
- **Quién:** Área de Lealtad & CRM, que gestiona las promociones Club. *(Inferido del documento fuente; por confirmar si también aplica a socios Club, concesionarios y áreas comercial y regional.)*
  **Qué quiere:** Administrar las promociones Club de forma centralizada, con integración por API REST a los PDV y e-commerce.
  **Para qué:** Lograr trazabilidad de la aplicación de promociones por transacción y por usuario, eliminar los reportes manuales para bonificaciones en NC y aplicar descuentos % según características de la transacción y del usuario.

#### Mapeo del Proceso Actual (**)
> Realizar un "walkthrough"" del proceso para conocer cómo funciona (\*\***Opcional**) 
1. Promociones de volumen (4x3 o 5x4) parametrizadas directamente en cada sistema PDV.
2. No existen descuentos directos a clientes o segmentos según perfil y consumo.
3. Plexus y CX+ no envían a Club el detalle de los cupones aplicados en las transacciones.
4. Para la bonificación en NC: Plexus se extrae de un módulo; CX+ y los demás sistemas ("No Plexus") envían un reporte mensual que se cruza manualmente con la base de transacciones Club.
5. Lealtad & CRM gestiona flujos de comunicación, solicitud de parámetros, escenarios de rentabilidad y difusión a red, comercial y regional.

### OBJETIVO PRINCIPAL
> La metas funcionales concretas del proyecto 
1. Lograr trazabilidad de la aplicación de promociones Club a nivel transacción y a nivel usuario.
2. Eliminar la dependencia de reportes manuales de cupones para bonificaciones en NC.
3. Aplicar descuentos en % considerando características de la transacción y del usuario.

#### Propuesta General de Solución (**)
> Resumen de ALTO nivel de cómo el equipo planea resolver ese problema  (\*\***Opcional**)  
- Módulo estándar dentro de la plataforma de Lealtad LMS para administrar promociones Club de forma centralizada.
- Integración por API REST con los PDV y e-commerce.
- **Pendiente:** flujo general (la imagen del documento fuente no llegó al repositorio), capacidad LMS para request y response, y si la discriminación de promociones se realiza en el PDV.

### DETERMINAR ALCANCE
> Identificar Límites donde inicia y termina, y que se incluye y excluye explícitamente
- **Incluye:** escenarios promocionales (% al total por monto mínimo o recurrencia; % a SKU por volumen mínimo; producto de regalo); parametrización (SKU, sucursales, concesionario, canal, vigencia, código de cupón, límite de usos por usuario, convivencia); audiencia (segmento, ocupación, nivel, antigüedad, montos y tickets acumulados); datos del cupón en el ticket; TyC Club y CAT para devoluciones y cancelaciones; reportes de uso de cupones por usuario.
- **Excluye:** **Pendiente:** no documentado.
- **Pendiente de confirmar:** migración de las promociones de volumen actuales; cambios en Plexus y CX+; si el módulo genera la NC; alcance de TyC, CAT y ticket.



------------------------------------------------------------
## DEFINICIÓN DE REQUERIMIENTOS
> 02_ReqsDefinition.md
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



------------------------------------------------------------
## CRITERIOS DE ACEPTACIÓN
>  03_AcceptCriteria.md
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



------------------------------------------------------------
## DISEÑO TÉCNICO Y ESPECIFICACIONES DE LA SOLUCIÓN
> 04_TecDesign.md

### Contexto
#### Introducción
#### Interoperabilidad

### Lineamientos de Diseño y Arquitectura de Código
#### Tecnologías
#### Arquitectura
##### Separación de Responsabilidades por Capas

### Diseño UI
#### Modo de Creación de Controles
#### Estilo de Controles

### Aspectos Técnicos
#### [Datos]
##### Modelado y Almacenamiento
#### [Configuración]
###### Variables y Parámetros
#### [Interacción UI]
#### Diseño Visual y Navegación
#### [Seguridad]
##### Controles de Seguridad
#### [Manejo de Excepciones]
###### Estrategia de Gestión de Errores
#### [Procesos BackEnd]
###### Procesamiento y Servicios
#### [Integraciones Externas]
##### Integraciones con Terceros

### Flujo de Funcionamiento General
##### Diagrama de Flujo (Opcional)

### Avances
#### Estructura Actual de la Solución
#### Flujo del Funcionamiento Actual Implementado



------------------------------------------------------------
## PLAN DE DESARROLLO
> 05_PlanDev.md

### Plan de Desarrollo (Desarrollo)
#### Actividades
### Consideraciones
### Criterios para Inicio de Desarrollo
### Aprobación Técnica