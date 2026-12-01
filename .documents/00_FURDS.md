# FORMATO ÚNICO DE REQUERIMIENTOS Y DISEÑO DE SOLUCIÓN

> "00_FURDS.md" - 
>  Formato Único de Requerimientos y Diseño de Solución

------------------------------------------------------------

## HISTORIA DE USUARIO

> 01_UserHistory.md

### HISTORIA Y PROPOSITO

> Definir el problema / necesidad desde la perspectiva del usuario 

- **Quién:** Área de Lealtad & CRM, que gestiona las promociones Club. *(Inferido del documento fuente; por confirmar si también aplica a socios Club, concesionarios y áreas comercial y regional.)*
  
- **Qué quiere:** Administrar las promociones Club de forma centralizada, con integración por API REST a los PDV y e-commerce.
- **Para qué:** Lograr trazabilidad de la aplicación de promociones por transacción y por usuario, eliminar los reportes manuales para bonificaciones en NC y aplicar descuentos % según características de la transacción y del usuario.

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

| Término                         | Definición                                                                                                         | Observaciones                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| Club Comex                      | Programa de lealtad cuyas promociones administra el área de Lealtad & CRM.                                         | Nombre usado en el documento fuente                |
| Promoción Club                  | Beneficio de descuento o regalo aplicado a transacciones mediante un código de cupón.                              |                                                    |
| Promoción de volumen (4x3, 5x4) | Promoción por cantidad de piezas, parametrizada hoy directamente en cada PDV.                                      |                                                    |
| Bonificación en NC              | Compensación a Club mediante nota de crédito por el descuento aplicado en la transacción.                          | Mecánica pendiente de confirmar                    |
| PDV                             | Punto de venta.                                                                                                    | Incluye Plexus, CX+ y otros sistemas ("No Plexus") |
| Concesionario                   | Entidad que recibe un porcentaje de bonificación por promociones.                                                  | Definición y alcance por confirmar                 |
| Audiencia                       | Parámetros de segmento, ocupación, nivel, antigüedad y consumo que determinan a qué clientes aplica una promoción. |                                                    |
| Antigüedad                      | Tiempo transcurrido desde la fecha de registro en Club.                                                            |                                                    |
| TyC Club                        | Términos y condiciones del programa Club.                                                                          |                                                    |
| CAT                             | Sin definición en el documento fuente.                                                                             | **Pendiente**                                      |
| CB                              | Sin definición en el documento fuente (acumulación, canje y saldo).                                                | **Pendiente**                                      |
| Nivel                           | Sin definición en el documento fuente (parámetro de audiencia).                                                    | **Pendiente**                                      |

---

### Matriz de Requerimientos Funcionales

> Flujo(s) e interacción de funciones, procedimientos y/o acciones requeridas para la solución.

> **Guía**

> **ID:** Nomenclatura Ejemplo `RF00`. | 
> **Nombre Módulo / Elemento:** Nombre del módulo, proceso, pantalla, integración o componente involucrado. |

> **Preexistencia y Funcionamiento Actual:** Descripción del comportamiento actual o referencia al sistema existente. |
> **Descripción:** Acción (Integrar / Modificar / Eliminar), indicando propósito(s), función(es) y objetivo(s).

> **Clasificación:** Nivel de impacto o complejidad (`Bajo`, `Medio`, `Alto`).

