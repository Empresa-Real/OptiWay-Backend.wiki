## 1. Objetivo del Sprint
Construir y desplegar el núcleo arquitectónico, administrativo y de seguridad de la plataforma OptiWay, permitiendo la autenticación de usuarios basada en roles (RBAC), el registro de tiendas comerciales y centros de distribución con sus zonas de cobertura, la catalogación de productos y el registro transaccional de ingresos de mercancía a centros de distribución con actualización automática de inventarios.

## 2. Modelo Verbal

### 2.1 Descripción del Problema y Solución Propuesta

Problema: Las empresas del sector retail sufren de sobrecostos por sobrestock en ciertas sedes y quiebres de inventario en otras, debido a la falta de visibilidad integral y control sobre los niveles de stock y ubicaciones.
Solución Propuesta: Implementar un registro centralizado (Catálogo Maestro) con actualización de inventarios en tiempo real (descuentos por ventas e incrementos por ingresos), garantizando trazabilidad y consistencia.

Problema: Falta de control de acceso y asignaciones poco claras de responsables operativos por sede.

Solución Propuesta: Implementar una arquitectura de seguridad basada en roles (RBAC) mediante JWT, donde cada usuario tiene acceso exclusivo y restringido únicamente a las ubicaciones operativas (Tiendas o CDs) que le han sido asignadas.

### 2.2 Objetivo del Sistema

Proporcionar una solución digital integral que centralice el catálogo maestro de productos, la infraestructura de distribución (CDs y tiendas) y los movimientos de recepción de mercancía, garantizando la consistencia de inventario por ubicación física y sentando las bases operativas para la reposición inteligente orientada a la demanda.

### 2.3 Alcance del Sprint 1

- **HU-01:** Creación de cuentas de usuario e invitación con asignación de roles de seguridad.
- **HU-02:** Asignación y reasignación de encargados a tiendas y centros de distribución con validación estricta de rol.
- **HU-04:** Registro de productos en el catálogo maestro (nombre, categoría, identificador).
- **HU-07:** Registro de tiendas comerciales con autogeneración de identificador único (`TND-XXXXXXXX`).
- **HU-09:** Registro de centros de distribución (`CD-XXXXXXXX`) y asignación de zona de cobertura (tiendas abastecidas).
- **HU-11:** Registro de ventas en tiendas para descuento automático de stock.
- **HU-12:** Consulta y filtrado avanzado de inventario en tienda desde la interfaz de usuario.
- **HU-16:** Consulta de inventario exclusivo del centro de distribución con detección visual de stock mínimo.
- **HU-18:** Registro de ingreso de mercancía al CD con incremento automático de inventario y registro del usuario responsable.
- **HU-29:** Autenticación e inicio de sesión según rol asignado mediante JWT y verificación de permisos locales.

### 2.4 Actores del Sistema (Nuevo)

A continuación, se definen los actores involucrados, sus acciones principales y los flujos de información (entradas y salidas):

Administrador:

Acciones: Crear cuentas de usuario, asignar roles, gestionar el catálogo de productos, y registrar la infraestructura física (Tiendas y Centros de Distribución).

Entradas: Datos personales de usuarios, información técnica de productos, direcciones y capacidades de ubicaciones logísticas.

Salidas: Cuentas de usuario activas, correos de invitación, catálogo actualizado, identificadores únicos de sedes (TND-XXXX, CD-XXXX).

Encargado de Tienda:

Acciones: Registrar ventas al consumidor final y consultar la disponibilidad de inventario de su local asignado.

Entradas: Identificador de producto a vender, cantidad solicitada, filtros de búsqueda de inventario.

Salidas: Confirmación de registro de venta, descuento automático de stock local, alertas visuales de stock por debajo del mínimo.

Encargado de Centro de Distribución (CD):

Acciones: Registrar el ingreso físico de nueva mercancía y consultar el inventario global de su CD.

Entradas: Datos de lote entrante (producto, cantidad, proveedor/origen), filtros de búsqueda de inventario.

Salidas: Confirmación de recepción, incremento automático del inventario del CD, registro de trazabilidad (usuario y fecha de ingreso).
---

## 3. Story Mapping

### 3.1 Actividades del Usuario

