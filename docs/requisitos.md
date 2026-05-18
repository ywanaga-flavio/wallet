# Requisitos

## Requisitos Funcionales

### Módulo de Billetera (Wallet Core)

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| WAL-01 | CRUD de cuentas de billetera (ARS, USD, EUR, etc.) | Must |
| WAL-02 | Depósitos y retiros via transferencia bancaria, tarjeta de crédito/débito, y otros medios | Must |
| WAL-03 | Transferencias P2P entre usuarios de la plataforma | Must |
| WAL-04 | Historial de movimientos con filtros y exportación | Must |
| WAL-05 | Alertas de saldo y notificaciones de movimientos | Should |
| WAL-06 | Múltiples cuentas por usuario con etiquetado | Should |

### Módulo de Instrumentos Tradicionales (TradFi)

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| TRD-01 | Visualización de cotizaciones en tiempo real y diferido | Must |
| TRD-02 | Órdenes de compra/venta: market, limit, stop-loss, stop-limit | Must |
| TRD-03 | Portfolio de instrumentos tradicionales con P&L | Must |
| TRD-04 | Soporte para acciones, bonos, ETFs, ADRs y warrants | Must |
| TRD-05 | Dividendos y eventos corporativos automáticos | Should |
| TRD-06 | Informes fiscales y de rendimiento | Should |

### Módulo de Criptoactivos (DeFi / CeFi)

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| CRY-01 | Soporte para múltiples redes (Bitcoin, Ethereum, Polygon, Solana, etc.) | Must |
| CRY-02 | Wallet de custody (hot wallet) y self-custody opcional | Must |
| CRY-03 | Depósito y retiro de cripto por address/QR | Must |
| CRY-04 | Swap entre criptomonedas | Must |
| CRY-05 | Staking y yield farming (opcional v2) | Could |
| CRY-06 | Integración con Web3 wallet (Metamask, WalletConnect) | Should |

### Módulo de Proveedores (Provider Gateway)

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| PRV-01 | Cambio de proveedor de cotización sin afectar frontend ni lógica de negocio | Must |
| PRV-02 | Cambio de proveedor de ejecución de órdenes sin afectar otras capas | Must |
| PRV-03 | Cambio de proveedor de custody crypto sin afectar wallet | Must |
| PRV-04 | Cambio de proveedor KYC/AML sin afectar onboarding | Must |
| PRV-05 | Soporte para múltiples proveedores simultáneos por tipo de activo/región | Should |
| PRV-06 | Circuit breaker y fallback automático entre proveedores | Should |

### Módulo de Onboarding y KYC

| ID | Requisito | Prioridad |
|----|-----------|-----------|
| KYC-01 | Registro de usuarios con verificación de email/teléfono | Must |
| KYC-02 | KYC nivel 1: identidad básica (DNI, pasaporte) | Must |
| KYC-03 | KYC nivel 2: domicilio, ingresos, perfil de riesgo | Must |
| KYC-04 | KYC nivel 3: persona políticamente expuesta (PEP), dueños beneficiarios (UBO) | Should |
| KYC-05 | Integración con bureaus de crédito y listas OFAC/UN | Should |

## Requisitos No Funcionales

| Categoría | Requisito |
|-----------|-----------|
| **Rendimiento** | Latencia de cotizaciones < 500ms para tiempo real; throughput de órdenes > 1000 TPS |
| **Disponibilidad** | 99.95% uptime; modos degradados cuando un proveedor falla |
| **Escalabilidad** | Horizontal para capa de aplicación; particionamiento por cliente para datos financieros |
| **Seguridad** | OWASP Top 10, encriptación AES-256, TLS 1.3, MFA, hardware security modules (HSM) para keys crypto |
| **Auditabilidad** | Toda operación financiera genera registro inmutable; trazabilidad end-to-end |
| **Compliance** | AML, CFT, FATF, regulaciones locales (CNV, BCRA si aplica Argentina; SEC/FINCEN si aplica USA) |
| **Observabilidad** | Métricas, logs estructurados, distributed tracing en 100% de transacciones |
| **Portabilidad** | Proveedores intercambiables mediante configuración y adaptadores |

## Restricciones

- La plataforma debe soportar operativa en múltiples jurisdicciones.
- Los fondos de clientes deben estar segregados.
- Las keys privadas crypto deben ser gestionadas con HSM o MPC.