| ID   | Nombre Módulo / Elemento                                   | Preexistencia y Funcionamiento Actual                                         | Descripción                                                                                                                                                 | Clasificación |
| ---- | ---------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| RF01 | Administración centralizada de promociones Club            | Promociones de volumen parametrizadas directamente en cada PDV                | Integrar: módulo estándar en la plataforma LMS de Lealtad para administrar promociones Club de forma centralizada.                                          | Alto          |
| RF02 | Integración API REST con PDV y e-commerce                  | Sin integración de cupones Club con los PDV                                   | Integrar: API REST para intercambiar promociones y transacciones con PDV y e-commerce. Propósito: centralizar la operación.                                 | Alto          |
| RF03 | Recepción del detalle de cupones aplicados por transacción | Plexus y CX+ no envían a Club el detalle de cupones aplicados                 | Integrar: recepción de cupones aplicados por transacción para lograr trazabilidad a nivel transacción y usuario.                                            | Alto          |
| RF04 | Escenario: % de descuento al total de la compra            | Solo existen promociones de volumen                                           | Integrar: descuento % al total por monto mínimo de compra o por recurrencia de compra.                                                                      | Medio         |
| RF05 | Escenario: % de descuento a un SKU                         | Solo existen promociones de volumen                                           | Integrar: descuento % a un SKU por mínimo de volumen.                                                                                                       | Medio         |
| RF06 | Escenario: producto de regalo                              | Solo existen promociones de volumen                                           | Integrar: producto sin costo al comprar X piezas (ej. compra 3 piezas de C y lleva la 4ª sin costo; compra piezas de C y lleva una de Y sin costo).         | Medio         |
| RF07 | Audiencia por perfil y consumo                             | Sin descuentos directos por cliente o segmento                                | Integrar: segmentación por segmento y ocupación, nivel, antigüedad, montos y tickets acumulados.                                                            | Alto          |
| RF08 | Parametrización de promociones                             | Parametrización directa en cada PDV                                           | Integrar: SKU participantes, sucursales, canal (físico/digital), vigencia, código de cupón, límite de usos por usuario y convivencia con otras promociones. | Medio         |
| RF09 | Bonificación a concesionario                               | No documentado                                                                | Integrar: porcentaje de bonificación configurable por concesionario. **Alcance por confirmar.**                                                             | Medio         |
| RF10 | Reporte de uso de cupones por usuario                      | Reportes manuales mensuales (CX+ y no Plexus) y extracción de módulo (Plexus) | Integrar: reporte de uso de cupones por usuario, para eliminar la dependencia de reportes manuales.                                                         | Medio         |
| RF11 | Bonificación en nota de crédito                            | Extracción manual de reportes y cruce con base de transacciones Club          | Integrar: bonificación en NC con base en el descuento aplicado. **Pendiente:** confirmar si el módulo genera la NC o solo entrega los datos.                | Alto          |
| RF12 | Ticket de compra con datos del cupón                       | Sin detalle documentado                                                       | Modificar: incluir últimos caracteres del cupón, descuento aplicado, acumulación y canje de CB, y saldo CB disponible. **Pendiente:** confirmar alcance.    | Pendiente     |

---

### Matriz de Reglas de Negocio

> Restricciones, validaciones y lógicas obligatorias que deben cumplirse dentro de la operación del negocio.

> **Guía**

> **ID:** Nomenclatura `NE00`. |
> **Nombre de la Regla:** Título representativo de la regla de negocio. |
> **Descripción Detallada de la Regla:** Explicación completa de la restricción, validación o comportamiento obligatorio.

| ID   | Nombre de la Regla                    | Descripción Detallada de la Regla                                                                                                                                     |
| ---- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NE01 | Bonificación según descuento aplicado | Confirmado (principio): la bonificación en NC corresponde al descuento aplicado en la transacción. **Pendiente:** mecánica de cálculo.                                |
| NE02 | Límite de usos por usuario            | Cada promoción define un límite de usos por usuario. **Pendiente:** valor por promoción.                                                                              |
| NE03 | Vigencia                              | Cada promoción define su vigencia. **Propuesta:** no aplicar fuera de ese periodo.                                                                                    |
| NE04 | Canal y sucursales participantes      | Cada promoción define su canal (físico/digital) y sus sucursales participantes.                                                                                       |
| NE05 | Ventanas de acumulado para audiencia  | Montos acumulados de 12, 6, 3 y 1 mes; tickets del mes, trimestre, año y últimos 12 meses. **Pendiente:** diferencia entre "últimos 12 meses" y "12 meses naturales". |
| NE06 | Convivencia entre promociones         | Cada promoción define con cuáles otras promociones convive. **Pendiente:** reglas de convivencia.                                                                     |
| NE07 | Una promoción por producto            | No aplicar dos promociones a un mismo producto. **Pendiente:** el documento lo indica como ideal, no como obligatorio.                                                |
| NE08 | Devoluciones y cancelaciones          | Se rigen por TyC Club y CAT. **Pendiente:** CAT sin definición.                                                                                                       |

---

### Matriz de Requerimientos No Funcionales

> Características de calidad y restricciones técnicas que debe cumplir la solución.

> **Guía**

> Categoria: Disponibilidad | Ejemplo :Tiempo de actividad esperado (*uptime*) y ventanas de mantenimiento.   

> Categoria: Escalabilidad: | Ejemplo :Capacidad para soportar el crecimiento de usuarios o carga de trabajo.  

> Categoria: Seguridad: | Ejemplo :Protección de la confidencialidad, integridad y disponibilidad de la información y del sistema. 

