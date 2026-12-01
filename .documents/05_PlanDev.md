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

| ID  | Actividad | Responsable | Prioridad | Estado | 
| --- | --------- | ----------- | --------- | ------ | 
| ACT01 | Confirmar pendientes bloqueantes: mecanismo de autenticación y autorización de APIs, roles, detalle de CB en RF12 y responsable de emisión del ticket | Por asignar | Alta | Pendiente |
| ACT02 | Definir IDE, librerías y control de versiones de la solución | Por asignar | Alta | Pendiente |
| ACT03 | Crear la solución en CODE/ (.NET Framework 4.5, C#) con proyectos LCommon, LData, LBusiness y UI. Depende de: ACT02 | Por asignar | Alta | Pendiente |
| ACT04 | Definir el modelo de datos en SQL Server (tablas, relaciones e índices). Depende de: ACT01 | Por asignar | Alta | Pendiente |
| ACT05 | Implementar LCommon: utilidades, constantes, enumeraciones y validaciones genéricas. Depende de: ACT03 | Por asignar | Media | Pendiente |
| ACT06 | Implementar LData: entidades, DTOs, repositorios y acceso a SQL Server. Depende de: ACT03, ACT04 | Por asignar | Alta | Pendiente |
| ACT07 | Implementar LBusiness para vigencia, canal/sucursal y límite de usos (EU01 a EU04, NE02 a NE04). Depende de: ACT06 | Por asignar | Alta | Pendiente |
| ACT08 | Implementar escenarios de descuento (RF04, RF05, RF06) y parametrización de promociones (RF08). Depende de: ACT07, ACT15 | Por asignar | Media | Pendiente |
| ACT09 | Implementar audiencia por perfil y consumo (RF07; ventanas NE05 pendientes). Depende de: ACT07 | Por asignar | Alta | Pendiente |
| ACT10 | Implementar API REST de recepción de transacciones y cupones (RF02, RF03; solo API REST). Depende de: ACT01, ACT07 | Por asignar | Alta | Pendiente |
| ACT11 | Implementar registro del detalle de cupón por transacción y usuario (EH02). Depende de: ACT06, ACT10 | Por asignar | Alta | Pendiente |
| ACT12 | Implementar entrega de datos para bonificación en NC, sin generar la NC (RF11). Depende de: ACT11 | Por asignar | Alta | Pendiente |
| ACT13 | Implementar datos del cupón para ticket (RF12). Depende de: ACT01, ACT11 | Por asignar | Media | Pendiente |
| ACT14 | Implementar reporte de uso de cupones por usuario (RF10, EH03). Depende de: ACT11 | Por asignar | Media | Pendiente |
| ACT15 | Definir pantallas de administración de promociones y reportes (UI no documentada). Depende de: ACT01 | Por asignar | Alta | Pendiente |
| ACT16 | Implementar la UI de administración de promociones y reportes. Depende de: ACT08, ACT15 | Por asignar | Media | Pendiente |
| ACT17 | Resolver contradicciones documentales (RF09, EH08, NC en RF11, EH09 y auditoría en 02 y 03) | Por asignar | Alta | Pendiente |
| ACT18 | Ejecutar pruebas de escenarios EH01 a EH11, EU01 a EU05 y criterios de rechazo CR01 a CR05. Depende de: ACT08 a ACT16, ACT17 | Por asignar | Alta | Pendiente |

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