| Actividad | Descripción |
|-----------|-------------|
| **Autenticación y Seguridad** | Acceso al sistema mediante credenciales válidas y redirección a funcionalidades exclusivas según el rol del usuario. |
| **Gestión de Cuentas y Accesos** | Creación de usuarios con roles definidos y asignación de ubicaciones operativas (tiendas o CDs) bajo su responsabilidad. |
| **Administración del Catálogo** | Alta y mantenimiento de productos con identificador, nombre, categoría, precio y unidad de medida. |
| **Gestión de Infraestructura Logística** | Registro de tiendas comerciales y centros de distribución con sus respectivas zonas de cobertura y abastecimiento. |
| **Control de Existencias en Puntos de Red** | Consulta y monitoreo de niveles de stock tanto en tiendas como en centros de distribución con alertas de mínimos. |
| **Recepción de Mercancía en CD** | Registro transaccional del ingreso de lotes de productos en centros de distribución con incremento de inventario. |
| **Operación Comercial en Tienda** | Registro de ventas en mostrador con descuento automático inmediato sobre las existencias de la tienda. |

### 3.2 Historias Asociadas

| HU | Título | Épica | Feature | Rol | Prioridad |
|:---:|--------|-------|---------|:---:|:---------:|
| **HU-01** | Crear cuenta de usuario y asignar rol | 1. Usuarios y accesos | Gestión de cuentas de usuario | Administrador | Must / 1 |
| **HU-02** | Asignar (o reasignar) tienda o CD a un usuario | 1. Usuarios y accesos | Gestión de ubicaciones asignadas | Administrador | Must / 1 |
| **HU-04** | Crear producto | 2. Catálogo de productos | Gestión de productos | Administrador | Must / 1 |
| **HU-07** | Crear tienda | 3. Gestión de tiendas | Gestión de tiendas | Administrador | Must / 1 |
| **HU-09** | Crear centro de distribución | 4. Gestión de CDs | Gestión de centros de distribución | Administrador | Must / 1 |
| **HU-11** | Registrar venta | 5. Ventas | Registro de ventas | Encargado de tienda | Must / 1 |
| **HU-12** | Consultar inventario de mi tienda | 6. Inventario en tienda | Consulta y ajuste de inventario en tienda | Encargado de tienda | Must / 1 |
| **HU-16** | Consultar inventario de mi centro de distribución | 7. Inventario en CD | Consulta y ajuste de inventario en CD | Encargado de CD | Must / 1 |
| **HU-18** | Registrar ingreso de mercancía al centro de distribución | 7. Inventario en CD | Ingreso de mercancía al CD | Encargado de CD | Must / 1 |
| **HU-29** | Iniciar sesión según rol asignado | 12. Autenticación y seguridad | Autenticación y roles | Todos los roles | Must / 1 |

### 3.3 Tablero de Story Mapping

Enlace al Tablero Interactivo: https://miro.com/welcomeonboard/UmFlc2tCMW9wUy94bnJDSzJUQ2tITUMzdUFYVVgyUWxwVXoybmNXRU1FbWxrZEtlVE1LZFBZNlQza1JBUU9FKzVWT2ZtbDMxZmtIaGg3RC8rZ1gxU0RmSW5NNVh1ZVMvOFJQc04xY0VpN1dKeFliRnJyZk1mZ0R6LzIzZThyQ1VNakdSWkpBejJWRjJhRnhhb1UwcS9BPT0hdjE=?share_link_id=552866472788

![story-mapping.svg](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/story-mapping.svg)



---

## 4. Historias de Usuario

### HU-01 — Crear cuenta de usuario y asignar rol
**Como** Administrador del sistema  
**Quiero** crear una cuenta de usuario asignándole uno de los roles del sistema  
**Para que** cada persona del equipo acceda solo a las funciones que le corresponden.  

#### Criterios de Aceptación
- Dado que ingreso nombre, correo y un rol válido, cuando guardo, entonces el sistema crea el usuario y queda disponible para iniciar sesión con los permisos de ese rol.
- El sistema no permite crear un usuario con un correo ya registrado; muestra error y no lo guarda.
- Al crearse el usuario, el sistema envía la información de acceso al correo registrado.

---