> Categoria: Trazabilidad: | Ejemplo : Monitoreo, auditoría y registro de eventos, transacciones y cambios relevantes.                

| Categoría      | Requerimiento                                                                                                                                               |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Disponibilidad | **Pendiente:** porcentaje de disponibilidad y horarios de mantenimiento (no documentados).                                                                  |
| Escalabilidad  | Confirmado: la infraestructura LMS debe soportar requests y responses de integración. **Pendiente:** volúmenes de usuarios, transacciones y almacenamiento. |
| Seguridad      | **Pendiente:** autenticación y autorización de APIs, cifrado y normativa de protección de datos.                                                            |
| Trazabilidad   | Confirmado: trazabilidad de promociones a nivel transacción y usuario, y reportes de uso de cupones por usuario.                                            |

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

| ID   | Descripción                                                                                                                                                                                                                              |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| EH01 | Dado que Lealtad & CRM crea una promoción Club con SKU, sucursales, canal, vigencia y código de cupón, cuando la guarda, entonces queda disponible en su vigencia. *(RF01, RF08, NE03, NE04)*                                            |
| EH02 | Dado que un PDV envía una transacción con cupón aplicado, cuando la API REST la recibe, entonces queda registrado el detalle del cupón por transacción y usuario. *(RF02, RF03, Trazabilidad)*                                           |
| EH03 | Dado que existen usos de cupones registrados, cuando se genera el reporte por usuario, entonces muestra los usos sin extracción manual. *(RF10)*                                                                                         |
| EH04 | Dado que una promoción de % al total con monto mínimo, cuando la compra alcanza el monto, entonces aplica el % de descuento. *(RF04)*                                                                                                    |
| EH05 | Dado que una promoción de % a SKU con volumen mínimo, cuando se alcanza el volumen, entonces aplica el % al SKU. *(RF05)*                                                                                                                |
| EH06 | Dado que una promoción de producto de regalo, cuando se compran X piezas, entonces el producto indicado se entrega sin costo. *(RF06)*                                                                                                   |
| EH07 | Dado que un socio cumple la audiencia configurada, cuando realiza una compra, entonces la promoción le aplica. *(RF07)*                                                                                                                  |
| EH08 | Dado que Lealtad & CRM configura un porcentaje de bonificación para un concesionario, cuando guarda la configuración, entonces el porcentaje queda asociado a ese concesionario. *(RF09; alcance por confirmar)*                         |
| EH09 | Dado que una transacción con promoción Club aplicada, cuando se genera la bonificación, entonces la bonificación en nota de crédito corresponde al descuento aplicado. *(RF11, NE01; mecánica de cálculo y generación de NC pendientes)* |
| EH10 | Dado que una transacción con cupón aplicado, cuando se emite el ticket, entonces muestra los últimos caracteres del cupón y el descuento aplicado. *(RF12; alcance pendiente de confirmar)*                                              |
| EH11 | Dado que un socio cumple la recurrencia de compra configurada, cuando realiza una compra, entonces se aplica el % de descuento al total. *(RF04)*                                                                                        |

---

### Escenarios "UnHappy Path"

> Ruta con posibles errores, validaciones o excepciones para comprobar el comportamiento de la funcionalidad ante situaciones no ideales.

> **Guía**

> **ID:** Nomenclatura `EU00`.
> Los escenarios deben representar errores funcionales, validaciones, restricciones o excepciones de negocio.
> Deben validar que el sistema responde de forma controlada y consistente ante condiciones inesperadas.
> La redacción debe seguir el formato:

| ID   | Descripción                                                                                                                                                |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| EU01 | Dado que la promoción está fuera de vigencia, cuando se intenta aplicar, entonces no se aplica. *(NE03, propuesta)*                                        |
| EU02 | Dado que la transacción es de un canal o sucursal no participante, cuando se intenta aplicar, entonces no se aplica. *(NE04)*                              |
| EU03 | Dado que el usuario alcanzó el límite de usos, cuando intenta usar el cupón, entonces se rechaza. *(NE02; valor pendiente)*                                |
| EU04 | Dado que el socio no cumple la audiencia, cuando intenta usar el cupón, entonces no se aplica. *(RF07)*                                                    |
| EU05 | Dado que dos promociones no son convivientes, cuando se intentan aplicar al mismo producto, entonces solo se aplica una. *(NE06, NE07; reglas pendientes)* |

---

### Criterios de Rechazo

