# OptiWay — Sprint 2

- **Video Sprint 2 Review (Demostración y Sustentación):** [Ver Video en YouTube](https://www.youtube.com/watch?v=yVJivGsKhH0)
- **Despliegues en Producción (Cloud):**
  - **Frontend Web:** [Opti-Way | SupplyCore (Vercel)](https://opti-way-frontend.vercel.app/)
  - **Backend API REST:** [OptiWay Backend (Render)](https://optiway-backend.onrender.com/)
  - **Documentación Interactiva Swagger UI:** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Tablero de Historias de Usuario (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)

---

### Objetivo del Sprint
Implementar la administración integral del catálogo de productos mediante su creación, edición y activación/desactivación con validación de existencias (HU-04, HU-05, HU-06), la desactivación controlada de cuentas de usuario con preservación de historial (HU-03), el registro de ventas en tiendas con reducción atómica de existencias (HU-11) y la supervisión de existencias en centros de distribución con detección de stock mínimo (HU-16). En el ámbito arquitectónico y de seguridad, blindar el acceso a los endpoints privados (HUS-01) e incorporar mitigación contra ataques automatizados de autenticación (HUS-02), respaldados por la centralización de permisos RBAC, estandarización de contratos con Java Records inmutables y pruebas de integración sobre H2.


## 1. Entrega 1 Corregida

### 1.1 Ajustes Realizados y Justificación
- **Subsanación documental del Sprint 1 (Modelo Verbal y Gherkin):** Se actualizó formalmente la página de la Entrega 1 (Sprint 1), incorporando en el Modelo Verbal la matriz de problemas vs. soluciones propuestas, la secuencia general de actividades logísticas y la tabla de actores con información de entrada y salida. Adicionalmente, se reformularon los criterios de aceptación de las 10 Historias de Usuario bajo el estándar formal Gherkin (`Escenario: ... Dado que / Cuando / Entonces / Y`), agregando flujos alternativos, validaciones de error e identificación de interfaces.
- **Unificación del modelo de existencias físicas:** Se eliminó la duplicidad conceptual y de persistencia entre `InventarioTienda` e `InventarioCentroDistribucion`. Se consolidó una sola entidad y tabla de dominio `Inventario` sujeta a una regla de exclusividad de ubicación (`tiendaId` XOR `centroDistribucionId`), reduciendo dispersión lógica y facilitando la futura consolidación de stock multi-ubicación.
- **Eliminación de fuga de dominio en la capa web:** Se erradicó la exposición directa de entidades de dominio en las respuestas REST. Se diseñaron e implementaron DTOs de respuesta dedicados e inmutables (`ProductoResponse`, `TiendaResponse`, `InventarioResponse`, `VentaResponse`, `UsuarioResponse`, `CentroDistribucionResponse`) en `application.port.in.dto`.
- **Adopción de Records inmutables y Bean Validation:** Se migraron los POJOs mutables de entrada a `record` inmutables de Java (`CrearTiendaRequest`, `CrearCentroDistribucionRequest`, `CrearUsuarioRequest`, `RegistrarVentaRequest`, etc.) que incorporan validaciones declarativas (`@NotNull`, `@Positive`, `@NotBlank`) y transformaciones directas a comandos de aplicación (`toCommand()`).
- **Estandarización de endpoints RESTful anidados:** Se refactorizaron las rutas planas desconectadas (`/api/ventas` y `/api/ingresos-mercancia`) hacia endpoints jerárquicos centrados en los recursos padre: `POST /api/tiendas/{id}/ventas` y `POST /api/centros-distribucion/{id}/ingresos`, eliminando controladores redundantes de un solo método.
- **Centralización del control de acceso por sede física:** Se sustituyeron las validaciones ad-hoc de roles por el puerto `AuthorizationPort` y el catálogo `AuthorizedAction`, verificando que los encargados solo interactúen con su sede asignada y resolviendo la inyección contextual limpia del usuario mediante la anotación `@AuthUserId`.
- **Estandarización semántica de errores HTTP y optimización JPA:** Se implementó `ApiExceptionHandler` para mapear de forma centralizada excepciones de negocio y de formato (`404 Not Found` en lugar de `400` para recursos inexistentes, `400 Bad Request` en español ante tipos de parámetros incorrectos), y se corrigieron consultas derivadas en JPA (`findByEncargado_Id`, etc.) evitando fallos de runtime `UnknownPathException` y eliminando problemas de consulta N+1.

### a. BPMN
El flujo de negocio modelado en el diagrama BPMN 2.0 consolida los procesos operativos y de control de acceso del sistema:
- **Autenticación y Control de Acceso:** Validación de credenciales y asignación de contexto operativo según rol (Administrador, Encargado de Tienda, Encargado de CD).
- **Configuración y Catálogo (Administrador):** Aprovisionamiento de sedes físicas (Tiendas y Centros de Distribución), asignación de encargados y registro de productos en el catálogo maestro.
- **Operación en Tienda (Encargado de Tienda):** Registro transaccional de ventas en mostrador con validación en tiempo real de disponibilidad física y reducción de existencias.
- **Operación en Centro de Distribución (Encargado de CD):** Recepción e ingreso de mercancía proveniente de proveedores y supervisión de existencias para abastecimiento.

> 🔗 **Diagrama BPMN 2.0 Corregido (Tablero en Miro):** [Ver Diagrama BPMN en Miro](https://miro.com/welcomeonboard/VjJRRFI3b2srYzNRQnJaVjhFdXFmSWhwdUx4dXNnQWZzQ29sZ1JvK0FscXZ0dzNQYzg2WnpnSWozSzBsUWhJTmQzeThPYjVIQ1Q0a3hNSUVNMHg3YXpmSW5NNVh1ZVMvOFJQc04xY0VpN1hiT2pXdHRReGwrNFFlZk9jRmEvUEdNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=749595330002)




## 2. HU del Sprint

A continuación se detallan las 8 Historias de Usuario implementadas en el Sprint 2 (3 traídas del backlog anterior, 3 nuevas funcionalidades y 2 historias de seguridad), especificando sus criterios de aceptación en formato formal Gherkin e historias de abuso con su correspondiente estrategia de mitigación:

### HU-03: Desactivar cuenta de usuario
**Como** Administrador  
**Quiero** desactivar una cuenta de usuario sin eliminar su registro de la base de datos  
**Para** revocar su acceso al sistema preservando la trazabilidad de las operaciones históricas que realizó.  

#### Criterios de Aceptación
**Escenario 1: Desactivación exitosa de cuenta**
- **Dado que** el Administrador se encuentra en el módulo de usuarios y selecciona una cuenta activa
- **Cuando** confirma la desactivación del usuario
- **Entonces** el sistema actualiza su estado a inactivo (`activo = false`)
- **Y** revoca de inmediato la validez de sus credenciales para impedir nuevos inicios de sesión.

**Escenario 2: Intento de desactivar cuenta previamente inactiva**
- **Dado que** el usuario seleccionado ya se encuentra en estado inactivo
- **Cuando** el Administrador intenta desactivarlo nuevamente
- **Entonces** el sistema informa que la cuenta ya está inactiva y no altera la base de datos.

---

### HU-04: Crear producto en catálogo maestro
**Como** Administrador  
**Quiero** registrar un nuevo producto en el catálogo con identificador único, nombre, categoría, precio y unidad de medida  
**Para** disponibilizar el artículo oficial para su posterior abastecimiento y comercialización en la red.  

#### Criterios de Aceptación
**Escenario 1: Creación exitosa de producto**
- **Dado que** el Administrador diligencia el formulario con datos válidos (código único, nombre, categoría, precio mayor a cero y unidad de medida)
- **Cuando** envía la solicitud de creación
- **Entonces** el sistema registra el producto en estado activo y retorna código HTTP 201 Created.

**Escenario 2: Intento de registro con código identificador duplicado**
- **Dado que** ya existe un producto registrado con el mismo código identificador
- **Cuando** el Administrador intenta registrar el nuevo producto
- **Entonces** el sistema rechaza la operación, retorna código HTTP 409 Conflict y notifica que el identificador ya se encuentra en uso.

**Escenario 3: Rechazo por campos obligatorios incompletos o precio negativo**
- **Dado que** el formulario carece de nombre o tiene un precio menor a cero
- **Cuando** se envía la petición
- **Entonces** el sistema rechaza la creación retornando código HTTP 400 Bad Request detallando los campos inválidos.

---

### HU-05: Editar producto en catálogo
**Como** Administrador  
**Quiero** modificar el nombre, categoría, precio unitario y unidad de medida de un producto existente, manteniendo su identificador bloqueado  
**Para** actualizar la información comercial del artículo sin romper la consistencia histórica del inventario.  

#### Criterios de Aceptación
**Escenario 1: Modificación válida de atributos comerciales**
- **Dado que** el Administrador ingresa nuevos valores válidos para nombre, categoría, precio y unidad de medida
- **Cuando** guarda los cambios del producto
- **Entonces** el sistema actualiza los datos, preserva inmutable el identificador original y retorna código HTTP 200 OK.

**Escenario 2: Intento de alteración de identificador único**
- **Dado que** el cliente intenta enviar un identificador comercial diferente al original
- **Cuando** procesa la solicitud de edición
- **Entonces** el sistema ignora o rechaza la modificación del código identificador garantizando la integridad referencial.

**Escenario 3: Producto inexistente**
- **Dado que** el identificador proporcionado no corresponde a ningún producto en la base de datos
- **Cuando** se solicita su modificación
- **Entonces** el sistema responde con código HTTP 404 Not Found.

---

### HU-06: Desactivar o reactivar producto con validación de existencias
**Como** Administrador  
**Quiero** cambiar el estado de un producto entre activo e inactivo validando previamente si posee existencias en la red  
**Para** evitar la comercialización de artículos obsoletos sin generar inconsistencias en el stock actual.  

#### Criterios de Aceptación
**Escenario 1: Desactivación de producto sin existencias**
- **Dado que** el producto no posee existencias registradas en ninguna tienda ni centro de distribución (saldo cero)
- **Cuando** el Administrador solicita su desactivación
- **Entonces** el sistema actualiza el producto a inactivo (`activo = false`) y confirma la operación con éxito.

**Escenario 2: Advertencia por existencias activas en inventario**
- **Dado que** el producto cuenta con unidades físicas disponibles en una o más sedes
- **Cuando** el Administrador intenta desactivarlo
- **Entonces** el sistema solicita confirmación explícita indicando que existen unidades en stock antes de aplicar la restricción.

**Escenario 3: Reactivación de producto inactivo**
- **Dado que** un producto se encuentra inactivo
- **Cuando** el Administrador selecciona reactivarlo
- **Entonces** el sistema cambia su estado a activo (`activo = true`) y lo habilita de inmediato para nuevas operaciones.

---

### HU-11: Registrar venta en tienda con reducción automática de existencias
**Como** Encargado de Tienda  
**Quiero** asentar una transacción de venta indicando producto y cantidad comercializada  
**Para** deducir de inmediato las existencias físicas locales y dejar constancia de la demanda real.  

#### Criterios de Aceptación
**Escenario 1: Venta exitosa con existencias suficientes**
- **Dado que** la tienda física dispone de existencias suficientes del producto y el usuario es el encargado autorizado
- **Cuando** registra la venta con una cantidad válida
- **Entonces** el sistema reduce atómicamente la cantidad del inventario de la tienda, registra el historial de venta y retorna HTTP 201 Created.

**Escenario 2: Rechazo por existencias insuficientes**
- **Dado que** la cantidad solicitada excede el saldo de existencias disponible en la tienda
- **Cuando** el usuario intenta procesar la venta
- **Entonces** el sistema bloquea la transacción, retorna código HTTP 400 Bad Request ("Stock insuficiente") y no descuenta unidades.

---

### HU-16: Consultar inventario exclusivo de centro de distribución
**Como** Encargado de Centro de Distribución  
**Quiero** consultar los niveles de existencias actuales de mi bodega con alertas visuales de mínimos  
**Para** conocer el inventario real disponible para despacho hacia las tiendas abastecidas.  

#### Criterios de Aceptación
**Escenario 1: Consulta exitosa de existencias en bodega propia**
- **Dado que** el Encargado de CD está autenticado con permisos sobre su sede logística
- **Cuando** ingresa a la vista de inventario de su centro
- **Entonces** el sistema retorna el listado de productos almacenados indicando cantidad actual y resaltando visualmente aquellos por debajo del umbral mínimo.

**Escenario 2: Restricción de acceso a bodegas ajenas**
- **Dado que** un usuario intenta consultar el inventario de un centro de distribución que no tiene asignado
- **Cuando** realiza la petición al sistema
- **Entonces** el sistema deniega el acceso retornando código HTTP 403 Forbidden.

---

### HUS-01: Restricción para endpoints privados (Seguridad)
**Como** Administrador  
**Quiero** que el sistema impida a usuarios no autenticados acceder a las rutas y recursos privados  
**Para** proteger la confidencialidad de la información operativa y asegurar que solo personal autorizado interactúe con el backend.  

#### Criterios de Aceptación
**Escenario 1: Petición sin token o con credenciales inválidas**
- **Dado que** un cliente no autenticado realiza una petición HTTP hacia un endpoint protegido (ej. `/api/tiendas/1/ventas`)
- **Cuando** la petición es interceptada por la capa de seguridad
- **Entonces** el sistema rechaza la solicitud retornando código HTTP 401 Unauthorized sin ejecutar lógica de negocio.

**Escenario 2: Petición con token JWT válido**
- **Dado que** un usuario presenta un token de autenticación válido y vigente
- **Cuando** envía una solicitud a un endpoint privado
- **Entonces** el sistema valida la identidad y permite el procesamiento normal del recurso.

#### Historia de Abuso (Abuse Story)
- **Como** atacante malintencionado
- **Quiero** enviar peticiones directas a endpoints privados de la API sin enviar credenciales de autenticación
- **Para** extraer información confidencial de inventarios, ventas y colaboradores sin autorización.

#### Estrategia de Mitigación
Implementación de un filtro de autenticación estricto en Spring Security que intercepta todas las peticiones a endpoints privados, valida la firma, vigencia y claims del token JWT emitido por Supabase Auth, y rechaza automáticamente cualquier solicitud anónima o con token alterado con código HTTP 401 Unauthorized.

---

### HUS-02: Protección contra ataques en el inicio de sesión / Rate Limiting (Seguridad)
**Como** Administrador  
**Quiero** implementar un mecanismo de limitación de tasa de peticiones en el endpoint de autenticación  
**Para** mitigar ataques automatizados de fuerza bruta y ataques de diccionario dirigidos a adivinar contraseñas de usuarios.  

#### Criterios de Aceptación
**Escenario 1: Superación del umbral de intentos fallidos permitidos**
- **Dado que** se registran múltiples intentos fallidos consecutivos de autenticación desde una misma dirección IP en un intervalo corto
- **Cuando** el número de peticiones supera el límite configurado (rate limit)
- **Entonces** el sistema bloquea temporalmente las solicitudes de esa IP retornando código HTTP 429 Too Many Requests.

**Escenario 2: Autenticación legítima dentro del límite**
- **Dado que** un usuario legítimo ingresa credenciales válidas dentro de la cuota de intentos permitidos
- **Cuando** envía su petición de acceso
- **Entonces** el sistema procesa el inicio de sesión con éxito y reinicia el contador de intentos.

#### Historia de Abuso (Abuse Story)
- **Como** atacante automatizado (bot)
- **Quiero** ejecutar miles de peticiones por segundo contra el endpoint de inicio de sesión probando listas masivas de correos y contraseñas filtradas
- **Para** vulnerar cuentas con privilegios operativos o administrativos y tomar control del sistema.

#### Estrategia de Mitigación
Configuración de una política de limitación de tasa (Rate Limiting) y bloqueo temporal en la capa perimetral/filtro de autenticación, respondiendo con código HTTP 429 Too Many Requests ante ráfagas anómalas y neutralizando la viabilidad de ataques de fuerza bruta.

---

## 3. Diagrama de Actividades

[Ver Diagrama de Actividades en Google Drive (Draw.io)](https://drive.google.com/file/d/1MEAXFc90tVppYVzXYQL9C9dsA6cj3sDf)


## 4. Aplicación de Principios SOLID

| Principio | Evidencia en el Código |
|-----------|------------------------|
| **SRP** (Single Responsibility Principle) | Cada clase posee una responsabilidad única y delimitada: `RegistrarVentaCommand` es un contenedor inmutable de datos de entrada; `VentaService` orquesta exclusivamente la lógica de ventas; `Inventario` gestiona las reglas matemáticas de stock; y `ApiExceptionHandler` centraliza la traducción de excepciones a respuestas HTTP. |
| **OCP** (Open-Closed Principle) | La arquitectura está abierta a la extensión y cerrada a la modificación mediante puertos (`InventarioRepositoryPort`, `AuthorizationPort`). Se pueden implementar nuevos adaptadores (p. ej. almacenamiento en caché con Redis o autenticación con otro proveedor) sin alterar la lógica de negocio de los servicios de aplicación. |
| **LSP** (Liskov Substitution Principle) | `AuthorizationService` implementa `AuthorizationPort` respetando su contrato: ante una denegación (identidad nula, usuario inexistente o sin permisos sobre la sede) siempre lanza `AccesoDenegadoException` (HTTP 403), y ante una autorización válida devuelve el `Usuario` autenticado. Por ello los servicios de aplicación (`VentaService`, `InventarioService`, etc.) dependen solo del puerto, y otra implementación del mismo contrato puede sustituir a `AuthorizationService` sin alterar el flujo de negocio ni el manejo de errores en `ApiExceptionHandler`. |
| **ISP** (Interface Segregation Principle) | Se definieron interfaces de casos de uso granulares y especializadas en `application.port.in` (`RegistrarVentaUseCase`, `CrearProductoUseCase`, `ObtenerInventarioUseCase`, `CambiarEstadoProductoUseCase`) en lugar de interfaces monolíticas. Los controladores y consumidores dependen solo de los métodos que realmente necesitan. |
| **DIP** (Dependency Inversion Principle) | Los módulos de alto nivel (como `VentaService` o `ProductoService`) no dependen de módulos de bajo nivel (JPA, repositorios de Spring Data o SDKs externos), sino de abstracciones (puertos de entrada y salida). Las dependencias se inyectan a través del constructor. |

### Fragmentos de Código Demostrativos

#### SRP (Single Responsibility) & DIP (Dependency Inversion) en `VentaService`
El servicio depende únicamente de abstracciones (puertos de repositorio y autorización) y se enfoca en coordinar la regla de negocio de venta:
```java
@Service
public class VentaService implements RegistrarVentaUseCase {

    private final VentaRepositoryPort ventaRepositoryPort;
    private final InventarioRepositoryPort inventarioRepositoryPort;
    private final TiendaRepositoryPort tiendaRepositoryPort;
    private final ProductoRepositoryPort productoRepositoryPort;
    private final AuthorizationPort authorizationService;

    public VentaService(
            VentaRepositoryPort ventaRepositoryPort,
            InventarioRepositoryPort inventarioRepositoryPort,
            TiendaRepositoryPort tiendaRepositoryPort,
            ProductoRepositoryPort productoRepositoryPort,
            AuthorizationPort authorizationService) {
        this.ventaRepositoryPort = ventaRepositoryPort;
        this.inventarioRepositoryPort = inventarioRepositoryPort;
        this.tiendaRepositoryPort = tiendaRepositoryPort;
        this.productoRepositoryPort = productoRepositoryPort;
        this.authorizationService = authorizationService;
    }
    // ...
}
```

#### ISP (Interface Segregation) en Casos de Uso
Interfaces atómicas que exponen una única intención operativa:
```java
package com.example.optiway.application.port.in;

import com.example.optiway.application.port.in.dto.VentaResponse;
import java.util.UUID;

public interface RegistrarVentaUseCase {
    VentaResponse registrarVenta(UUID authUserId, RegistrarVentaCommand command);
}
```

#### OCP & Encapsulación en Entidad de Dominio `Inventario`
El cálculo y mutación de existencias está protegido dentro de la entidad de dominio, sin exponer lógica procedural en capas externas:
```java
public void descontarStock(int cantidad) {
    if (cantidad <= 0) {
        throw new IllegalArgumentException("La cantidad de venta debe ser mayor a cero.");
    }
    int actual = this.cantidadActual != null ? this.cantidadActual : 0;
    if (actual < cantidad) {
        throw new IllegalStateException("Stock insuficiente para realizar el descuento: disponible " + actual + ", solicitado " + cantidad);
    }
    this.cantidadActual = actual - cantidad;
}
```

---

## 5. Selección de Arquitectura

### 1. Arquitectura de Software Seleccionada
Para el sistema **OptiWay**, orientado a la optimización de la cadena de suministro y reposición ágil en retail, se seleccionó una **Arquitectura Hexagonal** bajo un enfoque de **Monolito Modular**, construida sobre **Java 21** y **Spring Boot 3**.

La arquitectura organiza el sistema en capas con una estricta regla de dependencia unidireccional hacia el núcleo:
- **Dominio (`domain`):** Contiene los modelos y reglas principales del negocio (`Inventario`, `Tienda`, `Producto`, `Venta`, `CentroDistribucion`, `Usuario`), como el control de existencias y la validación de sedes. No depende de frameworks ni de la base de datos.
- **Aplicación (`application`):** Define los casos de uso atómicos a través de puertos de entrada (`application.port.in`), los contratos con sistemas externos a través de puertos de salida (`application.port.out`) y los servicios orquestadores (`application.service`) que coordinan transacciones sin acoplarse a tecnologías específicas.
- **Infraestructura (`infrastructure`):** Aloja los adaptadores tecnológicos:
  - *Adaptadores de Entrada (Primary / Driving):* Controladores REST Spring MVC (`infrastructure.adapter.in.rest`) que transforman peticiones HTTP/JSON y validan parámetros.
  - *Adaptadores de Salida (Secondary / Driven):* Adaptadores de persistencia JPA (`infrastructure.adapter.out.persistence`) hacia PostgreSQL y adaptadores de autenticación (`infrastructure.adapter.out.auth`) hacia Supabase Auth.

### 2. Justificación Técnica según las Necesidades del Sistema
- **Consistencia Transaccional Crítica:** Movimientos como el registro de ventas con reducción automática de existencias (`HU-11`) o recepciones de mercancía (`HU-18`) exigen atomicidad y estricta integridad para evitar quiebres o saldos negativos. Aislar el dominio garantiza que la lógica del inventario resida en la entidad `Inventario` y no en procedimientos SQL ni controladores web.
- **Independencia de Proveedores Externos:** El sistema utiliza Supabase para autenticación y PostgreSQL en la nube para persistencia. La arquitectura hexagonal garantiza que si en el futuro se reemplaza el proveedor de identidad o la base de datos, el núcleo de aplicación y dominio permanece intacto, pues solo interactúa con abstracciones (`AuthorizationPort` y `*RepositoryPort`).
- **Evolución Modular hacia Microservicios:** El monolito modular establece fronteras bien delimitadas entre contextos (Ventas, Catálogo, Inventario, Red Logística), permitiendo evolucionar en sprints posteriores hacia microservicios independientes sin necesidad de reescribir la lógica de negocio.

### 3. Fundamentación en Sistemas Existentes y Casos Reales
- **Netflix (Alistair Cockburn / Clean Architecture):** Netflix documentó la adopción de la Arquitectura Hexagonal para desacoplar sus servicios de distribución y procesamiento de video de drivers de transporte y bases de datos heterogéneas (Cassandra, DynamoDB, REST), posibilitando la prueba y evolución aislada de sus reglas de negocio.
- **Inditex / Zara (Logística Ágil y Omnicanalidad):** En el modelo logístico de referencia de Inditex, el motor central de inventarios y balance de existencias funciona de forma desacoplada de los canales físicos (tiendas) y bodegas. OptiWay emula este modelo al centralizar la inteligencia de stock en el dominio, consumida uniformemente por los adaptadores de tienda y centros de distribución.
- **Comparación con la Arquitectura en Capas Tradicional (N-Tiers):**
  - *En capas tradicional:* Las capas superiores dependen en cascada de la base de datos (Presentación $\rightarrow$ Lógica $\rightarrow$ Datos). La lógica de negocio termina acoplada a entidades JPA (modelo anémico), dificultando las pruebas y atando el negocio al motor SQL.
  - *En Arquitectura Hexagonal:* Aplica el Principio de Inversión de Dependencias (DIP). La base de datos y la web son simples detalles externos periféricos. Esto permite sustituir la persistencia por una base de datos en memoria (H2) para testing sin modificar una sola línea de lógica de negocio.

### 4. Pertinencia en Términos de Atributos de Calidad del Software
- **Mantenibilidad y Modificabilidad:** Cada componente tiene una única responsabilidad delimitada. Alterar un contrato REST o incorporar un nuevo canal no genera efectos colaterales en las reglas de inventario.
- **Testeabilidad:** Las entidades y servicios de aplicación se prueban unitariamente en milisegundos sin levantar contenedores web ni conexiones de red, utilizando mocks para los puertos.
- **Seguridad (Aislamiento RBAC):** La verificación de permisos por sede se centraliza en `AuthorizationPort` y el enum `AuthorizedAction`, blindando las transacciones de tiendas y centros de distribución contra accesos cruzados no autorizados.
- **Rendimiento y Simplicidad Operativa:** El despliegue como monolito modular evita la latencia y complejidad de red inherente a microservicios distribuidos prematuros, manteniendo transacciones locales ACID eficientes.

---

## 6. Modelo C4

> 🔗 **Modelo C4 Completo (Nivel 1 Contexto, Nivel 2 Contenedores y Nivel 3 Componentes en Draw.io):** [Ver Diagramas C4 en Google Drive](https://drive.google.com/file/d/1rfxFvkIqRcNXxfIF_r7Iq6A61kQjzFl6/view)

### Nivel 1 – Contexto
El diagrama de contexto ilustra los usuarios que interactúan con OptiWay y los sistemas externos con los que se comunica:
- **Personas (Usuarios):**
  - **Administrador:** Gestiona productos, tiendas, centros de distribución y asignación de usuarios.
  - **Encargado de Tienda:** Consulta existencias de su local y registra ventas en mostrador.
  - **Encargado de CD:** Consulta existencias de bodega y registra ingresos de mercancía de proveedores.
  - **Planificador Logístico:** Supervisa inventarios consolidados para coordinar el abastecimiento.
- **Sistema Central:**
  - **OptiWay:** Plataforma integral para la gestión y planificación de la cadena de suministro.
- **Sistemas Externos:**
  - **Supabase Auth:** Servicio externo de autenticación encargado de la gestión de identidades y emisión de tokens JWT.
  - **Base de Datos PostgreSQL:** Almacenamiento estructurado en la nube para persistencia transaccional del sistema.


### Nivel 2 – Contenedores
El diagrama de contenedores detalla la topología de ejecución de alto nivel y los protocolos de comunicación entre aplicaciones:
- **Single Page Application (Frontend Web):** Aplicación cliente ejecutada en el navegador web del usuario, desarrollada con HTML5, CSS y JavaScript moderno modular, que consume la API REST mediante llamadas HTTPS asíncronas con cabeceras Bearer JWT.
- **OptiWay REST API (Backend Application):** Aplicación monolítica modular construida sobre **Java 21** y **Spring Boot 3.x**. Expone endpoints RESTful, valida identidades y permisos, ejecuta la lógica del dominio logístico y gestiona las transacciones.
- **Base de Datos Relacional (PostgreSQL):** Motor de base de datos relacional alojado en la nube que persiste esquemas de tiendas, CDs, productos, inventario unificado, ventas, ingresos de mercancía y auditoría de ediciones.
- **Supabase Auth API:** Servicio en la nube consumido por el backend a través de endpoints administrativos HTTPS (Admin API) para el aprovisionamiento y sincronización de cuentas de usuario.


### Nivel 3 – Componentes
El diagrama de componentes desglosa la estructura interna del contenedor **OptiWay REST API**, siguiendo rigurosamente los principios de la Arquitectura Hexagonal y la notación de interfaces provistas y requeridas (UML):
- **Adaptadores de Entrada (Driving / Inbound Adapters - `infrastructure.adapter.in.rest`):** Controladores Spring MVC (`TiendaController`, `CentroDistribucionController`, `ProductoController`, `InventarioController`, `UsuarioController`) que reciben peticiones HTTP, delegan en resolvedores como `AuthUserIdArgumentResolver`, validan payloads y transforman excepciones mediante `ApiExceptionHandler`.
- **Puertos de Entrada (Inbound Ports - `application.port.in`):** Interfaces formales de casos de uso (`RegistrarVentaUseCase`, `CrearTiendaUseCase`, `ObtenerInventarioUseCase`, etc.) y contratos de comandos (`*Command`) que delimitan las capacidades ofrecidas por el núcleo.
- **Servicios de Aplicación (Application Services - `application.service`):** Clases orquestadoras (`VentaService`, `TiendaService`, `InventarioService`, `ProductoService`, `UsuarioService`, `IngresoMercanciaService`) que implementan los casos de uso, gestionan los límites transaccionales (`@Transactional`) y coordinan llamadas a puertos de salida.
- **Modelo de Dominio (Domain Core - `domain.model`):** Entidades puras libres de dependencias de frameworks (`Inventario`, `Tienda`, `Producto`, `Venta`, `CentroDistribucion`, `Usuario`), que encapsulan reglas invariantes del negocio.
- **Puertos de Salida (Outbound Ports - `application.port.out`):** Interfaces que declaran las operaciones requeridas hacia el exterior (`InventarioRepositoryPort`, `VentaRepositoryPort`, `TiendaRepositoryPort`, `AuthorizationPort`).
- **Adaptadores de Salida (Driven / Outbound Adapters - `infrastructure.adapter.out`):** Implementaciones técnicas como `InventarioPersistenceAdapter` y `VentaPersistenceAdapter` que interactúan con `Spring Data JPA` y entidades JPA (`*JpaEntity`), además del adaptador de autorización `SupabaseAuthorizationAdapter`.


## 7. Diagrama de Componentes y de Despliegue


> 🔗 **Diagrama de Componentes y Despliegue (Draw.io):** [Ver en Google Drive](https://drive.google.com/drive/u/1/folders/1FA_bZSwWPEGeJ415NGEFkG6674hqIA2w)


## 8. Uso de Código Limpio

### Evidencias

#### 1. Nombres Significativos
El código utiliza identificadores autoexplicativos en español que reflejan con exactitud la intención del negocio, evitando abreviaturas crípticas o nombres genéricos:
- Clases de comandos y respuestas: `RegistrarVentaCommand`, `ObtenerInventarioCommand`, `InventarioResponse`, `StockInsuficienteException`.
- Métodos de dominio: `descontarStock(int cantidad)`, `calcularStockBajo()`, `tieneStockDisponible(int cantidad)`, `validarUbicacionExclusiva()`.

```java
// Ejemplo en Inventario.java: Regla de exclusividad autoexplicativa
public void validarUbicacionExclusiva() {
    boolean tieneTienda = (this.tiendaId != null);
    boolean tieneCd = (this.centroDistribucionId != null);

    if (tieneTienda && tieneCd) {
        throw new IllegalArgumentException(
                "Un registro de inventario no puede pertenecer a una tienda y a un centro de distribución al mismo tiempo.");
    }
    if (!tieneTienda && !tieneCd) {
        throw new IllegalArgumentException(
                "El registro de inventario debe estar asociado obligatoriamente a una tienda o a un centro de distribución.");
    }
}
```

#### 2. Métodos Pequeños y Enfocados
Los métodos en las capas de presentación y dominio son breves y realizan una sola tarea de forma concisa. En los controladores REST, cada método se limita a delegar en el caso de uso y transformar el resultado:

```java
// Ejemplo en TiendaController.java: Delegación concisa y limpia
@PostMapping("/{id}/ventas")
@ResponseStatus(HttpStatus.CREATED)
@Operation(summary = "Registrar venta", description = "Registra una transacción de venta descontando stock local.")
public VentaResponse registrarVenta(
        @AuthUserId UUID authUserId,
        @Parameter(description = "ID numérico (Long) de la tienda", example = "1")
        @PathVariable("id") Long tiendaId,
        @Valid @RequestBody RegistrarVentaRequest request) {
    return registrarVentaUseCase.registrarVenta(authUserId, request.toCommand(tiendaId));
}
```

#### 3. Eliminación de Duplicidad
- **Unificación de Inventarios:** Se eliminó la duplicidad de persistencia entre tiendas y centros de distribución al unificar la lógica en `Inventario`.
- **Inyección Centralizada de Identidad:** La anotación `@AuthUserId` resuelve el `UUID` del usuario autenticado en toda la API mediante `AuthUserIdArgumentResolver`, eliminando la extracción manual y repetitiva del token JWT en cada controlador.
- **Manejo Global de Excepciones:** `ApiExceptionHandler` captura excepciones comunes (`RecursoNoEncontradoException`, `StockInsuficienteException`, `MethodArgumentTypeMismatchException`), evitando bloques `try-catch` redundantes en los controladores.

```java
// Ejemplo en ApiExceptionHandler.java: Tratamiento uniforme de errores
@ExceptionHandler(StockInsuficienteException.class)
public ResponseEntity<ErrorResponse> handleStockInsuficiente(
        StockInsuficienteException ex, HttpServletRequest request) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(
            new ErrorResponse(HttpStatus.BAD_REQUEST.value(), ex.getMessage(), request.getRequestURI())
    );
}
```

#### 4. Refactorización
- **Records Inmutables con Validación Integrada:** Se sustituyeron los antiguos POJOs mutables por Java Records inmutables con validaciones declarativas y métodos de conversión de dominio:

```java
// Ejemplo en RegistrarVentaRequest.java: Record inmutable con factory method a comando
public record RegistrarVentaRequest(
        @NotNull(message = "El ID del producto es obligatorio")
        @Positive(message = "El ID del producto debe ser positivo")
        Long productoId,

        @NotNull(message = "La cantidad vendida es obligatoria")
        @Positive(message = "La cantidad vendida debe ser mayor a cero")
        Integer cantidad
) {
    public RegistrarVentaCommand toCommand(Long tiendaId) {
        return new RegistrarVentaCommand(tiendaId, productoId, cantidad, LocalDateTime.now());
    }
}
```
- **Rutas RESTful Jerárquicas:** Se migraron endpoints planos como `POST /api/ventas` y `POST /api/ingresos-mercancia` a recursos anidados (`POST /api/tiendas/{id}/ventas` y `POST /api/centros-distribucion/{id}/ingresos`), clarificando la semántica de la API.


## 9. Conclusiones del Sprint

- **Cumplimiento del Alcance del Sprint:** Se implementaron con éxito las 8 Historias de Usuario priorizadas para el ciclo: el ciclo de vida completo del catálogo de productos (`HU-04`, `HU-05`, `HU-06`), la desactivación controlada de usuarios (`HU-03`), el registro de ventas en tienda (`HU-11`), la consulta de existencias en centros de distribución (`HU-16`) y los mecanismos de blindaje de endpoints privados (`HUS-01`) y mitigación de fuerza bruta (`HUS-02`).
- **Madurez de la Arquitectura Hexagonal:** El backend logró un desacoplamiento estricto entre el dominio y las capas externas. La introducción de `Commands` y DTOs inmutables mediante Java Records y la eliminación de entidades de dominio en las respuestas REST garantizan la integridad de los contratos y la protección del modelo conceptual.
- **Seguridad Contextual Robusta (RBAC):** Se centralizó la validación de permisos en `AuthorizationPort` y `AuthorizedAction`, garantizando que cada usuario opere exclusivamente sobre la sede física (tienda o centro de distribución) que tiene asignada, blindando el sistema contra accesos no autorizados entre sedes.
- **Robustez y Mantenibilidad:** La estandarización de respuestas de error en español (`ApiExceptionHandler`), la optimización de consultas JPA evitando el problema N+1 y el desarrollo de suites de pruebas automáticas ejecutables sobre H2 consolidan una base de código estable, lista para incorporar en el Sprint 3 los algoritmos de recomendación de reposición y transferencia de mercancía.


## 10. Evidencias

- **Tablero de Historias de Usuario (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog - Boards](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Historial de Commits y Pull Requests:** [Commits en la rama principal](https://github.com/ema28pro/OptiWay-Backend/commits/main)
- **Diagrama de Procesos BPMN 2.0 Corregido:** [Tablero BPMN en Miro](https://miro.com/welcomeonboard/VjJRRFI3b2srYzNRQnJaVjhFdXFmSWhwdUx4dXNnQWZzQ29sZ1JvK0FscXZ0dzNQYzg2WnpnSWozSzBsUWhJTmQzeThPYjVIQ1Q0a3hNSUVNMHg3YXpmSW5NNVh1ZVMvOFJQc04xY0VpN1hiT2pXdHRReGwrNFFlZk9jRmEvUEdNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=749595330002)
- **Modelado de Arquitectura C4 (Nivel 1, 2 y 3 en Draw.io):** [DiagramasC4.drawio en Google Drive](https://drive.google.com/file/d/1rfxFvkIqRcNXxfIF_r7Iq6A61kQjzFl6/view)
- **Diagrama de Actividades — Venta en Tienda HU-11:** [Diagrama de Actividades en Google Drive](https://drive.google.com/file/d/1MEAXFc90tVppYVzXYQL9C9dsA6cj3sDf)
- **Diagrama de Componentes (UML):** [Ver en Google Drive (Carpeta Fábrica)](https://drive.google.com/drive/u/1/folders/1FA_bZSwWPEGeJ415NGEFkG6674hqIA2w)
- **Diagrama de Despliegue:** [Ver en Google Drive (Carpeta Fábrica)](https://drive.google.com/drive/u/1/folders/1FA_bZSwWPEGeJ415NGEFkG6674hqIA2w)
- **Carpeta de Entregables y Diagramas (Fábrica Escuela):** [Carpeta Fábrica en Google Drive](https://drive.google.com/drive/u/1/folders/1FA_bZSwWPEGeJ415NGEFkG6674hqIA2w)
- **Despliegues en Producción:**
  - **Frontend Web:** [Opti-Way | SupplyCore (Vercel)](https://opti-way-frontend.vercel.app/)
  - **Backend API REST:** [OptiWay Backend (Render)](https://optiway-backend.onrender.com/)
  - **Documentación Interactiva Swagger UI:** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Documentación Técnica y Trazabilidad del Repositorio:**
  - **Gestión de Deuda Técnica:** [docs/deudaTecnica.md](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/deudaTecnica.md)
  - **Registro de Cambios del Proyecto (Changelog):** [docs/CHANGELOG.md](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/CHANGELOG.md)
  - **Bitácora de Correcciones y Ajustes:** [docs/Fix´s/](https://github.com/ema28pro/OptiWay-Backend/tree/main/docs/Fix%C2%B4s)
- **Historias de Usuario Implementadas (8 HUs del Sprint 2):**
  - `HU-03`: Desactivar cuenta de usuario conservando historial de auditoría.
  - `HU-04`: Crear producto en catálogo maestro con código único.
  - `HU-05`: Editar producto (nombre, categoría, precio y unidad de medida).
  - `HU-06`: Desactivar o reactivar producto con verificación previa de existencias.
  - `HU-11`: Registrar venta en tienda con reducción automática de existencias.
  - `HU-16`: Consultar inventario exclusivo de centro de distribución con alertas de stock mínimo.
  - `HUS-01`: Restricción para endpoints privados (Autenticación JWT obligatoria y respuesta HTTP 401).
  - `HUS-02`: Protección contra ataques de fuerza bruta en inicio de sesión (Rate limiting y respuesta HTTP 429).
