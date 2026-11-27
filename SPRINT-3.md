# OptiWay — Sprint 3

- **Integrantes:**
  - Cristian Andrés Arenas Villada - Backend Developer
  - Emanuel López Franco - Backend Developer
  - Mateo Alejandro Ramírez Orozco - Backend Developer
- **Video Sprint 3 Review :**
  - [Demo](https://youtu.be/PKmsT-sonDw)
- **Credenciales de Desarrollo:** [AQUÍ](https://github.com/Empresa-Real/OptiWay-Backend#credenciales-de-desarrollo-y-pruebas)
- **Despliegues en Producción (Cloud):**
  - **Frontend Web:** [Opti-Way | SupplyCore (Vercel)](https://opti-way-frontend.vercel.app/)
  - **Backend API REST:** [OptiWay Backend (Render)](https://optiway-backend.onrender.com/)
  - **Documentación Interactiva Swagger UI:** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Tablero de Historias de Usuario (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Repositorios en GitHub:** [OptiWay-Backend](https://github.com/Empresa-Real/OptiWay-Backend) · [OptiWay-Frontend](https://github.com/Empresa-Real/OptiWay-Frontend)

## Índice

1. [Objetivo del Sprint](#1-objetivo-del-sprint)
2. [Entrega 1 y 2 Corregida (Retroalimentación)](#2-entrega-1-y-2-corregida)
   - 2.1 [Observaciones de Retroalimentación Atendidas](#21-observaciones-de-retroalimentacion-atendidas)
   - 2.2 [Diagrama de Componentes](#22-diagrama-de-componentes)
   - 2.3 [Diagrama de Despliegue](#23-diagrama-de-despliegue)
3. [Historias de Usuario del Sprint 3](#3-historias-de-usuario-del-sprint-3)
4. [Diagramas de Secuencias](#6-diagramas-de-secuencias)
5. [Máquina de Estados](#7-maquina-de-estados)
6. [Aplicación de Patrón de Diseño](#8-aplicacion-de-patron-de-diseno)
7. [Uso de Código Limpio y Principios SOLID](#9-uso-de-codigo-limpio)
8. [Identificación de Vulnerabilidades del Sistema](#10-identificacion-de-vulnerabilidades-del-sistema)
   - 8.1 [Análisis de Dependencias (SCA)](#101-analisis-de-dependencias-sca)
   - 8.2 [Análisis Dinámico (DAST)](#102-analisis-dinamico-dast)
   - 8.3 [Matriz de Hallazgos y Mitigación](#103-matriz-de-hallazgos-y-mitigacion)
   - 8.4 [Evidencias de Seguridad](#104-evidencias-de-seguridad)
9. [Casos de Prueba](#11-casos-de-prueba)
10. [Validación del MVP y Funcionalidad del Prototipo](#12-validacion-del-mvp)
11. [Conclusiones Finales del Proyecto](#13-conclusiones-finales-del-proyecto)
12. [Evidencias](#14-evidencias)


<a id="1-objetivo-del-sprint"></a>
## 1. Objetivo del Sprint

Cerrar el ciclo completo de **optimización de rutas y flujos de reposición** de inventario y dotar al **Planificador** de herramientas analíticas para tomar decisiones logísticas basadas en datos reales, consolidando el **Producto Mínimo Viable (MVP)** de **OptiWay** (**25 de 32 historias entregadas** al cierre de los 3 sprints, incluyendo la historia de accesibilidad; **10 historias funcionales / 40 puntos de historia + HU de accesibilidad** en el Sprint 3) para lograr mayor disponibilidad en tienda, menor inventario ocioso y trazabilidad operativa.

### Frentes del Sprint 3 y Historias de Usuario Asociadas

1. **Red de tiendas y centros de distribución:** Permitir al **Administrador** desactivar tiendas y centros que dejan de operar conservando su historial (`HU-08`, `HU-10`).
2. **Inventario al día:** Permitir a los **Encargados** de tienda y de CD ajustar las existencias registradas al conteo físico con fecha y responsable (`HU-13`, `HU-17`).
3. **Flujo de reposición:** Habilitar que la tienda solicite reposición y que el **Planificador** cree, apruebe, ajuste o rechace recomendaciones antes de convertirse en órdenes (`HU-15`, `HU-20`, `HU-21`).
4. **Análisis de demanda y rotación:** Brindar al **Planificador** la consulta de patrones de demanda por tienda/producto y la generación/exportación del reporte de rotación (`HU-19`, `HU-27`).
5. **Accesibilidad visual:** Incorporar un modo de alto contraste para usuarios con baja visión cumpliendo WCAG 2.2 AA (`HU-ACC`).


<a id="2-entrega-1-y-2-corregida"></a>
## 2. Entrega 1 y 2 Corregida

<a id="21-observaciones-de-retroalimentacion-atendidas"></a>
### 2.1 Observaciones de Retroalimentación Atendidas

| Entrega | Observación de la Docente / Fábrica Escuela | Corrección Realizada | Evidencia |
|:-------:|---------------------------------------------|----------------------|-----------|
| Entrega 2 | **C4 Sintaxis:** Uso de líneas punteadas, símbolos no recomendados y falta de marco del sistema. | Se corrigió la sintaxis, notación C4 y se agregó el marco del sistema. | [![C4-Contexto.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contexto.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contexto.png) |
| Entrega 2 | **C4 Contenedores:** Faltaban los actores en el diagrama y había problemas de notación. | Se agregaron los actores y se corrigió la notación del diagrama de contenedores. | [![C4-Contenedores.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contenedores.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Contenedores.png) |
| Entrega 2 | **C4 Componentes:** Problemas de notación y ausencia de detalle en componentes del backend. | Se actualizó el diagrama de componentes del backend con la notación C4 correcta. | [![C4-Componentes-Backend.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Componentes-Backend.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/C4-Componentes-Backend.png) |

<a id="22-diagrama-de-componentes"></a>
### 2.2 Diagrama de Componentes

- **Descripción de ajustes realizados:**
  - Modelado de la interacción entre subsistemas de la Arquitectura Hexagonal (`Adaptador de entrada`, `Aplicación`, `Dominio y seguridad`, `Adaptadores de salida`) y nodos externos (`Supabase Auth`, `PostgreSQL en Supabase`).
  - Detalle de interfaces provistas y requeridas entre controladores REST, puertos de entrada/salida, servicios de aplicación, repositorios Spring Data JPA y adaptadores de persistencia/autenticación.
- **Enlace al Diagrama:** [Diagramas.drawio — Diagrama de Componentes (Google Drive)](https://drive.google.com/file/d/1i5nCwzzIN6r8wwuDTDMaXJVI7XiLDrWY/view)
- **Diagrama:**
  [![diagrama_componentes.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/diagrama_componentes.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/diagrama_componentes.jpg)

<a id="23-diagrama-de-despliegue"></a>
### 2.3 Diagrama de Despliegue

- **Infraestructura propuesta:**
  - **Estación del usuario (`<<device>>`):** Navegador web (`Chrome`, `Edge`, `Firefox`, `Safari`) que carga la SPA estática y gestiona la sesión JWT con Supabase.
  - **Frontend (`<<node>> Vercel Cloud`):** Entorno *Static Web Hosting* que sirve el artefacto `OptiWay Frontend` (HTML, JavaScript, CSS) vía **HTTPS**.
  - **Backend (`<<node>> Render · Oregon · Web Service`):** Contenedor Docker (`Container · Temurin 17 JRE Alpine`) ejecutando `optiway-backend.jar` (Java 17 / Spring Boot — API REST, OpenAPI/Swagger, Actuator) con variables de entorno gestionadas en Render (`PORT`, `DB_PASSWORD`, `SUPABASE_PROJECT_REF`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_INVITE_REDIRECT_URL`), expuesto vía **HTTPS** (`REST/JSON` + `Bearer JWT`).
  - **Autenticación y Base de Datos (`<<node>> Supabase Cloud`):**
    - `Supabase Auth`: OIDC issuer, JWKS y Admin REST API para gestión de usuarios (`HTTPS`).
    - `PostgreSQL managed service`: Esquema relacional `OptiWay` con connection pooler conectado desde el backend por **JDBC / TCP 5432**.
- **Enlace al Diagrama:** [Diagramas2.drawio — Diagrama de Despliegue (Google Drive)](https://drive.google.com/file/d/1J9QZLvO4u8V2-EWQwsLq4PeVwg5emnNX/view)
- **Diagrama:**
  [![diagrama_despliegue.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/diagrama_despliegue.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/diagrama_despliegue.png)



<a id="3-historias-de-usuario-del-sprint-3"></a>
## 3. Historias de Usuario del Sprint 3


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


<a id="6-diagramas-de-secuencias"></a>
## 4. Diagramas de Secuencias

### HU-10 — Desactivar centro de distribución
- **Enlace al Diagrama:** [Diagramas2.drawio — Secuencia HU-10 (Google Drive)](https://drive.google.com/file/d/1J9QZLvO4u8V2-EWQwsLq4PeVwg5emnNX/view)
- **Diagrama:**
  [![SD-10-HU.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-10-HU.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-10-HU.png)

### 6.1 HU-13 — `Ajustar inventario de tienda`
- **Enlace al Diagrama:** [Diagrama de Secuencia HU-13 (Google Drive)](https://drive.google.com/file/d/15oYhnVVPdIZXbbElXcWoSFaf02SHSbsx/view?usp=sharing)
- **Diagrama:**
  [![SD-13-HU.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-13-HU.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-13-HU.png)

### 6.2 HU-19 — `Consultar patrones de demanda`
- **Enlace al Diagrama:** [Diagrama de Secuencia HU-19 (Google Drive)](https://drive.google.com/file/d/1WiY0dnwesiuLOwtfea1d-UN-QMzBvaUW/view?usp=sharing)
- **Diagrama:**
  [![SD-19-HU.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-19-HU.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-19-HU.png)

### HU-20 — Crear recomendación de reposición
- **Diagrama:**
  [![HU-20-Crear-Recomendacion-Reposicion.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/HU-20-Crear-Recomendacion-Reposicion.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/docs/diagramas/imagenes/HU-20-Crear-Recomendacion-Reposicion.png)

### HU-21 — Aprobar, ajustar o rechazar una recomendación de reposición
- **Enlace al Diagrama:** [Diagrama de Secuencia HU-21 (Google Drive)](https://drive.google.com/file/d/15l2BMIB5-MfzaF-rsZxvcaSUzCyF72ZO/view?usp=sharing)
- **Diagrama:**
  [![SD-21-HU.drawio.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-21-HU.drawio.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-21-HU.drawio.png)

### HU-27 — Reporte de rotación de productos por tienda
- **Enlace al Diagrama:** [Diagramas.drawio — Secuencia HU-27 (Google Drive)](https://drive.google.com/file/d/1i5nCwzzIN6r8wwuDTDMaXJVI7XiLDrWY/view)
- **Diagrama:**
  [![SD-27-HU.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-27-HU.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/SD-27-HU.jpg)


<a id="7-maquina-de-estados"></a>
## 5. Máquina de Estados

### 5.1 Entidad Analizada
- **Objeto / Entidad seleccionada:** `OrdenReposicion` (entidad de dominio del ciclo de reposición de inventario en OptiWay).
- **Relación con las HUs del MVP (`HU-20` / `HU-21`):** En el alcance implementado del Sprint 3, `RecomendacionReposicion` gestiona los estados `PROPUESTA`, `APROBADA` y `RECHAZADA`; al aprobarse (`HU-21`), genera la `OrdenReposicion` en estado `APROBADA`. Esta máquina de estados modela el ciclo de vida completo de `OrdenReposicion` en el dominio (incluyendo confirmación desde `PENDIENTE`, suspensión en `INACTIVA`, vencimiento en `VENCIDA`, cancelación y cierre en `COMPLETADA` para las siguientes fases operativas).
- **Atributos de estado:** `cantidadSolicitada`, `origenId`, `destinoId`, `fechaLimiteConfirmacion`.
- **Actividades internas en `PENDIENTE`:**
  - `entry / registrarPendienteYPlazo()`
  - `do / esperarConfirmacionDentroDelPlazo()`
  - `exit / limpiarEsperaConfirmacion()`

#### Transiciones de estado
- **`[*]` $\rightarrow$ `PENDIENTE`:** Se crea la orden de reposición (`crearOrden(...)`) con cantidad, origen, destino y ventana límite de confirmación (`fechaLimiteConfirmacion`).
- **`PENDIENTE` $\rightarrow$ `APROBADA`:** Evento `confirmar()` con guarda `[confirmacionExplicita && ahora <= fechaLimiteConfirmacion && stockDisponible]`. Requiere confirmación explícita dentro del plazo máximo; aprueba la orden, registra responsable/fecha y habilita el despacho/recepción.
- **`PENDIENTE` $\rightarrow$ `CANCELADA`:** Evento `cancelar(motivo)` con guarda `[motivoValido]`. Permite cancelar directamente estando en `PENDIENTE`; registra motivo y fecha de cancelación.
- **`PENDIENTE` $\rightarrow$ `VENCIDA`:** Evento `vencerPlazo()` con guarda `[ahora > fechaLimiteConfirmacion && !confirmacionExplicita]`. Se dispara al expirar el tiempo máximo sin confirmación explícita y marca la orden como vencida.
- **`PENDIENTE` $\rightarrow$ `INACTIVA`:** Evento `desactivar(motivo)` con guarda `[confirmacionExplicita]`. Suspende temporalmente la orden registrando el motivo de inactividad.
- **`INACTIVA` $\rightarrow$ `PENDIENTE`:** Evento `activar()` con guarda `[confirmacionExplicita && ahora <= fechaLimiteConfirmacion]`. Reactiva la orden suspendida si sigue dentro del plazo y cuenta con confirmación explícita.
- **`VENCIDA` $\rightarrow$ `PENDIENTE`:** Evento `reactivar(nuevaFechaLimite)` con guarda `[confirmacionExplicita && stockDisponible]`. Reabre la orden vencida asignando una nueva ventana de confirmación.
- **`APROBADA` $\rightarrow$ `COMPLETADA`:** Evento `completarRecepcion()` con guarda `[confirmacionExplicita && recepcionCompletaConfirmada]`. Cierra operativamente la orden al confirmarse la recepción completa.
- **`COMPLETADA` / `CANCELADA` $\rightarrow$ `[*]`:** Estados terminales del ciclo de vida que transicionan hacia el pseudoestado final.

#### Funciones de cambio de estado modeladas en el Diagrama de Clases
- `confirmar()` — `PENDIENTE` $\rightarrow$ `APROBADA`
- `cancelar(motivo)` — `PENDIENTE` $\rightarrow$ `CANCELADA`
- `vencerPlazo()` — `PENDIENTE` $\rightarrow$ `VENCIDA`
- `desactivar(motivo)` — `PENDIENTE` $\rightarrow$ `INACTIVA`
- `activar()` — `INACTIVA` $\rightarrow$ `PENDIENTE`
- `reactivar(nuevaFechaLimite)` — `VENCIDA` $\rightarrow$ `PENDIENTE`
- `completarRecepcion()` — `APROBADA` $\rightarrow$ `COMPLETADA`

### 5.2 Diagrama de Máquina de Estados
- **Enlace al Diagrama:** [Máquina de Estados — OrdenReposicion (Google Drive)](https://drive.google.com/file/d/1PwIAFPJV-biujh5J_x5agmIdl_Coaqsg/view?usp=sharing)
- **Diagrama:**
  [![maquina_estados_orden_reposicion.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/maquina_estados_orden_reposicion.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/maquina_estados_orden_reposicion.png)


<a id="8-aplicacion-de-patron-de-diseno"></a>
## 6. Aplicación de Patrón de Diseño

### 6.1 Patrón Seleccionado y Justificación
- **Patrón de diseño elegido:** **Fachada (`Facade`)** aplicado en `IngresoMercanciaService.registrarIngreso(...)`, combinado con **bloqueo pesimista (`Pessimistic Lock`)** sobre la operación de inventario.
- **Justificación en el dominio de OptiWay:** El registro de mercancía en un centro de distribución (CD) exige ejecutar de forma ordenada y atómica múltiples reglas de negocio y consultas a distintos puertos del dominio antes de confirmar el ingreso: validar el CD, verificar la autorización del usuario/rol, comprobar la existencia del producto, controlar que la cantidad ingresada no supere la capacidad máxima del CD, obtener o inicializar el registro de inventario con bloqueo pesimista para evitar condiciones de carrera concurrentes, actualizar el saldo y persistir el movimiento de ingreso. Centralizar esta orquestación en `IngresoMercanciaService.registrarIngreso` evita que el controlador o el caso de uso acoplen directamente múltiples puertos o repitan validaciones dispersas, garantizando consistencia transaccional ante ingresos simultáneos.

### 6.2 Modelado en el Diagrama de Clases
- **Roles del patrón adaptados al dominio:**
  - **Cliente / Caso de uso:** `IngresoMercanciaController` / `RegistrarIngresoUseCase` (invoca el punto único de entrada sin conocer las validaciones internas ni los detalles de bloqueo/persistencia).
  - **Fachada (`Facade`):** `IngresoMercanciaService` (expone `registrarIngreso(...)` y coordina la secuencia de validación, autorización, control de capacidad, bloqueo/actualización de inventario y registro del ingreso).
  - **Subsistema / Puertos del dominio:** puertos de repositorio y validación para Centro de Distribución, Autorización/Permisos, Producto, Inventario (consulta bajo bloqueo pesimista e inicialización/guardado) y Registro de Ingreso.
- **Enlace al Diagrama:** [Diagrama de Clases — Patrón Fachada (Google Drive)](https://drive.google.com/file/d/1tK_bwX7SKZo30Ns0zGU2M4BfPYkhio9g/view?usp=drive_link)
- **Diagrama:**
  [![diagrama_clases_facade.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/diagrama_clases_facade.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/diagrama_clases_facade.jpg)

### 6.3 Evidencia de Implementación en Código

```java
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

### 6.4 Evidencia de Funcionamiento en el Prototipo
- Flujo verificado en el prototipo desplegado mediante `POST /api/centros-distribucion/{id}/ingresos` ([Swagger UI](https://optiway-backend.onrender.com/docs)) y la vista de **Registrar ingreso en Centro de Distribución**, validando capacidad máxima, bloqueo transaccional y actualización de stock en bodega.


<a id="9-uso-de-codigo-limpio"></a>
## 7. Uso de Código Limpio

### 7.1 Refactorización Final y Principios SOLID
Tomando como ejemplo [`RecomendacionReposicionService.java`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/src/main/java/com/example/optiway/application/service/RecomendacionReposicionService.java) (HU-20 y HU-21), se aplicaron prácticas de **Código Limpio** para mantener la lógica de negocio legible y fácil de mantener:

- **Nombres significativos:** Los métodos y constantes describen exactamente su propósito sin necesidad de comentarios extensos (`obtenerPropuestaPendiente`, `validarProductoActivo`, `validarTiendaActiva`, `validarCentroYDisponibilidad`, `esFueraDeCobertura`, `ESTADO_PROPUESTA`, `ESTADO_APROBADA`, `ESTADO_RECHAZADA`).
- **Métodos pequeños y enfocados (cláusulas de guarda):** Cada caso de uso (`crear`, `aprobar`, `rechazar`) valida primero la autorización y los parámetros de entrada (*fallar rápido* lanzando excepciones claras) antes de ejecutar la lógica principal, evitando bloques `if/else` profundamente anidados.
- **Eliminación de duplicidad:** Las validaciones comunes (existencia y bloqueo pesimista de la propuesta, producto activo, tienda activa y stock suficiente en CD) se extrajeron en métodos privados reutilizados entre `crear()`, `aprobar()` y `rechazar()`.
- **Principios SOLID aplicados en Sprint 3:**
  - **SRP (Responsabilidad Única):** El controlador (`RecomendacionReposicionController`) solo traduce peticiones HTTP y DTOs, mientras el servicio (`RecomendacionReposicionService`) orquesta las reglas de negocio.
  - **DIP (Inversión de Dependencias):** El servicio de aplicación depende exclusivamente de puertos de salida (`AuthorizationPort`, `RecomendacionReposicionRepositoryPort`, `OrdenReposicionRepositoryPort`, etc.) y no de detalles de infraestructura JPA.

```java
// Ejemplo en RecomendacionReposicionService.java:
// Flujo principal corto, con cláusulas de guarda y reutilización de helpers

@Override
public RecomendacionReposicionResponse rechazar(
        UUID authUserId,
        RechazarRecomendacionCommand command) {

    // 1. Autorización explícita
    Usuario usuario = authorizationPort.requirePlanificador(
            authUserId, AuthorizedAction.RECHAZAR_RECOMENDACION_REPOSICION);

    // 2. Cláusulas de guarda: validar y salir rápido si la entrada es inválida
    if (command == null || command.recomendacionId() == null || command.recomendacionId() <= 0) {
        throw new IllegalArgumentException("El ID de la recomendación debe ser válido.");
    }
    if (command.motivo() == null || command.motivo().isBlank()) {
        throw new IllegalArgumentException("El motivo de rechazo es obligatorio.");
    }

    // 3. Reutilización del helper común (usado también en aprobar)
    RecomendacionReposicion recomendacion = obtenerPropuestaPendiente(command.recomendacionId());

    // 4. Actualización y persistencia
    recomendacion.setEstado(ESTADO_RECHAZADA);
    recomendacion.setMotivoRechazo(command.motivo().trim());
    recomendacion.setResueltoPorUsuarioId(usuario.getAuthUserId());
    recomendacion.setAccionTomada("RECHAZADA");
    recomendacion.setFechaResolucion(LocalDateTime.now());

    return toResponse(recomendacionRepositoryPort.guardar(recomendacion));
}

// Helper enfocado: evita duplicar el bloqueo pesimista y la validación de estado
private RecomendacionReposicion obtenerPropuestaPendiente(Long recomendacionId) {
    RecomendacionReposicion recomendacion = recomendacionRepositoryPort
            .obtenerPorIdParaActualizar(recomendacionId)
            .orElseThrow(() -> new RecursoNoEncontradoException(
                    "No se encontró la recomendación de reposición con ID: " + recomendacionId));

    if (!ESTADO_PROPUESTA.equalsIgnoreCase(recomendacion.getEstado())) {
        throw new ResponseStatusException(
                HttpStatus.CONFLICT,
                "La recomendación ya fue resuelta con estado: " + recomendacion.getEstado());
    }
    return recomendacion;
}
```


<a id="10-identificacion-de-vulnerabilidades-del-sistema"></a>
## 8. Identificación de Vulnerabilidades del Sistema

El proyecto incorpora mecanismos de autenticación, autorización (RBAC / JWT) y análisis automatizado de seguridad estático/dependencias (SCA) y dinámico (DAST).

<a id="101-analisis-de-dependencias-sca"></a>
### 8.1 Análisis de Dependencias (SCA)
- **Herramienta utilizada:** **OWASP Dependency-Check** para analizar las dependencias declaradas del proyecto.
- **Alcance del informe:** El informe generado documenta las dependencias examinadas y los resultados obtenidos a partir de las fuentes de vulnerabilidades consultadas (NVD / CVE).
- **Criterio de interpretación:** El resultado del análisis no debe interpretarse como una garantía absoluta de ausencia de vulnerabilidades, sino como una línea base auditable del estado de las librerías.

<a id="102-analisis-dinamico-dast"></a>
### 8.2 Análisis Dinámico (DAST)
- **Herramienta utilizada:** **OWASP ZAP** para ejecutar pruebas dinámicas de seguridad directamente sobre los endpoints del backend.
- **Trazabilidad:** Se conservaron informes **inicial** y **final** para documentar la evolución de los resultados y las alertas detectadas.
- **Gestión de hallazgos:** Los hallazgos detectados deben evaluarse y corregirse según su impacto y prioridad. La existencia de un informe final no implica que todos los hallazgos estén resueltos, sino el estado documentado al cierre del análisis.

<a id="103-matriz-de-hallazgos-y-mitigacion"></a>
### 8.3 Matriz de Hallazgos y Mitigación

| ID | Vulnerabilidad / Alerta Identificada | Origen (SCA / DAST) | Componente Afectado | Severidad | Mitigación / Acción | Estado |
|:--:|--------------------------------------|:-------------------:|---------------------|:---------:|---------------------|:------:|
| VUL-01 | `CSP: script-src unsafe-inline` (2 ocurrencias) | DAST (OWASP ZAP) | `SecurityConfig.java` | Media | Se configuró `Content-Security-Policy` sin `'unsafe-inline'` en `script-src`. | Mitigada (0 alertas en escaneo final) |
| VUL-02 | `CSP: style-src unsafe-inline` (2 ocurrencias) | DAST (OWASP ZAP) | `SecurityConfig.java` | Media | Se configuró `Content-Security-Policy` sin `'unsafe-inline'` en `style-src`. | Mitigada (0 alertas en escaneo final) |
| VUL-03 | Cabecera `Content-Security-Policy (CSP)` no configurada (2 ocurrencias) | DAST (OWASP ZAP) | `SecurityConfig.java` | Media | Se habilitó la cabecera CSP con `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'` y `form-action 'self'`. | Mitigada (0 alertas en escaneo final) |
| VUL-04 | Cookie sin el atributo `SameSite` (1 ocurrencia) | DAST (OWASP ZAP) | `SecurityConfig.java` | Baja | Se configuró `SessionCreationPolicy.STATELESS` para evitar sesiones basadas en cookies. | Mitigada (0 alertas en escaneo final) |
| VUL-05 | Respuesta de Gestión de Sesión Identificada (1 ocurrencia) | DAST (OWASP ZAP) | `SecurityConfig.java` | Informativa | Se estandarizó autenticación *stateless* mediante *Bearer JWT* sin gestión de sesión por cookie. | Mitigada (0 alertas en escaneo final) |

<a id="104-evidencias-de-seguridad"></a>

### 8.4 Evidencias de Seguridad

La documentación consolidada de controles de seguridad y resultados de análisis se encuentra en:
- **Documento de Seguridad y Evidencias (DAST / SCA):** [`docs/seguridad.md`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/seguridad.md)
  - **DAST (OWASP ZAP 2.17.0):** escaneo inicial con 5 tipos de alerta (0 Alto, 3 Medio, 1 Bajo, 1 Informativo) y escaneo final con **0 alertas** tras endurecer `SecurityConfig.java`.
  - **SCA (OWASP Dependency-Check 13.0.0):** **127 dependencias** escaneadas (73 únicas), **0 dependencias vulnerables** y **0 vulnerabilidades** detectadas.
- **Validaciones automatizadas en CI/CD ([`.github/workflows/ci.yml`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/.github/workflows/ci.yml)):**
  - **Detección de secretos:** ejecución de **Gitleaks** (`gitleaks/gitleaks-action@v2`) sobre la rama `produccion` (*No leaks detected*).
  - **Cobertura mínima obligatoria:** verificación con **JaCoCo** ($\ge 40\%$ de líneas; **77.95%** alcanzado en el último build).


<a id="11-casos-de-prueba"></a>
## 9. Casos de Prueba

Los casos de prueba funcionales del Sprint 3 se encuentran documentados en formato Gherkin y ejecutados directamente en **Azure DevOps** ([Tablero FabricaEscuela-EBP06](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)), junto con sus respectivas evidencias de ejecución adjuntas en cada ítem de prueba.

### 9.1 Matriz de Pruebas por Historia de Usuario

| ID Azure | Caso | HU Asociada | Escenario | Estado en Azure |
|:--------:|------|:-----------:|-----------|:---------------:|
| 203 | `CP-13-01` | HU-13 | Ajustar inventario de tienda de 60 a 59 unidades | Closed |
| 204 | `CP-13-02` | HU-13 | Rechazar una cantidad negativa | Closed |
| 205 | `CP-13-03` | HU-13 | Rechazar dos ubicaciones en el mismo ajuste | Closed |
| 206 | `CP-19-01` | HU-19 | Histórico de una tienda en un día | Closed |
| 207 | `CP-19-02` | HU-19 | Mayor y menor rotación | Closed |
| 208 | `CP-19-03` | HU-19 | Empate de rotación | Closed |
| 212 | `HU-21 \| CP-01` | HU-21 | Aprobar o ajustar y aprobar recomendación de reposición | Closed |
| 213 | `HU-21 \| CP-02` | HU-21 | Rechazar recomendación de reposición desde la interfaz | Closed |
| 209 | `HU27-01` | HU-27 | Cálculo de métricas y clasificación de rotación | Closed |
| 210 | `HU27-02` | HU-27 | Validación de parámetros y rango de fechas | Closed |
| 211 | `HU27-03` | HU-27 | Exportación del reporte en CSV descargable | Closed |

### 9.2 Evidencia en Azure DevOps
[![evidencia_casos_prueba_azure.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_casos_prueba_azure.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_casos_prueba_azure.jpg)


<a id="12-validacion-del-mvp"></a>
## 10. Validación del MVP

| Criterio del MVP | Descripción / Verificación | Evidencia | Estado |
|------------------|----------------------------|-----------|:------:|
| **Funcionalidad básica y flujos alternativos** | Verificación de flujos principales y respuestas de error controladas (`400`, `403`, `404`, `409`) en el prototipo desplegado y casos de prueba. | [Swagger UI](https://optiway-backend.onrender.com/docs) [![evidencia_casos_prueba_azure.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_casos_prueba_azure.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_casos_prueba_azure.jpg) | Cumple |
| **Persistencia en Base de Datos** | Esquema relacional, integridad referencial y almacenamiento real en **PostgreSQL (Supabase)** junto con trazabilidad en logs de producción. | [![evidencia_supabase_schema.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_supabase_schema.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_supabase_schema.jpg) [![evidencia_supabase_tablas.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_supabase_tablas.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_supabase_tablas.jpg) [![evidencia_supabase_usuarios.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_supabase_usuarios.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_supabase_usuarios.jpg) [![evidencia_panel_admin_logs.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_panel_admin_logs.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_panel_admin_logs.jpg) | Cumple |
| **Cambio de estado de un objeto del sistema** | Transición real de estado en producción implementada en el MVP (`RecomendacionReposicion`: `PROPUESTA` $\rightarrow$ `APROBADA`, generando `OrdenReposicion` en estado `APROBADA`), articulada con el ciclo de vida modelado en la Máquina de Estados. | [![evidencia_despliegue_plataforma.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_despliegue_plataforma.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_despliegue_plataforma.png) [![maquina_estados_orden_reposicion.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/maquina_estados_orden_reposicion.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/maquina_estados_orden_reposicion.png) | Cumple |
| **Cumplimiento integral del MVP** | Operación completa de las **25 de 32 historias** del backlog (incluyendo accesibilidad) en los entornos desplegados. | [Demo Sprint 3 (YouTube)](https://youtu.be/PKmsT-sonDw) · [Frontend Vercel](https://opti-way-frontend.vercel.app/) [![evidencia_login_despliegue.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_login_despliegue.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_login_despliegue.jpg) | Cumple |


<a id="13-conclusiones-finales-del-proyecto"></a>
## 11. Conclusiones Finales del Proyecto

- **Cumplimiento del alcance y consolidación del MVP:** Al cierre de los tres sprints se entregaron **25 de las 32 historias** planteadas en el backlog, incluyendo la historia de accesibilidad, lo que permitió alcanzar el **Producto Mínimo Viable** de **OptiWay** para sus cuatro roles operativos. Enfocado en la **optimización de rutas y flujos de reposición**, el sistema integra el cierre del ciclo de reposición, los ajustes físicos de inventario, las consultas de demanda y rotación, y el modo de alto contraste para lograr mayor disponibilidad en tienda, menor inventario ocioso y decisiones logísticas basadas en datos.
- **Consolidación arquitectónica, calidad de código y pruebas:** La adopción de **Arquitectura Hexagonal** permitió mantener desacoplada la lógica de dominio frente a la infraestructura en Spring Boot, PostgreSQL sobre Supabase y autenticación OIDC/JWT, aplicando principios SOLID, código limpio y el patrón **Fachada** junto con **bloqueo pesimista** en operaciones críticas de inventario y recomendaciones. La calidad del producto quedó respaldada por pruebas unitarias y de integración automatizadas en **CI/CD** mediante GitHub Actions con validación de cobertura mínima, detección de secretos y despliegue automático en Render, además del análisis de seguridad **SCA/DAST** y los casos de prueba funcionales ejecutados en **Azure DevOps**.
- **Aprendizajes y líneas de evolución futura:** El desarrollo incremental evidenció la importancia de mantener coherencia entre los artefactos de diseño y el código en producción, así como proteger la concurrencia y el control de acceso desde la arquitectura. Como evolución natural sobre las **7 historias restantes** adicionales al MVP, el sistema queda preparado para incorporar el seguimiento completo de despachos y recepciones en tránsito, el descuento automático de stock en ruta y la analítica predictiva de demanda.


<a id="14-evidencias"></a>
## 12. Evidencias

### 12.1 Artefactos del Sprint 3 y Cierre del Proyecto
- **Repositorios en GitHub Actualizados:** [OptiWay-Backend](https://github.com/Empresa-Real/OptiWay-Backend) · [OptiWay-Frontend](https://github.com/Empresa-Real/OptiWay-Frontend)
- **Tablero de Historias y Casos de Prueba (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Video de Sustentación / Demo Sprint 3:** [Demo Sprint 3 (YouTube)](https://youtu.be/PKmsT-sonDw)
- **Pipeline CI/CD (GitHub Actions + Render):** Ejecución exitosa en [`ci.yml`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/.github/workflows/ci.yml) (*Merge pull request #26*), sin fugas detectadas (*No leaks detected*), **cobertura de líneas del 77.95%** (mínimo 40%) y despliegue automático en Render (`HTTP 200`). Documentación técnica: [`docs/CI-CD-Gitflow.md`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/CI-CD-Gitflow.md):
  [![evidencia_cicd.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_cicd.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_cicd.png)
- **Panel de Administración (Métricas y Logs en Memoria):** Monitoreo en tiempo real de métricas de JVM (`memoriaUsadaMB`, `uptimeSegundos`, `hilosActivos`) y últimas líneas de log en producción ([`docs/logs.md`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/logs.md) · [`fix49`](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Fix%C2%B4s/fix49-panel-admin-logs-en-memoria-y-ci-cd.md)):
  [![evidencia_panel_admin_logs.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_panel_admin_logs.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_panel_admin_logs.jpg)
- **Plataforma Desplegada en Producción (Vercel + Render + Supabase):** Vista operativa del rol `PLANIFICADOR` en [opti-way-frontend.vercel.app](https://opti-way-frontend.vercel.app/) con solicitudes de tienda, recomendaciones, órdenes aprobadas y modo de alto contraste:
  [![evidencia_despliegue_plataforma.png](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_despliegue_plataforma.png)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_despliegue_plataforma.png)
- **Pantalla de Inicio de Sesión en Producción:** Acceso autenticado con Supabase Auth, indicadores en tiempo real de la red logística y selector de modo alto contraste:
  [![evidencia_login_despliegue.jpg](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_login_despliegue.jpg)](https://raw.githubusercontent.com/Empresa-Real/OptiWay-Backend/main/img/evidencia_login_despliegue.jpg)


### 12.2 Documentación del Sistema (Fábrica Escuela)
- **Documentación Interactiva API (Swagger UI):** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Documentación Técnica en Repositorio (`docs/`):**
  - [Arquitectura Hexagonal](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Hexagonal-Arquitecture.md)
  - [Gestión de Deuda Técnica](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/deudaTecnica.md)
  - [Changelog del Proyecto](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/CHANGELOG.md)
  - [Documentación de Pruebas (`docs/tests/README.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/tests/README.md)
  - [Documentación del Sistema (`docs/Documentacion-del-Sistema-OptiWay.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Documentacion-del-Sistema-OptiWay.md)
  - [CI/CD y Gitflow (`docs/CI-CD-Gitflow.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/CI-CD-Gitflow.md)
  - [Seguridad y Evidencias DAST/SCA (`docs/seguridad.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/seguridad.md)
  - [Contrato de Errores de la API (`docs/Contrato-Errores-API.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Contrato-Errores-API.md)
  - [Documentación de Logs (`docs/logs.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/logs.md)
  - [Historial de Correcciones / Fixes (`docs/Fix´s/`)](https://github.com/Empresa-Real/OptiWay-Backend/tree/main/docs/Fix%C2%B4s)
  - [Contrato de Errores de la API (`docs/Contrato-Errores-API.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/Contrato-Errores-API.md)
  - [Documentación de Logs (`docs/logs.md`)](https://github.com/Empresa-Real/OptiWay-Backend/blob/main/docs/logs.md)
  - [Historial de Correcciones / Fixes (`docs/Fix´s/`)](https://github.com/Empresa-Real/OptiWay-Backend/tree/main/docs/Fix%C2%B4s)