> Definir las condiciones que impedirán la aceptación formal de la funcionalidad, módulo o entrega.

| ID   | Condición de Rechazo                                                                 | Impacto |
| ---- | ------------------------------------------------------------------------------------ | ------- |
| CR01 | No cumple requerimientos funcionales aprobados.                                      | Alto    |
| CR02 | Incumple reglas de negocio (NE01–NE08).                                              | Alto    |
| CR03 | No entrega el reporte de uso de cupones por usuario (RF10).                          | Medio   |
| CR04 | Vulnerabilidades críticas o altas en las APIs REST (seguridad pendiente de definir). | Alto    |
| CR05 | Evidencia de pruebas insuficiente o inconsistente.                                   | Medio   |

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
> Este documento describe la arquitectura técnica, lineamientos de diseño, componentes tecnológicos, flujo de funcionamiento y estado actual de implementación de la solución.

---

### Contexto

#### Introducción

> Describir el objetivo técnico de la solución, el problema que resuelve y el alcance de la implementación.

>  Información General

- Nombre de la Solución: Administración centralizada de promociones Club (cupones) en la plataforma LMS de Lealtad. *(RF01)*
- Objetivo: Centralizar la administración de promociones Club, integrar cupones aplicados por transacción desde PDV y e-commerce mediante API REST, y generar reportes de uso por usuario. Alcance según `02_ReqsDefinition.md` y `03_AcceptCriteria.md`. *(Alcance confirmado por el usuario: RF12 incluido; RF11 limitado a la entrega de datos para bonificación en NC; detalle de CB en RF12 pendiente.)*
- Exclusiones (confirmadas por el usuario): RF09 (bonificación a concesionario) y auditoría de parametrización, retención y respaldo.

---

#### Interoperabilidad

> Describir las conexiones, dependencias e interacción con componentes internos y externos.

>  **GUIA**

> Sistemas origen y destino. | 
> Protocolos de comunicación. | 
> Dependencias críticas. | 
> Servicios compartidos. | 
> Compatibilidad tecnológica. | 
> Sistema | API | Servicio | Base de Datos | 

| Componente          | Tipo    | Descripción                                                                                                        | Dependencia    |
| ------------------- | ------- | ------------------------------------------------------------------------------------------------------------------ | -------------- |
| PDV Plexus          | Origen  | Envía transacciones con cupón aplicado al LMS. *(RF03; confirmado: envío exclusivamente por API REST, sin correo)* | API REST       |
| CX+ / PDV no Plexus | Origen  | Envía transacciones con cupón aplicado; hoy no envía el detalle de cupones. *(RF03)*                               | API REST       |
| E-commerce          | Origen  | Intercambia promociones y transacciones con el LMS. *(RF02)*                                                       | API REST       |
| LMS Lealtad         | Destino | Administra promociones Club, recibe transacciones y genera reportes. *(RF01, RF02, RF10)*                          | Plataforma LMS |

---

### Lineamientos de Diseño y Arquitectura de Código

#### Tecnologías

> Definir el stack tecnológico utilizado para la solución.

| Categoría            | Tecnología                      |
| -------------------- | ------------------------------- |
| Plataforma           | LMS de Lealtad (confirmado)     |
| IDE                  | Pendiente                       |
| Lenguaje             | C# (confirmado)                 |
| Frameworks           | .NET Framework 4.5 (confirmado) |
| Base de Datos        | SQL Server (confirmado)         |
| Librerías            | Pendiente                       |
| Control de Versiones | Pendiente                       |

---

#### Arquitectura

> Principios técnicos que deben regir la implementación.
> Modularidad | 
> Atomicidad | 
> Encapsulamiento | 
> Reutilización | 
> Escalabilidad | 
> Mantenibilidad | 
> Bajo Acoplamiento | 
> Alta Cohesión | 

- Pendiente de confirmación: principios de modularidad, atomicidad, encapsulamiento, reutilización, escalabilidad, mantenibilidad, bajo acoplamiento y alta cohesión. No están documentados ni confirmados por el usuario.

---

##### Separación de Responsabilidades por Capas

---

###### LCommon

> **Responsabilidades Comunes**

> Utilidades compartidas. | 
> Constantes. | 
> Enumeraciones. | 
> Validaciones genéricas. | 
> Helpers. | 
> Manejo de configuraciones comunes. | 

- Propuesta (pendiente de validación): utilidades, constantes, enumeraciones, validaciones genéricas y configuración común compartida por las demás capas. No existe código previo.