### HU-02 — Asignar (o reasignar) tienda o centro de distribución a un usuario
**Como** Administrador del sistema  
**Quiero** asignar una tienda o un centro de distribución a un usuario con rol de Encargado, y poder reasignarlo más adelante a otra ubicación  
**Para que** esa persona siempre opere solo sobre la ubicación que le corresponde.  

#### Criterios de Aceptación
- Puedo asignar una tienda a un usuario con rol Encargado de tienda; el sistema no permite asignarle un CD (ni viceversa), y muestra error si se intenta.
- Un usuario puede quedar asignado a más de una ubicación; al iniciar sesión ve automáticamente todas las asignadas, sin tener que seleccionarlas.
- Al reasignar a un usuario a otra ubicación, el sistema revoca de inmediato el acceso a la anterior y conserva su historial de acciones asociado a su nombre.

---

### HU-04 — Crear producto
**Como** Administrador del sistema  
**Quiero** registrar un producto con identificador, nombre, categoría, precio y unidad de medida  
**Para que** contar con un catálogo de referencia completo que se use en ventas, inventario y reportes.  

#### Criterios de Aceptación
- Dado que indico identificador, nombre y categoría (obligatorios), junto con precio y unidad de medida, cuando guardo, entonces el producto queda creado con estado "activo" y disponible en el catálogo.
- El sistema no permite crear un producto con un identificador ya existente; muestra error y no lo crea.
- Un usuario con rol distinto a Administrador no puede crear productos; el sistema bloquea la acción y muestra mensaje de permisos insuficientes.
- **Requisito no funcional (seguridad):** Solo el Administrador del sistema puede crear o editar productos.

---

### HU-07 — Crear tienda
**Como** Administrador del sistema  
**Quiero** registrar una tienda con nombre, dirección y ciudad  
**Para poder** asociarle usuarios, ventas e inventario.  

#### Criterios de Aceptación
- Dado que ingreso nombre, dirección y ciudad válidos, cuando guardo, entonces el sistema crea la tienda con un código único y estado "activa".
- La dirección y la ciudad son obligatorias; si faltan, el sistema muestra error y no crea la tienda.

---

### HU-09 — Crear centro de distribución
**Como** Administrador del sistema  
**Quiero** registrar un centro de distribución con nombre, dirección, capacidad y las tiendas que puede abastecer (su zona de cobertura)  
**Para poder** asignarle despachos hacia esas tiendas.  

#### Criterios de Aceptación
- Dado que ingreso nombre, dirección y capacidad válidos, cuando guardo, entonces el sistema crea el CD con código único, disponible como origen de reposición.
- La dirección es obligatoria; si falta, el sistema muestra error y no crea el CD.
- Puedo asignarle al CD las tiendas que abastece (zona de cobertura); el sistema las considera al generar recomendaciones de reposición.

---

### HU-11 — Registrar venta
**Como** Encargado de tienda  
**Quiero** registrar una venta indicando el producto, la cantidad y la fecha y hora  
**Para** mantener un historial que actualice el inventario y alimente el análisis de demanda.  

#### Criterios de Aceptación
- Dado que el producto tiene stock disponible, cuando registro la venta, entonces el sistema la guarda en el historial y descuenta la cantidad del inventario de mi tienda.
- El sistema no permite registrar una venta por una cantidad mayor al stock disponible; muestra error y no la registra.
- El inventario se actualiza de inmediato tras registrar la venta.

---

### HU-12 — Consultar inventario de mi tienda
**Como** Encargado de tienda  
**Quiero** consultar el nivel de inventario actual de los productos de mi tienda  
**Para** identificar stock bajo o excedente y anticipar necesidades de reposición.  

#### Criterios de Aceptación
- El sistema resalta visualmente los productos por debajo del mínimo definido.
- Puedo buscar/filtrar productos por nombre, categoría o identificador.
- No puedo ver el inventario de tiendas distintas a la(s) mía(s) asignada(s); el sistema bloquea el acceso y muestra mensaje de permisos.

---

### HU-16 — Consultar inventario de mi centro de distribución
**Como** Encargado de centro de distribución  
**Quiero** consultar el nivel de inventario actual de mi centro  
**Para** saber qué tengo disponible para despachar.  

