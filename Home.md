# Documentación del Proyecto

## Información Básica

**Nombre del Proyecto:**  
OptiWay — Sistema de Optimización de Cadena de Suministro tipo Zara (Caso 7)

**Equipo:**  
- Cristian Andrés Arenas Villada - Backend Developer  
- Daniel Duque Jiménez - Backend Developer  
- Emanuel López Franco - Backend Developer  
- Mateo Alejandro Ramírez Orozco - Backend Developer  
- Mariana Tobón Torres - Backend Developer  

**Docente:**  
Grissa Vianney Maturana González

**Versión actual:**  
v0.1 – Sprint 1

---

## Descripción General

OptiWay es una plataforma tecnológica orientada a la gestión y optimización ágil de la cadena de suministro en el sector retail de moda y distribución rápida. El sistema resuelve la falta de visibilidad operativa sobre inventarios, ventas y procesos de abastecimiento que habitualmente produce desbalances críticos en el mercado (exceso de stock ocioso en determinadas sucursales y desabastecimiento o pérdida de ventas en otras). Proporciona a administradores, planificadores logísticos y encargados de tiendas y centros de distribución una solución centralizada basada en datos para supervisar existencias en tiempo real, registrar ingresos de mercancía y coordinar una red de reposición ágil y sincronizada.

---

## Objetivo General

Desarrollar e implementar una plataforma tecnológica escalable y desacoplada que permita gestionar de forma centralizada la información operativa clave de la cadena de suministro (productos, tiendas, centros de distribución, inventarios e ingresos de mercancía), facilitando la toma de decisiones basada en datos para reducir inventarios ociosos y maximizar la disponibilidad de productos en los puntos de venta.

---

## Alcance del Proyecto

### Dentro del Alcance
- **Gestión de Entidades Logísticas:** Registro y administración de catálogo de productos, tiendas comerciales y centros de distribución (CD) con delimitación de zonas de cobertura abastecidas.
- **Control de Acceso y Seguridad (RBAC):** Gestión centralizada de usuarios con roles específicos (`ADMINISTRADOR`, `ENCARGADO_TIENDA`, `ENCARGADO_CD`, `PLANIFICADOR`) respaldados por autenticación segura mediante tokens JWT (Supabase Auth).
- **Control y Trazabilidad de Inventarios:** Registro de existencias con regla de exclusividad de ubicación (tienda o CD), detección de umbrales de stock mínimo/bajo y trazabilidad histórica de ingresos de mercancía.
- **Ventas y Reposición (Sprints 2 y 3):** Captura de ventas en tienda, cálculo de patrones de demanda por ubicación, recomendaciones de reabastecimiento y ciclo de vida de órdenes de reposición.
- **Reportes Analíticos:** Generación y exportación de reportes de rotación de productos por tienda y niveles de inventario consolidado multi-ubicación.

### Fuera del Alcance (Exclusiones)
- Procesamiento de pagos o transacciones monetarias (el sistema registra la venta a nivel de inventario, no procesa dinero).
- Tienda virtual (e-commerce) para clientes finales; el sistema es de uso estrictamente interno y operativo.
- Gestión o seguimiento en tiempo real de transportistas y vehículos de reparto.

---

## Enlace al Repositorio

[Repositorio GitHub](https://github.com/ema28pro/OptiWay-Backend)

---

## Estado del Proyecto

- **Sprint actual:** Sprint 1
- **Milestone asociado:** Milestone 1 – Fundamentos de Distribución, Inventarios y Autenticación
- **Porcentaje de avance:** 24% (7 de 29 historias totales del backlog implementadas)