---

###### LData

> **Responsabilidades de Datos y Modelos**

> Entidades.
> DTOs.
> Objetos de transferencia.
> Repositorios.
> Acceso a datos.
> Mapeos.
> Persistencia.

- Propuesta (pendiente de validación): entidades, DTOs, repositorios y acceso a datos sobre SQL Server para promociones, cupones aplicados por transacción y usuario, y reportes.

---

###### LBusiness

> **Responsabilidades de Lógica y Servicios de Negocio**

> Casos de uso. | 
> Reglas de negocio. | 
> Servicios. | 
> Procesos de validación. | 
> Orquestación de operaciones. | 
> Integración entre capas. | 

- Propuesta (pendiente de validación): validación de vigencia, canal/sucursal, audiencia y límite de usos (EU01 a EU04, NE02 a NE07); recepción de transacciones; entrega de datos para bonificación en NC (sin generar la NC, RF11); datos del cupón para ticket (RF12) y reporte de uso por usuario (RF10).

---

###### UI

> **Responsabilidades de la Interfaz de Usuario**

> Pantallas. | 
> Formularios. | 
> Componentes visuales. | 
> Eventos de usuario. | 
> Navegación. | 
> Presentación de información. | 

- Pendiente: no hay interfaz de usuario documentada. Responsabilidades de pantallas, formularios y navegación se definirán al confirmar la administración de promociones (RF01).

---

### Diseño UI

#### Modo de Creación de Controles

| Modalidad           | Descripción                                               |
| ------------------- | --------------------------------------------------------- |
| Tiempo de Diseño    | Controles definidos y configurados durante el desarrollo. |
| Tiempo de Ejecución | Controles generados dinámicamente en tiempo de ejecución. |

- Pendiente: modalidad de creación de controles no definida (no hay UI documentada).

---

#### Estilo de Controles

> Definir lineamientos visuales y de experiencia de usuario.

> Colores corporativos. | 
> Tipografía. | 
> Distribución de elementos. | 
> Responsividad. | 
> Accesibilidad. | 
> Convenciones de interacción. | 

- Pendiente: colores corporativos, tipografía, responsividad, accesibilidad y convenciones de interacción no documentados.

---

### Aspectos Técnicos

#### [Datos]

##### Modelado y Almacenamiento

>  **GUIA**

> Integridad de datos. | 
> Normalización. | 
> Rendimiento de consultas. | 
> Retención de información. | 

> Base de Datos: SQL Server (confirmado).

> Tablas principales: pendiente de definir (modelo de datos no documentado).

> Relaciones: pendiente de definir.

> Índices: pendiente de definir.

> Estrategia de respaldo: excluida del alcance por decisión del usuario.

| Elemento                     | Descripción                                                                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Trazabilidad                 | Registro del detalle de cupón por transacción y usuario. *(RF03, EH02)*                                                                         |
| Datos de bonificación en NC  | Entrega de datos del descuento aplicado por transacción. La generación de la NC no forma parte del módulo. *(RF11, NE01; confirmado)*           |
| Datos del cupón para ticket  | Últimos caracteres del cupón, descuento aplicado, acumulación y canje de CB, y saldo CB disponible. *(RF12; incluido; detalle de CB pendiente)* |
| Reportes                     | Reporte de uso de cupones por usuario sin extracción manual. *(RF10, EH03)*                                                                     |
| Auditoría de parametrización | Excluido del alcance por decisión del usuario.                                                                                                  |
| Retención y respaldo         | Excluido del alcance por decisión del usuario.                                                                                                  |

- Pendiente: el detalle de trazabilidad, reportes y datos del ticket se completará al definir el modelo de datos (tablas, relaciones e índices).

---

#### [Configuración]

###### Variables y Parámetros

>  **GUIA**
> Variables de entorno. | 
> Configuración por ambiente. | 
> Configuración de servidor. | 
> Configuración de red. | 
> Secretos y credenciales. | 

| Parámetro | Tipo | Valor | Descripción                                                         |
| --------- | ---- | ----- | ------------------------------------------------------------------- |
| Pendiente | -    | -     | Variables, parámetros y configuración por ambiente no documentados. |

---

#### [Interacción UI]

#### Diseño Visual y Navegación

| Pantalla  | Objetivo                                                            | Observaciones                      |
| --------- | ------------------------------------------------------------------- | ---------------------------------- |
| Pendiente | Pantallas de administración de promociones y reportes no definidas. | Pendiente de definir (RF01, RF10). |

