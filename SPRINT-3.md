# OptiWay — Sprint 3

- **Video Sprint 3 Review :**
  - [Demo](https://youtu.be/PKmsT-sonDw)
- **Credenciales de Desarrollo:** [AQUÍ](https://github.com/Empresa-Real/OptiWay-Backend#credenciales-de-desarrollo-y-pruebas)
- **Despliegues en Producción (Cloud):**
  - **Frontend Web:** [Opti-Way | SupplyCore (Vercel)](https://opti-way-frontend.vercel.app/)
  - **Backend API REST:** [OptiWay Backend (Render)](https://optiway-backend.onrender.com/)
  - **Documentación Interactiva Swagger UI:** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Tablero de Historias de Usuario (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Repositorio en GitHub:** [OptiWay-Backend](https://github.com/Empresa-Real/OptiWay-Backend)

## Índice

1. [Objetivo del Sprint](#1-objetivo-del-sprint)
2. [Entrega 1 y 2 Corregida (Retroalimentación)](#2-entrega-1-y-2-corregida)
   - 2.1 [Observaciones de Retroalimentación Atendidas](#21-observaciones-de-retroalimentacion-atendidas)
   - 2.2 [BPMN Actualizado y Corregido (Sprints 1, 2 y 3)](#22-bpmn-actualizado-y-corregido)
   - 2.3 [Diagrama de Clases Actualizado y Corregido (SOLID y Patrones)](#23-diagrama-de-clases-actualizado-y-corregido)
3. [Historias de Usuario del Sprint 3](#3-historias-de-usuario-del-sprint-3)
4. [Diagrama de Componentes](#4-diagrama-de-componentes)
5. [Diagrama de Despliegue (Refinado)](#5-diagrama-de-despliegue)
6. [Diagramas de Secuencias (Uno por cada HU del Sprint 3)](#6-diagramas-de-secuencias)
7. [Máquina de Estados](#7-maquina-de-estados)
8. [Aplicación de Patrón de Diseño](#8-aplicacion-de-patron-de-diseno)
9. [Uso de Código Limpio y Principios SOLID](#9-uso-de-codigo-limpio)
10. [Identificación de Vulnerabilidades del Sistema](#10-identificacion-de-vulnerabilidades-del-sistema)
    - 10.1 [Análisis de Dependencias (SCA)](#101-analisis-de-dependencias-sca)
    - 10.2 [Análisis Dinámico (DAST)](#102-analisis-dinamico-dast)
    - 10.3 [Matriz de Hallazgos y Mitigación](#103-matriz-de-hallazgos-y-mitigacion)
    - 10.4 [Evidencias de Seguridad](#104-evidencias-de-seguridad)
11. [Casos de Prueba (Mínimo 3 por HU)](#11-casos-de-prueba)
12. [Validación del MVP y Funcionalidad del Prototipo](#12-validacion-del-mvp)
13. [Conclusiones Finales del Proyecto](#13-conclusiones-finales-del-proyecto)
14. [Evidencias (Sprint 3 y Fábrica Escuela)](#14-evidencias)

---

<a id="1-objetivo-del-sprint"></a>
## 1. Objetivo del Sprint

> *(Definir consolidación arquitectónica, funcionalidades finales del MVP, aplicación de patrón de diseño, pruebas integrales y documentación del sistema.)*

---

<a id="2-entrega-1-y-2-corregida"></a>
## 2. Entrega 1 y 2 Corregida

> **Requisito obligatorio (sin penalización):** Se deben aplicar **todas** las observaciones y recomendaciones previas de las Entregas 1 y 2.

<a id="21-observaciones-de-retroalimentacion-atendidas"></a>
### 2.1 Observaciones de Retroalimentación Atendidas

| Entrega | Observación de la Docente / Fábrica Escuela | Corrección Realizada | Evidencia |
|:-------:|---------------------------------------------|----------------------|-----------|
| Entrega 1 | *(Describir observación 1)* | *(Describir ajuste realizado)* | *(Enlace / imagen)* |
| Entrega 2 | **C4 Sintaxis:** Uso de líneas punteadas, símbolos no recomendados y falta de marco del sistema. | Se corrigió la sintaxis, notación C4 y se agregó el marco del sistema. | [![C4-Contexto.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contexto.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contexto.png) |
| Entrega 2 | **C4 Contenedores:** Faltaban los actores en el diagrama y había problemas de notación. | Se agregaron los actores y se corrigió la notación del diagrama de contenedores. | [![C4-Contenedores.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contenedores.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contenedores.png) |
| Entrega 2 | **C4 Componentes:** Problemas de notación y ausencia de detalle en componentes del backend. | Se actualizó el diagrama de componentes del backend con la notación C4 correcta. | [![C4-Componentes-Backend.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Componentes-Backend.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Componentes-Backend.png) |

<a id="22-bpmn-actualizado-y-corregido"></a>
### 2.2 BPMN Actualizado y Corregido (Sprints 1, 2 y 3)

- **Descripción de ajustes realizados al proceso:** *(Explicar refinamientos al BPMN para cubrir de forma consistente los Sprints 1, 2 y 3.)*
- **Enlace al Diagrama BPMN Corregido:** `(Insertar enlace a Miro / Drive)`
- *(Insertar imagen del diagrama BPMN actualizado.)*

<a id="23-diagrama-de-clases-actualizado-y-corregido"></a>
### 2.3 Diagrama de Clases Actualizado y Corregido (SOLID y Patrones) (Cristian)

- **Descripción de ajustes realizados:**
  - Inclusión de los métodos identificados en los **Diagramas de Secuencias**.
  - Inclusión de las funciones/métodos responsables de los **cambios de estado** de la Máquina de Estados.
  - Refinamiento aplicando **principios SOLID** y la estructura del **Patrón de Diseño** seleccionado para los Sprints 1, 2 y 3.
- **Enlace al Diagrama de Clases Corregido:** `(Insertar enlace a Draw.io / Drive)`
- *(Insertar imagen del diagrama de clases actualizado.)*

---

<a id="3-historias-de-usuario-del-sprint-3"></a>
## 3. Historias de Usuario del Sprint 3

A continuación se detallan las **10 Historias de Usuario** del Sprint 3 (**9 funcionales** + **1 de accesibilidad**) en formato formal Gherkin (`Dado que / Cuando / Entonces / Y`), para su trazabilidad con los diagramas de secuencia y casos de prueba:

---

### HU-08: Desactivar tienda
**Como** Administrador del sistema  
**Quiero** desactivar una tienda  
**Para** mantener actualizada la plataforma cuando esa tienda cierra o deja de operar, conservando su historial.  

#### Criterios de Aceptación
**Escenario 1: Desactivación exitosa de tienda sin órdenes en tránsito**
- **Dado que** el Administrador está autenticado y selecciona una tienda activa que no tiene órdenes de reposición en tránsito
- **Cuando** solicita desactivar la tienda (`activo = false`) mediante `PATCH /api/tiendas/{id}/estado`
- **Entonces** el sistema cambia el estado de la tienda a `"Inactiva"` (`200 OK`)
- **Y** conserva su historial de ventas e inventario sin permitir nuevas asignaciones.

**Escenario 2: Advertencia por órdenes de reposición en tránsito (Flujo alternativo)**
- **Dado que** la tienda seleccionada posee órdenes de reposición en estado `EN_TRANSITO` o `ENVIADA`
- **Cuando** el Administrador intenta desactivarla sin confirmación (`confirmarConOrdenesEnTransito = false` o ausente)
- **Entonces** el sistema detiene la operación (`409 Conflict`) y advierte que existen órdenes en tránsito solicitando confirmación explícita.

**Escenario 3: Confirmación explícita de desactivación con órdenes en tránsito**
- **Dado que** el sistema advirtió sobre órdenes en tránsito en la tienda
- **Cuando** el Administrador confirma la acción enviando `confirmarConOrdenesEnTransito = true`
- **Entonces** el sistema actualiza la tienda a `"Inactiva"` (`200 OK`) preservando el historial.

---

### HU-10: Desactivar centro de distribución
**Como** Administrador del sistema  
**Quiero** desactivar un centro de distribución  
**Para** reflejar que ya no está operativo y evitar que se le sigan asignando tiendas o recomendaciones de reposición.  

#### Criterios de Aceptación
**Escenario 1: Desactivación exitosa de CD sin tiendas asignadas**
- **Dado que** el Administrador está autenticado y selecciona un CD activo sin tiendas en su zona de cobertura
- **Cuando** envía la solicitud de desactivación (`activo = false`) a `PATCH /api/centros-distribucion/{id}/estado`
- **Entonces** el sistema actualiza el estado del CD a `"Inactivo"` (`200 OK`) y conserva su historial.

**Escenario 2: Advertencia por tiendas asignadas en cobertura (Flujo alternativo)**
- **Dado que** el CD seleccionado abastece a una o más tiendas activas
- **Cuando** el Administrador intenta desactivarlo sin enviar `confirmarConTiendasAsignadas = true`
- **Entonces** el sistema rechaza la operación (`409 Conflict`) y advierte que el centro tiene tiendas asignadas.

**Escenario 3: Confirmación explícita de desactivación con tiendas asignadas**
- **Dado que** el Administrador decide continuar tras la advertencia de tiendas asignadas
- **Cuando** envía `activo = false` junto con `confirmarConTiendasAsignadas = true`
- **Entonces** el sistema marca el CD como `"Inactivo"` (`200 OK`) e impide que reciba nuevos ingresos de mercancía o recomendaciones.

---

### HU-13: Ajustar inventario de mi tienda
**Como** Encargado de tienda  
**Quiero** ajustar la cantidad registrada de un producto  
**Para** que coincida con el conteo físico y evitar diferencias entre lo real y lo registrado en el sistema.  

#### Criterios de Aceptación
**Escenario 1: Ajuste exitoso de inventario en tienda**
- **Dado que** el Encargado de Tienda está autenticado sobre su tienda asignada y el producto existe en su inventario
- **Cuando** envía la nueva cantidad física (`nuevaCantidad >= 0`) a `POST /api/inventario/ajustes`
- **Entonces** el sistema actualiza `cantidadActual` en el inventario con bloqueo transaccional (`201 Created`)
- **Y** registra la auditoría del ajuste con la diferencia, la fecha y el usuario responsable.

**Escenario 2: Rechazo por cantidad negativa (Flujo alternativo)**
- **Dado que** el Encargado de Tienda ingresa una `nuevaCantidad` menor a cero
- **Cuando** intenta guardar el ajuste
- **Entonces** el sistema rechaza la petición (`400 Bad Request`) indicando que la nueva cantidad debe ser mayor o igual a cero y no modifica el inventario.

**Escenario 3: Restricción de acceso a otra tienda (Flujo alternativo)**
- **Dado que** un usuario intenta ajustar el inventario de una tienda que no tiene asignada
- **Cuando** envía la solicitud
- **Entonces** el sistema bloquea la operación (`403 Forbidden`).

---

### HU-15: Solicitar reposición manual
**Como** Encargado de tienda  
**Quiero** solicitar reposición de un producto cuando note que se está agotando  
**Para** anticiparme antes de perder ventas.  

#### Criterios de Aceptación
**Escenario 1: Registro exitoso de solicitud de reposición**
- **Dado que** el Encargado de Tienda está autenticado sobre su tienda activa y selecciona un producto existente
- **Cuando** envía `productoId` y una `cantidad` válida (`>= 1`) a `POST /api/tiendas/{id}/solicitudes-reposicion`
- **Entonces** el sistema registra la solicitud en estado `PENDIENTE` (`201 Created`)
- **Y** la deja visible para el Planificador en `GET /api/solicitudes-reposicion`.

**Escenario 2: Rechazo por cantidad faltante o inválida (Flujo alternativo)**
- **Dado que** el Encargado de Tienda omite la cantidad o ingresa un valor menor a `1`
- **Cuando** intenta enviar la solicitud de reposición
- **Entonces** el sistema rechaza la petición (`400 Bad Request`) y no registra la solicitud.

**Escenario 3: Rechazo por tienda inactiva (Flujo alternativo)**
- **Dado que** la tienda se encuentra en estado `"Inactiva"`
- **Cuando** se intenta registrar una solicitud de reposición manual
- **Entonces** el sistema bloquea la operación (`409 Conflict`).

---

### HU-17: Ajustar inventario de mi centro de distribución
**Como** Encargado de centro de distribución  
**Quiero** ajustar la cantidad registrada de un producto  
**Para** que coincida con el conteo físico de mi centro.  

#### Criterios de Aceptación
**Escenario 1: Ajuste exitoso de inventario en CD propio**
- **Dado que** el Encargado de CD está autenticado como encargado asignado al centro y el producto está en su inventario
- **Cuando** envía `productoId` y `nuevaCantidad >= 0` a `PATCH /api/centros-distribucion/{id}/inventario`
- **Entonces** el sistema actualiza la cantidad en bodega (`200 OK`)
- **Y** registra la auditoría del ajuste con diferencia, fecha y usuario responsable.

**Escenario 2: Rechazo por cantidad negativa (Flujo alternativo)**
- **Dado que** el Encargado de CD ingresa una `nuevaCantidad` negativa
- **Cuando** envía la solicitud de ajuste
- **Entonces** el sistema responde con `400 Bad Request` y no altera las existencias del CD.

**Escenario 3: Restricción a usuarios no asignados al CD (Flujo alternativo)**
- **Dado que** un usuario que no es el `ENCARGADO_CD` asignado intenta ajustar el inventario del centro
- **Cuando** realiza la petición
- **Entonces** el sistema deniega el acceso (`403 Forbidden`).

---

### HU-19: Consultar patrones de demanda por tienda y producto
**Como** Planificador de cadena de suministro  
**Quiero** ver el histórico de ventas de cada producto por tienda en un rango de fechas  
**Para** identificar qué se vende más, en qué temporadas y qué tiendas tienen mayor o menor rotación.  

#### Criterios de Aceptación
**Escenario 1: Consulta y comparación de patrones de demanda entre tiendas**
- **Dado que** el Planificador está autenticado y existen ventas registradas para el producto en el rango `[desde, hasta]`
- **Cuando** consulta `GET /api/demanda/patrones` indicando `productoId`, una o más `tiendaIds`, `desde` y `hasta` (máximo 366 días y 50 tiendas)
- **Entonces** el sistema retorna `200 OK` con la evolución diaria de unidades vendidas por tienda (completando con `0` los días sin ventas)
- **Y** resalta en `tiendasMayorRotacion` y `tiendasMenorRotacion` las tiendas con mayor y menor volumen vendido.

**Escenario 2: Rechazo por rango de fechas o límite de tiendas excedido (Flujo alternativo)**
- **Dado que** el Planificador envía fechas invertidas (`desde > hasta`), un rango superior a `366` días o más de `50` tiendas distintas
- **Cuando** realiza la consulta
- **Entonces** el sistema rechaza la petición con `400 Bad Request`.

**Escenario 3: Restricción por rol (Flujo alternativo)**
- **Dado que** un usuario con rol distinto a `PLANIFICADOR` intenta consultar los patrones de demanda
- **Cuando** envía la petición
- **Entonces** el sistema deniega el acceso (`403 Forbidden`).

---

### HU-20: Crear recomendación de reposición
**Como** Planificador de cadena de suministro  
**Quiero** crear una recomendación de reposición indicando producto, cantidad, centro de distribución de origen y tienda de destino  
**Para** decidir con criterio qué trasladar y hacia dónde a partir del inventario consolidado.  

#### Criterios de Aceptación
**Escenario 1: Creación exitosa de recomendación dentro de cobertura**
- **Dado que** el Planificador está autenticado, el producto/CD/tienda están activos, el CD pertenece a la zona de cobertura de la tienda y cuenta con stock suficiente
- **Cuando** envía la solicitud a `POST /api/recomendaciones-reposicion`
- **Entonces** el sistema registra la recomendación en estado `PROPUESTA` (`201 Created`).

**Escenario 2: Rechazo por stock insuficiente en el CD de origen (Flujo alternativo)**
- **Dado que** la cantidad solicitada supera las existencias disponibles del producto en el CD de origen
- **Cuando** el Planificador intenta crear la recomendación
- **Entonces** el sistema bloquea la creación (`400 Bad Request`) informando el stock disponible y no guarda la propuesta.

**Escenario 3: Advertencia y confirmación cuando el CD está fuera de cobertura (Flujo alternativo)**
- **Dado que** el CD seleccionado no cubre a la tienda destino
- **Cuando** el Planificador envía la solicitud sin confirmación (`confirmarFueraDeCobertura = false`)
- **Entonces** el sistema advierte la inconsistencia (`409 Conflict`)
- **Y** si el Planificador reenvía con `confirmarFueraDeCobertura = true`, registra la recomendación en estado `PROPUESTA` marcando `fueraDeCobertura = true`.

---

### HU-21: Aprobar, ajustar o rechazar una recomendación de reposición
**Como** Planificador de cadena de suministro  
**Quiero** aprobar, ajustar o rechazar una recomendación de reposición antes de que se convierta en una orden  
**Para** mantener control sobre los traslados de mercancía.  

#### Criterios de Aceptación
**Escenario 1: Aprobación directa de recomendación**
- **Dado que** existe una recomendación en estado `PROPUESTA` y el CD de origen tiene stock suficiente
- **Cuando** el Planificador la aprueba en `PATCH /api/recomendaciones-reposicion/{id}/aprobar`
- **Entonces** el sistema cambia la recomendación a `APROBADA`, genera una orden de reposición en estado `APROBADA` (`200 OK`) y registra el usuario y la fecha de resolución.

**Escenario 2: Aprobación con ajuste de cantidad o CD de origen**
- **Dado que** existe una recomendación en estado `PROPUESTA`
- **Cuando** el Planificador envía `cantidadAjustada` o un nuevo `centroDistribucionOrigenId` válido al aprobar
- **Entonces** el sistema valida el stock del CD final, genera la orden de reposición `APROBADA` con los valores ajustados (`200 OK`) y conserva trazabilidad de la propuesta original.

**Escenario 3: Rechazo con motivo obligatorio**
- **Dado que** existe una recomendación en estado `PROPUESTA`
- **Cuando** el Planificador la rechaza en `PATCH /api/recomendaciones-reposicion/{id}/rechazar` indicando un `motivo` no vacío
- **Entonces** el sistema marca la recomendación como `RECHAZADA` (`200 OK`), guarda el motivo y el responsable, y **no** genera ninguna orden de reposición.

---

### HU-27: Reporte de rotación de productos por tienda
**Como** Planificador de cadena de suministro  
**Quiero** generar y exportar un reporte de rotación de productos por tienda con métricas como unidades vendidas y tiempo promedio en inventario  
**Para** identificar cuáles productos rotan rápido y cuáles casi no se venden.  

#### Criterios de Aceptación
**Escenario 1: Generación de reporte de rotación por tienda y rango de fechas**
- **Dado que** el Planificador está autenticado y selecciona una tienda y un rango de fechas `[desde, hasta]`
- **Cuando** consulta `GET /api/reportes/rotacion`
- **Entonces** el sistema retorna `200 OK` con las métricas por producto (unidades vendidas, tiempo promedio en inventario y clasificación de rotación).

**Escenario 2: Exportación del reporte a archivo descargable**
- **Dado que** el Planificador visualiza o solicita el reporte de rotación para un rango de fechas válido
- **Cuando** solicita la exportación en `GET /api/reportes/rotacion/exportar`
- **Entonces** el sistema genera y descarga el archivo del reporte (`200 OK`) con los datos filtrados.

**Escenario 3: Parámetros de fecha inválidos o rol no autorizado (Flujo alternativo)**
- **Dado que** se envía un rango con `desde > hasta` o accede un usuario sin rol `PLANIFICADOR`
- **Cuando** se solicita el reporte o su exportación
- **Entonces** el sistema rechaza la petición (`400 Bad Request` o `403 Forbidden` respectivamente).

---

### HU-ACC: Modo de alto contraste (Accesibilidad — WCAG 2.2 AA)
**Como** Usuario del sistema con baja visión o sensibilidad al contraste  
**Quiero** activar un modo de alto contraste en la interfaz web  
**Para** distinguir claramente textos, botones, alertas y formularios cumpliendo con los criterios de accesibilidad WCAG 2.2 AA.  

#### Criterios de Aceptación
**Escenario 1: Activación del modo de alto contraste desde la interfaz**
- **Dado que** el usuario se encuentra autenticado o en la aplicación web de OptiWay
- **Cuando** activa el control de **Modo de alto contraste** (accesible también mediante teclado)
- **Entonces** la interfaz aplica de inmediato la paleta de alto contraste en textos, fondos, bordes y estados de foco manteniendo legibilidad según WCAG 2.2 AA.

**Escenario 2: Persistencia de la preferencia de accesibilidad**
- **Dado que** el usuario activó el modo de alto contraste en su sesión
- **Cuando** navega entre distintos módulos o recarga la página
- **Entonces** el sistema conserva activo el modo de alto contraste hasta que el usuario decida desactivarlo.

**Escenario 3: Desactivación y retorno al tema estándar**
- **Dado que** el modo de alto contraste se encuentra activo
- **Cuando** el usuario pulsa nuevamente el control para desactivarlo
- **Entonces** la interfaz restaura de forma inmediata la paleta visual estándar sin perder el estado de la pantalla actual.

---

<a id="4-diagrama-de-componentes"></a>
## 4. Diagrama de Componentes (Mateo)

### 4.1 Descripción
*(Explicar la interacción entre módulos de la Arquitectura Hexagonal: adaptadores de entrada REST, puertos de entrada, servicios de aplicación, modelo de dominio, puertos de salida y adaptadores de persistencia/autenticación.)*

### 4.2 Diagrama
- **Enlace al Diagrama de Componentes:** `(Insertar enlace)`
- *(Insertar diagrama.)*

---

<a id="5-diagrama-de-despliegue"></a>
## 5. Diagrama de Despliegue (Mateo)

### 5.1 Infraestructura Propuesta (Refinamiento Completo)
*(Describir nodos, servidores, contenedores, servicios gestionados en la nube —Vercel, Render, PostgreSQL/Supabase—, protocolos de comunicación y entorno de ejecución completo para el proyecto.)*

### 5.2 Diagrama
- **Enlace al Diagrama de Despliegue Refinado:** `(Insertar enlace)`
- *(Insertar diagrama.)*

---

<a id="6-diagramas-de-secuencias"></a>
## 6. Diagramas de Secuencias (Cada dueño de HU; consolida Emanuel)

> **Reglas de elaboración y rúbrica:**
> - Incluir **un diagrama de secuencias por cada Historia de Usuario funcional del Sprint 3** (no del sistema completo).
> - Identificar los objetos principales que interactúan, usando sintaxis UML adecuada.
> - Detallar los **métodos concretos** y el **manejo de errores** (flujos alternativos / excepciones).
> - **Consistencia obligatoria:** Todos los métodos que aparezcan en los diagramas de secuencia deben existir modelados en el **Diagrama de Clases**.

### 6.1 HU-13 — `Ajustar inventario de tienda`
https://drive.google.com/file/d/15oYhnVVPdIZXbbElXcWoSFaf02SHSbsx/view?usp=sharing

### 6.2 HU-19 — `Consultar patrones de demanda`
https://drive.google.com/file/d/1WiY0dnwesiuLOwtfea1d-UN-QMzBvaUW/view?usp=sharing

### HU-21 — Aprobar, ajustar o rechazar una recomendación de reposición
- **Enlace al Diagrama:** [Diagrama de Secuencia HU-21](https://drive.google.com/file/d/15l2BMIB5-MfzaF-rsZxvcaSUzCyF72ZO/view?usp=sharing)

[![Diagrama de Secuencia HU-21](https://drive.google.com/uc?export=view&id=15l2BMIB5-MfzaF-rsZxvcaSUzCyF72ZO)](https://drive.google.com/file/d/15l2BMIB5-MfzaF-rsZxvcaSUzCyF72ZO/view?usp=sharing)

---

<a id="7-maquina-de-estados"></a>
## 7. Máquina de Estados (Cristian)

> **Reglas de elaboración y rúbrica:**
> - Mínimo **una máquina de estados por objeto/entidad interesante** del sistema (**NO** por historia de usuario).
> - Usar el símbolo de estado estándar **UML 2.5** (con sus **tres divisiones**: nombre del estado, atributos/variables de estado y actividades internas `entry / do / exit`).
> - **Sin objetos externos dentro del diagrama** (ej. no incluir objetos de notificación dentro de la máquina de estados).
> - Incluir **estado inactivo** cuando aplique, **estados finales** tras los estados terminales (ej. completada y cancelada), **guardas explícitas** de confirmación (no basta con que llegue la hora/plazo; debe existir confirmación explícita), **tiempo máximo de confirmación** cuando aplique, y transiciones válidas desde estado **pendiente** (ej. permitir cancelación estando pendiente).
> - Las funciones/métodos que ejecutan los cambios de estado deben quedar modelados en el **Diagrama de Clases**.

### 7.1 Entidad Analizada
- **Objeto / Entidad seleccionada:** *OrdenReposicion (entidad de dominio del ciclo de reposición de inventario en OptiWay)*
- **Descripción de estados y transiciones:** **Estado inicial ([*]) $\rightarrow$ PENDIENTE:** Se crea la orden de reposición (crearOrden(...)) con cantidad, origen, destino y ventana de tiempo límite de confirmación (fechaLimiteConfirmacion)

**Atributos del estado:** cantidadSolicitada, origenId, destinoId, fechaLimiteConfirmacion.

**Actividades internas (UML 2.5): entry / registrarPendienteYPlazo(), do / esperarConfirmacionDentroDelPlazo(), exit / limpiarEsperaConfirmacion().

**PENDIENTE $\rightarrow$ APROBADA:** Evento confirmar() con guarda [confirmacionExplicita && ahora <= fechaLimiteConfirmacion && stockDisponible]. Requiere confirmación explícita dentro del plazo máximo; no basta con el paso del tiempo. Efecto: aprobar la orden, registrar responsable/fecha y habilitar el despacho/recepción.

**PENDIENTE $\rightarrow$ CANCELADA:** Evento cancelar(motivo) con guarda [motivoValido]. Permite cancelar directamente estando en PENDIENTE (y sin requerir confirmación de ejecución posterior). Efecto: registrar motivo y fecha de cancelación.

**PENDIENTE $\rightarrow$ VENCIDA:** Evento vencerPlazo() con guarda [ahora > fechaLimiteConfirmacion && !confirmacionExplicita]. Se dispara cuando expira el tiempo máximo de confirmación sin que exista confirmación explícita. Efecto: marcar la orden como vencida.

**PENDIENTE $\rightarrow$ INACTIVA:** Evento desactivar(motivo) con guarda [confirmacionExplicita]. Suspende temporalmente la orden mientras se resuelve una pausa operativa. Efecto: registrar motivo de inactividad y suspender la gestión activa.

**INACTIVA $\rightarrow$ PENDIENTE:** Evento activar() con guarda [confirmacionExplicita && ahora <= fechaLimiteConfirmacion]. Reactiva la orden suspendida si sigue dentro del plazo y cuenta con confirmación explícita.

**VENCIDA $\rightarrow$ PENDIENTE:** Evento reactivar(nuevaFechaLimite) con guarda [confirmacionExplicita && stockDisponible]. Reabre la orden vencida asignando una nueva ventana de confirmación y confirmando explícitamente.

**APROBADA $\rightarrow$ COMPLETADA:** Evento completarRecepcion() con guarda [confirmacionExplicita && recepcionCompletaConfirmada]. Cierra operativamente la orden al confirmarse la recepción completa.

**Estados finales ([*]) desde estados terminales:** COMPLETADA y CANCELADA actúan como estados terminales del ciclo de vida y transicionan hacia el pseudostado final ([*])*

- **Funciones de cambio de estado agregadas al Diagrama de Clases:**
  - `metodoCambioEstado1()` — *confirmar() — (PENDIENTE $\rightarrow$ APROBADA)*
  - `metodoCambioEstado2()` — *cancelar() — (PENDIENTE $\rightarrow$ CANCELADA)*
 - `metodoCambioEstado3()`  — *vencerPlazo() — (PENDIENTE $\rightarrow$ VENCIDA)*
 - `metodoCambioEstado4()`  —*desactivar() — (PENDIENTE $\rightarrow$ INACTIVA)*  
 - `metodoCambioEstado5()`  —*activar() — (INACTIVA $\rightarrow$ PENDIENTE)*
 - `metodoCambioEstado6()`  —*reactivar() — (VENCIDA $\rightarrow$ PENDIENTE)*
 - `metodoCambioEstado7()` —*completarRecepcion() — (APROBADA $\rightarrow$ COMPLETADA)*

### 7.2 Diagrama de Máquina de Estados
- **Enlace al Diagrama:** `https://drive.google.com/file/d/1PwIAFPJV-biujh5J_x5agmIdl_Coaqsg/view?usp=sharing`


---

<a id="8-aplicacion-de-patron-de-diseno"></a>
## 8. Aplicación de Patrón de Diseño (Cristian)

> **Reglas de elaboración:** Reportar **un único patrón de diseño** pertinente al dominio, incluyendo: fragmento del Diagrama de Clases donde se aplicó, explicación técnica y evidencia de funcionamiento en el prototipo.

### 8.1 Patrón Seleccionado y Justificación
- **Patrón de diseño elegido:** *Patrón de diseño elegido: Fachada (Facade) —aplicado en IngresoMercanciaService.registrarIngreso(...)— con bloqueo pesimista (Pessimistic Lock) en la operación de inventario.*
- **Justificación en el dominio de OptiWay:** *El registro de mercancía en un centro de distribución (CD) exige ejecutar en orden y de forma atómica varias reglas de negocio y consultas a distintos puertos del dominio antes de confirmar el ingreso: validar el CD, verificar la autorización del usuario/rol, comprobar la existencia del producto, controlar que la cantidad ingresada no supere la capacidad máxima del CD, obtener o inicializar el registro de inventario con bloqueo pesimista para evitar condiciones de carrera concurrentes, actualizar el saldo y persistir el movimiento de ingreso. Centralizar esta orquestación en IngresoMercanciaService.registrarIngreso evita que el controlador o el caso de uso acoplen directamente múltiples puertos o repitan validaciones dispersas, garantizando consistencia transaccional ante ingresos simultáneos.*

### 8.2 Modelado en el Diagrama de Clases
- *Roles del patrón adaptados al dominio:

Cliente / Caso de uso: IngresoMercanciaController / RegistrarIngresoUseCase (invoca el punto único de entrada sin conocer las validaciones internas ni los detalles de bloqueo/persistencia).

Fachada (Facade): IngresoMercanciaService (expone registrarIngreso(...) y coordina la secuencia de validación, autorización, control de capacidad, bloqueo/actualización de inventario y registro del ingreso).

Subsistema / Puertos del dominio: puertos de repositorio/validación para Centro de Distribución, Autorización/Permisos, Producto, Inventario (con consulta bajo bloqueo pesimista e inicialización/guardado) y Registro de Ingreso.*

- *https://drive.google.com/file/d/1tK_bwX7SKZo30Ns0zGU2M4BfPYkhio9g/view?usp=drive_link*

### 8.3 Evidencia de Implementación en Código

**

```java
// private final CentroDistribucionPort centroDistribucionPort;
private final AutorizacionPort autorizacionPort;
private final ProductoPort productoPort;
private final InventarioCdRepositoryPort inventarioCdRepositoryPort;
private final IngresoMercanciaRepositoryPort ingresoMercanciaRepositoryPort;

public IngresoMercanciaService(
        CentroDistribucionPort centroDistribucionPort,
        AutorizacionPort autorizacionPort,
        ProductoPort productoPort,
        InventarioCdRepositoryPort inventarioCdRepositoryPort,
        IngresoMercanciaRepositoryPort ingresoMercanciaRepositoryPort) {
    this.centroDistribucionPort = centroDistribucionPort;
    this.autorizacionPort = autorizacionPort;
    this.productoPort = productoPort;
    this.inventarioCdRepositoryPort = inventarioCdRepositoryPort;
    this.ingresoMercanciaRepositoryPort = ingresoMercanciaRepositoryPort;
}

@Override
@Transactional
public IngresoMercanciaResponse registrarIngreso(RegistrarIngresoCommand command) {
    // 1. Validación de entrada y existencia del Centro de Distribución
    validarCantidad(command.cantidad());
    CentroDistribucion cd = centroDistribucionPort.buscarPorIdOrThrow(command.centroDistribucionId());

    // 2. Autorización sobre el Centro de Distribución
    autorizacionPort.autorizarIngresoEnCd(command.usuarioId(), cd.getId());

    // 3. Existencia del producto
    Producto producto = productoPort.buscarPorIdOrThrow(command.productoId());

    // 4. Control de capacidad máxima del CD
    validarCapacidadMaxima(cd, command.cantidad());

    // 5. Lectura con bloqueo pesimista, inicialización si no existe y actualización de saldo
    InventarioCd inventario = inventarioCdRepositoryPort
            .findByCdIdAndProductoIdForUpdate(cd.getId(), producto.getId())
            .orElseGet(() -> InventarioCd.inicializar(cd.getId(), producto.getId(), 0));

    inventario.sumarCantidad(command.cantidad());
    InventarioCd inventarioActualizado = inventarioCdRepositoryPort.save(inventario);

    // 6. Registro del movimiento de ingreso
    IngresoMercancia ingreso = IngresoMercancia.crear(
            cd.getId(),
            producto.getId(),
            command.cantidad(),
            command.usuarioId()
    );
    IngresoMercancia ingresoGuardado = ingresoMercanciaRepositoryPort.guardar(ingreso);

    return IngresoMercanciaResponse.from(ingresoGuardado, inventarioActualizado);
}

private void validarCantidad(int cantidad) {
    if (cantidad <= 0) {
        throw new IllegalArgumentException("La cantidad de ingreso debe ser mayor que cero");
    }
}

private void validarCapacidadMaxima(CentroDistribucion cd, int cantidadIngreso) {
    if (!cd.soportaIngreso(cantidadIngreso)) {
        throw new IllegalStateException("El ingreso supera la capacidad máxima del centro de distribución");
    }
}
```

### 8.4 Evidencia de Funcionamiento en el Prototipo
*(Describir o adjuntar captura/flujo de ejecución que demuestre que el patrón funciona correctamente en el prototipo desplegado.)*

---

<a id="9-uso-de-codigo-limpio"></a>
## 9. Uso de Código Limpio

### 9.1 Refactorización Final y Principios SOLID
- **Nombres significativos:** En IngresoMercanciaService.registrarIngreso(...) y sus auxiliares (validarCantidad, validarCapacidadMaxima, findByCdIdAndProductoIdForUpdate), el nombre de cada método y variable (capacidadMaxima, cantidadIngresada, nuevoSaldoCd, registradoPor) expresa la intención de negocio y el mecanismo técnico de bloqueo pesimista sin comentarios redundantes.
- Asimismo, en el Sprint 3 se emplean identificadores explícitos como findByTiendaIdAndProductoIdForUpdate, buscarVentasPorProductoYTiendasEnPeriodo y obtenerPropuestaPendiente que reflejan el dominio de inventario, demanda y reposición.   
- **Métodos pequeños y enfocados:** registrarIngreso(...) actúa como orquestador de alto nivel de la transacción, delegando reglas puntuales a métodos privados acotados (validarCantidad y validarCapacidadMaxima) y comportamientos de dominio a las entidades (InventarioCd.sumarCantidad, IngresoMercancia.crear).
- En los demás flujos del Sprint 3 se mantiene este mismo enfoque, separando validación de comandos (validarCommand), cálculo de totales por tienda (tiendasConTotal) y resolución de propuestas pendientes (obtenerPropuestaPendiente).   

- **Eliminación de duplicidad:** Las reglas de validación de cantidad y capacidad máxima del centro de distribución se concentran en métodos auxiliares reutilizables dentro del servicio y en la entidad CentroDistribucion, evitando repetir verificaciones de límites o inicialización de saldos en controladores o adaptadores. 
- De forma similar, tiendasConTotal en ConsultarPatronesDemandaService centraliza el cálculo y la detección de empates en ambos extremos sin duplicar lógica de agregación.

- **Principios SOLID aplicados en Sprint 3:**
 
-**SRP (Responsabilidad única):** Cada componente tiene un motivo de cambio claro: el controlador gestiona el transporte HTTP, IngresoMercanciaService coordina el caso de uso transaccional, los puertos definen contratos de dominio y los adaptadores/entidades encapsulan persistencia o reglas de estado.   

-OCP (Abierto/cerrado): Nuevos adaptadores de persistencia o reglas de validación encapsuladas en las entidades o puertos pueden incorporarse sin alterar la firma del caso de uso ni el contrato de entrada del controlador.

-LSP (Sustitución de Liskov): Cualquier implementación de los puertos (CentroDistribucionPort, AutorizacionPort, ProductoPort, InventarioCdRepositoryPort, IngresoMercanciaRepositoryPort, VentaRepositoryPort) puede sustituirse por su adaptador real o por un mock/fake en pruebas unitarias cumpliendo el contrato esperado sin romper el flujo.

-ISP (Segregación de interfaces): Los puertos de salida se definen por responsabilidad específica (autorización, consulta de CD, consulta de producto, gestión de inventario de CD, registro de ingreso o consulta de ventas) en lugar de forzar una interfaz monolítica con métodos que el servicio no necesita.

-DIP (Inversión de dependencias): IngresoMercanciaService depende de abstracciones (puertos e interfaces de caso de uso) inyectadas por constructor y no de implementaciones concretas de JPA ni detalles de infraestructura.*

*(Insertar fragmentos de código representativos.)*

```java
// @Service
public class IngresoMercanciaService implements RegistrarIngresoUseCase {

    private final CentroDistribucionPort centroDistribucionPort;
    private final AutorizacionPort autorizacionPort;
    private final ProductoPort productoPort;
    private final InventarioCdRepositoryPort inventarioCdRepositoryPort;
    private final IngresoMercanciaRepositoryPort ingresoMercanciaRepositoryPort;

    public IngresoMercanciaService(
            CentroDistribucionPort centroDistribucionPort,
            AutorizacionPort autorizacionPort,
            ProductoPort productoPort,
            InventarioCdRepositoryPort inventarioCdRepositoryPort,
            IngresoMercanciaRepositoryPort ingresoMercanciaRepositoryPort) {
        this.centroDistribucionPort = centroDistribucionPort;
        this.autorizacionPort = autorizacionPort;
        this.productoPort = productoPort;
        this.inventarioCdRepositoryPort = inventarioCdRepositoryPort;
        this.ingresoMercanciaRepositoryPort = ingresoMercanciaRepositoryPort;
    }

    @Override
    @Transactional
    public IngresoMercanciaResponse registrarIngreso(RegistrarIngresoCommand command) {
        validarCantidad(command.cantidad());

        CentroDistribucion centroDistribucion = obtenerCentroDistribucion(command.centroDistribucionId());
        autorizacionPort.validarAccesoCD(command.usuarioId(), centroDistribucion.getId());
        Producto producto = obtenerProducto(command.productoId());

        int stockActualTotal = inventarioCdRepositoryPort.calcularStockTotalPorCd(centroDistribucion.getId());
        validarCapacidadMaxima(centroDistribucion, stockActualTotal, command.cantidad());

        InventarioCd inventarioActualizado = actualizarInventarioConBloqueo(
                centroDistribucion.getId(),
                producto.getId(),
                command.cantidad()
        );

        IngresoMercancia ingresoGuardado = ingresoMercanciaRepositoryPort.guardar(
                IngresoMercancia.crear(
                        centroDistribucion.getId(),
                        producto.getId(),
                        command.cantidad(),
                        command.usuarioId()
                )
        );

        return IngresoMercanciaResponse.from(ingresoGuardado, inventarioActualizado);
    }

    private void validarCantidad(int cantidad) {
        if (cantidad <= 0) {
            throw new IllegalArgumentException("La cantidad ingresada debe ser mayor que cero");
        }
    }

    private CentroDistribucion obtenerCentroDistribucion(Long centroDistribucionId) {
        return centroDistribucionPort.buscarPorId(centroDistribucionId)
                .orElseThrow(() -> new IllegalArgumentException("Centro de distribución no encontrado"));
    }

    private Producto obtenerProducto(Long productoId) {
        return productoPort.buscarPorId(productoId)
                .orElseThrow(() -> new IllegalArgumentException("Producto no encontrado"));
    }

    private void validarCapacidadMaxima(CentroDistribucion cd, int stockActualTotal, int cantidadIngreso) {
        if (!cd.soportaIngreso(stockActualTotal, cantidadIngreso)) {
            throw new IllegalStateException("La cantidad supera la capacidad máxima del centro de distribución");
        }
    }

    private InventarioCd actualizarInventarioConBloqueo(Long cdId, Long productoId, int cantidadIngreso) {
        InventarioCd inventario = inventarioCdRepositoryPort
                .findByCdIdAndProductoIdForUpdate(cdId, productoId)
                .orElseGet(() -> InventarioCd.inicializar(cdId, productoId, 0));

        inventario.sumarCantidad(cantidadIngreso);
        return inventarioCdRepositoryPort.save(inventario);
    }
}
```

---

<a id="10-identificacion-de-vulnerabilidades-del-sistema"></a>
## 10. Identificación de Vulnerabilidades del Sistema (Daniel)

El proyecto incorpora mecanismos de autenticación, autorización (RBAC / JWT) y análisis automatizado de seguridad estático/dependencias (SCA) y dinámico (DAST).

<a id="101-analisis-de-dependencias-sca"></a>
### 10.1 Análisis de Dependencias (SCA)
- **Herramienta utilizada:** **OWASP Dependency-Check** para analizar las dependencias declaradas del proyecto.
- **Alcance del informe:** El informe generado documenta las dependencias examinadas y los resultados obtenidos a partir de las fuentes de vulnerabilidades consultadas (NVD / CVE).
- **Criterio de interpretación:** El resultado del análisis no debe interpretarse como una garantía absoluta de ausencia de vulnerabilidades, sino como una línea base auditable del estado de las librerías.

<a id="102-analisis-dinamico-dast"></a>
### 10.2 Análisis Dinámico (DAST)
- **Herramienta utilizada:** **OWASP ZAP** para ejecutar pruebas dinámicas de seguridad directamente sobre los endpoints del backend.
- **Trazabilidad:** Se conservaron informes **inicial** y **final** para documentar la evolución de los resultados y las alertas detectadas.
- **Gestión de hallazgos:** Los hallazgos detectados deben evaluarse y corregirse según su impacto y prioridad. La existencia de un informe final no implica que todos los hallazgos estén resueltos, sino el estado documentado al cierre del análisis.

<a id="103-matriz-de-hallazgos-y-mitigacion"></a>
### 10.3 Matriz de Hallazgos y Mitigación

| ID | Vulnerabilidad / Alerta Identificada | Origen (SCA / DAST) | Componente Afectado | Severidad | Mitigación / Acción | Estado |
|:--:|--------------------------------------|:-------------------:|---------------------|:---------:|---------------------|:------:|
| VUL-01 | *(Registrar hallazgo relevante del informe)* | SCA / DAST | *(Componente / Endpoint)* | Alta / Media / Baja | *(Medida aplicada o planificada)* | Mitigada / En seguimiento |

<a id="104-evidencias-de-seguridad"></a>
### 10.4 Evidencias de Seguridad
Los informes completos de análisis de seguridad se encuentran almacenados en la carpeta [`evidencias/seguridad/`](https://github.com/Empresa-Real/OptiWay-Backend/tree/main/evidencias/seguridad):
- **Informe SCA (OWASP Dependency-Check):** [`Evidencia_SCA_OWASP_Dependency_Check_OptiWay.html`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/evidencias/seguridad/Evidencia_SCA_OWASP_Dependency_Check_OptiWay.html)
- **Informe DAST Inicial (OWASP ZAP):** [`Evidencia_DAST_OWASP_ZAP_OptiWay_Inicial.html`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/evidencias/seguridad/Evidencia_DAST_OWASP_ZAP_OptiWay_Inicial.html)
- **Informe DAST Final (OWASP ZAP):** [`Evidencia_DAST_OWASP_ZAP_OptiWay_Final.html`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/evidencias/seguridad/Evidencia_DAST_OWASP_ZAP_OptiWay_Final.html)

---

<a id="11-casos-de-prueba"></a>
## 11. Casos de Prueba (3 casos por HU: cada dueño de HU; matriz consolidada: Daniel; documentación de pruebas: Emanuel)

> **Reglas de elaboración y rúbrica:**
> - Diseñar **y ejecutar** por lo menos **3 casos de prueba por cada Historia de Usuario funcional del Sprint 3** (**las historias de seguridad HUS quedan excluidas**, ya que corresponden a la materia de Calidad).
> - Documentar en **formato Gherkin** dentro de **Azure DevOps / Jira**, vinculados a su respectiva HU y con **capturas de evidencia** de ejecución.
> - El **resultado esperado debe ser concreto y verificable** (evitar frases genéricas como *"el sistema notifica"*; especificar pantalla/endpoint, código HTTP y contenido exacto a validar).
> - Se permite ejecutar únicamente contra el **backend (Swagger / Postman)** y apoyarse en generadores automáticos.
> - Si algún caso falla durante la ejecución, **reportar el defecto** y documentar la corrección aplicada.

### 11.1 Matriz de Pruebas por Historia de Usuario

| Caso | HU Asociada | Tipo / Escenario | Entrada | Resultado Esperado | Resultado Obtenido | Estado | Enlace en Plataforma |
|:----:|:-----------:|------------------|---------|--------------------|--------------------|:------:|----------------------|
| CP-01 | HU-XX | *(Positivo / Alternativo / Error)* | | | | Aprobado / Fallido | *(Enlace Azure DevOps)* |
| CP-02 | HU-XX | | | | | | |
| CP-03 | HU-XX | | | | | | |

### 11.2 Evidencias de Ejecución y Corrección de Novedades

#### HU-XX — `(Título de la HU)`
- **CP-01:** *(Captura de evidencia en HU / ejecución)*
- **CP-02:** *(Captura de evidencia en HU / ejecución)*
- **CP-03:** *(Captura de evidencia en HU / ejecución)*
- **Novedades encontradas y correcciones aplicadas:** *(Describir defectos detectados durante la ejecución y cómo fueron corregidos, con referencia al commit/fix.)*

---

<a id="12-validacion-del-mvp"></a>
## 12. Validación del MVP

| Criterio del MVP | Descripción / Verificación | Evidencia | Estado |
|------------------|----------------------------|-----------|:------:|
| **Funcionalidad básica y flujos alternativos** | *(Verificar flujos principales y manejo de errores/alternativas en el prototipo.)* | *(Enlace / captura)* | Cumple / Pendiente |
| **Persistencia en Base de Datos** | *(Verificar almacenamiento correcto en PostgreSQL/Supabase.)* | *(Captura BD / respuesta API)* | Cumple / Pendiente |
| **Cambio de estado de un objeto del sistema** | *(Evidenciar transición real de estado en el prototipo según la Máquina de Estados.)* | *(Captura antes/después)* | Cumple / Pendiente |
| **Cumplimiento integral del MVP** | *(Confirmar que todas las funcionalidades pactadas para el MVP están operativas y se cumplen los objetivos del semestre.)* | *(Demo / Video Sprint 3)* | Cumple / Pendiente |

---

<a id="13-conclusiones-finales-del-proyecto"></a>
## 13. Conclusiones Finales del Proyecto

- *(Conclusión sobre cumplimiento del alcance y MVP.)*
- *(Conclusión sobre consolidación arquitectónica, calidad de código, patrones y pruebas.)*
- *(Conclusión sobre aprendizajes y posibles líneas de evolución futura.)*

---

<a id="14-evidencias"></a>
## 14. Evidencias

### 14.1 Artefactos del Sprint 3 y Cierre del Proyecto
- **Repositorio en GitHub Actualizado (Emanuel):** [https://github.com/Empresa-Real/OptiWay-Backend](https://github.com/Empresa-Real/OptiWay-Backend)
- **Commits y Milestone Final:** `(Insertar enlace al Milestone final y commits del Sprint 3)`
- **Tablero de Historias y Casos de Prueba (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Video de Sustentación Sprint 3 (Daniel):** `(Insertar enlace)`

### 14.2 Diagramas Refinados (Sprints 1, 2 y 3)
- **Modelo C4 Refinado (Contexto, Contenedores y Componentes — Daniel):**
  - **Nivel 1 — Contexto:** [C4-Contexto.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contexto.png)
  - **Nivel 2 — Contenedores:** [C4-Contenedores.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contenedores.png)
  - **Nivel 3 — Componentes Backend:** [C4-Componentes-Backend.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Componentes-Backend.png)
- **Diagrama de Procesos BPMN 2.0 (Sprints 1, 2 y 3):** `(Insertar enlace)`
- **Diagrama de Clases Refinado (SOLID, Patrones, Secuencias y Máquina de Estados) (Cristian):** `(Insertar enlace)`
- **Diagrama de Componentes (Mateo):** `(Insertar enlace)`
- **Diagrama de Despliegue Completo Refinado (Mateo):** `(Insertar enlace)`
- **Diagramas de Secuencias por HU (Cada dueño de HU; consolida Emanuel):** `(Insertar enlace)`
- **Diagrama de Máquina de Estados (Cristian):** `(Insertar enlace)`

### 14.3 Documentación del Sistema (Fábrica Escuela)
- **Documentación Interactiva API (Swagger UI):** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Documentación Técnica en Repositorio (`docs/`) (Daniel):**
  - [Arquitectura Hexagonal](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Hexagonal-Arquitecture.md)
  - [Estructura y Funcionamiento de BD](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/How-Work-DB.md)
  - [Gestión de Deuda Técnica](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/deudaTecnica.md)
  - [Changelog del Proyecto](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/CHANGELOG.md)
  - [Documentación de Pruebas (`docs/tests/README.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/tests/README.md)
  - [Documentación del Sistema (`docs/Documentacion-del-Sistema-OptiWay.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Documentacion-del-Sistema-OptiWay.md)
  - [Evidencias de Seguridad SCA y DAST (`evidencias/seguridad/`)](https://github.com/Empresa-Real/OptiWay-Backend/tree/main/evidencias/seguridad)
