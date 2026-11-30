## DISEÑO TÉCNICO Y ESPECIFICACIONES DE LA SOLUCIÓN

> 04_TecDesign.md
> Este documento describe la arquitectura técnica, lineamientos de diseño, componentes tecnológicos, flujo de funcionamiento y estado actual de implementación de la solución.

---

### Contexto

#### Introducción

> Describir el objetivo técnico de la solución, el problema que resuelve y el alcance de la implementación.

>  Información General

- Nombre de la Solución: Administración centralizada de promociones Club (cupones) en la plataforma LMS de Lealtad. *(RF01)*
- Objetivo: Centralizar la administración de promociones Club, integrar cupones aplicados por transacción desde PDV y e-commerce mediante API REST, y generar reportes de uso por usuario. Alcance según `02_ReqsDefinition.md` y `03_AcceptCriteria.md`. *(Propuesta; alcance de RF09, RF11 y RF12 pendiente de confirmar)*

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
| PDV Plexus | Origen        | Envía transacciones con cupón aplicado al LMS. *(RF03, pendiente detalle de envío)* | API REST |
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
| Lenguaje             | Pendiente |
| Frameworks           | Pendiente |
| Base de Datos        | Pendiente |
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

- 
- 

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

- 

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

- 

---

###### LBusiness

> **Responsabilidades de Lógica y Servicios de Negocio**

> Casos de uso. | 
> Reglas de negocio. | 
> Servicios. | 
> Procesos de validación. | 
> Orquestación de operaciones. | 
> Integración entre capas. | 

- 

---

###### UI

> **Responsabilidades de la Interfaz de Usuario**

> Pantallas. | 
> Formularios. | 
> Componentes visuales. | 
> Eventos de usuario. | 
> Navegación. | 
> Presentación de información. | 

- 

---

### Diseño UI

#### Modo de Creación de Controles

| Modalidad           | Descripción                                               |
| ------------------- | --------------------------------------------------------- |
| Tiempo de Diseño    | Controles definidos y configurados durante el desarrollo. |
| Tiempo de Ejecución | Controles generados dinámicamente en tiempo de ejecución. |

---

#### Estilo de Controles

> Definir lineamientos visuales y de experiencia de usuario.

> Colores corporativos. | 
> Tipografía. | 
> Distribución de elementos. | 
> Responsividad. | 
> Accesibilidad. | 
> Convenciones de interacción. | 

- 

---

### Aspectos Técnicos

#### [Datos]

##### Modelado y Almacenamiento

>  **GUIA**

> Integridad de datos. | 
> Normalización. | 
> Rendimiento de consultas. | 
> Retención de información. | 

> | Base de Datos | |

> | Tablas Principales | |

> | Relaciones | |

> | Índices | |

> | Estrategia de Respaldo | |

| Elemento | Descripción |
| -------- | ----------- |
| Trazabilidad | Registro del detalle de cupón por transacción y usuario. *(RF03, EH02)* |
| Reportes | Reporte de uso de cupones por usuario sin extracción manual. *(RF10, EH03)* |
| Auditoría de parametrización | Pendiente: no documentado. |
| Retención y respaldo | Pendiente: no documentado. |

- 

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
|           |      |       |             |

- 

---

#### [Interacción UI]

#### Diseño Visual y Navegación

| Pantalla | Objetivo | Observaciones |
| -------- | -------- | ------------- |
|          |          |               |

>  **GUIA**
> Experiencia de usuario.
> Flujo de navegación.
> Accesibilidad.
> Adaptabilidad.

- 

---

#### [Seguridad]

##### Controles de Seguridad

| Elemento      | Implementación |
| ------------- | -------------- |
| Autenticación | Pendiente: mecanismo de autenticación de APIs REST no definido. *(02, Seguridad)* |
| Autorización  | Pendiente: no definido. |
| Roles         | Pendiente: no definido. |
| Permisos      | Pendiente: no definido. |
| Cifrado       | Pendiente: cifrado y normativa de protección de datos de perfiles de socios. |
| Auditoría     | Pendiente: auditoría de cambios de parametrización. |

>  **GUIA**
> Principio de mínimo privilegio. | 
> Protección de datos sensibles. | 
> Manejo seguro de credenciales. | 
> Cumplimiento normativo. | 

- 

---

#### [Manejo de Excepciones]

###### Estrategia de Gestión de Errores

| Tipo de Error | Comportamiento Esperado | Mensaje al Usuario |
| ------------- | ----------------------- | ------------------ |
| Funcional     | Rechazar o no aplicar la promoción fuera de vigencia, canal/sucursal no participante, límite de usos o audiencia no cumplida. *(EU01 a EU04)* | Pendiente |
| Técnico       | Pendiente: no documentado. | Pendiente |
| Integración   | Pendiente: comportamiento ante fallo de la integración API no definido (EU06 eliminado por decisión). | Pendiente |
| Seguridad     | Pendiente: no definido. | Pendiente |

>  **GUIA**
> Registro de errores. | 
> Notificaciones. | 
> Recuperación controlada. | 
> Mensajes amigables. | 

- 

---

#### [Procesos BackEnd]

###### Procesamiento y Servicios

| Proceso | Descripción | Tipo          |
| ------- | ----------- | ------------- |
|         |             | Servicio      |
|         |             | Job           |
|         |             | Proceso Batch |
|         |             | Microservicio |

>  **GUIA**
> Procesamiento asíncrono.
> Optimización de recursos.
> Escalabilidad.
> Monitoreo.

- 

---

#### [Integraciones Externas]

##### Integraciones con Terceros

| Sistema / API | Propósito | Método de Comunicación |
| ------------- | --------- | ---------------------- |
|               |           |                        |

>  **GUIA**
> Disponibilidad del servicio. | 
> Manejo de errores. | 
> Seguridad de comunicación. | 
> Versionamiento de APIs. | 
> Límites de consumo. | 

- 

---

### Flujo de Funcionamiento General

> Describir la secuencia operativa de la solución.

> Paso 1: PDV o e-commerce envía la transacción con cupón aplicado a la API REST. Paso 2: el LMS valida vigencia, canal, sucursal, audiencia y límite de usos. Paso 3: el LMS registra el detalle del cupón por transacción y usuario. Paso 4: el LMS genera el reporte de uso por usuario. Resultado: trazabilidad de promociones sin extracción manual. *(Propuesta basada en EH02, EH03, EU01 a EU04)*

> Paso 1 / Procedimiento 1.

> Paso 2 / Procedimiento 2.

> Resultado Final.

1.     
2. 
3.
4. 
5. 

---

##### Diagrama de Flujo (Opcional)

```text
[Inicio]
    |
    v
[Proceso 1]
    |
    v
[Proceso 2]
    |
    v
[Resultado]
    |
    v
   [Fin]
```

---

### Avances

#### Estructura Actual de la Solución

> Describir la estructura técnica existente.

```text
Solution
│
├── LCommon
├── LData
├── LBusiness
├── UI
└── Recursos
```

- 

---

#### Flujo del Funcionamiento Actual Implementado

> Documentar el comportamiento actual de la solución previo a los cambios.
> Funcionalidades completadas. |  Funcionalidades en progreso. | 
> Componentes existentes. |  Componentes faltantes. | 
> Estado de cada módulo. | 

| Funcionalidad | Estado        | Observaciones |
| ------------- | ------------- | ------------- |
|               | Pendiente     |               |
|               | En Desarrollo |               |
|               | Implementado  |               |

---