# Operaciones, Infraestructura y Despliegue

Este documento detalla la estrategia para garantizar la alta disponibilidad, el rendimiento extremo y la flexibilidad de despliegue del sistema.

## 1. Resiliencia y Alta Disponibilidad (HA)

El sistema debe operar bajo la premisa de que "todo falla".

### Estrategias de Tolerancia a Fallos
- **Circuit Breaker Avanzado**: Implementación de estados (Closed, Open, Half-Open) para evitar el efecto cascada. Si un proveedor de cotizaciones falla, el sistema conmuta automáticamente a un proveedor secundario o a un modo de "último precio conocido" con aviso al usuario.
- **Retries con Exponential Backoff**: Para errores transitorios (HTTP 503, Timeouts), se implementan reintentos con espera creciente y *jitter* para evitar tormentas de peticiones.
- **Degradación Graciosa (Graceful Degradation)**: 
  - Si el módulo de trading cae, la funcionalidad de "consulta de saldos" y "transferencias P2P" debe seguir operativa.
  - Si la base de datos principal está en modo read-only, el usuario puede ver su portfolio pero no operar.
- **Redundancia Geográfica**: Despliegue en múltiples zonas de disponibilidad (AZ) con balanceo de carga global (GSLB).
- **Consistencia Eventual via Message Bus**: Operaciones que no requieren atomicidad inmediata (ej: actualización de notificaciones, reportes fiscales) se procesan asincrónicamente vía Kafka para no bloquear el flujo crítico.

## 2. Performance y Optimización

El sistema maneja dos perfiles de tráfico: Consultas masivas (Cotizaciones) y Transacciones críticas (Órdenes).

### Optimización de Latencia
- **L1/L2 Caching Strategy**:
  - **L1 (Local/In-Memory)**: Caché de muy corto tiempo (segundos) para cotizaciones más solicitadas en el nodo de aplicación.
  - **L2 (Redis)**: Caché distribuida para sesiones, estados de órdenes y precios de mercado.
- **WebSocket Streaming**: Evitar el polling. El servidor empuja los cambios de precio y estados de orden en tiempo real al cliente.
- **Asincronismo en el Path Crítico**: El flujo de colocación de órdenes se divide en:
  1. Validación síncrona (fondos, límites).
  2. Despacho asíncrono al provider via cola de alta prioridad.
  3. Notificación de ejecución via WebSocket.

### Optimización de Datos
- **TimescaleDB / InfluxDB**: Para el historial de precios y logs de transacciones, evitando que la tabla de PostgreSQL crezca indefinidamente y degrade el rendimiento.
- **Read Replicas**: Separación de tráfico de lectura (consultas de portfolio, historial) y escritura (órdenes, depósitos).
- **Connection Pooling**: Uso de PgBouncer para gestionar miles de conexiones concurrentes a la DB.

## 3. Estrategia de Despliegue: Cloud vs On-Premise

El sistema se diseña bajo la filosofía de **Cloud-Agnostic**, permitiendo la ejecución en AWS, Azure, GCP o infraestructura propia (On-Premise) sin cambios en el código.

### Abstracción via Contenedores y Orquestación
- **Docker + Kubernetes (K8s)**: Toda la aplicación se empaqueta en contenedores. El despliegue se gestiona via Helm Charts.
- **Infrastructure as Code (IaC)**: Uso de Terraform para definir la infraestructura, permitiendo recrear el entorno completo en cualquier nube o servidor local.
- **Abstracción de Servicios**:
  - Storage: Interface `FileStorage` $\rightarrow$ Implementaciones S3 (Cloud) o MinIO (On-Prem).
  - Database: PostgreSQL estándar (RDS en cloud / Docker en on-prem).
  - Messaging: Kafka o RabbitMQ (MSK en cloud / Self-hosted en on-prem).

### Comparativa de Modelos

| Característica | Cloud (PaaS/IaaS) | On-Premise (Bare Metal/VM) |
|----------------|-------------------|-----------------------------|
| **Escalabilidad** | Elástica y automática | Manual / Basada en capacidad instalada |
| **Control** | Compartido (Shared Responsibility) | Total sobre el hardware y red |
| **Costo** | OpEx (Pago por uso) | CapEx (Inversión inicial alta) |
| **Latencia** | Depende de la región | Mínima si el proveedor está en el mismo DC |
| **Seguridad** | Certificaciones Cloud (SOC2, PCI) | Control físico total, auditoría interna |

## 4. Seguridad de Operaciones (SecOps)

Más allá de la seguridad del código, se implementan controles sobre la operación del sistema.

### Control de Acceso Administrativo
- **Zero Trust Architecture**: Ningún usuario interno tiene acceso por defecto a la base de datos o servidores.
- **Privileged Access Management (PAM)**: Acceso temporal y justificado (Just-in-Time access) a entornos de producción.
- **Principio de los "Cuatro Ojos" (Dual Control)**: Operaciones críticas requieren aprobación de dos administradores diferentes:
  - Cambio de provider activo en producción.
  - Ajustes manuales de saldos de cuentas.
  - Rotación de keys maestras de custodia.

### Gestión de Secretos
- **HashiCorp Vault / AWS Secrets Manager**: Ninguna API Key o Password reside en archivos de configuración o variables de entorno planas. Se inyectan en tiempo de ejecución.
- **Rotación Automática**: Rotación programada de credenciales de base de datos y API keys de proveedores.

### Auditoría Operacional
- **Immutable Audit Log**: Cada comando ejecutado por un admin en el panel de control se registra en un log inmutable con timestamp, usuario, IP y cambio realizado (antes/después).
- **Monitoreo de Anomalías**: Alertas automáticas si un administrador accede a datos de usuarios fuera de un ticket de soporte abierto.