>  **GUIA**
> Experiencia de usuario.
> Flujo de navegación.
> Accesibilidad.
> Adaptabilidad.

- Pendiente: pantallas, flujo de navegación, experiencia de usuario, accesibilidad y adaptabilidad no definidos.

---

#### [Seguridad]

##### Controles de Seguridad

| Elemento      | Implementación                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Autenticación | Pendiente: mecanismo de autenticación de APIs REST no definido por el usuario. No se propone mecanismo. *(02, Seguridad)* |
| Autorización  | Pendiente: no definido.                                                                                                   |
| Roles         | Pendiente: no hay roles definidos.                                                                                        |
| Permisos      | Pendiente: no definido.                                                                                                   |
| Cifrado       | Confirmado por el usuario: no habrá cifrado de datos de socios. Normativa de protección de datos: pendiente.              |
| Auditoría     | Excluido del alcance por decisión del usuario (auditoría de parametrización).                                             |

>  **GUIA**
> Principio de mínimo privilegio. | 
> Protección de datos sensibles. | 
> Manejo seguro de credenciales. | 
> Cumplimiento normativo. | 

- Confirmado: no se implementará cifrado de datos de socios. Autenticación, autorización, roles y permisos quedan pendientes; no se proponen mecanismos sin definición del usuario.

---

#### [Manejo de Excepciones]

###### Estrategia de Gestión de Errores

| Tipo de Error | Comportamiento Esperado                                                                                                                       | Mensaje al Usuario |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| Funcional     | Rechazar o no aplicar la promoción fuera de vigencia, canal/sucursal no participante, límite de usos o audiencia no cumplida. *(EU01 a EU04)* | Pendiente          |
| Técnico       | Pendiente: no documentado.                                                                                                                    | Pendiente          |
| Integración   | No definido: por decisión del usuario se eliminó EU06 y no se define comportamiento ante fallo de integración.                                | Pendiente          |
| Seguridad     | Pendiente: depende de autenticación y autorización, aún no definidas.                                                                         | Pendiente          |

>  **GUIA**
> Registro de errores. | 
> Notificaciones. | 
> Recuperación controlada. | 
> Mensajes amigables. | 

- Pendiente: manejo de registro de errores, notificaciones y mensajes amigables al usuario. Los mensajes técnicos y de seguridad no están definidos.

---

#### [Procesos BackEnd]

###### Procesamiento y Servicios

| Proceso                                          | Descripción                                                                                            | Tipo          |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------- |
| API REST de recepción de transacciones y cupones | Servicio que recibe transacciones con cupón aplicado desde PDV y e-commerce. *(RF02, RF03; propuesta)* | Servicio      |
| Pendiente                                        | Pendiente de definir.                                                                                  | Job           |
| Pendiente                                        | Pendiente de definir (p. ej., generación de reportes de uso).                                          | Proceso Batch |
| Pendiente                                        | Pendiente de definir.                                                                                  | Microservicio |

>  **GUIA**
> Procesamiento asíncrono.
> Optimización de recursos.
> Escalabilidad.
> Monitoreo.

- Propuesta: la recepción de transacciones se realiza mediante la API REST. El modo de procesamiento (síncrono o asíncrono), jobs y procesos batch no están definidos.

---

#### [Integraciones Externas]

##### Integraciones con Terceros

| Sistema / API       | Propósito                                  | Método de Comunicación |
| ------------------- | ------------------------------------------ | ---------------------- |
| PDV Plexus          | Envío de transacciones con cupón aplicado  | API REST (confirmado)  |
| CX+ / PDV no Plexus | Envío de transacciones con cupón aplicado  | API REST               |
| E-commerce          | Intercambio de promociones y transacciones | API REST               |

>  **GUIA**
> Disponibilidad del servicio. | 
> Manejo de errores. | 
> Seguridad de comunicación. | 
> Versionamiento de APIs. | 
> Límites de consumo. | 

- Pendiente: disponibilidad del servicio, límites de consumo, versionamiento de APIs y seguridad de comunicación. Comportamiento ante fallo de integración: no definido (EU06 eliminado).

---

### Flujo de Funcionamiento General

> Describir la secuencia operativa de la solución.

