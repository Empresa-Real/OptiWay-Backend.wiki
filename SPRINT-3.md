# OptiWay — Sprint 3

- **Video Sprint 3 Review (Demostración y Sustentación):** `(Insertar enlace al video)`
- **Credenciales de Desarrollo:** [AQUÍ](https://github.com/Empresa-Real/OptiWay-Backend#credenciales-de-desarrollo-y-pruebas)
- **Despliegues en Producción (Cloud):**
  - **Frontend Web:** [Opti-Way | SupplyCore (Vercel)](https://opti-way-frontend.vercel.app/)
  - **Backend API REST:** [OptiWay Backend (Render)](https://optiway-backend.onrender.com/)
  - **Documentación Interactiva Swagger UI:** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Tablero de Historias de Usuario (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Repositorio en GitHub:** [OptiWay-Backend](https://github.com/ema28pro/OptiWay-Backend)

---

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

| Entrega | Observación de la Docente / Fábrica Escuela | Corrección Realizada | Estado | Enlace / Evidencia |
|:-------:|---------------------------------------------|----------------------|:------:|--------------------|
| Entrega 1 | *(Describir observación 1)* | *(Describir ajuste realizado)* | Pendiente / Corregido | *(Enlace)* |
| Entrega 2 | *(Describir observación 2)* | *(Describir ajuste realizado)* | Pendiente / Corregido | *(Enlace)* |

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

> *(Listar cada HU / HUS abordada en el Sprint 3 con sus criterios de aceptación en formato Gherkin `Dado que / Cuando / Entonces / Y` para enlazarlas con sus diagramas de secuencia y casos de prueba.)*

### HU-XX: `(Título de la HU)`
**Como** `(rol)`  
**Quiero** `(funcionalidad)`  
**Para** `(beneficio)`  

#### Criterios de Aceptación
**Escenario 1: `(Flujo principal)`**
- **Dado que** ...
- **Cuando** ...
- **Entonces** ...

**Escenario 2: `(Flujo alternativo / validación)`**
- **Dado que** ...
- **Cuando** ...
- **Entonces** ...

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

### 6.1 HU-XX — `(Nombre de la HU)`
- **Escenario analizado:** *(Describir el caso de uso representado y los objetos principales participantes.)*
- **Métodos / mensajes clave modelados en el Diagrama de Clases:**
  - `ObjetoA.metodo1(...)`
  - `ObjetoB.metodo2(...)`
- **Enlace / Diagrama:** `(Insertar diagrama de secuencia HU-XX)`

### 6.2 HU-YY — `(Nombre de la HU)`
- **Escenario analizado:** *(Describir el caso de uso representado y los objetos principales participantes.)*
- **Métodos / mensajes clave modelados en el Diagrama de Clases:**
  - `...`
- **Enlace / Diagrama:** `(Insertar diagrama de secuencia HU-YY)`

*(Replicar una subsección por cada Historia de Usuario del Sprint 3.)*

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
- **Objeto / Entidad seleccionada:** *(Ej. Orden de Reposición / Solicitud de Transferencia / Producto / Usuario)*
- **Descripción de estados y transiciones:** *(Explicar cada estado, evento disparador, condición de guarda y efecto.)*
- **Funciones de cambio de estado agregadas al Diagrama de Clases:**
  - `metodoCambioEstado1()` — *(Estado origen $\rightarrow$ Estado destino)*
  - `metodoCambioEstado2()` — *(Estado origen $\rightarrow$ Estado destino)*

### 7.2 Diagrama de Máquina de Estados
- **Enlace al Diagrama:** `(Insertar enlace)`
- *(Insertar diagrama.)*

---

<a id="8-aplicacion-de-patron-de-diseno"></a>
## 8. Aplicación de Patrón de Diseño (Cristian)

> **Reglas de elaboración:** Reportar **un único patrón de diseño** pertinente al dominio, incluyendo: fragmento del Diagrama de Clases donde se aplicó, explicación técnica y evidencia de funcionamiento en el prototipo.

### 8.1 Patrón Seleccionado y Justificación
- **Patrón de diseño elegido:** *(Ej. Strategy, Factory, State, Observer, Adapter, etc.)*
- **Justificación en el dominio de OptiWay:** *(Explicar por qué es pertinente para el problema que resuelve en el producto software.)*

### 8.2 Modelado en el Diagrama de Clases
- *(Describir los roles del patrón —interfaz, implementaciones concretas, contexto/cliente— adaptados al dominio.)*
- *(Insertar recorte o enlace al Diagrama de Clases donde se evidencia la estructura del patrón.)*

### 8.3 Evidencia de Implementación en Código
*(Insertar fragmentos de código de las clases programadas consistentemente en el backend/prototipo.)*

```java
// Insertar fragmento representativo del patrón de diseño implementado
```

### 8.4 Evidencia de Funcionamiento en el Prototipo
*(Describir o adjuntar captura/flujo de ejecución que demuestre que el patrón funciona correctamente en el prototipo desplegado.)*

---

<a id="9-uso-de-codigo-limpio"></a>
## 9. Uso de Código Limpio

### 9.1 Refactorización Final y Principios SOLID
- **Nombres significativos:** *(Evidencia)*
- **Métodos pequeños y enfocados:** *(Evidencia)*
- **Eliminación de duplicidad:** *(Evidencia)*
- **Principios SOLID aplicados en Sprint 3:** *(SRP, OCP, LSP, ISP, DIP)*

*(Insertar fragmentos de código representativos.)*

```java
// Insertar fragmento de refactorización o código limpio del Sprint 3
```

---

<a id="10-identificacion-de-vulnerabilidades-del-sistema"></a>
## 10. Identificación de Vulnerabilidades del Sistema (Daniel)

> *(Requerimiento de Fábrica Escuela: documentar las vulnerabilidades identificadas en el sistema, su nivel de riesgo, el mecanismo de mitigación implementado o planificado y su trazabilidad.)*

| ID | Vulnerabilidad Identificada | Componente Afectado | Severidad | Mitigación / Control Aplicado | Estado |
|:--:|----------------------------|---------------------|:---------:|-------------------------------|:------:|
| VUL-01 | *(Ej. Exposición de endpoints sin validación de rol / fuerza bruta / etc.)* | *(Componente)* | Alta / Media / Baja | *(Medida aplicada)* | Mitigada / En progreso |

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
- **Repositorio en GitHub Actualizado (Emanuel):** [https://github.com/ema28pro/OptiWay-Backend](https://github.com/ema28pro/OptiWay-Backend)
- **Commits y Milestone Final:** `(Insertar enlace al Milestone final y commits del Sprint 3)`
- **Tablero de Historias y Casos de Prueba (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Video de Sustentación Sprint 3 (Daniel):** `(Insertar enlace)`

### 14.2 Diagramas Refinados (Sprints 1, 2 y 3)
- **Diagrama de Procesos BPMN 2.0 (Sprints 1, 2 y 3):** `(Insertar enlace)`
- **Diagrama de Clases Refinado (SOLID, Patrones, Secuencias y Máquina de Estados) (Cristian):** `(Insertar enlace)`
- **Diagrama de Componentes (Mateo):** `(Insertar enlace)`
- **Diagrama de Despliegue Completo Refinado (Mateo):** `(Insertar enlace)`
- **Diagramas de Secuencias por HU (Cada dueño de HU; consolida Emanuel):** `(Insertar enlace)`
- **Diagrama de Máquina de Estados (Cristian):** `(Insertar enlace)`

### 14.3 Documentación del Sistema (Fábrica Escuela)
- **Documentación Interactiva API (Swagger UI):** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Documentación Técnica en Repositorio (`docs/`) (Daniel):**
  - [Arquitectura Hexagonal](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/Hexagonal-Arquitecture.md)
  - [Estructura y Funcionamiento de BD](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/How-Work-DB.md)
  - [Gestión de Deuda Técnica](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/deudaTecnica.md)
  - [Changelog del Proyecto](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/CHANGELOG.md)
  - [Documentación de Pruebas (`docs/tests/README.md`)](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/tests/README.md)
  - *(Agregar aquí cualquier nuevo documento del sistema generado para el cierre, p. ej. manual técnico / de usuario / reporte de vulnerabilidades.)*
