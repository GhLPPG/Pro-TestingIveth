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

| Componente | Tipo          | Descripción | Dependencia |
| ---------- | ------------- | ----------- | ----------- |
| PDV Plexus | Origen        | Envía transacciones con cupón aplicado al LMS. *(RF03; confirmado: envío exclusivamente por API REST, sin correo)* | API REST |
| CX+ / PDV no Plexus | Origen | Envía transacciones con cupón aplicado; hoy no envía el detalle de cupones. *(RF03)* | API REST |
| E-commerce | Origen   | Intercambia promociones y transacciones con el LMS. *(RF02)* | API REST |
| LMS Lealtad | Destino | Administra promociones Club, recibe transacciones y genera reportes. *(RF01, RF02, RF10)* | Plataforma LMS |



---

### Lineamientos de Diseño y Arquitectura de Código

#### Tecnologías

> Definir el stack tecnológico utilizado para la solución.

| Categoría            | Tecnología |
| -------------------- | ---------- |
| Plataforma           | LMS de Lealtad (confirmado) |
| IDE                  | Pendiente |
| Lenguaje             | C# (confirmado) |
| Frameworks           | .NET Framework 4.5 (confirmado) |
| Base de Datos        | SQL Server (confirmado) |
| Librerías            | Pendiente |
| Control de Versiones | Pendiente |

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

| Elemento | Descripción |
| -------- | ----------- |
| Trazabilidad | Registro del detalle de cupón por transacción y usuario. *(RF03, EH02)* |
| Datos de bonificación en NC | Entrega de datos del descuento aplicado por transacción. La generación de la NC no forma parte del módulo. *(RF11, NE01; confirmado)* |
| Datos del cupón para ticket | Últimos caracteres del cupón, descuento aplicado, acumulación y canje de CB, y saldo CB disponible. *(RF12; incluido; detalle de CB pendiente)* |
| Reportes | Reporte de uso de cupones por usuario sin extracción manual. *(RF10, EH03)* |
| Auditoría de parametrización | Excluido del alcance por decisión del usuario. |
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

| Parámetro | Tipo | Valor | Descripción |
| --------- | ---- | ----- | ----------- |
| Pendiente | - | - | Variables, parámetros y configuración por ambiente no documentados. |

- 

---

#### [Interacción UI]

#### Diseño Visual y Navegación

| Pantalla | Objetivo | Observaciones |
| -------- | -------- | ------------- |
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

| Elemento      | Implementación |
| ------------- | -------------- |
| Autenticación | Pendiente: mecanismo de autenticación de APIs REST no definido por el usuario. No se propone mecanismo. *(02, Seguridad)* |
| Autorización  | Pendiente: no definido. |
| Roles         | Pendiente: no hay roles definidos. |
| Permisos      | Pendiente: no definido. |
| Cifrado       | Confirmado por el usuario: no habrá cifrado de datos de socios. Normativa de protección de datos: pendiente. |
| Auditoría     | Excluido del alcance por decisión del usuario (auditoría de parametrización). |

>  **GUIA**
> Principio de mínimo privilegio. | 
> Protección de datos sensibles. | 
> Manejo seguro de credenciales. | 
> Cumplimiento normativo. | 

- Confirmado: no se implementará cifrado de datos de socios. Autenticación, autorización, roles y permisos quedan pendientes; no se proponen mecanismos sin definición del usuario.

---

#### [Manejo de Excepciones]

###### Estrategia de Gestión de Errores

| Tipo de Error | Comportamiento Esperado | Mensaje al Usuario |
| ------------- | ----------------------- | ------------------ |
| Funcional     | Rechazar o no aplicar la promoción fuera de vigencia, canal/sucursal no participante, límite de usos o audiencia no cumplida. *(EU01 a EU04)* | Pendiente |
| Técnico       | Pendiente: no documentado. | Pendiente |
| Integración   | No definido: por decisión del usuario se eliminó EU06 y no se define comportamiento ante fallo de integración. | Pendiente |
| Seguridad     | Pendiente: depende de autenticación y autorización, aún no definidas. | Pendiente |

>  **GUIA**
> Registro de errores. | 
> Notificaciones. | 
> Recuperación controlada. | 
> Mensajes amigables. | 

- Pendiente: manejo de registro de errores, notificaciones y mensajes amigables al usuario. Los mensajes técnicos y de seguridad no están definidos.

---

#### [Procesos BackEnd]

###### Procesamiento y Servicios

| Proceso | Descripción | Tipo          |
| ------- | ----------- | ------------- |
| API REST de recepción de transacciones y cupones | Servicio que recibe transacciones con cupón aplicado desde PDV y e-commerce. *(RF02, RF03; propuesta)* | Servicio      |
| Pendiente | Pendiente de definir. | Job           |
| Pendiente | Pendiente de definir (p. ej., generación de reportes de uso). | Proceso Batch |
| Pendiente | Pendiente de definir. | Microservicio |

>  **GUIA**
> Procesamiento asíncrono.
> Optimización de recursos.
> Escalabilidad.
> Monitoreo.

- Propuesta: la recepción de transacciones se realiza mediante la API REST. El modo de procesamiento (síncrono o asíncrono), jobs y procesos batch no están definidos.

---

#### [Integraciones Externas]

##### Integraciones con Terceros

| Sistema / API | Propósito | Método de Comunicación |
| ------------- | --------- | ---------------------- |
| PDV Plexus | Envío de transacciones con cupón aplicado | API REST (confirmado) |
| CX+ / PDV no Plexus | Envío de transacciones con cupón aplicado | API REST |
| E-commerce | Intercambio de promociones y transacciones | API REST |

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

| Funcionalidad | Estado        | Observaciones |
| ------------- | ------------- | ------------- |
| Administración de promociones Club en LMS (RF01) | Pendiente | Sin implementación; CODE/ solo contiene .gitkeep. |
| Integración API REST con PDV y e-commerce (RF02, RF03) | Pendiente | Plexus y CX+ no envían detalle de cupones hoy. |
| Promociones de volumen (4x3, 5x4) en PDV | Implementado | Operan parametrizadas en cada PDV, fuera del LMS. |
| Reportes manuales de cupones (RF10 actual) | Implementado | Proceso manual vigente: reportes mensuales CX+ y no Plexus; extracción de módulo en Plexus. |

---