> Paso 1: PDV o e-commerce envía la transacción con cupón aplicado a la API REST. Paso 2: el LMS valida vigencia, canal, sucursal, audiencia y límite de usos. Paso 3: el LMS registra el detalle del cupón por transacción y usuario. Paso 4: el LMS genera el reporte de uso por usuario y entrega los datos para la bonificación en NC (sin generar la NC) y los datos del cupón para el ticket (RF12; responsable de emisión del ticket pendiente). Resultado: trazabilidad de promociones sin extracción manual. *(Propuesta basada en EH02, EH03, EU01 a EU04)*

> Paso 1 / Procedimiento 1.

> Paso 2 / Procedimiento 2.

> Resultado Final.

1. PDV o e-commerce envía la transacción con cupón aplicado mediante la API REST.
2. El LMS valida vigencia, canal, sucursal, audiencia y límite de usos (EU01 a EU04).
3. El LMS registra el detalle del cupón por transacción y usuario (EH02).
4. El LMS entrega datos para la bonificación en NC (sin generar la NC) y datos del cupón para el ticket (RF11, RF12).
5. El LMS genera el reporte de uso de cupones por usuario (EH03).

---

##### Diagrama de Flujo (Opcional)

```text
[Inicio]
    |
    v
[Recibir transacción con cupón (API REST)]
    |
    v
[Validar promoción y registrar detalle del cupón]
    |
    v
[Reporte de uso, datos para NC y datos para ticket]
    |
    v
   [Fin]
```

---

### Avances

#### Estructura Actual de la Solución

> Describir la estructura técnica existente.
> Estado: la carpeta CODE/ solo contiene .gitkeep; no existe solución .NET implementada. La estructura siguiente es propuesta y está pendiente de validación.

```text
Solution
│
├── LCommon
├── LData
├── LBusiness
├── UI
└── Recursos
```

- Pendiente: estructura de la solución por capas (LCommon, LData, LBusiness, UI). Aún no existe código en CODE/.

---

#### Flujo del Funcionamiento Actual Implementado

> Documentar el comportamiento actual de la solución previo a los cambios.
> Funcionalidades completadas. |  Funcionalidades en progreso. | 
> Componentes existentes. |  Componentes faltantes. | 
> Estado de cada módulo. | 

| Funcionalidad                                          | Estado       | Observaciones                                                                               |
| ------------------------------------------------------ | ------------ | ------------------------------------------------------------------------------------------- |
| Administración de promociones Club en LMS (RF01)       | Pendiente    | Sin implementación; CODE/ solo contiene .gitkeep.                                           |
| Integración API REST con PDV y e-commerce (RF02, RF03) | Pendiente    | Plexus y CX+ no envían detalle de cupones hoy.                                              |
| Promociones de volumen (4x3, 5x4) en PDV               | Implementado | Operan parametrizadas en cada PDV, fuera del LMS.                                           |
| Reportes manuales de cupones (RF10 actual)             | Implementado | Proceso manual vigente: reportes mensuales CX+ y no Plexus; extracción de módulo en Plexus. |

---

------------------------------------------------------------

## PLAN DE DESARROLLO

> 05_PlanDev.md

---

### Plan de Desarrollo (Desarrollo)

> Lista jerarquizada de tareas accionables que deberán ser ejecutadas durante el ciclo de vida del proyecto.

> GUIA

> ID : Identificador de actividad - ACT02 

> Actividad : Nombre de Actividad  - "Actividad 2"

> Responsable:  Nombre de responsable - "Luis Zavala"

> Prioridad : Alta / Media / Baja 

> Estado : Parcial / Completo

#### Actividades