#### Criterios de Aceptación
- El sistema resalta visualmente los productos por debajo del mínimo definido.
- No puedo ver el inventario de otro CD distinto al mío; el sistema bloquea el acceso y muestra mensaje de permisos.

---

### HU-18 — Registrar ingreso de mercancía al centro de distribución
**Como** Encargado de centro de distribución  
**Quiero** registrar el ingreso de mercancía nueva, proveniente de proveedores o de otros centros de distribución  
**Para** mantener actualizado el inventario disponible para despachar hacia las tiendas.  

#### Criterios de Aceptación
- Al registrar un ingreso indicando producto, cantidad y origen, el sistema suma la cantidad al inventario del CD y deja constancia con fecha y usuario responsable.
- El sistema no permite registrar una cantidad en cero o negativa; muestra error y no lo registra.

---

### HU-29 — Iniciar sesión según rol asignado
**Como** Usuario del sistema, sin importar mi rol  
**Quiero** iniciar sesión con mi correo y contraseña  
**Para** acceder únicamente a las funciones y ubicaciones que corresponden a mi rol.  

#### Criterios de Aceptación
- Al iniciar sesión con credenciales válidas, el sistema me redirige al panel correspondiente a mi rol (Administrador, Encargado de tienda, Encargado de CD o Planificador).
- Un usuario con rol Encargado (tienda o CD) no puede ver información de ubicaciones que no tiene asignadas.

---

## 5. Mockups

### 5.1 Descripción de Interfaces

| Pantalla | Mockup | Descripción | Historias Asociadas |
|----------|:------:|-------------|:-------------------:|
| **Inicio de Sesión** | ![loggin.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/loggin.png) | Pantalla de autenticación y control de acceso seguro para usuarios corporativos según su rol (`ADMINISTRADOR`, `ENCARGADO_TIENDA`, `ENCARGADO_CD`, `PLANIFICADOR`). | HU-29 |
| **Panel Admin: Gestión de Usuarios** | ![panel_admin_usuarios.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/panel_admin_usuarios.png) | Vista administrativa para invitar/crear cuentas de usuario, asignar roles del sistema y vincular ubicaciones operativas asignadas. | HU-01, HU-02 |
| **Panel Admin: Catálogo de Productos** | ![panel_admin_productos.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/panel_admin_productos.png) | Interfaz para gestionar el catálogo maestro de artículos, registrando identificador, nombre, categoría y detalles. | HU-04 |
| **Panel Admin: Gestión de Tiendas** | ![panel_admin_tiendas.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/panel_admin_tiendas.png) | Módulo administrativo para gestionar y crear Tiendas. | HU-07, HU-02 |
| **Panel Admin: Centros de Distribución** | ![panel_admin_centros_distribucion.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/panel_admin_centros_distribucion.png) | Módulo de configuración y gestion de centros de distribución. | HU-09 |
| **Consulta de Inventario en Tienda** | ![inventario_tienda.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/inventario_tienda.png) | Vista exclusiva del Encargado de Tienda para consultar existencias locales, buscar por categoría/producto y monitorear alertas de stock mínimo. | HU-12 |
| **Registro de Venta en Tienda** | ![registrar_venta_tienda.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/registrar_venta_tienda.png) | Interfaz operativa de punto de venta donde el Encargado registra salidas de productos con descuento automático inmediato sobre el inventario. | HU-11 |
| **Consulta de Inventario en CD** | ![inventario_centro_distribucion.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/inventario_centro_distribucion.png) | Panel para que el Encargado de CD supervise el stock disponible para despacho hacia las tiendas asignadas a su cobertura. | HU-16 |
| **Registro de Ingreso de Mercancía al CD** | ![registrar_ingreso_centro_distribucion.png](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/registrar_ingreso_centro_distribucion.png) | Formulario de recepción física de lotes entrantes de mercancía al CD, registrando producto, cantidad, origen y fecha de asiento. | HU-18 |

---

## 6. Modelo de Dominio

### 6.1 Descripción Conceptual

El modelo de dominio representa de manera sencilla la estructura y operación de la red de distribución:

- **Usuario y Rol:** Define a los colaboradores del sistema (`ADMINISTRADOR`, `ENCARGADO_TIENDA`, `ENCARGADO_CD`, `PLANIFICADOR`), determinando las acciones y pantallas a las que tienen acceso.
- **Tienda:** Punto de venta comercial que atiende al público final y mantiene stock local para sus ventas.
- **Centro de Distribución (CD):** Bodega logística principal encargada de almacenar grandes volúmenes y abastecer a las tiendas que forman parte de su zona de cobertura.
- **Producto:** Bien comercializable registrado en el catálogo maestro (con nombre, categoría, identificador).
- **Inventario:** Representa las existencias físicas de un producto en una ubicación concreta, controlando la cantidad actual y el umbral de stock mínimo.
- **Ingreso de Mercancía:** Registra la entrada de nuevos lotes de productos a un centro de distribución desde proveedores externos, incrementando automáticamente el stock disponible.

![Modelos de Dominio](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/modelo_dominio.png)

---

## 7. Diagrama de Clases (Inicial)

### 7.1 Justificación del Diseño

Para el diseño de clases del sistema se adoptaron las siguientes decisiones arquitectónicas y de modelado:

- **Unificación de Inventarios en una sola entidad:**  
  En lugar de crear estructuras separadas y redundantes para tiendas y centros de distribución (`InventarioTienda` e `InventarioCD`), se optó por unificar el control de existencias en una única clase y tabla `Inventario`. Cada registro se asocia de forma excluyente a una tienda o a un centro de distribución (regla de exclusividad de ubicación), lo cual simplifica las consultas, evita duplicidad de código en los servicios y facilita la futura consolidación de stock multi-ubicación para los algoritmos de reposición.
- **Separación entre Dominio y Persistencia:**  
  Las clases de negocio del dominio (`Usuario`, `Tienda`, `Inventario`, etc.) son independientes de los frameworks y de la base de datos, mientras que las entidades JPA gestionan únicamente la persistencia técnica relacional.
- **Encapsulación de Lógica en Servicios de Aplicación:**  
  Toda la orquestación, validación de reglas de negocio y control de permisos por rol reside en los servicios de aplicación (`UsuarioService`, `TiendaService`, `InventarioService`, `IngresoMercanciaService`), manteniendo los controladores REST ligeros y desacoplados.

![Diagrama de Clases](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/diagrama_clases.png)

---

## 8. BPMN

### 8.1 Proceso Modelado

