## HISTORIA DE USUARIO

> 01_UserHistory.md

### HISTORIA Y PROPOSITO

> Definir el problema / necesidad desde la perspectiva del usuario

- **Quién:** Área de Lealtad & CRM, que gestiona las promociones Club. *(Inferido del documento fuente; por confirmar si también aplica a socios Club, concesionarios y áreas comercial y regional.)*
  **Qué quiere:** Administrar las promociones Club de forma centralizada, con integración por API REST a los PDV y e-commerce.
  **Para qué:** Lograr trazabilidad de la aplicación de promociones por transacción y por usuario, eliminar los reportes manuales para bonificaciones en NC y aplicar descuentos % según características de la transacción y del usuario.

#### Mapeo del Proceso Actual (**)

> Realizar un "walkthrough"" del proceso para conocer cómo funciona (****Opcional**)  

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

> Resumen de ALTO nivel de cómo el equipo planea resolver ese problema  (****Opcional**) 

- Módulo estándar dentro de la plataforma de Lealtad LMS para administrar promociones Club de forma centralizada.
- Integración por API REST con los PDV y e-commerce.
- **Pendiente:** flujo general (la imagen del documento fuente no llegó al repositorio), capacidad LMS para request y response, y si la discriminación de promociones se realiza en el PDV.

<br><br><br><br><br>

### DETERMINAR ALCANCE

> Identificar Límites donde inicia y termina, y que se incluye y excluye explícitamente  

- **Incluye:** escenarios promocionales (% al total por monto mínimo o recurrencia; % a SKU por volumen mínimo; producto de regalo); parametrización (SKU, sucursales, concesionario, canal, vigencia, código de cupón, límite de usos por usuario, convivencia); audiencia (segmento, ocupación, nivel, antigüedad, montos y tickets acumulados); datos del cupón en el ticket; TyC Club y CAT para devoluciones y cancelaciones; reportes de uso de cupones por usuario.
- **Excluye:** **Pendiente:** no documentado.
- **Pendiente de confirmar:** migración de las promociones de volumen actuales; cambios en Plexus y CX+; si el módulo genera la NC; alcance de TyC, CAT y ticket.

_ _ _ 