| ID    | Actividad                                                                                                                                             | Responsable | Prioridad | Estado    |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | --------- | --------- |
| ACT01 | Confirmar pendientes bloqueantes: mecanismo de autenticación y autorización de APIs, roles, detalle de CB en RF12 y responsable de emisión del ticket | Por asignar | Alta      | Pendiente |
| ACT02 | Definir IDE, librerías y control de versiones de la solución                                                                                          | Por asignar | Alta      | Pendiente |
| ACT03 | Crear la solución en CODE/ (.NET Framework 4.5, C#) con proyectos LCommon, LData, LBusiness y UI. Depende de: ACT02                                   | Por asignar | Alta      | Pendiente |
| ACT04 | Definir el modelo de datos en SQL Server (tablas, relaciones e índices). Depende de: ACT01                                                            | Por asignar | Alta      | Pendiente |
| ACT05 | Implementar LCommon: utilidades, constantes, enumeraciones y validaciones genéricas. Depende de: ACT03                                                | Por asignar | Media     | Pendiente |
| ACT06 | Implementar LData: entidades, DTOs, repositorios y acceso a SQL Server. Depende de: ACT03, ACT04                                                      | Por asignar | Alta      | Pendiente |
| ACT07 | Implementar LBusiness para vigencia, canal/sucursal y límite de usos (EU01 a EU04, NE02 a NE04). Depende de: ACT06                                    | Por asignar | Alta      | Pendiente |
| ACT08 | Implementar escenarios de descuento (RF04, RF05, RF06) y parametrización de promociones (RF08). Depende de: ACT07, ACT15                              | Por asignar | Media     | Pendiente |
| ACT09 | Implementar audiencia por perfil y consumo (RF07; ventanas NE05 pendientes). Depende de: ACT07                                                        | Por asignar | Alta      | Pendiente |
| ACT10 | Implementar API REST de recepción de transacciones y cupones (RF02, RF03; solo API REST). Depende de: ACT01, ACT07                                    | Por asignar | Alta      | Pendiente |
| ACT11 | Implementar registro del detalle de cupón por transacción y usuario (EH02). Depende de: ACT06, ACT10                                                  | Por asignar | Alta      | Pendiente |
| ACT12 | Implementar entrega de datos para bonificación en NC, sin generar la NC (RF11). Depende de: ACT11                                                     | Por asignar | Alta      | Pendiente |
| ACT13 | Implementar datos del cupón para ticket (RF12). Depende de: ACT01, ACT11                                                                              | Por asignar | Media     | Pendiente |
| ACT14 | Implementar reporte de uso de cupones por usuario (RF10, EH03). Depende de: ACT11                                                                     | Por asignar | Media     | Pendiente |
| ACT15 | Definir pantallas de administración de promociones y reportes (UI no documentada). Depende de: ACT01                                                  | Por asignar | Alta      | Pendiente |
| ACT16 | Implementar la UI de administración de promociones y reportes. Depende de: ACT08, ACT15                                                               | Por asignar | Media     | Pendiente |
| ACT17 | Resolver contradicciones documentales (RF09, EH08, NC en RF11, EH09 y auditoría en 02 y 03)                                                           | Por asignar | Alta      | Pendiente |
| ACT18 | Ejecutar pruebas de escenarios EH01 a EH11, EU01 a EU05 y criterios de rechazo CR01 a CR05. Depende de: ACT08 a ACT16, ACT17                          | Por asignar | Alta      | Pendiente |

---

### Consideraciones

> Identificar actividades bloqueantes.
> Identificar prerrequisitos técnicos o funcionales.
> Determinar riesgos asociados a retrasos.

- Actividades bloqueantes: ACT01 (autenticación, roles, detalle de CB) y ACT02 (IDE, librerías, control de versiones) bloquean el inicio de la codificación. ACT17 bloquea las pruebas (ACT18).
- Prerrequisitos técnicos: C#, .NET Framework 4.5 y SQL Server (confirmados). Pendientes: IDE, librerías, control de versiones y ambiente de base de datos.
- Prerrequisitos funcionales pendientes: valor del límite de usos (NE02), reglas de convivencia (NE06, NE07), ventanas de acumulado (NE05), mecánica de cálculo de bonificación en NC (NE01), alcance de RF12 y responsable de emisión del ticket.
- Riesgos de retraso: sin comportamiento definido ante fallo de integración (EU06 eliminado); sin mecanismo de seguridad de APIs; CODE/ no contiene código previo; contradicciones en 02 y 03 (RF09, EH08, NC en RF11, auditoría).
- Exclusiones confirmadas: RF09 (bonificación a concesionario), auditoría de parametrización, retención y respaldo, y cifrado de datos de socios.
- Los responsables, prioridades y estados son propuestas pendientes de asignación y confirmación por el usuario.

---

### Criterios para Inicio de Desarrollo

Antes de comenzar la ejecución del backlog deben cumplirse las siguientes condiciones:

- [ ] Requerimientos funcionales aprobados.
- [ ] Reglas de negocio definidas.
- [ ] Diseño técnico validado.
- [ ] Dependencias identificadas.
- [ ] Ambientes disponibles.
- [ ] Accesos y permisos otorgados.

---

---

### Aprobación Técnica

| Rol                       | Responsable | Fecha | Comentarios |
| ------------------------- | ----------- | ----- | ----------- |
| Arquitecto de Solución    |             |       |             |
| Líder Técnico             |             |       |             |
| Desarrollador Responsable |             |       |             |
| Responsable Funcional     |             |       |             |

---