![BPMN](https://raw.githubusercontent.com/ema28pro/OptiWay-Backend/main/img/bpnm.png)

El flujo del **Sprint 1** modelado en el diagrama BPMN 2.0 se divide por módulos y carriles de responsabilidad (roles operativos):

#### 1. Proceso de Autenticación y Control de Acceso (HU-29)
Cualquier usuario debe pasar por esta validación inicial antes de ejecutar acciones en la plataforma:
- **Iniciar sesión:** El usuario ingresa sus credenciales de acceso (correo y contraseña).
- **¿Credenciales válidas?:**
  - **No:** El sistema despliega una alerta de error de acceso y redirige nuevamente al inicio de sesión.
  - **Sí:** El sistema identifica el rol y permisos asignados al usuario y le concede el acceso al panel correspondiente.

#### 2. Proceso de Configuración Inicial y Catálogo (Administrador)
El Administrador prepara la estructura base del sistema (Épicas 1 a 4):
- **Inicio de administración:** Detonante del flujo.
- **HU-01 (Crear cuenta y asignar rol):** Crea los usuarios del equipo y les otorga su perfil técnico.
- **HU-02 (Asignar/reasignar tienda o CD):** Asocia el usuario a su ubicación correspondiente.
- **HU-04 (Crear producto):** Registra los productos con sus atributos básicos en el catálogo.
- **HU-07 (Crear tienda):** Registra las tiendas físicas en la red.
- **HU-09 (Crear centro de distribución):** Registra los centros de distribución (CD) y configura su zona de cobertura.
- **Salida de datos:** Se genera la entidad consolidada del catálogo básico en la base de datos.

#### 3. Proceso Operativo en Tienda (Encargado de Tienda)
Gestiona la venta en punto físico y la consulta de disponibilidad (Épicas 5 y 6):

##### Flujo A: Registro de Ventas (HU-11)
- **Inicio de operación en tienda:** Detonante del flujo comercial.
- **HU-11 (Registrar venta):** Ingresa la transacción del producto y la cantidad vendida.
- **¿Stock suficiente?:**
  - **No:** El sistema despliega la alerta *"Stock insuficiente"*, rechaza la transacción y el proceso termina (Venta no registrada).
  - **Sí:** Actualiza el inventario restando la cantidad vendida y registra la transacción en la base de datos centralizada.

##### Flujo B: Consulta de Inventario (HU-12)
- **Inicio de consulta:** Activado una vez autenticado el rol de Encargado de Tienda.
- **HU-12 (Consultar inventario):** Permite verificar la disponibilidad de productos exclusivamente en la tienda asignada.

#### 4. Proceso Operativo en Centro de Distribución (Encargado de CD)
Gestiona el ingreso y consulta del stock en las bodegas principales (Épica 7):
- **Inicio de operación en CD:** Detonante del flujo operativo.
- **HU-16 (Consultar inventario del CD):** Muestra las existencias del centro de distribución asignado.
- **HU-18 (Registrar ingreso de mercancía):** Registra la llegada de nuevos productos desde proveedores o de otros centros, sumando las cantidades al stock del CD en la base de datos.

#### 5. Servicios de Soporte Automático (Sistema)
Ejecuta las operaciones en segundo plano sin intervención manual directa:
- **Base de Datos Centralizada:** Almacena la información de usuarios, catálogo, ubicaciones e inventarios.
- **Validar datos y permisos:** Verifica la validez de los datos ingresados y las restricciones por rol.
- **Actualizar inventario y registrar movimientos:** Aplica en tiempo real los aumentos por ingresos (HU-18) o disminuciones por ventas (HU-11) en la base de datos.

---

## 9. Conclusiones del Sprint
- **Consolidación de las bases estructurales y de seguridad:** Se completó con éxito la infraestructura base de la plataforma, garantizando la autenticación segura, la administración de usuarios con control de acceso según roles y la asignación de encargados a sus respectivas ubicaciones operativas.
- **Parametrización del catálogo y de la red logística:** Quedó configurado el catálogo maestro de productos y se culminó el registro de las entidades operativas (tiendas comerciales y centros de distribución con sus zonas de cobertura), permitiendo además la recepción y registro transaccional de ingresos de mercancía a las bodegas.
- **Cumplimiento y alcance del ciclo:** El objetivo del sprint se alcanzó de manera parcial (70% de avance), logrando toda la estructura jerárquica y administrativa, pero postergando para el siguiente ciclo componentes de alta prioridad operativa como la consulta interactiva de inventarios y el registro de ventas en tienda.
- **Impacto operativo:** Si bien la plataforma cuenta con sus cimientos firmes y el catálogo maestro listo, la ausencia temporal del registro de ventas y la visualización de stock limita la operación del día a día por parte de los encargados en los puntos físicos.
- **Próximos pasos prioritarios:** La prioridad inmediata del equipo al iniciar el siguiente ciclo será desbloquear el flujo de ventas y la consulta de existencias en tiendas y centros de distribución, ya que constituyen los habilitadores esenciales para que los futuros algoritmos de recomendación de reposición puedan operar sobre datos reales.

## 10. Evidencias

- [Arquitectura Hexagonal y Puertos & Adaptadores](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/Hexagonal-Arquitecture.md): Detalle técnico del desacoplamiento en capas, flujo de datos y puertos de entrada/salida.
- [Estructura y Funcionamiento de la Base de Datos](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/How-Work-DB.md): Explicación del modelo relacional en PostgreSQL/Supabase, claves primarias numéricas y validación de tokens JWT.
- [Historial de Versiones y Cambios (Changelog)](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/CHANGELOG.md): Registro cronológico de implementaciones, mejoras y correcciones realizadas en el Sprint 1.
- [Registro de Tareas Pendientes y Deuda Técnica](https://github.com/ema28pro/OptiWay-Backend/blob/main/docs/pendientes.md): Control de requerimientos a desbloquear al inicio del Sprint 2.
- [Historial de Commits del Sprint 1](https://github.com/ema28pro/OptiWay-Backend/commits/main): Registro de confirmaciones de código y entregables en la rama principal.
- [Repositorio Central en GitHub](https://github.com/ema28pro/OptiWay-Backend): Código fuente completo del backend.