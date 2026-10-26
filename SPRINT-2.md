## 1. Objetivo del Sprint
Implementar la administración integral del catálogo de productos mediante su creación, edición y activación/desactivación con validación de existencias (HU-04, HU-05, HU-06), la desactivación controlada de cuentas de usuario con preservación de historial (HU-03), el registro de ventas en tiendas con descuento atómico de inventario (HU-11) y la supervisión de existencias en centros de distribución con detección de stock mínimo (HU-16). En el ámbito arquitectónico y de seguridad, blindar el acceso a los endpoints privados (HUS-01) e incorporar mitigación contra ataques automatizados de autenticación (HUS-02), respaldados por la centralización de permisos RBAC, estandarización de contratos con Java Records inmutables y pruebas de integración sobre H2.


## 2. Entrega 1 Corregida

### 2.1 Ajustes Realizados
- **Subsanación documental del Sprint 1 (Modelo Verbal y Gherkin):** Se actualizó formalmente la página de la Entrega 1 ([wiki_sprint1.md](file:///c:/Users/Fixer/Desktop/Git%20Kraken/OptiWay-Backend/wiki_sprint1.md)), incorporando en el Modelo Verbal la matriz de problemas vs. soluciones propuestas, la secuencia general de actividades logísticas y la tabla de actores con información de entrada y salida. Adicionalmente, se reformularon los criterios de aceptación de las 10 Historias de Usuario bajo el estándar formal Gherkin (`Escenario: ... Dado que / Cuando / Entonces / Y`), agregando flujos alternativos, validaciones de error e identificación de interfaces.
- **Unificación del modelo de existencias físicas:** Se eliminó la duplicidad conceptual y de persistencia entre `InventarioTienda` e `InventarioCentroDistribucion`. Se consolidó una sola entidad y tabla de dominio `Inventario` sujeta a una regla de exclusividad de ubicación (`tiendaId` XOR `centroDistribucionId`), reduciendo dispersión lógica y facilitando la futura consolidación de stock multi-ubicación.
- **Eliminación de fuga de dominio en la capa web:** Se erradicó la exposición directa de entidades de dominio en las respuestas REST. Se diseñaron e implementaron DTOs de respuesta dedicados e inmutables (`ProductoResponse`, `TiendaResponse`, `InventarioResponse`, `VentaResponse`, `UsuarioResponse`, `CentroDistribucionResponse`) en `application.port.in.dto`.
- **Adopción de Records inmutables y Bean Validation:** Se migraron los POJOs mutables de entrada a `record` inmutables de Java (`CrearTiendaRequest`, `CrearCentroDistribucionRequest`, `CrearUsuarioRequest`, `RegistrarVentaRequest`, etc.) que incorporan validaciones declarativas (`@NotNull`, `@Positive`, `@NotBlank`) y transformaciones directas a comandos de aplicación (`toCommand()`).
- **Estandarización de endpoints RESTful anidados:** Se refactorizaron las rutas planas desconectadas (`/api/ventas` y `/api/ingresos-mercancia`) hacia endpoints jerárquicos centrados en los recursos padre: `POST /api/tiendas/{id}/ventas` y `POST /api/centros-distribucion/{id}/ingresos`, eliminando controladores redundantes de un solo método.
- **Centralización del control de acceso por sede física:** Se sustituyeron las validaciones ad-hoc de roles por el puerto `AuthorizationPort` y el catálogo `AuthorizedAction`, verificando que los encargados solo interactúen con su sede asignada y resolviendo la inyección contextual limpia del usuario mediante la anotación `@AuthUserId`.
- **Estandarización semántica de errores HTTP y optimización JPA:** Se implementó `ApiExceptionHandler` para mapear de forma centralizada excepciones de negocio y de formato (`404 Not Found` en lugar de `400` para recursos inexistentes, `400 Bad Request` en español ante tipos de parámetros incorrectos), y se corrigieron consultas derivadas en JPA (`findByEncargado_Id`, etc.) evitando fallos de runtime `UnknownPathException` y eliminando problemas de consulta N+1.

### 2.2 Justificación de Cambios
- **Alineación con la Arquitectura Hexagonal:** El dominio no debe depender de bibliotecas externas, esquemas de serialización JSON ni frameworks web. Al introducir DTOs de respuesta y comandos inmutables, el núcleo de negocio permanece aislado y fácilmente verificable mediante pruebas unitarias.
- **Integridad y consistencia de los datos:** Las operaciones de venta e ingreso ahora son atómicas y transaccionales (`@Transactional`), impidiendo quiebres de inventario o inconsistencias ante fallos concurrentes en el cálculo de existencias.
- **Seguridad defensiva y desacoplamiento de controladores:** Centralizar la autorización y extraer automáticamente el identificador de usuario (`UUID`) desde el token JWT evita duplicación de código en los controladores, reduce la superficie de error en validaciones de permisos y blinda las operaciones críticas entre sedes operativas.
- **Experiencia de integración predecible para el Frontend:** Una API REST jerárquica con contratos consistentes y respuestas de error unificadas (código HTTP, timestamp y mensaje descriptivo en español) agiliza el consumo desde las vistas web y herramientas de pruebas automatizadas.


## 3. Diagrama de Actividades

### 3.1 Proceso Analizado
**Proceso: Registro y Asentamiento Transaccional de Venta en Tienda (HU-11)**

El proceso modelado describe el ciclo de vida completo desde que un Encargado de Tienda o Administrador registra una transacción comercial en un punto de venta físico hasta el descuento automático de stock y su persistencia en la base de datos:

1. **Recepción de la Petición:** El cliente envía una petición HTTP `POST /api/tiendas/{id}/ventas` adjuntando el token JWT en el encabezado `Authorization` y el cuerpo JSON (`productoId`, `cantidad`).
2. **Validación de Formato e Identidad:** El resolvedor `@AuthUserId` extrae y valida el identificador del usuario autenticado; la capa de entrada valida la sintaxis y reglas de Bean Validation (`cantidad > 0`, IDs obligatorios).
3. **Verificación de Existencia de la Tienda:** El servicio consulta la tienda por su identificador. Si no existe, se lanza `RecursoNoEncontradoException` (HTTP 404).
4. **Comprobación de Autorización Contextual:** Se invoca `AuthorizationPort.requirePermisoTienda(...)`. Si el usuario no es Administrador ni el Encargado asignado a esa tienda específica, se detiene el flujo con `AccesoDenegadoException` (HTTP 403).
5. **Verificación de Producto en Catálogo:** Se comprueba la existencia del producto y su estado activo (`producto.getActivo() == true`). Si no existe se retorna 404; si está inactivo se rechaza con HTTP 400.
6. **Verificación de Existencia en Inventario:** Se busca el registro de inventario asociado a la tienda y producto. Si no está registrado en el inventario local, se responde con HTTP 404.
7. **Evaluación de Disponibilidad de Existencias:** Se consulta `inventario.tieneStockDisponible(cantidad)`. Si el stock actual es menor al solicitado, se lanza `StockInsuficienteException` (HTTP 400) y se cancela la transacción.
8. **Descuento de Stock y Persistencia:** El método de dominio `inventario.descontarStock(cantidad)` actualiza la cantidad en memoria y se persiste en `InventarioRepositoryPort`.
9. **Registro Histórico de la Venta:** Se instancia la entidad `Venta` con la fecha/hora actual del sistema y se guarda a través de `VentaRepositoryPort`.
10. **Respuesta Exitosa:** Se genera y retorna el `VentaResponse` con código HTTP 201 Created.

> 🔗 **Diagrama de Actividades (Visualización y archivo fuente en alta resolución):** [Ver Diagrama de Actividades en Google Drive](https://drive.google.com/file/d/1MEAXFc90tVppYVzXYQL9C9dsA6cj3sDf)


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

## 5. Modelo C4

### Nivel 1 – Contexto
El diagrama de contexto ilustra la posición de OptiWay dentro de su entorno operativo, los usuarios que interactúan con él y los sistemas externos integrados:
- **Actores del Sistema:**
  - **Administrador:** Configura el catálogo de productos, crea tiendas físicas y centros de distribución (CD), y gestiona cuentas de usuario asignando roles y sedes operativas.
  - **Encargado de Tienda:** Consulta en tiempo real las existencias de su tienda asignada y registra ventas directas con descuento automático de inventario.
  - **Encargado de CD:** Monitorea el inventario de la bodega central y asienta los ingresos de mercancía provenientes de proveedores o traslados.
  - **Planificador Logístico:** Supervisa métricas de inventario consolidado y zonas de abastecimiento para planificar el balance de existencias.
- **Sistema Central:**
  - **OptiWay Platform:** Plataforma tecnológica backend que procesa reglas logísticas, asegura aislamiento por sede y garantiza la consistencia transaccional.
- **Sistemas Externos:**
  - **Supabase Auth / GoTrue:** Proveedor de identidad externo encargado de la emisión, firma y verificación de tokens JWT y credenciales de usuario.
  - **PostgreSQL Database:** Base de datos relacional externa encargada del almacenamiento estructurado y transaccional de todas las entidades del negocio.

(Insertar diagrama.)

### Nivel 2 – Contenedores
El diagrama de contenedores detalla la topología de ejecución de alto nivel y los protocolos de comunicación entre aplicaciones:
- **Single Page Application (Frontend Web):** Aplicación cliente ejecutada en el navegador web del usuario, desarrollada con HTML5, CSS y JavaScript moderno modular, que consume la API REST mediante llamadas HTTPS asíncronas con cabeceras Bearer JWT.
- **OptiWay REST API (Backend Application):** Aplicación monolítica modular construida sobre **Java 21** y **Spring Boot 3.x**. Expone endpoints RESTful, valida identidades y permisos, ejecuta la lógica del dominio logístico y gestiona las transacciones.
- **Base de Datos Relacional (PostgreSQL):** Motor de base de datos relacional alojado en la nube que persiste esquemas de tiendas, CDs, productos, inventario unificado, ventas, ingresos de mercancía y auditoría de ediciones.
- **Supabase Auth API:** Servicio en la nube consumido por el backend a través de endpoints administrativos HTTPS (Admin API) para el aprovisionamiento y sincronización de cuentas de usuario.

(Insertar diagrama.)

### Nivel 3 – Componentes
El diagrama de componentes desglosa la estructura interna del contenedor **OptiWay REST API**, siguiendo rigurosamente los principios de la Arquitectura Hexagonal:
- **Adaptadores de Entrada (Driving / Inbound Adapters - `infrastructure.adapter.in.rest`):** Controladores Spring MVC (`TiendaController`, `CentroDistribucionController`, `ProductoController`, `InventarioController`, `UsuarioController`) que reciben peticiones HTTP, delegan en resolvedores como `AuthUserIdArgumentResolver`, validan payloads y transforman excepciones mediante `ApiExceptionHandler`.
- **Puertos de Entrada (Inbound Ports - `application.port.in`):** Interfaces formales de casos de uso (`RegistrarVentaUseCase`, `CrearTiendaUseCase`, `ObtenerInventarioUseCase`, etc.) y contratos de comandos (`*Command`) que delimitan las capacidades ofrecidas por el núcleo.
- **Servicios de Aplicación (Application Services - `application.service`):** Clases orquestadoras (`VentaService`, `TiendaService`, `InventarioService`, `ProductoService`, `UsuarioService`, `IngresoMercanciaService`) que implementan los casos de uso, gestionan los límites transaccionales (`@Transactional`) y coordinan llamadas a puertos de salida.
- **Modelo de Dominio (Domain Core - `domain.model`):** Entidades puras libres de dependencias de frameworks (`Inventario`, `Tienda`, `Producto`, `Venta`, `CentroDistribucion`, `Usuario`), que encapsulan reglas invariantes del negocio.
- **Puertos de Salida (Outbound Ports - `application.port.out`):** Interfaces que declaran las operaciones requeridas hacia el exterior (`InventarioRepositoryPort`, `VentaRepositoryPort`, `TiendaRepositoryPort`, `AuthorizationPort`).
- **Adaptadores de Salida (Driven / Outbound Adapters - `infrastructure.adapter.out`):** Implementaciones técnicas como `InventarioPersistenceAdapter` y `VentaPersistenceAdapter` que interactúan con `Spring Data JPA` y entidades JPA (`*JpaEntity`), además del adaptador de autorización `SupabaseAuthorizationAdapter`.

(Insertar diagrama.)


## 6. Diagrama de Clases con Patrón de Diseño

### Patrón Aplicado
(Nombre del patrón.)

### Justificación
(Argumentar su selección.)

(Insertar diagrama.)


## 7. Aplicación de GRASP

| Principio | Aplicación en el Proyecto |
|-----------|--------------------------|
| **Controller** | Los controladores REST (`TiendaController`, `CentroDistribucionController`, `InventarioController`, `ProductoController`, `UsuarioController`) actúan como puntos de entrada de primer contacto. No implementan lógica de negocio; su rol es capturar la solicitud HTTP, extraer y validar parámetros (`@Valid`, `@PathVariable`, `@AuthUserId`) y delegar la ejecución inmediatamente a los casos de uso correspondientes (`*UseCase`). |
| **Creator** | Los servicios de aplicación asumen la responsabilidad de crear instancias de entidades del dominio en función de los comandos inmutables recibidos. Por ejemplo, `VentaService` instancia y persiste la entidad `Venta` a partir de `RegistrarVentaCommand`, e `IngresoMercanciaService` crea instancias de `IngresoMercancia` tras validar la capacidad de la bodega. |
| **Information Expert** | La lógica y las reglas operativas residen en la clase que posee la información necesaria para ejecutarlas. La entidad `Inventario` posee los campos `cantidadActual` y `stockMinimo`, por lo que es la experta encargada de evaluar si hay existencias disponibles (`tieneStockDisponible`), ejecutar el descuento (`descontarStock`), incrementar existencias (`agregarStock`) y diagnosticar umbrales críticos (`calcularStockBajo`). |
| **Low Coupling** | El bajo acoplamiento se garantiza mediante la arquitectura hexagonal: el núcleo de dominio no tiene dependencias hacia bases de datos o frameworks. Los adaptadores de infraestructura dependen de abstracciones (`RepositoryPort`, `AuthorizationPort`). A su vez, los DTOs de entrada y salida desacoplan los esquemas de transferencia JSON de la estructura interna de los modelos de persistencia. |
| **High Cohesion** | Cada clase y paquete en el sistema concentra una única familia de responsabilidades altamente relacionadas. Por ejemplo, `InventarioService` maneja exclusivamente consultas y ajustes de stock; `VentaService` procesa transacciones de venta en tienda; y `AuthorizationPort` concentra las directivas de control de acceso RBAC. |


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

### 10.1 Gestión del Proyecto y Control de Versiones
- **Milestone del Sprint 2:** [Milestone 2 – Operación Transaccional e Inventario Unificado](https://github.com/ema28pro/OptiWay-Backend/milestones)
- **Historial de Commits y Pull Requests:** [Commits en la rama principal](https://github.com/ema28pro/OptiWay-Backend/commits/main)
- **Tablero de Historias de Usuario (Azure DevOps):** [FabricaEscuela-EBP06 Team Stories Backlog - Boards](https://dev.azure.com/FabricaEscuela-2026-2/FabricaEscuela-EBP06/_backlogs/backlog/FabricaEscuela-EBP06%20Team/Stories)
- **Despliegues en Producción (Cloud):**
  - **Frontend Web:** [Opti-Way | SupplyCore (Vercel)](https://opti-way-frontend.vercel.app/)
  - **Backend API REST:** [OptiWay Backend (Render)](https://optiway-backend.onrender.com/)
  - **Documentación Interactiva Swagger UI:** [https://optiway-backend.onrender.com/docs](https://optiway-backend.onrender.com/docs)
- **Issues Implementadas (8 Historias del Sprint 2):**
  - `HU-03`: Desactivar cuenta de usuario conservando historial de auditoría.
  - `HU-04`: Crear producto en catálogo maestro con código único.
  - `HU-05`: Editar producto (nombre, categoría, precio y unidad de medida).
  - `HU-06`: Desactivar o reactivar producto con verificación previa de existencias.
  - `HU-11`: Registrar venta en tienda con descuento automático de inventario.
  - `HU-16`: Consultar inventario exclusivo de centro de distribución con alertas de stock mínimo.
  - `HUS-01`: Restricción para endpoints privados (Autenticación JWT obligatoria y respuesta HTTP 401).
  - `HUS-02`: Protección contra ataques de fuerza bruta en inicio de sesión (Rate limiting y respuesta HTTP 429).

### 10.2 Documentación Técnica de Soporte en el Repositorio
- [Registro de Fixes y Refactorizaciones del Sprint (`docs/Fix´s/`)](https://github.com/ema28pro/OptiWay-Backend/tree/main/docs/Fix%C2%B4s): Bitácora técnica detallada de los 41 ajustes arquitectónicos aplicados durante el ciclo.
- [Changelog Consolidado (`docs/CHANGELOG.md`)](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/CHANGELOG.md): Registro cronológico de cambios por módulo.
- [Especificación OpenAPI y Documentación Swagger (`docs/Swagger_OpenAPI.md`)](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/Swagger_OpenAPI.md): Contratos de la API REST e interfaces de prueba.
- [Estructura y Persistencia en Base de Datos (`docs/How-Work-DB.md`)](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/How-Work-DB.md): Detalle del modelo relacional, claves foráneas y relaciones JPA.
- [Contratos de DTOs para Frontend (`docs/dto/`)](https://github.com/ema28pro/OptiWay-Backend/tree/main/docs/dto): Definiciones JSON y TypeScript para la integración del cliente web.
