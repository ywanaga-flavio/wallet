# Roadmap de Implementación

## Fase 0: Fundamentos y Diseño (Sprint 0-2)

**Duración**: 4-6 semanas

- [ ] Finalizar análisis de requisitos y arquitectura.
- [ ] Seleccionar stack tecnológico y proveedores iniciales.
- [ ] Diseñar modelo de datos y esquema de base de datos.
- [ ] Definir contratos de API (OpenAPI/Swagger).
- [ ] Crear estructura base del proyecto (monorepo o multi-repo).
- [ ] Setup CI/CD, lint, test frameworks.
- [ ] Implementar `ProviderRegistry` y primer adapter dummy (mock).
- [ ] Setup de observabilidad (logs, métricas, trazabilidad).

**Entregables**:
- Repositorio con estructura base.
- Documento de decisiones arquitectónicas (ADRs).
- API spec v1 publicada.

## Fase 1: Core Wallet (Sprint 3-6)

**Duración**: 8-10 semanas

- [ ] Módulo de autenticación y autorización (MFA, JWT, RBAC).
- [ ] CRUD de cuentas y subcuentas.
- [ ] Depósitos y retiros fiat via proveedor de pagos (uno).
- [ ] Transferencias P2P internas.
- [ ] Historial de movimientos y estados.
- [ ] Notificaciones básicas (email via SendGrid / Twilio).

**Entregables**:
- Wallet funcional con flujo de depósito/retiro/transferencia.
- KYC nivel 1 integrado con un proveedor.

## Fase 2: TradFi - Cotización y Trading (Sprint 7-10)

**Duración**: 8-10 semanas

- [ ] Integrar primer `QuoteProvider` (ej: IEX o Alpaca).
- [ ] Pantalla de cotización y búsqueda de activos.
- [ ] Integrar primer `ExecutionProvider` (ej: Alpaca paper).
- [ ] Órdenes MARKET y LIMIT.
- [ ] Portfolio y cálculo de P&L.
- [ ] Conciliación diaria balance interno vs broker.

**Entregables**:
- Trading de acciones y ETFs operativo.
- Reportes básicos de portfolio.

## Fase 3: Crypto (Sprint 11-14)

**Duración**: 8-10 semanas

- [ ] Integrar `CustodyProvider` (ej: Fireblocks).
- [ ] Soporte para Bitcoin y Ethereum.
- [ ] Generación de addresses y flujo de depósito on-chain.
- [ ] Retiros on-chain con fee estimation.
- [ ] Swaps crypto-crypto (ruteo a exchange o DEX aggregator).
- [ ] Integración Web3 (WalletConnect opcional).

**Entregables**:
- Depósito/retiro/swaps de BTC, ETH, USDC operativos.
- Conciliación on-chain vs sistema.

## Fase 4: Resiliencia y Multi-Provider (Sprint 15-18)

**Duración**: 8-10 semanas

- [ ] Implementar `CircuitBreaker` y `Fallback` en todos los adapters.
- [ ] Segundo adapter por cada tipo de provider.
- [ ] Feature flags para cambio dinámico de provider.
- [ ] Shadow mode: ejecutar ambos proveedores en paralelo y comparar.
- [ ] Disaster recovery y runbooks operacionales.
- [ ] Load testing y optimización de rendimiento.

**Entregables**:
- Cambio de provider de cotización/ejecución via config sin deploy.
- Sistema tolerante a fallas de proveedores.

## Fase 5: Compliance y Escalabilidad (Sprint 19-22)

**Duración**: 8-10 semanas

- [ ] Transaction monitoring y rules engine (AML).
- [ ] Screening en tiempo real OFAC/UN.
- [ ] KYC nivel 2 y 3.
- [ ] Informes fiscales automáticos.
- [ ] Test de penetración y remediación.
- [ ] Escalado horizontal (sharding, regional deployment).

**Entregables**:
- Compliance completo para 1-2 jurisdicciones.
- Certificaciones de seguridad (SOC 2 Type I roadmap).

## Fase 6: Features Avanzadas (Sprint 23+)

- [ ] Bonos y otros instrumentos de renta fija.
- [ ] Staking crypto.
- [ ] Margin trading (evaluación de riesgo).
- [ ] API pública para desarrolladores terceros.
- [ ] App móvil nativa (Flutter o React Native).

## Métricas de Éxito por Fase

| Fase | Métrica | Target |
|------|---------|--------|
| 1 | Transacciones fiat sin error | > 99.5% |
| 2 | Latencia de cotización | < 300ms p95 |
| 2 | Ordenes ejecutadas / colocadas | > 99% |
| 3 | Confirmación on-chain promedio | < 10 min BTC, < 2 min ETH |
| 4 | Uptime con provider caído | > 99.9% (con fallback) |
| 5 | Falsos positivos AML | < 2% |

## Riesgos y Mitigaciones

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Regulación cambia (crypto ban) | Alto | Arquitectura modular; poder deshabilitar módulo crypto sin afectar wallet tradicional |
| Proveedor de ejecución cae o sube precios | Alto | Circuit breaker; múltiples adapters; shadow mode |
| Brecha de seguridad en keys crypto | Crítico | MPC/HSM; seguros cibernéticos; monitoreo 24/7 |
| Latencia en cotizaciones | Medio | Cache inteligente; conexiones WebSocket directas; colocar cache en CDN edge |
